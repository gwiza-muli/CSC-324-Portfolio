# Testing Infrastructure

## How have you automated your tests so that they both take “1-click” to run and run automatically as part of build validation.

The ⌘+U runs every swift test in xcode, meaning it takes 1-click to run. With the help of Claude, I wrote the scheme Unicab.xscheme, lines 25-54 (pictured below), which comes with everyone’s copy of the repo. The specific tests listed in the scheme are the unit, live, and UI tests. Normally xcode saves that scheme privately to my own computer, so other people wouldn’t be able to use the one click run, but I pushed the file to github earlier on in the semester to allow this.

```xml
<TestAction
   buildConfiguration = "Debug"
   ...>
   <Testables>
      <TestableReference
         skipped = "NO"
         parallelizable = "NO">
         <BuildableReference
            ...
            BuildableName = "UniCabTests.xctest"
            BlueprintName = "UniCabTests"
            ...>
         </BuildableReference>
      </TestableReference>
      <TestableReference
         skipped = "NO"
         parallelizable = "NO">
         <BuildableReference
            ...
            BuildableName = "UniCabUITests.xctest"
            BlueprintName = "UniCabUITests"
            ...>
         </BuildableReference>
      </TestableReference>
   </Testables>
</TestAction>
```

For automatic running, github Actions runs the tests and lint on every PR. From my understanding (since Koast and Nicky were the major proponents of this part of testing), github is automatically able to run backend tests because of Github secrets, which stores the keys to backend in a locked storage area that isn’t our very public codebase. I will mention that the github frontend checks only runs the unit and black-box screen-drawing tests because they are faster; the rest is tested by me through the command mentioned in the previous paragraph.

## Describe a specific occurrence in which your testing infrastructure saved you and/or your team work?

Our original messaging setup had the following rule:

```sql
body             text not null check (char_length(btrim(body)) between 1 and 2000),
```

This rule was supposed to refuse empty messages by trimming them (remove blank chars at start and end of text) , then requiring that the remaining string be between 1 and 2000 characters. The problem was that function btrim only removes floating spaces and not newlines/tabs. Thus, a message of just a tab would’ve counted as a valid message.

The test that caught this error was:

```python
def test_spaces_do_not_count_as_text(self):
    """Only spaces/new lines is refused, but surrounding spaces around real text are kept."""
    self.assertRejected(self.body(" \n\t "))        # space, new line, tab, space
    saved = self.body("  hi  ")
    self.assertOk(saved)
    self.assertEqual(saved.data[0]["body"], "  hi  ")
```

The test failed on the first line “self.assertRejected…”, because the first line failed. The message should have failed to send, but it didn’t.

I acknowledge that Claude helped me find the cause for this initial bug. Importantly, even after we fixed the bug in PR #54, the backend check on github stayed red until we fixed the rule in Supabase (pasted fixes to the sql editor).

This check saved us work because it caught the bug before a real Unicab user would’ve been able to send blank messages. Also, since the test runs on every PR after #54, we are ensuring that we don’t accidentally reintroduce the bug. In my opinion, this helped address our larger security concerns, particularly with users’ ability to spam message others.
