# Quality

## Internal quality

Internal quality, as I understand it, is how the project looks from the inside, to the person who has to read and change the code.

If a new developer cloned UniCab the first place I would send them is the root README, the instructions file at the top level of the project. It explains what the app does, what to install, how to get it running, and how to run the tests and check code style. It also explains how to set up a separate backend. Once they start working in a particular area, there are four more READMEs, one each for Supabase, tests, formal verification, and sample data. The testing README is the one I find most useful, because it tells you what each test folder checks, how long the tests take, and which ones need a network connection. Plenty of information for a developer to understand what tests are appropriate.

CodeBase/UniCab/tests/README.md

| Folder | What does it run | Network? |
|---|---|---|
| `UnitTests/` | One small piece of the app on its own, with sample data built in the test | No |
| `ScreenTests/` | Whole screens, drawn once with sample data. Proves they draw without crashing, not that they look right | No |
| `ServiceTests/` | The app's data code (`HomeService`) against a fake Supabase: what it asks the database for, and what it does with the answer | No |
| `IntegrationTests/` | The app's data code (`HomeService`, `MessagingService`) against the real Supabase project, as throwaway students | Yes. Skipped without keys |
| `UITests/` | The whole running app, tapped like a person would | Some of them |

The source code is organized in a similar way. If I am working on sign-in, I start in `src/Auth`. For messaging, I go to `src/Communications`, and for rider-specific screens I go to `src/Home/Rider`. The tests are grouped by what they exercise, starting from individual functions and going up through screens, services, and full interactions. The app also divides responsibility in a consistent way. Essentially, screens handle what the student sees and does, while services (like `MessagingService` and `HomeService`) handle the requests to Supabase( my Abstraction and Architecture pages show this in more detail). In practice, it means I can often tell which part I need to change before opening a file.

We also spent time making the code easier to read once someone finds it. Across 118 Swift files and about 13,500 lines, I counted 1,319 lines of documentation comments (using Claude) , which is roughly one line in ten. In addition to the high count, the comments themselves are very explanatory. For example, my October 4 comment on `authErrorMessage` explains why I distinguished between kinds of sign-in failures “instead of always blaming the connection.” That is, the comment gives the next person a solid to keep that distinction when they edit the function. Commit `f804055` was a deliberate documentation pass across the backend, tests, and Swift code. scanning over our codebase with Claude, I also found no TODO, FIXME, or HACK markers  in the Swift, Python, or SQL files we counted.

AuthClient.swift, commit aebe2e7 (October 4)

```swift
/// Turns a sign-in error into a message a student can act on, instead of
/// always blaming the connection. Also prints the real error to Xcode's
/// console so teammates can see what actually went wrong.
func authErrorMessage(_ error: Error, fallback: String) -> String {
```

Of course, some of this consistency comes from the various tools we used. SwiftLint is a tool that checks Swift code using a set of style rules, and our `.swiftlint.yml` file (its settings) explains the exceptions we make, including why `me` is an allowed name for the signed-in student. We have a pre-commit hook, which is a script that runs automatically before each commit, and it runs swift-format when that is installed. We also have separate lint workflows, one for checking only the changed files and one for checking the entire project. In commit `42731aa`, we made a pass to wrap lines over 120 characters and give closure parameters clearer names. This makes a diff (the line-by-line view of a change) easier to read when the  behavior change is small and could go unnoticed.

CodeBase/.swiftlint.yml

```yaml
    # Short names that are words, or the usual names where they're used.
    - id
    - me  # the signed-in student
    - to  # a trip's destination, next to `from`
    - by  # TimeLimit.by(date)
    - ok  # whether a request succeeded
    - pm  # the AM/PM wheel
```

.githooks/pre-commit

```bash
#!/bin/bash
# Formats the Swift files you're committing with swift-format (it comes with Xcode), so every commit
# has formatted code. The rules are in CodeBase/.swift-format and agree with SwiftLint's.
#
# Turn it on once per clone, from the repository's top folder:
#     git config core.hooksPath .githooks
```

The test suite gives a developer several ways to check their work. The frontend has 374 Swift tests across 48 files, which break down as follows:

1. 244 unit tests
2. 38 screen tests
3. 66 service tests, which use a fake Supabase instead of the real one
4. 26 UI tests

The backend has 411 pytest tests across 27 files. Some of the UI tests run Apple’s `performAccessibilityAudit`, which automatically checks a screen for accessibility problems, and we used Z3 to compare the app’s messaging rules with the database’s rules ( I am aware of Z3's limitations, though). Importantly, tests that need a live backend skip themselves in xcode when the keys they need are missing on someone’s laptop. This means a newcomer can still press ⌘U (the Xcode shortcut for running the tests) and get useful feedback before they have set up Supabase access. [PR #111](https://github.com/grinnell-csc324-fall-2026/UniCab/pull/111)

CodeBase/UniCab/tests/UITests/AccessibilityAuditUITests.swift

```swift
override func setUp() async throws {
    continueAfterFailure = true
    guard UITestBackend.isConfigured else {
        throw XCTSkip("Needs CodeBase/Supabase/.env or SUPABASE_* environment variables")
    }
    // ...
}
```

Our six GitHub Actions workflows cover frontend and backend testing, coverage, and linting. The backend coverage workflow starts with a fresh Supabase instance and applies the migrations. So beyond the coverage number, it also checks whether those files can still build the database from scratch, which is always an important check to a in incoming backend developer. There are 24 timestamped migrations and 22 rollback scripts. With these, I can follow how a rule changed over time, and for most migrations there is a matching script to undo the change. Rules like who can read a chat or how many seats are available are also enforced in the database itself, so a change to one screen can’t accidentally remove them.

Of course, our project history is another major feature that would help the incoming developer understand how we reached certain milestones. PRs #110 and #111 are examples of changes with a specific purpose, and, in particular, their descriptions and commit messages give a very good idea of what they change in the codebase and future steps . For work distribution we used labels, priorities, assignees, and a sprint board to track work on github. Our usual process was to work on a branch, open a PR, run checks, get feedback, and merge. We also made it easier to test and demo the app without email sign-in getting in the way. The sample-data script fills a test version of our backend with fake rides, so the app has something to show when you open it. Normally, Supabase emails a sign-in code, but our development email setup only sent about two emails an hour for the whole team. Instead, `dev_login_code.py` gets a code for a test account without sending an email, and you type it into the “Enter a code (dev)” button, which only appears in debug builds, so real users never see it. Thus, we could rehearse sign-in as many times as we needed without using up the shared email limit. Nice

### What to change:

The first thing I would improve is how well the repository reflects work we have already done. The README still listed until very recently “Profile and account setup” under Future Work, even though PR #108 implemented them (Claude caught this mistake). We sometimes had this same issue of synching our unfulfilled tasks to the work that had been done in our Issues page. For example Issue #98 is still open even though #108 included the fix. Here, I would put a closing reference like “Fixes #98” in the PR description, so that the issue closes on its own when the fix merges to main.

I would also make reviews easier to see after the fact. We often reviewed changes in person or on WhatsApp, which made things hard to track. As a result, someone reading a PR later can’t easily tell what a teammate checked or what concerns they raised, unless if they’re added to all other communciation media. Inside the code, I would start breaking up our largest files: `RiderHomeView.swift` (524 lines), `ChatModels.swift` (393), and `RideDetailView.swift` (388). I would split out pieces that have a clear job, like one section of a screen, or a set of display rules that can be tested on its own.

Finally, I would make the backend tests easier to run independently. As of right now they all share one hosted Supabase project,  meaning that teammates’ runs can interfere with each other, and an interrupted run can leave test accounts behind, as we recorded in #97. I would make a local Supabase instance the default for development, using the coverage workflow as a starting point (it already starts from a fresh instance). For the tests that still need the hosted project, I would add cleanup that can pick up accounts left by a previous run. I would also have CI (our automated checks) flag coverage regressions in the areas we rely on most (like booking seats or messaging). Currently it only reports the numbers, so a PR can still pass even if coverage drops.

<figure>
<img src="../images/verification/backend-coverage.png" alt="Part of the backend coverage report: each database function's statement and branch coverage">
<figcaption>Part of the backend coverage report from CI: it lists the numbers, but nothing fails if they drop</figcaption>
</figure>

## External

In needfinding, my interviewee told me that knowing the other people were Grinnell students made her more comfortable arranging a ride. We carried that into the app in two ways:

1. The backend only accepts sign-ups from grinnell.edu addresses.
2. We use 21 row-level security policies that decide which rows each signed-in user is allowed to see or change.

migrations/20261003000001_profiles_rides_bookings.sql

```sql
begin
  if new.email is null or lower(new.email) not like '%@grinnell.edu' then
    raise exception 'UniCab is only open to @grinnell.edu email addresses';
  end if;
```

migrations/20261003000002_messaging.sql

```sql
create policy "Members can read messages"
  on public.messages for select
  to authenticated
  using ((select public.is_conversation_member(conversation_id)));
```

For the messaging, we tested this separation by signing in as a different student and checking that they could not read a conversation they weren’t part of. We also addressed the findings from Supabase’s Security Advisor by restricting access to the functions it flagged, and by making sure only the scheduled job from #110 can mark stale seat requests as expired. That is, a student’s app can’t trigger that, so nobody can expire someone else’s request early.

![Security Advisor before the fixes: 0 errors, 33 warnings, 0 suggestions](../images/security/security-advisor-before.png)

![Security Advisor after the trigger-function fix: 0 errors, 21 warnings, 0 suggestions](../images/security/security-advisor-after.png)

migrations/20261210000002_expire_requests_cron_only.sql (PR #110)

```sql
revoke execute on function public.expire_stale_requests(interval) from public, anon, authenticated;
grant execute on function public.expire_stale_requests(interval) to service_role;
```

I also wanted the app to tell students about errors in a way that pointed them to things they could actually act on, instead of a vague error that leaves them guessing. In line with this, in my October 4 sign-in changes, I extracted three cases from what looked like a plain connection problem. Those three were, an expired code, an invalid or non-Grinnell email address, and a rate limit (when too many sign-in attempts happen in a short time because of our Supabase plan). since each of these require different actions, we ensure to display what those differet actions were instead of showing them all as a connection error. Similarly, if a saved session has expired, the student is sent back to the sign-in screen so they can simply sign in again. We did the same for seat requests in commit `4dbeb20`, so that when a request fails, the student sees a plain-language message explaining what happened. The database also has its own checks as a backup, so even if something slips past the app’s screens, the database itself still refuses anything that breaks our rules (security!). It rejects blank messages, and it enforces seat limits even if two riders request the last seat at around the same time (that is, a ride can never end up with more riders than it has seats).

RequestSeatMessage.swift, commit 4dbeb20 (October 17)

```swift
static func text(forDatabaseMessage message: String) -> String {
    let lower = message.lowercased()
    if lower.contains("duplicate") || lower.contains("unique") {
        return "You already asked for a seat on this ride."
    }
    if lower.contains("own ride") { return "That's your own ride." }
    if lower.contains("not open") { return "This ride is no longer open." }
    if lower.contains("not enough seats") { return "This ride is full." }
    if lower.contains("not found") { return "That ride is no longer available." }
    return "Couldn't send your request. Check your connection and try again."
}
```

migrations/20261025000001_message_blank_bodies.sql

```sql
alter table public.messages add constraint messages_body_check
  check (body ~ '[^[:space:]]' and char_length(body) <= 2000) not valid;
```

migrations/20261003000001_profiles_rides_bookings.sql, inside `respond_to_booking`

```sql
--   How:  1. Locks the booking and its ride ("for update") so two taps at
--            the same moment can't both grab the last seat.
  select * into b from public.bookings where id = p_booking_id for update;
  -- ...
  select * into r from public.rides where id = b.ride_id for update;
  -- ...
    if b.seats > r.seats - r.seats_filled then
      raise exception 'Not enough seats left';
```

In line with my needfinding interview, the part of UniCab I was most interested in evaluating was whether it actually made coordinating a ride easier. As shown in our demo, once a request is accepted by the driver, the rider and driver get a chat where they can agree on where to meet or talk about gas money. On the backend, the new messages come in through Supabase Realtime, and the unread badge updates without the student rider having to refresh the inbox. In the evaluation, the participant told me the ease of communication was what she was referring to during our needfinding interview. She also got through sign-in, posting a ride, chatting, and cancelling without much interference or guidance from me. When she cancelled, she quickly found the action and entered the reasoning (which is required) , so that the rider is informed on what happened to their ride.

Also Some parts of the interface worked because they were already familiar, at least to longtime Apple users. Evidence for this comes from my evaluation, where the participant understood the one-time code screen, the date pickers, and the unread badge without any explanation from me. On my UI Design page, I explain how I used Apple’s tab bar, sheets, system colors, and text styles to give students that familiarity. For VoiceOver (Apple’s screen reader), we grouped related content, like reading the sender and the message together.

ChatView.swift

```swift
private func bubble(_ message: Message) -> some View {
    let mine = message.senderId == me
    return HStack(alignment: .bottom, spacing: 8) {
        // ... profile photo and the message bubble
    }
    .accessibilityElement(children: .combine)
    .accessibilityLabel("\(mine ? "You" : otherName): \(message.body)")
}
```

### What to change:

If I had more time, my first fix would be making requests harder for drivers to miss, something I only noticed after the evaluation. currently, nothing tells a driver that a student has asked for a seat: the request list doesn’t refresh on its own, and no badge or alert appears. Since an unanswered request expires an hour after the ride leaves, a driver who never saw it could have left a student without a ride they would otherwise have gotten. I would start with a request badge like the one we already use for Messages, and then make the list update live. Push notifications would be the next step, since at the moment students have to open UniCab to see anything new. On the Offer a Ride form, I would also give the date and time pickers more room, try putting them on separate rows, and test the result on more different sized iphones.

There are two other problems I would address before expecting a larger group of students to use the app:

1. The email setup we have is limited to two emails per hour, so we’d have to get a paid supabase plan.
2. Because of the character count discrepancy between Swift and Supabase, some users may encounter errors with emojis (this is explained in my verification competency).

As a part of our security wishful thinking, it would also be nice to have a reporting feature. Also, much further down the line, it would be nice to have in-app payment.
