# Self-Learning

## Describe the technology that the tutorial addresses and how it fits into your project.

The portion of my tech tutorial that I covered was setting up Xcode, Apple’s IDE for Swift, and basic Swift syntax. One of the use cases for Xcode that I talked about during our tech tutorial was xcode’s built-in simulator, which we ended up using (even though it had some bugs) . We wrote Unicab’s frontend in Swift and built the screens with SwiftUI. In the client-server model of our app, the client is the Swift app that the users interact with, while the server is Supabase.

<div style="display:flex;flex-wrap:wrap;justify-content:center;gap:16px 4%;">
<figure style="width:48%;margin:0">
<img src="../images/self-learning/slide-setting-up-swift.webp" alt="Slide: Setting up Swift, with Xcode as the IDE and install links for Linux and Windows">
<figcaption>Setting up Swift and Xcode (Tech Talk slide deck, slide 6)</figcaption>
</figure>
<figure style="width:48%;margin:0">
<img src="../images/self-learning/slide-high-level-swift.webp" alt="Slide: High level Swift usage, a screenshot of Xcode with code, files and a phone preview">
<figcaption>High-level Swift usage in Xcode (Tech Talk slide deck, slide 7)</figcaption>
</figure>
<figure style="width:48%;margin:0">
<img src="../images/self-learning/slide-basic-syntax.webp" alt="Slide: Basic syntax, with a short Swift example of constants, variables, a conditional, a loop and a function">
<figcaption>Basic Swift syntax (Tech Talk slide deck, slide 8)</figcaption>
</figure>
</div>

## Evaluate how useful the tool was in your work. What were its strengths and weaknesses, especially in comparison with other tools you have used.

Since we intended for this app to be iOS, xcode and swift were perfect for the task. In particular, xcode’s built in simulator made it very easy to see what our app would look like on a given iPhone, a feature that I have repeatedly used throughout the semester. Additionally, xcode takes a lot of RAM, which made it difficult for my team members to use its more advanced features like the simulator (hence why, for example, I was the only one who was able to run demos on my computer during presentations). Regardless, I appreciated being able to edit code, run the app, start UI tests in the same app. For messaging, I could also run UniCab on two simulators at once, sign in as a different student on each one, and see/show live how two students would interact and communicate through our app. 

Like I mentioned, however, Xcode is a large download, and the simulator needs an iOS runtime installed before it can run the app. Even after setup, we had to check the run destination in Xcode and switch it from My Mac to an iPhone simulator. I was the only one able to run the demo on my computer during our presentations, so I had to build early enough to ensure time for the simulator to start.

## Identify one particular sticking point to using this technology that you would want your team to know about when adopting the tool and how you resolved it.

One of the most frustrating things I ran into was trying to type @ in the sign-in screen (so that it would only show alphabet letters (like the screenshot below shows). The iPhone 17 simulator wasn’t picking up what I typed on my Mac keyboard, and the on-screen keyboard wouldn’t appear either. The instructions I found said to toggle Connect Hardware Keyboard, but the simulator window in my version of Xcode was called Device Hub, and the menu wasn’t where the instructions said it would be. I learned that the ⇧⌘K shortcut toggles the hardware keyboard connection only when the simulator window is active, because the same shortcut cleans the build in Xcode, which is something that happened a few times.  I eventually got past sign-in by clicking the simulator window and pasting the @ sign from the safari app in that phone simulator. I guess in general I would (and have) advise my teammates to be wary of the xcode simulator, because it can get very unreliable.

<figure>
<img src="../images/self-learning/simulator-at-sign-stuck.webp" alt="The iPhone 17 simulator's sign-in screen with the email stuck at &quot;muligand&quot;, where the @ wouldn't type" width="280">
<figcaption>simulator stuck on just the first part of a student email, not being able to type in the @ sign</figcaption>
</figure>
