# Medium-Scale Abstraction

When a student taps Send in UniCab, the chat screen already has two things: the text they typed and the ID of the conversation. I wrote MessagingService so those are the only inputs the screen has to pass along to send the message. The service handles which Supabase table to use, what the database calls each field, and how to turn the response from the database into a Swift Message. That same idea applies to loading a chat, marking it as read, and listening for new messages. For instance, the messaging service sets up the live subscription for a valid conversation and handles the different timestamp formats it can receive.

This setup was aided by Claude. I made the Supabase client a private let inside MessagingService. The app sets up one shared Supabase client, which it uses to talk to the database. When ChatView creates a MessagingService, it passes in that client, and the service saves it in a private property so it can reuse it whenever it needs to send or load messages. Other parts of the app use methods named for what they want to do, like messages(in:) or markRead(_:). For a method like send, the async throws signature tells the caller that the operation may take time and can fail, while -> Message tells it what it gets back if the request succeeds.

Here you can see where MessagingService takes the app’s shared Supabase client and saves it in a private property so it can use that same connection for later requests.

MessagingService.swift, lines 17–24

```swift
final class MessagingService: Sendable {
    /// The shared Supabase connection (see `supabase` in AuthClient.swift).
    private let client: SupabaseClient

    /// - Parameter client: the app's shared `SupabaseClient`.
    init(client: SupabaseClient) {
        self.client = client
    }
```

The send method shows what that interface hides. It takes a string and a conversation ID, then builds a record whose fields match the database columns. In particular, the screen’s Swift parameter conversationId switch to conversation_id in the record sent to Supabase. After inserting the record into messages, the service asks Supabase to return the saved row as a single object (since, by default, supabase doesn’t return the message, and if it does, it send its as a list, which is inconvenient) and gives it back to the caller as a Message struct.

Below is also the code from send. the service takes the text and conversation ID, puts them in the format Supabase expects, and returns the saved message as a Swift Message struct.

MessagingService.swift, lines 99–112

```swift
func send(_ body: String, to conversationId: UUID) async throws -> Message {
    // Snake_case names to match the database columns.
    nonisolated struct NewMessage: Encodable {
        let conversation_id: UUID
        let body: String
    }
    return try await client
        .from("messages")
        .insert(NewMessage(conversation_id: conversationId, body: body))
        .select()   // ask the database to send back the saved row...
        .single()   // ...as one object instead of a list
        .execute()
        .value
}
```

We can see the call that triggers the database request in ChatView below: The code around it shows what the screen is responsible for: checking that the draft is ready to send, preventing another send while the request is in progress, and adding the saved message to the conversation before clearing the text box.

From the screen’s side, sending takes one call to service.send, and the lines right after it add the saved message to the chat and clear the text box. Prime abstraction

ChatView.swift, lines 317–324

```swift
private func send() async {
    guard MessageDraft.canSend(draft), !sending else { return }
    sending = true
    defer { sending = false }
    do {
        let saved = try await service.send(MessageDraft.cleaned(draft), to: conversationId) //here!!
        timeline.insert(saved)
        draft = ""
```

What made this a medium-scale abstraction for me was how much of the app could reuse it. ChatView, InboxStore, RidesTogetherView, and RideDetailView all call into the same service for different tasks. For example, the Message button on a ride’s detail page calls startConversation to open the right chat. If I change how the app sends a message or looks up a conversation, I can make that change in the service. As long as the method still takes the same inputs and returns the result its callers expect, the screens can keep using it the same way. I should also note that each screen must make its own copy of MessageService.
