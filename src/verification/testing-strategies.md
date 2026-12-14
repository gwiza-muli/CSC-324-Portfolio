# Testing Strategies

The component of our project that I was responsible for testing is the messaging feature.

## According to code coverage tools, what aspects of this component are covered with tests?

There are 6 messaging files on the frontend side. According to xcode's code coverage tool, all 6 of those files had at least 84% coverage:

InboxStore (keeps the inbox and badge up to date) had 100%.

ChatModels (the chat logic) and MessagingService (the go-between with the database) were close to 100%.

ChatView (the chat screen) and RidesTogetherView (the shared-rides list) were the lowest, around 84–90%.

For the database side, Koast's backend coverage script reported that messaging had that all 14 of the messaging functions were called by tests, 96% of the statements ran, and 90% of all branches were taken. I am crediting Claude for helping me navigate Koast's scripts and the tables.

## What kinds of tests are they?

These tests are a mix of black box and white box tests. For example, the test in ChatModelsTests.swift:135-140 [ADDING THIS HERE FOR SCREENSHOT PURPOSES] shows a black box test that tests whether a message that is over 2000 characters can send (which goes against the rule that messages cannot be > 2000 characters). This test has functional purpose, because it checks if the feature shows expected behavior. Additionally, ChatModelsTests.swift:43-51 [AGAIN ADDING FOR SCREENSHOT PURPOSES] shows a tests which checks that a message that is sent once, only shows on the screen once. That is, the chat screen code should be skipping a message it has already seen.

## For code that is not covered by tests, why did you not cover them?

For the backend tests, there are 4 lines that aren't covered, and these are safety checks that cannot possibly happen in practice. Those are: someone not signed in, a ride that no longer exists, or a status that didn't change. The database's other rules stop these cases before those lines run.
