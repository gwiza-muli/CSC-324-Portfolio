# User Interface Design
In designing UniCab’s messaging, I began from the premise that a student should never have to learn how to chat, and for this reason I modeled the layout on the familiar texting app, placing one’s own messages on the right and the other person’s on the left, so that students arrive with a conceptual model already in place: one conversation per person, which they read from top to bottom, and which carries every update about their ride within the same timeline. Further, I wanted students to discover the state of the system at a glance; that is, the unread counts on the tab and on each inbox row, the ride pill that names the trip, and, once texting has closed, a lock note that reads “You can only message [user x] while you have a ride together” all tell the student what they can do before they attempt it. While the text field and send button act as the affordances for writing, the placeholder “Message Lynn,” the send/plane icon, and the car icon with its small count serve as their signifiers, and the mappings between them are direct, since the send button is text it sends and the number on the car matches the rides it opens. Importantly, I chose constraints that prevent errors rather than report them, so our UI keeps “Send” disabled for a blank text and for ride cancellation/rider removal, it holds the reason sheet’s button off until the student writes a real reason of 1 to 200 characters, which means the interface never invites what the database would refuse.
The chat also leans on the Gestalt principles of grouping, as the app gathers the messages that a student sends within fifteen minutes of each other under a single time label, and through proximity these messages read as one exchange rather than as scattered lines. Similarity, in turn, we gave each person’s bubbles one color and one side, so that a student can tell who wrote what without reading a single name, while the ride cards deliberately break that pattern, since I centered them, outlined them, and colored them green for an accepted ride or red for a cancelled one, so that they rise from the conversation as figure against ground. Coupled with the continuity of messages that flow from oldest to newest toward the text box, and the symmetry of bubbles that balance each other on either side of the screen, the design asks the student to recognize rather than recall, to reach the send button where the thumb already rests, as Fitts’s law suggests, and to trust that a message will appear the moment they send it.
I did consider other designs, the first of which would have kept the message box after a ride ended and shown an error once a student tried to send, but such a design hides the state of the system until the user has already acted, whereas the lock note makes the constraint discoverable from the start. Another, our original design opened one chat per ride, which scattered conversations with the same person across the inbox and, in doing so, broke the conceptual model that the layout use, so I changed the ratio to one chat per pair and added the rides-together icon at the top to let students see every ride they share. Finally, I considered showing ride updates as ordinary message bubbles, but these would have blended into the students’ own typed text, whereas message cards, through similarity in shape, read clearly as events in the ride’s story, and it is this clarity, I believe, that justified the current design.

## How the design fits Apple's Human Interface Guidelines

Since UniCab is an iPhone app, I also held the messaging screens to Apple's Human Interface Guidelines (HIG), and in most places I followed them by building from the system's own components, styles and colors rather than drawing my own, so that the chat behaves the way every other iOS app does and inherits Dark Mode, Dynamic Type and VoiceOver support for free.

**Tab bars and badges.** The HIG says a tab bar should let people move between the app's main sections and that a badge should tell them, without opening a tab, that there's something new inside it, which is exactly what the Messages tab does with its unread count, and because it comes from SwiftUI's own `Tab` and `.badge`, it looks and animates like the badge in Messages or Mail:

```swift
Tab("Messages", systemImage: "bubble.left.and.bubble.right", value: AppTab.messages) {
    MessagesView()
}
.badge(inbox.unreadTotal(on: mode))
```

**SF Symbols.** Instead of drawing icons, I used SF Symbols, which the HIG recommends because they match the system font, scale with the text size and adapt to bold text and Dark Mode, so the send button is `paperplane.fill`, the closed chat shows `lock.fill`, and each ride card's icon comes from the same set, all of them symbols that a student has already seen elsewhere on their phone.

**Color.** The HIG asks for system and semantic colors, which adapt to Light and Dark Mode and to increased contrast, rather than fixed colors, so my bubbles are the app's accent color for my messages and `secondarySystemBackground` for the other person's, and the bars use the system `.bar` material:

```swift
Text(message.body)
    .padding(.horizontal, 12)
    .padding(.vertical, 8)
    .foregroundStyle(mine ? .white : .primary)
    .background(
        RoundedRectangle(cornerRadius: 16)
            .fill(mine ? Color.accentColor : Color(.secondarySystemBackground)))
```

The HIG also warns against using color as the only way to tell things apart, which is why a ride card is never only green or red, since it also carries an icon and a title that says what happened ("Lynn accepted the ride", "Lynn cancelled the ride") and, when there is one, the reason in words.

**Typography.** Every piece of text uses one of the system's text styles (`.footnote`, `.caption2`, `.subheadline`) rather than a fixed point size, which is what the HIG asks for so that the chat follows Dynamic Type and grows with the student's chosen text size, and the hierarchy comes from weight and `.secondary` color rather than from many sizes, so a ride card's title is semibold while its route and time sit quieter beneath it:

```swift
Label(title, systemImage: RideCardMessage.icon(kind))
    .font(.subheadline.weight(.semibold))
    .foregroundStyle(color)
Text(ride.route)
    .font(.footnote)
    .foregroundStyle(.secondary)
```

**Sheets for a focused task.** The HIG recommends a sheet for a short, scoped task that the person finishes or dismisses before returning to where they were, so cancelling a ride or removing a rider opens the reason sheet at a medium height, with the destructive action marked as destructive and disabled until the reason is valid, and a plain "Keep It" button to back out:

```swift
Button(role: .destructive) {
    Task { await confirm() }
} label: { /* ... */ }
.disabled(!ReasonDraft.isValid(text) || working)

Button("Keep It") { dismiss() }
// ...
.presentationDetents([.medium, .large])
```

**Accessibility.** The HIG asks that every element have a label that VoiceOver can read and that grouped content be read as one element, so each bubble is combined and read as "You: Running 5 min late!" or "Lynn: On my way," the send button, which is only an icon, is labeled "Send," and the lock note is read as a single sentence:

```swift
.accessibilityElement(children: .combine)
.accessibilityLabel("\(mine ? "You" : otherName): \(message.body)")
```

**Where I fall short.** The HIG recommends a hit target of at least 44 by 44 points for any control, and our send button is drawn at 36 by 36, so while it sits where the thumb already rests, it's a smaller target than Apple advises, which I'd fix by keeping the circle the same size but padding its tappable area out to 44 points.
