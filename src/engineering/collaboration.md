# Collaboration

## 1. Fixing blank messages with Koast [(PR #54)](https://github.com/grinnell-csc324-fall-2026/UniCab/pull/54)

While writing the backend chat tests for issue #33, I tried sending a message that contained only a space, a newline, and a tab. The database accepted it, even though it would look empty to the person receiving it. I traced the problem to a rule I had written earlier. It used btrim, which removed regular spaces but didn’t recognize tabs and newlines as spaces. I wrote a migration in sql to require at least one character that isn’t whitespace. (Commit 86ac60f.)

test_driver_rider_chat.py, lines 244–249 (commit 86ac60f)

```python
def test_spaces_do_not_count_as_text(self):
    """Only spaces/new lines is refused, but surrounding spaces around real text are kept."""
    self.assertRejected(self.body(" \n\t "))
    saved = self.body("  hi  ")
    self.assertOk(saved)
    self.assertEqual(saved.data[0]["body"], "  hi  ")
```

message_blank_bodies.sql, lines 21–24

```sql
alter table public.messages drop constraint if exists messages_body_check;

alter table public.messages add constraint messages_body_check
  check (body ~ '[^[:space:]]' and char_length(body) <= 2000) not valid;
```

SInce Koast and I are backend, the fix affected both of us. Committing the migration to GitHub gave Koast a chance to look it over, but the database would keep using the old rule until I applied it. His automated backend check was still failing for that reason, so I waited for his go-ahead before making the change.

We also both tried to update the PR branch around the same time. Koast had already brought in the latest changes from main and fixed an outdated test, so I kept the version he pushed. Once he gave me the OK in our team chat, I applied the migration, all 178 backend tests passed, and he merged the PR on October 29. His approval happened in chat, so the PR timeline shows the merge but our conversation is where we agreed to apply the change. Koast merged it in merge commit 22700d0.

![PR #54's Backend tests check: pytest succeeded on Oct 28](../images/collaboration/pr54-backend-check.png)

## 2. Filing the Profile page PR with Nicky and Koast ([PR #108](https://github.com/grinnell-csc324-fall-2026/UniCab/pull/108))

I opened this PR to build the app side of Koast’s Profile Plan using the backend he added in PR #101, which I had merged on December 3. My work covered first-time account setup, editing your own profile and uploading a photo, deleting your own account, and viewing other students’ profiles. I also added unit tests, tests for the live backend, and UI tests.

The part I needed to talk through with Nicky was what happened right after sign-in. Her existing UI tests assumed a new account would land on Home. Since this PR was about profile setup, however, my change sent new accounts (so, right after verification code/sign up)  to the account setup first, so those tests needed to finish setup before continuing. The automated PR checks could still show green because they didn’t run the UI tests. I asked Nicky on the PR if I could add one finishSetup() call to each of her two test files. 

AccessibilityAuditUITests.swift (commit 7f64973)

```diff
  let code = try await rider!.signInCode()
+ try await rider!.finishSetup()  // straight to Home, past first-time setup
```

SignedInUITests.swift (commit 7f64973)

```diff
  let code = try await student!.signInCode()
+ try await student!.finishSetup()  // straight to Home, past first-time setup
```

In this PR, I showed her exactly what I wanted to change before editing her test files. She replied that she was fine with it and that the change was necessary because the sign-in flow had changed. I kept the edits to the two setup lines in addition to one minor text update, noted her approval in the commit titles, and requested reviews from both her and Koast. Nicky approved and merged the PR on December 7. (Commits 7f64973 and dcfd76b.)

![My question to Nicky at the end of PR #108's description](../images/collaboration/pr108-ask-nicky.png)

![Nicky's reply on PR #108](../images/collaboration/pr108-nicky-reply.png)

## 3. Reviewing Nicky’s ride-booking PR ([PR #73](https://github.com/grinnell-csc324-fall-2026/UniCab/pull/73))

Nicky assigned me to review her ride-booking PR, which had 37 commits covering ride offers, seat requests, ride details, a folder reorganization, and our first automated frontend checks. I built her branch and ran 150 unit, screen-drawing, and live-backend tests, along with 13 UI tests that all passed. In a review comment, I flagged two things I thought we could follow up on after merging: placemark used an older API, and a warning in a screen-drawing test would become an error under Swift 6. I posted that feedback as a regular PR comment, which is why GitHub’s formal review sidebar says “No reviews.” I merged the PR on October 29. (Merge commit 7d43a32.)

![My review comment on PR #73](../images/collaboration/pr73-review-comment.png)

ScreenDrawTests.swift, lines 49–51 (as merged in 7d43a32)

```swift
static func mine(_ status: String, ride: FeedRide = Sample.ride) -> MyBooking {
    MyBooking(booking: booking(status), ride: ride)
}
```

The review also mattered for work I had already started. I had opened my Feed and Messages PRs, #55 and #56, on top of Nicky’s branch while it was still under review. Since my changes depended on hers, the team had to keep track of which work had actually been reviewed and what needed to merge first. Nicky raised a concern about that setup, and I also had to account for the fact that the automatic frontend checks only ran on PRs targeting main.

I closed #55 and #56, finished reviewing and merging Nicky’s PR first, then reopened my messaging work as #74 with main as its target. That gave us a shared version of the app to build on. Nicky then identified two issues, #76 and #77, that needed to be resolved before the messaging PR could go into main, and she merged it later.

## 4. Changing when pending ride requests expire ([PR #110](https://github.com/grinnell-csc324-fall-2026/UniCab/pull/110))

Unicab gives drivers an hour (grace period) after a ride’s scheduled departure to accept a pending request, which is a useful feature if a rider is running late and the driver wants to let them on. While looking at a warning from Supabase’s Security Advisor, I realized that a signed-in student could cause those requests to expire before that hour was up. Koast had originally allowed students to run the expiry function because it only affected rides whose scheduled departure had already passed. I proposed letting the scheduled job handle expiry on its own, and I updated the backend tests to check that behavior.

20261210000002_expire_requests_cron_only.sql, lines 30–31

```sql
revoke execute on function public.expire_stale_requests(interval) from public, anon, authenticated;
grant execute on function public.expire_stale_requests(interval) to service_role;
```

I wanted Koast to weigh in because I was changing a decision he had made deliberately and editing tests he had written. I opened the PR as a proposal, explained what could happen to a late rider’s request, and left room for him to disagree. I also waited for #109 to merge before opening it, following our practice of keeping one PR open at a time. The two new tests initially failed because the shared database still had the old permissions. Koast approved the change during a meeting, so I applied the migration, reran the checks, and merged on December 10. I recorded his in-person approval in the merge message because it wasn’t part of the PR discussion. (Merge commit 030f6bb.)

Merge commit 030f6bb

```text
Merge pull request #110 from grinnell-csc324-fall-2026/expire-requests-cron-only

Expire requests cron only. Confirming that Koast approved of these changes during meeting and allowed me to merge.
```
