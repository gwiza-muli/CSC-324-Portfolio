# Security

For this competency, I threat-modeled UniCab using the process in Carnegie Mellon's [Stop Imagining Threats, Start Mitigating Them: A Practical Guide to Threat Modeling](https://www.sei.cmu.edu/blog/stop-imagining-threats-start-mitigating-them-a-practical-guide-to-threat-modeling), which works through four questions, asking what we are building, what can go wrong, what we should do about those wrongs, and whether the analysis was sufficient. The sections below answer the first three for UniCab. The section after them answers the fourth, describing how our backend tests attack the real database the way a student could, and how Supabase's Security Advisor, a tool that scans our live database for risky settings, pointed me to permissions I had missed.

Throughout the model, I assumed that anyone can skip our app entirely and send requests straight to the database (the next section explains how), which means that a rule the app enforces on its own does not actually protect anything. For this reason, our team put the rules that decide what a student can do into the database itself, and whenever I found a rule that only the app enforced, I viewed it as an accepted risk rather than a defense.

## What is UniCab's surface area?

UniCab talks to our Supabase backend using a publishable key, which is built into the app and so comes along with every download. The key works like a public ID that tells Supabase which project a request is for, so anyone who finds it can send requests to our backend from their own computer, with a simple tool like `curl`, without ever opening UniCab. Those requests skip any checks that are only found in the app's screens, which we wrote in Swift, such as the Send button staying off for an empty message. This is by design and is safe, since the key does not unlock anything on its own. That is, the rules in our database still decide what each person can see or change, whether a request comes from UniCab or from somewhere else. For this reason, the places an attacker can actually reach are the API and the places where we work on the code and keep our keys, all of which the table below lists.

| Surface | What can be touched |
|---|---|
| Sign-in (Supabase Auth) | entering an email, requesting a code, verifying a code |
| Text inputs | name and bio, ride and request notes, messages, reasons for cancelling or removing a rider |
| File upload (Supabase Storage) | profile photos in the `avatars` bucket |
| REST API (PostgREST) | every table, and more than 30 database functions students can call (`request_booking`, `cancel_ride`, `start_conversation` and the rest) |
| Realtime (WebSocket) | live streams of new messages |
| Behind the scenes | the GitHub repo and its CI, the `.env` file with the secret key, the Supabase dashboard, the dev-only seed script |

## What are the possible threats?

To write each threat, I followed the template from the same Carnegie Mellon guide where some malicious actor performs an action to attack an asset to achieve an effect and/or objective. The guide also sorts threats with Microsoft's STRIDE categories (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege), so I used STRIDE as a checklist, going through each place in the surface-area table and assessing whether someone could do each of the six things there, which kept me from stopping at the obvious threats. Threat 7, harassment, fits none of the six actions, which is why its STRIDE cell says "none". I also assumed that the most likely attacker is a Grinnell student rather than an outsider, since only Grinnell emails can sign up, which means anyone with real access to the app already has a valid sign-in and can reach the whole API. After creating the initial table, I utilized Claude in identifying other actions that I may have missed, and came across threats 12 and 13.

| # | Actor | Action / attack | Asset | Objective | STRIDE |
|---|---|---|---|---|---|
| 1 | Outsider | signs up with a non-Grinnell email | the student-only community | see who is going where | S |
| 2 | Malicious student | sends a message with someone else's `sender_id` | message integrity | impersonate another student | S, T |
| 3 | Curious student | queries `messages` for chats they aren't in | private conversations | read other students' messages | I |
| 4 | Curious student | subscribes to Realtime without a chat filter | live messages | eavesdrop on every chat | I |
| 5 | Malicious student | uploads a photo into another student's avatar folder | profiles | deface or impersonate someone | T, S |
| 6 | Malicious student | backdates a message, or edits or deletes one | chat history | rewrite or deny what was said | T, R |
| 7 | Harasser | keeps messaging a student after their ride is over | a student's wellbeing | harass them | none (harassment) |
| 8 | Bot or angry student | scripts thousands of rides, requests or messages | availability | spam or disrupt the app | D |
| 9 | Teammate, by accident | commits `.env` with the secret key | the whole database | none, but the key gives anyone full admin access | E, I |
| 10 | Malicious student | posts a fake ride to lure someone | a student's physical safety | harm someone in person | S |
| 11 | Any student | reads another student's date of birth | private profile data | collect personal information | I |
| 12 | Curious student | checks the "rides given / taken" counts on profiles (`get_ride_counts`) before and after each ride leaves | who rode with whom | rebuild passenger lists and track someone | I |
| 13 | Malicious student | runs the hourly clean-up `expire_stale_requests` early, without the usual hour's wait after a ride leaves | pending seat requests | expire other riders' requests before the driver can accept them | T, D |

Threat 10 worries me most, because a fake ride could get a student hurt.

## How is each threat triaged?

For each threat, I first judged how likely it is to happen and how much harm it would do if it did, rating each as low, medium, high or critical, so that the threats a student could easily carry out, and that would hurt someone the most, would stand apart from the unlikely or minor ones. I then decided how to handle each threat, choosing to mitigate it by adding a defense, accept it by writing down the risk and moving on, transfer it by letting a provider such as Supabase handle it, or avoid it by removing the feature that makes it possible. Rules in our database mitigate most of the threats below, but no database rule can fully stop two of them, harassment and fake rides, so we only partly mitigate those. For threat 8, we transfer the flood of sign-in emails to Supabase, which already limits them, and none of the threats called for removing a feature.

| # | Likelihood / Impact | Decision | How we handle it |
|---|---|---|---|
| 1 | Medium / Medium | Mitigate | a sign-up trigger (code the database runs by itself when a row changes) rejects any email not ending in `@grinnell.edu`, even when someone skips the app |
| 2 | Medium / High | Mitigate | RLS (Row-Level Security, a rule Postgres checks on every row) requires a message's `sender_id` to equal `auth.uid()`, the user ID from the student's signed login token (JWT), which they can't change |
| 3 | Medium / High | Mitigate | RLS lets only a chat's members read its messages |
| 4 | Low / High | Mitigate | Realtime applies RLS to each subscriber before pushing a message, so dropping the filter still only delivers your own chats |
| 5 | Low / Medium | Mitigate | Storage policies allow uploads, replacements and deletes only inside your own `<your id>/` folder |
| 6 | Low / Medium | Mitigate | a trigger sets each message's time on the server, and students can't update or delete messages |
| 7 | Medium / High | Mitigate partly, accept the rest | `can_message` allows texting only while two students share a ride that's still on, so the chat locks when the ride ends. There's no block or report button yet |
| 8 | Medium / Medium | Transfer sign-in, mitigate the rest (planned) | Supabase rate-limits sign-in emails, but nothing limits how many rides, requests or messages a student creates. This is the biggest weakness we still need to fix |
| 9 | Low / Critical | Mitigate | only the publishable key ships in the app, `.env` is in `.gitignore`, and my scan of all 315 commits on every branch found no secret key, token or `.env` file |
| 10 | Low / Critical | Mitigate partly, accept the rest | accounts are Grinnell-only, and profiles set up through the app show a name, class year and usually a photo. Riding with someone you don't know is part of ridesharing, so we accept the rest; a report feature or ratings would reduce it |
| 11 | Medium / Medium | Mitigate | date of birth is in `private_profiles`, which only its owner can read |
| 12 | Low / Medium | Mitigate (planned) | counts change the moment a ride leaves, and departure times are public, so a script can tie each change to a ride. My proposed fix updates other students' counts only weekly (your own stay exact), which makes that much harder, though a quiet week could still narrow it down |
| 13 | Low / Low | Mitigate (done) | only the hourly job needs this function, so a database change Koast reviewed removed students' permission to call it |

## Was the analysis sufficient?

### Do the defenses actually work?

Our backend tests sign in as different fake students and try the attacks straight on the real database, skipping the app like an attacker with our publishable key. `test_messaging.py`, for example, shows that a student outside a chat can't read its messages, nobody can send as someone else, and nobody can backdate, edit or delete a message (threats 2, 3 and 6).

### Did we set the database up the way we meant to?

With Claude, I did a static check, reading all 22 of our migrations (the SQL files that build the database) without running them and looking for the mistakes Supabase's Security Advisor flags. All 7 tables have RLS turned on. Functions marked `security definer` run with their owner's rights, which can be more than a student's. Postgres looks for a function in a list of places, the `search_path`, where someone could plant a look-alike. All 59 of these definitions (counting rewrites) set `search_path = ''`, an empty list, which blocks that trick. By default, Supabase lets `anon` (signed-out visitors) run new functions. Our 58 `revoke ... from public, anon` statements seemed to remove that permission, but the Advisor found six functions they missed.

### What did Supabase's own scanner find?

The Security Advisor scans the live database instead of our files, so it sees the permissions that really exist. I ran it and got 33 warnings.

![Security Advisor before the fixes: 0 errors, 33 warnings, 0 suggestions](../images/security/security-advisor-before.png)

I checked each warning against the migration that created the function, with Claude's help, and called the function as an attacker would before deciding what to do with each group.

| Warnings | What the Advisor flagged | What it really was | What I decided |
|---|---|---|---|
| 12 (6 functions, once for signed-out visitors, once for students) | six `security definer` functions anyone could run | all trigger functions. The API already answered "function not found" for them, but they kept Supabase's default permission | A migration removed that permission as a precaution, and new tests show every trigger still works |
| 1 | students can run `expire_stale_requests` | a real, small hole (threat 13). A new test on the live database showed a student running this hourly clean-up early and expiring another rider's request | Koast reviewed the migration that fixed it, and the same test now passes |
| 19 | students can run other `security definer` functions | functions the app calls on purpose, like requesting a seat or starting a chat, plus one helper for our RLS rules. Each checks who is calling, and the app needs all except `withdraw_request`, which it no longer uses. Reading them turned up threat 12, the ride-count leak, in `get_ride_counts` | Accepted, except threat 12 (fix planned) |
| 1 | leaked-password protection, which refuses passwords found in known data breaches, is off | the app signs in with emailed codes, but password sign-in is still on (our tests use it), so a student calling the API could set a password | Accepted. The check needs a paid plan, and a weak password only exposes that student's own account |

After the trigger fix, the Advisor showed 21 warnings, none about signed-out visitors.

![Security Advisor after the trigger-function fix: 0 errors, 21 warnings, 0 suggestions](../images/security/security-advisor-after.png)

After the threat 13 fix, it showed 20, the 19 accepted functions plus the password check.

### Did the scanner agree with our check?

Not completely. Our static check had concluded that nothing was granted to `anon`, yet the Advisor found six functions that signed-out visitors could still run, and the reason for the mismatch lay in how the check worked, since it had counted the `revoke` statements we had written, rather than going through every function to confirm that each one actually had one, so a function we had never written a `revoke` for never showed up in the count at all. At the same time, I could not take the Advisor's warnings at face value either, since it flagged 20 other functions in exactly the same way, even though most of them are functions the app is meant to let students call, such as requesting a seat or starting a chat. Only by reading each of those functions, and seeing what it checks before it acts, could I tell which warnings pointed to a real problem, and in the end only two of them did, which became threats 12 and 13. In this way, the two checks made up for each other, since reading our files told me what each function was meant to do, while the Advisor told me which permissions actually existed in the live database.

## Still open

- For rate limiting (threat 8), I plan a check before each insert that refuses anything past limits no real student would reach, such as 20 messages a minute or 10 ride posts an hour.
- For the ride counts (threat 12), the weekly-count fix changes Koast's backend tests, so like the threat 13 fix it will be a pull request for him to approve or turn down.
- Smaller risks I'm accepting for now, which Claude found while reading those 19 functions. Through the API, a student can put an empty chat in anyone's inbox, and leave or cancel a ride after it happened (changing ride counts). Since only the app enforces first-time setup, they can also skip it and post a ride with no name or class year.
