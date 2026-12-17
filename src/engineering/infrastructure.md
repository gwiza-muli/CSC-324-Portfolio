# Infrastructure

## What development tools did you use through process to help write code and automate the build/deployment process?

Xcode was our IDE, compiler, simulator, and test runner. Nicky set up the initial file, and with the help of Claude Code, I created the Unicab scheme, which specified the logic tests and UI tests as targets. This scheme standardized the testing process for the team. We also used the Swift Package Manager, to which I added the supabase-swift library when we switched our backend to Supabase. Also with the help of Claude, I setup Supabase, which was our project's backend dev platform. Lastly, I used Claude code for both frontend and backend work.

## What is one specific problem (e.g., debugging and issue) that you encountered while writing code and how did your tools help or hinder your ability to address that problem?

One specific problem I faced in the early stages of Supabase was the Grinnell student email verification set up. In testing the sign-in flow, my idea was to manually check how sign in codes sent to student emails (that is, typing in my grinnell email, waiting for a sign-in code from Supabase, then typing that into the app simulator). What I didn't know is that these emails were being sent through Supabase, and our group's free plan only allowed for two emails to be sent per hour, so after a couple of test tries, the codes stopped arriving in my inbox. Additionally, whenever sending a code failed for any reason, the xcode simulator showed the same message: "Couldn't send a code. Check your connection and try again.", meaning that I read the very specific 2-email limit problem as a connection issue. To fix this, and with Claude's help, in Xcode, I printed the raw error from Supabase (see image below) Additionally, to get over the hurdle of limited emails (but no funds to get us a better Supabase subscription), I generated a script with Claude that requests Supabase's admin API to make a code for an email, so the code is created on Supabase without an email being sent, allowing the developers to test the code-sending feature without the receiving an email.

AuthClient.swift, commit aebe2e7 (October 4)

```swift
/// Turns a sign-in error into a message a student can act on, instead of
/// always blaming the connection. Also prints the real error to Xcode's
/// console so teammates can see what actually went wrong.
///
/// - Parameters:
///   - error: whatever `sendCode` or `verify` threw.
///   - fallback: the message to show for anything not listed below.
/// - Returns: the text to show in red under the text field.
func authErrorMessage(_ error: Error, fallback: String) -> String {
    print("Auth error:", error)
    guard let authError = error as? AuthError else { return fallback }
    switch authError.errorCode.rawValue {
    case "over_email_send_rate_limit", "over_request_rate_limit":
        return "Too many codes were requested. Please wait a few minutes and try again."
    case "validation_failed", "email_address_invalid":
        return "That doesn't look like a valid email address."
    case "otp_expired":
        return "That code is wrong or has expired. Check it, or go back and request a new one."
    case "unexpected_failure":
        // e.g. the database refused the sign-up (non-Grinnell email).
        return "Sign-in is limited to @grinnell.edu email addresses."
    default:
        return fallback
    }
}
```
