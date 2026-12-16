# User Interface Design
In designing UniCab’s messaging, I began from the premise that a student should never have to learn how to chat, and for this reason I modeled the layout on the familiar texting app, placing one’s own messages on the right and the other person’s on the left, so that students arrive with a conceptual model already in place: one conversation per person, which they read from top to bottom, and which carries every update about their ride within the same timeline. Further, I wanted students to discover the state of the system at a glance; that is, the unread counts on the tab and on each inbox row, the ride pill that names the trip, and, once texting has closed, a lock note that reads “You can only message [user x] while you have a ride together” all tell the student what they can do before they attempt it. While the text field and send button act as the affordances for writing, the placeholder “Message Lynn,” the send/plane icon, and the car icon with its small count serve as their signifiers, and the mappings between them are direct, since the send button is text it sends and the number on the car matches the rides it opens. Importantly, I chose constraints that prevent errors rather than report them, so our UI keeps “Send” disabled for a blank text and for ride cancellation/rider removal, it holds the reason sheet’s button off until the student writes a real reason of 1 to 200 characters, which means the interface never invites what the database would refuse.
The chat also leans on the Gestalt principles of grouping, as the app gathers the messages that a student sends within fifteen minutes of each other under a single time label, and through proximity these messages read as one exchange rather than as scattered lines. Similarity, in turn, we gave each person’s bubbles one color and one side, so that a student can tell who wrote what without reading a single name, while the ride cards deliberately break that pattern, since I centered them, outlined them, and colored them green for an accepted ride or red for a cancelled one, so that they rise from the conversation as figure against ground. Coupled with the continuity of messages that flow from oldest to newest toward the text box, and the symmetry of bubbles that balance each other on either side of the screen, the design asks the student to recognize rather than recall, to reach the send button where the thumb already rests, as Fitts’s law suggests, and to trust that a message will appear the moment they send it.
I did consider other designs, the first of which would have kept the message box after a ride ended and shown an error once a student tried to send, but such a design hides the state of the system until the user has already acted, whereas the lock note makes the constraint discoverable from the start. Another, our original design opened one chat per ride, which scattered conversations with the same person across the inbox and, in doing so, broke the conceptual model that the layout use, so I changed the ratio to one chat per pair and added the rides-together icon at the top to let students see every ride they share. Finally, I considered showing ride updates as ordinary message bubbles, but these would have blended into the students’ own typed text, whereas message cards, through similarity in shape, read clearly as events in the ride’s story, and it is this clarity, I believe, that justified the current design.

## How the design fits Apple's Human Interface Guidelines

I used Apple’s Human Interface Guidelines (HIG) to think through what a student would see and do in UniCab’s messaging screens. Since the app is for iPhone, I wanted parts of the chat to feel familiar the first time someone opened it. Using SwiftUI’s built-in components gave me a starting point for things like Dark Mode, larger text sizes, and VoiceOver. I still had to make decisions about what those components should show and how they should behave in our app.

> Tab bars: "Use a badge to indicate that critical information is available."
>
> [https://developer.apple.com/design/human-interface-guidelines/tab-bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars)

The Messages tab is one prime example of this. A student can see how many unread messages they have before opening the tab, much like they can in Mail. I used SwiftUI’s `Tab` and `.badge` for that, so the unread count appears where an iPhone user would expect it. I also used SF Symbols for the paper plane on Send, the lock in a closed chat, and the icons on the ride cards. Those symbols fit with the rest of the interface and give students another clue about what a button does or what has happened.

```swift
Tab("Messages", systemImage: "bubble.left.and.bubble.right", value: AppTab.messages) {
    MessagesView()
}
.badge(inbox.unreadTotal(on: mode))
```

> Color: "Using system colors is a convenient way to make your experience feel at home on the device."
>
> [https://developer.apple.com/design/human-interface-guidelines/color](https://developer.apple.com/design/human-interface-guidelines/color)

In the chat itself, I used the app’s accent color for the messages I send and `secondarySystemBackground` for the messages I receive. That second color comes from the system, so it adjusts when the student switches between Light and Dark Mode. I used the system’s `.bar` material for the bars for the same reason. For ride cards, I wanted someone to be able to tell what happened even if they couldn’t distinguish the colors. A card has an icon and a title like “Lynn accepted the ride” or “Lynn cancelled the ride,” with the reason underneath when there is one.

```swift
Text(message.body)
    .padding(.horizontal, 12)
    .padding(.vertical, 8)
    .foregroundStyle(mine ? .white : .primary)
    .background(
        RoundedRectangle(cornerRadius: 16)
            .fill(mine ? Color.accentColor : Color(.secondarySystemBackground)))
```

> Text: "Consider using the built-in text styles. The system-defined text styles give you a convenient and consistent way to convey your information hierarchy through font size and weight."
>
> [https://developer.apple.com/design/human-interface-guidelines/typography](https://developer.apple.com/design/human-interface-guidelines/typography)

I used built-in text styles like `.footnote`, `.caption2`, and `.subheadline` so that the text can grow with the size a student has chosen in their phone settings. On a ride card, I made the title semibold because it tells you what happened. The route and time sit underneath in a quieter color, where you can still find them once you know which ride update you’re looking at.

```swift
Label(title, systemImage: RideCardMessage.icon(kind))
    .font(.subheadline.weight(.semibold))
    .foregroundStyle(color)
Text(ride.route)
    .font(.footnote)
    .foregroundStyle(.secondary)
```

> Sheets: "A sheet is useful for requesting specific information from people or presenting a simple task that they can complete before returning to the parent view."
>
> [https://developer.apple.com/design/human-interface-guidelines/sheets](https://developer.apple.com/design/human-interface-guidelines/sheets)

When a student cancels a ride or removes a rider, the app opens a sheet asking for a reason. Apple recommends sheets for short tasks that someone can finish or dismiss before going back to what they were doing. That fit this situation because the student can enter a reason without leaving the screen they were on. I marked the confirmation button as destructive and kept it disabled until the reason was valid. I also added a “Keep It” button so the student has a clear way to back out.

```swift
Button(role: .destructive) {
    Task { await confirm() }
} label: { /* ... */ }
.disabled(!ReasonDraft.isValid(text) || working)

Button("Keep It") { dismiss() }
// ...
.presentationDetents([.medium, .large])
```

> VoiceOver: "Specify how elements are grouped, ordered, or linked."
>
> [https://developer.apple.com/design/human-interface-guidelines/voiceover](https://developer.apple.com/design/human-interface-guidelines/voiceover)

I also thought about what a student would hear when using VoiceOver. When you look at the chat, you can tell who sent a message from where the bubble sits. I wanted that information to come through when the message is read aloud, too. I grouped each bubble so VoiceOver reads the sender and message together, as in “You: Running 5 min late!” or “Lynn: On my way.” I labeled the paper-plane button “Send” and grouped the lock note so it reads as one sentence.

```swift
.accessibilityElement(children: .combine)
.accessibilityLabel("\(mine ? "You" : otherName): \(message.body)")
```

One thing I would revisit is the size of the Send button. I drew the circle at 36 by 36 points, and Apple recommends a tappable area of at least 44 by 44 points. I would keep the circle at its current size and give it a larger touch area, so the button is easier to tap and the chat still looks the same.
