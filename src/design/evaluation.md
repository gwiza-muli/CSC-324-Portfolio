# Evaluation

## What was the design of your user study to evaluate your artifact?

The design of my user study was, just like the beginning of the semester, centered around the student driver’s experience. The goal was to see how easily the student could navigate the app as a new user who wants to join UniCab as a student driver. Since I interviewed the same student from the beginning of the semester, my main question dealt with their concerns about how–given the fact that they already trust other Grinnell students to drive them– this app can facilitate the process of communicating and setting up car rides for them. More specifically, I wanted to know if the user could sign up for UniCab, post a ride, respond to a rider’s request, and message that rider without my intervention or help. To do this, I took the role of the rider in the other simulator, and we took turns silently responding to each other’s actions as regular UniCab users would. We both started from scratch, meaning that I got to see how the entire UniCab process from profile setup to ride execution would look like.

## What were the results of this user study?

As aforementioned, I wanted to let them control their experience as much as possible, so all I did to start was prompt them to open the app and try to set up a ride, keeping in mind that they’ll get ride requests.

I will answer this question about each step of their usage of the app, starting at account setup:

1. When they set up their account, they seemed to understand that they needed to check their email for a sign-in code, which worked very easily. It seems like the initial screen was intuitive enough (despite the dev line at the bottom, which I thought would confuse students).
2. I gave them a hypothetical that they’re driving to Ames on Saturday and want to offer a ride to others. I tell them to do so and observe.
3. When they do, I, on the other simulator, request a seat from a rider’s perspective on their ride. I tell them (verbally) to accept the request.
4. When they do, we chat about things like cost and where to meet
5. Finally, I tell them that their plans changed, and ask them to cancel the ride.

Each step had a corresponding main question:

1. Do they understand the sign-in code process? Answer: Yes, they checked their email and were able to access the code. I think part of this is the generic one-time code look that the screen has; it made things intuitive for them.
2. Could they easily see the “offer ride” button? And were they able to input all of their information with ease? Answer: For the most part, yes. They were able to search a location and fix the number of seats. Although the time and date functionality were in line with typical Apple UI, I think it was too small for the screen to scroll. Good note for the future. Additionally, the suggested/example “leaving from noyce” example in the extra notes section led them to use that functionality, precising that they wanted to leave from Steiner.
3. Do they have an easy or hard time accepting and understanding the rider’s request? Answer: They had a hard time even finding the request, just because a request doesn’t bring an unread badge; it’s only visible once they’ve refreshed their home page or visit their ride page. It took some exploring of the app before they were able to find my ride request. Maybe a notification feature (like one we have for messages) would help drivers in the future to avoid unseen ride requests. When they did find it, though, they could easily understand the ride request.
4. Is chatting easy for them? Do they notice and navigate the ride bar in the chat with ease? Answer: Chatting was easy for them, especially after they saw the notification on the chat icon. Things went smoothly for this step, and they commented on the fact that this ease of communication was exactly what they were looking for. They did notice the bar up top and briefly looked at the ride information.
5. Do they find their ride on the “my rides” page, and can they easily follow the red “cancel ride” buttons? Answer: yes. The bright ‘cancel ride’ text and subsequent button led them to easily find this feature, and they were able to write the reasoning for their cancellation. They finished this part in very little time.

## What were the main points of future development that you took away from this activity?

Main takeaways:

1. Firstly, I think drivers can very easily miss a ride request. Since the driver didn’t get an alert when a request comes in, and the list doesn’t update on its own. To minimize chances of  riders and drivers missing each other’s opportunities,  I would consider adding a badge like the one we already have for messages, updating the list live, or sending a push notification (I think PM also suggested this in class).
2. Some parts of the app utilized ‘universal’ interfaces, making the navigation easy for the driver. The participant understood the one-time code screen, the date pickers, and the unread badge without me having to explain them, good design.
3. Parts of our interface provided helpful written ‘tips’/examples, which led the user to engage with a given feature. Here, I am talking about the suggestions about what to write in a textbox. Perhaps we can implement this same kind of ‘hint’ giving in future parts of the app that we know will be hard to navigate.
4. The date and time pickers could use more room. On the Offer a Ride form, the two controls felt cramped together. Given the student’s experience with the date and time picker and how awkwardly it fits on the screen, we need to account for the iphone size problem in the future. I think we neglected this a little bit in our interface design, and just assumed a kind of one size fits all.

<figure>
<img src="../images/evaluation/driver-home.png" alt="UniCab's Home screen in Driver mode, with the Offer a Ride button, an empty Your Upcoming Rides list and no pending ride requests" width="280">
<figcaption>a basic view of the student driver's perspective during the evaluation</figcaption>
</figure>
