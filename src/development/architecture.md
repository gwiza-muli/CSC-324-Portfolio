# Medium-Scale Architecture

The component I chose is UniCab's messaging: the Messages tab, the chat screen and the backend behind them. I designed it from end to end, so I wrote the database tables and their security rules, `MessagingService` (the Swift class that talks to the backend), and the chat screens themselves.

## What architectural pattern does it use?

- Messaging follows a client–server pattern. The iOS app is the client, which shows the screens and sends requests, while Supabase is the server, which stores every message and decides who is allowed to read and send. This means the two phones never talk to each other directly: when Cindy texts Lynn, the message goes from Cindy's phone to Supabase and only then to Lynn's phone.
- The most important decision I made was to put the rules in the database rather than in the app. Postgres checks every read and write with Row-Level Security (RLS), and I did this because the app sits outside the trust boundary: anyone can modify an app or send requests by hand, so a rule that lives only in Swift wouldn't really protect anything.
- We didn't start here. Our first backend was a small Node.js server with Express and Better Auth that only handled sign-in, which would have meant writing every endpoint, every permission check and our own live-update server. In October I moved us to Supabase, which gave us sign-in, a REST API and live updates without writing a server, plus one place for all the rules. The trade-off is that we now depend on one provider and write our rules in SQL, which is harder for the whole team to read than Swift.

## What components come out of this pattern, and what are they made of?

- **The iOS app**, written in Swift and SwiftUI with async/await and the supabase-swift library. It has the screens (`MessagesView` and `ChatView`), shared state like the unread badge (`InboxStore`), and `MessagingService`, which makes every request so that no screen ever builds one itself.
- **Supabase Auth**, which checks the code a student gets by email and returns a JWT, a signed token holding their user id.
- **The REST API (PostgREST)**, which turns the app's HTTP requests into SQL and runs them as the signed-in student, not as an admin.
- **Postgres**, which stores the chats and messages and enforces every rule through RLS policies, SQL functions, a `CHECK` constraint and triggers.
- **Realtime**, which keeps a WebSocket (a connection that stays open so the server can push to it) open to each phone, and pushes a new message the moment it's saved.

## How do the components work together?

This sequence diagram follows one message from Cindy to Lynn: time runs downward, solid arrows are requests and dashed arrows are responses.

![Sequence diagram of Cindy sending a message to Lynn through Supabase Auth, the REST API, Postgres and Realtime](../images/architecture/message-sequence.webp)

- **Sign in (steps 1–2).** Cindy enters the code from her email and Auth hands back a JWT. The app attaches it to every request after that, so the server always knows who is asking without the app ever having to say "I am Cindy."
- **Subscribe (step 3).** When Lynn opens the chat, her phone opens a WebSocket and subscribes to new messages in that chat. This way her phone doesn't have to keep asking "anything new?", because the server tells it:

  ```swift
  let inserts = channel.postgresChange(InsertAction.self, schema: "public",
      table: "messages", filter: .eq("conversation_id", value: conversationId))
  try await channel.subscribeWithError()
  ```

- **Send (steps 4–8).** The app sends only the chat id and the text, never who the sender is. The REST API verifies the JWT and runs the `INSERT` as Cindy, and Postgres checks the RLS policy I wrote:

  ```sql
  with check (
    sender_id = (select auth.uid())                              -- sending as yourself
    and (select public.is_conversation_member(conversation_id))  -- you're in this chat
    and (select public.can_message(conversation_id))             -- you share a ride that's still on
  )
  ```

  A `CHECK` constraint makes sure the text has 1–2,000 real characters, and a trigger stamps the time on the server. If everything passes, the server answers `201 Created` and Cindy's bubble appears.
- **Deliver (steps 9–11).** Realtime reads the new row from Postgres's write-ahead log, re-checks RLS for Lynn, and pushes the message over her WebSocket. The filter in step 3 only narrows what she asks for and isn't the security; what keeps a student from receiving messages from chats they aren't in is this RLS check.
- **Mark as read (step 12).** Lynn's app calls `mark_conversation_read` and her unread badge goes back to zero.
- **When a check fails,** nothing is saved: Postgres raises error `42501`, the REST API returns `403`, and the app asks `can_message` why. If the two no longer share a ride, it swaps the text box for "You can only message Lynn while you have a ride together," so the server decides and the app explains.

## Why this design?

- The same RLS rules protect loading a chat, sending in it and receiving live messages, so no new screen we add can sneak around them.
- `MessagingService` is handed its Supabase client instead of creating one, so our tests can give it a fake server and check the exact request it makes.
- The cost is that our logic is split between Swift and SQL, and changing a rule means writing a new database migration instead of just editing the app. I think that's worth it, since trusting the phone isn't safe in an app where students arrange rides with each other.
