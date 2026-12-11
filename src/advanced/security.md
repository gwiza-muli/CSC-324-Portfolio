# Security

For this competency I threat-modeled UniCab with Adam Shostack's four questions: what are we building, what can go wrong, what are we going to do about it, and did we do a good job. The headings below are the assignment's versions of the first three. For the fourth, our tests and Supabase's Security Advisor check the model against the live database. I treat the app as outside our trust boundary, so the rules that matter live in the database, and anything only the app enforces counts as a gap.

## What is UniCab's surface area?

UniCab ships with the publishable key for our Supabase backend, so anyone can pull it out of the app and call the backend with `curl`, skipping every check we wrote in Swift. The key is meant to be public, since it can only do what our database rules allow. The surface area, then, is the API underneath the screens, plus the tools we build it with:

| Surface | What can be touched |
|---|---|
| Sign-in (Supabase Auth) | entering an email, requesting a code, verifying a code |
| Text inputs | name and bio, ride and request notes, messages, reasons for cancelling or removing a rider |
| File upload (Supabase Storage) | profile photos in the `avatars` bucket |
| REST API (PostgREST) | every table, and more than 30 database functions students can call (`request_booking`, `cancel_ride`, `start_conversation` and the rest) |
| Realtime (WebSocket) | live streams of new messages |
| Behind the scenes | the GitHub repo and its CI, the `.env` file with the secret key, the Supabase dashboard, the dev-only seed script |

## What are the possible threats?

I used STRIDE (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) as a checklist so I wouldn't stop at the obvious threats, though threat 7 fits none of its letters. I also assumed the most likely attacker is a Grinnell student, who already has a valid sign-in and can reach the whole API.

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

I rated each threat by likelihood and impact, then chose to mitigate it (add a defense), accept it (write down the risk), transfer it (let a provider handle it) or avoid it (remove the feature).

| # | Likelihood / Impact | Decision | How we handle it |
|---|---|---|---|
| 1 | Medium / Medium | Mitigate | a sign-up trigger (code the database runs by itself when a row changes) rejects any email not ending in `@grinnell.edu`, even when someone skips the app |
| 2 | Medium / High | Mitigate | RLS (Row-Level Security, a rule Postgres checks on every row) requires a message's `sender_id` to equal `auth.uid()`, the user ID from the student's signed login token (JWT), which they can't change |
| 3 | Medium / High | Mitigate | RLS lets only a chat's members read its messages |
| 4 | Low / High | Mitigate | Realtime applies RLS to each subscriber before pushing a message, so dropping the filter still only delivers your own chats |
| 5 | Low / Medium | Mitigate | Storage policies allow uploads, replacements and deletes only inside your own `<your id>/` folder |
| 6 | Low / Medium | Mitigate | a trigger sets each message's time on the server, and students can't update or delete messages |
| 7 | Medium / High | Mitigate partly, accept the rest | `can_message` allows texting only while two students share a ride that's still on, so the chat locks when the ride ends. There's no block or report button yet |
| 8 | Medium / Medium | Transfer sign-in, mitigate the rest (planned) | Supabase rate-limits sign-in emails, but nothing limits how many rides, requests or messages a student creates. This is our biggest gap |
| 9 | Low / Critical | Mitigate | only the publishable key ships in the app, `.env` is in `.gitignore`, and my scan of all 315 commits on every branch found no secret key, token or `.env` file |
| 10 | Low / Critical | Mitigate partly, accept the rest | accounts are Grinnell-only, and profiles set up through the app show a name, class year and usually a photo. Riding with someone you don't know is part of ridesharing, so we accept the rest; a report feature or ratings would reduce it |
| 11 | Medium / Medium | Mitigate | date of birth is in `private_profiles`, which only its owner can read |
| 12 | Low / Medium | Mitigate (planned) | counts change the moment a ride leaves, and departure times are public, so a script can tie each change to a ride. My proposed fix updates other students' counts only weekly (your own stay exact), which makes that much harder, though a quiet week could still narrow it down |
| 13 | Low / Low | Mitigate (done) | only the hourly job needs this function, so a database change my teammate Koast reviewed removed students' permission to call it |

## Did we do a good job?

### Tests

Our backend tests sign in as different students and try these attacks on the real database. `test_messaging.py`, for example, covers threats 2, 3 and 6: a student outside a chat can't read its messages, nobody can send as someone else, and a message can't be backdated, edited or deleted. Like an attacker with our publishable key, the tests skip the app and call the API directly.

### A static check of the database

I read all 22 of our migrations, the SQL files that build the database, for the mistakes Supabase's Security Advisor looks for. All 7 tables have RLS turned on. All 59 `security definer` definitions (counting rewrites) run with their owner's rights, so each sets `search_path = ''` to avoid being tricked into calling a look-alike function. Our 58 `revoke ... from public, anon` statements seemed to remove Supabase's default grants to `anon`, the signed-out role, but the Advisor found six functions they missed.

### Supabase Security Advisor

The Advisor reads the live database instead of our files. Its first run found 33 warnings:

![Security Advisor before the fixes: 0 errors, 33 warnings, 0 suggestions](../images/security/security-advisor-before.png)

I checked each warning against its migration and called the functions as an attacker would:

| Warnings | What the Advisor said | What I found | Decision |
|---|---|---|---|
| 12 (6 functions, once for signed-out visitors and once for students) | six `security definer` functions can be run by anyone | all six are trigger functions. The API already answered "function not found" for them, but they kept Supabase's default permission | Fixed, as a precaution, by a migration; new tests show every trigger still works |
| 1 | students can run `expire_stale_requests` | a real, small hole (threat 13). A new test showed it on the live database: a student's early sweep expired another rider's request | Fixed. After the migration, the same test passes |
| 19 | students can run `security definer` functions | the functions the app calls on purpose, such as requesting a seat or starting a chat, plus one helper for our RLS rules. Each checks who is calling, and the app needs all of them except `withdraw_request`, which it no longer uses. Reading them turned up threat 12 in `get_ride_counts` | Accepted, except threat 12 (fix planned) |
| 1 | leaked-password protection (refusing passwords found in known data breaches) is off | the app signs in with emailed codes, but password sign-in is still on (our tests use it), so a student calling the API could set a password | Accepted. The check needs a paid plan, and a weak password only exposes that student's own account |

After the trigger-function fix, the Advisor showed 21 warnings, none about signed-out visitors:

![Security Advisor after the trigger-function fix: 0 errors, 21 warnings, 0 suggestions](../images/security/security-advisor-after.png)

After the threat 13 fix, it showed 20: the 19 accepted functions and the password check.

The Advisor corrected my own static check, which had said nothing was granted to `anon` while six functions still had the default permission: I had counted the `revoke` statements we wrote instead of checking that every function had one. Its warnings needed checking in turn. It also said students could run 20 other functions, and only reading each one showed that two were real problems (threats 12 and 13).

## Still open

- Rate limiting (threat 8): I plan a check before each insert that refuses anything past limits no real student would reach, such as 20 messages a minute or 10 ride posts an hour.
- Ride counts (threat 12): the weekly-count fix changes Koast's backend tests, so like the threat 13 fix it will be a pull request for him to approve or turn down.
- Smaller gaps I'm accepting for now, which Claude, the AI assistant I worked with, found while reading those 19 functions: through the API, a student can put an empty chat in anyone's inbox, and leave or cancel a ride after it happened (changing ride counts). Since only the app enforces first-time setup, they can also skip it and post a ride with no name or class year.
