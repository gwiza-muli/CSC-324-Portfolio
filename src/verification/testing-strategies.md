# Testing Strategies

The component of our project that I was responsible for testing is the messaging feature. 

## According to code coverage tools, what aspects of this component are covered with tests?

There are 6 messaging files on the frontend side. According to xcode’s code coverage tool, all 6 of those files had at least 84% coverage: 

InboxStore (keeps the inbox and badge up to date) had 100%.

ChatModels (the chat logic) and MessagingService (the go-between with the database) were close to 100%.

ChatView (the chat screen) and RidesTogetherView (the shared-rides list) were the lowest, around 84–90%.

For the database side, Koast's backend coverage script reported that messaging had that all 14 of the messaging functions were called by tests, 96% of the statements ran, and 90% of all branches were taken. I am crediting Claude for helping me navigate Koast’s scripts and the tables.

![Part of the backend coverage report: each database function's statement and branch coverage](../images/verification/backend-coverage.png)

## What kinds of tests are they?

These tests are a mix of black box and white box tests. For example, the test in ChatModelsTests.swift:135-140 shows a black box test that tests whether a message that is over 2000 characters can send (which goes against the rule that messages cannot be > 2000 characters). This test has functional purpose, because it checks if the feature shows expected behavior. Additionally, ChatModelsTests.swift:43-51 shows a tests which checks that a message that is sent once, only shows on the screen once. That is, the chat screen code should be skipping a message it has already seen.

ChatModelsTests.swift, lines 135–140

```swift
@Test("Length boundary: 1 and 2000 characters send, 2001 doesn't", .tags(.blackBox))
func lengthBoundary() {
    #expect(MessageDraft.canSend("k"))
    #expect(MessageDraft.canSend(String(repeating: "x", count: 2000)))
    #expect(!MessageDraft.canSend(String(repeating: "x", count: 2001)))
}
```

ChatModelsTests.swift, lines 43–51

```swift
@Test("The same message arriving twice (sent + live echo) shows once", .tags(.whiteBox))
func timelineDropsRepeats() {
    var timeline = ChatTimeline()
    let sent = message("hi", from: me)
    timeline.insert(sent)
    timeline.insert(sent)
    timeline.merge([sent, sent])
    #expect(timeline.messages.count == 1)
}
```

## For code that is not covered by tests, why did you not cover them?

For the backend tests, there are 4 lines that aren’t covered, and these are safety checks that cannot possibly happen in practice. Those are: someone not signed in, a ride that no longer exists, or a status that didn't change. The database's other rules stop these cases before those lines run. This is how these barriers are established in our code:

start_conversation is the function the app calls when a user taps "message" on a ride. That is, it runs a series of checks, then finds or creates the chat between the user and another student. Inside that function (lines 295-296), are checks for whether or not the requesting user is a signed in student . More specifically, if the user is null (that is, not signed in), the function does not allow them to start a chat. Importantly, line 296 is actually backup for the database rule that runs when someone calls the function, before its body runs. This database rule (Lines 308-314 in the super-base messaging migration) ensure that functions cannot be called by everyone (which was the default) but rather only signed in users. If the caller somehow gets into start_conversation, then, 296 is the backup stop. 

20261112000001_chats_by_direction.sql, lines 295–297

```sql
  if me is null then
    raise exception 'Not signed in' using errcode = '42501';
  end if;
```

20261003000002_messaging.sql, lines 308–314

```sql
-- Functions can be called by anyone by default. Lock these to signed-in
-- students only (logged-out visitors, the "anon" role, can't call them).
revoke execute on function public.start_conversation(uuid, uuid) from public, anon;
revoke execute on function public.mark_conversation_read(uuid) from public, anon;
revoke execute on function public.get_my_conversations() from public, anon;
revoke execute on function public.is_conversation_member(uuid) from public, anon;
grant execute on function public.start_conversation(uuid, uuid) to authenticated;
```

test_messaging.py, lines 164–166

```python
def test_logged_out_users_cannot_start_conversations(self):
    """A logged-out visitor can't start a chat (EXECUTE on the function is revoked from ``anon``)."""
    self.assertRejected(anon.rpc("start_conversation", {"p_other_user_id": self.lynn.id}))
```

test_driver_rider_chat.py, lines 192–195

```python
def test_logged_out_visitor_gets_nothing(self):
    """EP (not signed in): no inbox, no messages, can't open a chat."""
    self.assertRejected(anon.rpc("get_my_conversations"))
    self.assertRejected(anon.rpc("start_conversation", {"p_other_user_id": self.driver.id}))
```

The same applies for bookings and rides that no longer exist. When we set up the bookings table in Supabase, we made sure that every booking must be assigned to a confirmed ride (so as to not keep someone from remaining booked on a ride even after it was canceled). There are two functions in the database that use and uphold this. In booking_status_message, if the booking doesn’t have a corresponding ride, the function stops. Similarly, ride_card_text– which writes the text to the ride card in a chat and is only used by booking_status_message to write out that ride card text before publishing it– stops if the booking ID it is given has no existing corresponding ride. These checks in these functions, then, mean that there are two checks outside of the database rules that ensure bookings only exist if their corresponding rides are still active. Ultimately, however, we never get to those parts of both of these functions because the database rules always already ensure that deleting a ride deletes its bookings too, so we never get to the point where a booking’s ride is not found.
