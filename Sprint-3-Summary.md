# Sprint 3 summary

## Team review

### Yann

For this sprint, I mainly implemented the account and guest fragments and I also had to change the authentication system. One can now access the app without signing-in and the account fragment shows different options depending on whether the user is connected or not; for example a guest user can only sign-in but a user that is connected can choose a profile picture, sign-out or delete its account. I spent a large part of the sprint debugging and adapting the code which prevented me to add more features to the user profile and start the map and localization part of the app.

### Anouk

During this sprint, I implemented the display of already stored questions on the main page. Also when clicking on a question, it now leads to a new page containing the question details as well as displaying all stored answers to that question. I intended on implementing the possibility to submit a new answer, but I ran out of time. Also I would have to talk about it with Romain, regarding the refresh of the DB.

### Romain

In this sprint, I made the database asynchronous and added methods to it. I also made a few modification to the Courses fragment.
I helped Caroline to manage futures list after one of our Stand up meeting and I also helped Yann to modify some parts of the Database code. During this sprint my work load seemed more reasonable than in last sprint so I took extra time refactor my database code. However, I had some trouble with code climate, and I couldn't find a great solution that satisfied both the platform and myself.

### Caroline
I decided to not sort the questions by course because it was too complicated to use an adapter in an other adapter

When you are not connected and you go to my_question a message saying you are not connected is displayed

When you are connected there are two options:
-You never posted a question: In this case a "You haven't post yet" message is diplayed on my_question fragment
- You have already posted question: In this case your questions are posted


Tests for NewQuestionFragment and MyQuestion have been added

### Luna

During this sprint I worked on fulfilling the app's requirement about sensor use.
Now the student can load or take a picture and edit it in order to emphasize ceratain points. 
This sprint everything went smoothly but I did struggle a lot with the testing suite. Also worked on making the code more mantainable and increasing coverage.

## Scrum Master Review

The team successfully implemented some additional core features to the project. It is now possible to view questions on the main page and click on them to have the details and answers. A user can also modify a picture to make its point when posting a question. The app is starting to feel like a real product ! We better divided the tasks than during Sprint 2. However I feel like some of us have underestimated the time it would take to complete some of their tasks. As a result, not all that we have planned has been implemented. On the other hand, we have improved the overall maintainability of the code.