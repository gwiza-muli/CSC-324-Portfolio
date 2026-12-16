# Verification: use static analysis or formal verification tools to rigorously assert the correctness of a portion of your project

Testing technologies: Identify a portion of your test suite that utilizes advanced testing tools or techniques.
Crediting Claude code here for helping me find the appropriate tool that would simultaneously check database and screen. 

## What advanced testing tool or technology did you employ in your code?

My advanced verification tool is Z3, a free SMT (Satisfiability Modulo Theories)  solver from Microsoft Research. Instead of describing it in the same jargon that confused me, I will explain it as I understand it. Essentially, this tool is a program that given a list of conditions, returns any value that makes all of those conditions true at once. I installed it with pip and call it from Python. For the Unicab app, I focused this tool on messaging, and chose the two following components of the Unicab project for conditions:

1. The app’s send button (MessageDraft.canSend), which determines if a user can press send.
2. The database’s rule (messages_body_check)

ChatModels.swift, which holds the rules for the messaging screen (like what each inbox row says, what the ride cards in a given chat say, when to show a timestamp, etc), we claimed that the two listed components above follow the same rule. If they don’t, it would be possible that a user press the send button and the database still refuses that message (thus, screens and db wouldn’t be following the same rule). When exploring this tool, I was advised by Claude code to think of this tool as mathematically as possible. That is, when checking for whether the screens and db agree, I ask the system to find an example of a message that would be let through in the app, but not in the database. Now, the only two answers to this are either that such a message does not exist (then, we are in the unsat case), or that Z3 did find such a message, a counterexample, that proves the claim is false (sat case). Again, my original claim was that the app and database follow the same rules.

```swift
/// What the message box accepts. Same rules as the database: 1-2000 characters, and not only
/// spaces, tabs or new lines.
enum MessageDraft {
    static let limit = 2000

    /// What actually gets sent: the text without blank lines or spaces around it.
    static func cleaned(_ text: String) -> String {
        text.trimmingCharacters(in: .whitespacesAndNewlines)
    }

    /// True when Send should be on.
    static func canSend(_ text: String) -> Bool {
        let body = cleaned(text)
        return !body.isEmpty && body.count <= limit
    }
```

## What did this tool/technology validate in your program?

Firstly,  Z3 can’t read Swift or SQL. With Claude, we rewrote each rule in Z3’s own language, and that rewrite was the model. The model, then, consists of two things:

1. On the app side, we cut spaces and newlines off of both ends of a potential message (I described this code in the testing infrastructure basic competency), and the rule is that for that message to be valid, the remaining count of characters is between 1 and 2000.
2. On the Database side, the message must have one non-empty character, and char_length <= 2000.

```python
def app_sends(limit, counts_code_points=False, check_length=True):
    """MessageDraft.canSend / ReasonDraft.isValid: what the student typed, trimmed, is not empty
    and at most `limit` characters long. Returns (typed text, what gets sent, facts)."""
    typed = String("typed")
    sent, facts = trim(typed, SWIFT_TRIMS, "sent")
    # Postgres text can't hold U+0000 at all, so leave it out.
    facts.append(Not(InRe(typed, Concat(ANY, Re(StringVal(chr(0))), ANY))))
    facts.append(sent != StringVal(""))
    if check_length:
        count, count_facts = swift_count(sent, "swift_count", counts_code_points)
        facts += count_facts + [count <= limit]
    return typed, sent, facts


def database_accepts_message(body, postgres_space, check_length=True):
    """messages_body_check: body ~ '[^[:space:]]' and char_length(body) <= 2000."""
    rule = [has_text(body, postgres_space)]
    if check_length:
        rule.append(Length(body) <= MESSAGE_LIMIT)
    return And(*rule)
```

Since, again, Z3 doesn’t see the real Swift or SQL code/tables (reiterating that it only sees the python description of these two things, which is the model), it only proves the model, and not the actual code. This is to say that if the description/python is wrong, the proof obviously does not apply to the real Unicab code. This is obviously a downfall of Z3, but can be avoided with accurate transcription. Another way to avoid this downfall is through tests that keep the model up to date with code. These tests are as follows:

1. Ensuring that the checks in ChatModels.swift (which, again, essentially contain the rules for the messaging screens), are written the way the model describes them. This is particularly important in case someone ever changes those rules in ChatModels.swift.
2. Same check as #1, but for the SQL rules regarding valid messages.
3. Runs real Swift to list every character it trims (since, apparently, there are many different kinds of characters that count as blank), and compares that list with the model’s own list (which are in a .py file named SWIFT_TRIMS).
4. Same idea as #3, except now we are checking Z3’s answers instead of a list of white-spaces. That is, if z3 finds the message I mentioned earlier, this test builds that message, runs the swift MessageDraft code (rules for the message box) on that message, then if Swift answers “yes, this message can send” but the database doesn’t, Z3 is proven correct. To know the database’s answer, it reads the message the way the database would.

Below is the Z3 report from my terminal: 

```text
% .venv/bin/python test_message_rules.py

Postgres [[:space:]] = ASCII blanks only
  Not blank in the app => not blank in the database: PROVED
  Every message the app sends, the database accepts:  sent text of 2001 code points, starting U+0001 U+0001 U+0001 U+0001 U+0001 U+0001 ...; Swift counts it as 2000 characters
  ... if the app counted code points:                 PROVED
  Every reason the app sends, the database accepts:   sent reason of 201 code points, starting U+0001 U+0001 U+0001 U+0001 U+0001 U+0001 ...; Swift counts it as 200 characters
  ... if the app counted code points:                 PROVED
  (For information) the database would take a message the app calls blank: 1 code points, starting U+0085

Postgres [[:space:]] = all Unicode White_Space
  Not blank in the app => not blank in the database: PROVED
  Every message the app sends, the database accepts:  sent text of 2001 code points, starting U+0001 U+0001 U+0001 U+0001 U+0001 U+0001 ...; Swift counts it as 2000 characters
  ... if the app counted code points:                 PROVED
  Every reason the app sends, the database accepts:   sent reason of 201 code points, starting U+0001 U+0001 U+0001 U+0001 U+0001 U+0001 ...; Swift counts it as 200 characters
  ... if the app counted code points:                 PROVED
  (For information) the database would take a message the app calls blank: 1 code points, starting U+200B
```

## How effective was it in this task?

It was effective. It found such a message reasoning about emojis. That is, Swift actually counts characters the way a user would– meaning that an emoji with skin tone would be one character (👍🏽 = 1). Postgres, it turns out, counts emojis as code points, meaning that the emoji counts as two, the original emoji plus the skin tone added (👍🏽 = 2). This means that if a message has a thousand and one 👍🏽, it would show as 1001 characters on the Swift side, but 2002 characters on the backend, which is higher than the 2000 character limit. Thus, this message would get accepted on the screen but rejected on the database side.  Our normal tests missed this emoji edge case.

```python
@pytest.mark.xfail(strict=True, reason="Swift counts characters, Postgres counts code points")
def test_the_real_canSend_only_passes_messages_of_at_most_2000_code_points():
    """Z3's counterexample needs a character made of more than one code point. 1,001 thumbs-up
    emoji with a skin tone (two code points each) is one, run through the real MessageDraft."""
    program = "import Foundation\n" + swift_enum("MessageDraft") + """
let typed = String(repeating: "\\u{1F44D}\\u{1F3FD}", count: 1001)
print(MessageDraft.canSend(typed), MessageDraft.cleaned(typed).unicodeScalars.count)
"""
    can_send, code_points = run_swift(program).split()
    assert can_send == "true"
    assert int(code_points) <= MESSAGE_LIMIT, f"canSend is true for {code_points} code points"
```

## In what contexts did you envision yourself utilizing this tool/technology in the future?

I envision using this tool in any other features of the app that directly recreate rules/restrictions in the screen and the backend. Things like, for example, a canceled ride showing with a red cancelled sign on the screen, and setting the status of that ride = ‘cancelled’ on the backend. Also, the app’s seat stepper uses seatRange = 1…8 and the db uses check (seats between 1 and 8), but there could be an exceptional case that a human couldn’t find by hand that Z3 could.
