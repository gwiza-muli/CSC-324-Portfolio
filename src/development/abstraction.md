# Medium-Scale Abstraction

The code I chose is `MessagingService`, the Swift class I wrote that sits between UniCab's chat screens and our Supabase backend. Every time the app opens a chat, loads messages, sends one, listens for new ones or clears an unread badge, it goes through this one class.

## What functionality does it abstract away?

- It hides everything about *how* the app talks to the backend. That includes:
  - the names of our tables and database functions (`messages`, `get_my_conversations`, `mark_conversation_read`, `can_message`);
  - the exact parameter names those functions expect (`p_conversation_id`);
  - the JSON going back and forth;
  - the WebSocket channel that delivers live messages.

  A screen just asks for what it wants in plain Swift, like "send this text to this chat," and gets back a Swift `Message`.
- It also hides the small tricks needed to get the data right. For example, to load a chat I ask the database for the newest 50 messages, newest first, so that the limit keeps the latest ones. Then I flip the list, because a chat screen shows the oldest at the top. None of the screens have to know that's happening:

  ```swift
  func messages(in conversationId: UUID, limit: Int = 50) async throws -> [Message] {
      let newestFirst: [Message] = try await client
          .from("messages")
          .select()
          .eq("conversation_id", value: conversationId)
          .order("created_at", ascending: false)
          .limit(limit)
          .execute()
          .value
      return newestFirst.reversed()
  }
  ```

- On top of that, it hides the messy parts of live updates. Realtime sends timestamps in a Postgres format the default decoder can't read, so the class carries its own decoder (`parsePostgresDate`). That way a live message comes out as the same `Message` type as one loaded normally.

## How does it achieve abstraction mechanically?

- **Encapsulation.** The Supabase client is stored as `private let client`, so the only way into the backend from the chat screens is through the class's methods. Each method is one clear action in Swift terms:

  ```swift
  func startConversation(with otherUserId: UUID, rideId: UUID? = nil) async throws -> UUID
  func conversations() async throws -> [ConversationSummary]
  func messages(in conversationId: UUID, limit: Int = 50) async throws -> [Message]
  func send(_ body: String, to conversationId: UUID) async throws -> Message
  func markRead(_ conversationId: UUID) async throws
  func subscribe(to conversationId: UUID, onMessage: @escaping @Sendable (Message) -> Void) async throws -> RealtimeChannelV2
  func canMessage(_ conversationId: UUID) async throws -> Bool
  ```

- **Hiding the backend's shape inside each method.** Parameter structs like `struct Params: Encodable { let p_conversation_id: UUID }` are declared *inside* the method that uses them, so the snake_case names the database wants never leak out to the rest of the app. In the other direction, the models (`Message`, `ConversationSummary`) use `Codable` with `CodingKeys`, which turn the database's `conversation_id` into Swift's `conversationId`.
- **A callback instead of a stream.** `subscribe` does all the live-update work inside:
  1. opens the channel;
  2. asks for new rows in this chat;
  3. runs a background `for await` loop that decodes each one, and skips anything broken instead of crashing.

  The caller only hands it a closure, `onMessage`, which receives finished `Message`s.
- **One contract for every method.** Every method is `async throws` and has a doc comment saying what it takes, what it returns and when it throws (for example, that a message must be 1–2,000 characters). So a teammate can use the class from the documentation without reading the code.
- **Dependency injection.** The class doesn't create its own client. It's handed one in `init(client:)`, which is what lets our tests swap in a fake server.

## What purpose does it serve in the larger program?

- It lets every screen work with messaging without knowing anything about Supabase:
  - `ChatView`, `InboxStore`, `RidesTogetherView` and the "Message" button on a ride's detail page all use it;
  - not one of them names a table or a database function.

  Opening a chat from a ride is a single line:

  ```swift
  openChat = try? await MessagingService(client: supabase)
      .startConversation(with: ride.creatorId, rideId: ride.id)
  ```

- It made the backend easier to change. When Koast added database functions like `get_chat_rides` and `get_ride`, I wrapped each one in a new method here (`chatRides(_:)` and `ride(_:)`), so the screens called a Swift method and never touched the new function names.
- It made messaging testable. Because the client is passed in, our service tests give `MessagingService` a `SupabaseClient` wired to `FakeSupabase`, check the exact request it builds, and feed it canned responses, all without a network.
- It isn't perfect, and that's something I'd fix next. `subscribe` returns the SDK's own `RealtimeChannelV2`, and to stop listening, `ChatView` and `InboxStore` call `supabase.removeChannel(channel)` directly. That's the one place where Supabase leaks past the abstraction. A cleaner version would return a small handle of our own with a `stop()` method, so that the screens never see an SDK type.
