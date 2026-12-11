# Testing Strategies

The component I was responsible for testing is UniCab's messaging, from the database rules that decide who can read and send, through `MessagingService`, up to the Messages tab and the chat screen. I wrote most of its tests on both sides, the Swift tests in Xcode and the Python tests that run against the database.

## What do the coverage tools say is covered?

- On the app side, I ran the whole test suite in Xcode with code coverage turned on (unit, service, live-backend and UI tests together). This is line coverage, meaning the share of lines that at least one test ran:

  | File | What it is | Lines covered |
  |---|---|---|
  | `InboxStore.swift` | the inbox list and unread badge | 100% (48/48) |
  | `ChatModels.swift` | the chat's rules: time labels, drafts, ride card text, who's driving | 99.1% (221/223) |
  | `MessagesView.swift` | the Messages tab | 99.2% (240/242) |
  | `MessagingService.swift` | every request to the backend | 98.7% (152/154) |
  | `ChatView.swift` | the chat screen | 90.2% (527/584) |
  | `RidesTogetherView.swift` | the list of rides you've shared | 84.0% (131/156) |

  For comparison, the app as a whole is at 81.7%, so messaging is one of the best-covered parts of it.
- On the database side, our backend coverage tool (which Koast built and which runs on GitHub) measures something stricter, branch coverage: for every `if` in a database function, it checks whether the tests took both paths. Across the whole backend, the tests run 92% of branches and 95% of statements, and every one of the 51 functions is called at least once. None of the messaging functions (`start_conversation`, `get_my_conversations`, `mark_conversation_read`, `can_message`) are among the least covered.
- Some of what matters most can't be measured by any tool. The RLS policies, the rules that stop an outsider from reading or sending in a chat, aren't code that runs line by line, so no tool can count how much of them ran. I covered them with tests instead: `test_messaging.py` alone has 27, such as an outsider can't read messages, you can't send as someone else, and you can't backdate a message.

## What kinds of tests are they?

- **Unit tests** check one small piece of logic on its own with sample data, such as `ChatModelsTests`, `RideCardTests` and `InboxSideTests`. I designed them two ways and tagged them in Swift Testing:
  - **black-box** (31 tests) checks what a student would notice without looking at the code;
  - **white-box** (18 tests) reads the code and goes after its hidden paths, like fallbacks and tie-breaks.
- I picked their inputs with **equivalence partitioning** and **boundary value analysis**. For a message draft, the groups are blank, normal and too long, and I tested right on the edges, since that's where bugs hide:

  ```swift
  @Test("Length boundary: 1 and 2000 characters send, 2001 doesn't", .tags(.blackBox))
  func lengthBoundary() {
      #expect(MessageDraft.canSend("k"))
      #expect(MessageDraft.canSend(String(repeating: "x", count: 2000)))
      #expect(!MessageDraft.canSend(String(repeating: "x", count: 2001)))
  }
  ```

- **Service tests** run `MessagingService` against `FakeSupabase`, a pretend server, and check the exact request it sends (the right database function, with the right parameters) without touching the network.
- **Integration tests** run the real `MessagingService` against our real Supabase project. They sign in as throwaway test students who really send, receive live and mark messages read, and delete the accounts afterwards.
- **Backend tests** in Python (pytest) act as different students against the database and check that the rules hold, such as an outsider being refused or a blank or 2,001-character message being rejected. These are the tests that prove the security, since the app can be skipped but the database can't.
- **UI tests** (XCUITest) tap through the real app in the simulator the way a student would. For example, an accepted ride opens a chat and opening it clears the badge, a message from the other person shows up live and the student can reply, and a cancelled ride shows its reason and turns the chat read-only.

## Why isn't the rest covered?

- **`ChatView` (90%).** Most of what's missing is the path where sending fails (`send()` is at 75%), when the network drops or the last ride ends while the chat is open. Making that happen on purpose in a UI test is hard. It's also partly covered elsewhere, since the backend tests check that the database refuses the message, and the logic behind the lock note is unit tested. The rest is view code for rare states, like the character counter that only appears past 1,800 characters. I tested its rules in `MessageDraft` instead of typing 1,800 characters in a UI test.
- **`MessagingService` (98.7%).** The two missing lines are the error thrown when a live message has a date in a format we don't recognize. Realtime always sends the same format, so a test would need a fake malformed message. I'd add one with a little more time, but it's a defensive check, not a path students take.
- **`RidesTogetherView` (84%).** The gaps are mostly in how each ride row is drawn and where it links. The UI test opens one ride from the list, not every kind of row, and I chose to test which rides belong in the list on the backend (`get_rides_together` and `get_chat_rides`), which is where the real logic lives.
- **The backend's 16 untested statements** are almost all error checks for situations the app can't create, like a caller who isn't signed in, or a ride that doesn't exist. They're there for safety in case someone skips the app and calls the database directly.
- Overall I aimed for full coverage of the logic and the rules, and accepted gaps in drawing code and rare failure paths, where a test would cost a lot to write and catch little.
