# HouseHeld App

*HouseHeld* is a shared household planning and management app for Android and iOS.

The development of *HouseHeld* was completed as an undergrad senior capstone project for the 
Department of Computer Sciences at the Metropolitan State University of Denver. 

This project was created by Angel Castillo, Alejandro Escobar, and Wendy Hielo, in Fall 2026.

# Introduction

When living in a shared space, it can be difficult for families and roommates to stay on the same page. 
People living together tend to get into arguments about responsibilities, groceries, belongings, and more. 
This project sought to alleviate these issues.

*HouseHeld* was built to be a shared household planning and management app intended to help 
housemates collaboratively manage their shared living spaces. 

The initial idea was an app where you could create and manage a digital representation of your household, 
where each member can join on their own devices and data is updated in real-time. Each household
member can be assigned one of three roles (Manager, Member, or Child) each with their own
preset permissions for what they can and cannot do in the app.

Our app gives users the ability to easily keep track of tasks and chores, their household inventory, 
and their grocery lists, all in one place, with everything synced across each member's device.

# Core Features

*HouseHeld* offers the following features to help households stay organized:

- Fully built and themed UI that changes depending on user role
- User accounts, secure authentication, and email verification
- Real-time data synchronization and updates
- Ability to create and join digital households with other users
- "Tasks & Chores" feature to track everyone’s responsibilities
- "Pantry" feature to keep track of all food-related items
- “Stuff” feature to keep track on household items and belongings
- "Grocery" feature to keep track of multiple grocery lists
- "Reminders" feature to keep track of events or deadlines
- "Inbox" feature to send messages to other household members
- App Menu for managing household members and user accounts

# Development Tools

HouseHeld works by allowing users to create and join a ‘Household’. Each member can be assigned a role between 
‘Manager’, ‘Member’, and ‘Child’, each with their own preset permissions for they can and cannot change in the household. 
The app features a variety of lists for each household, including Tasks, Pantry, Household Items, and Grocery Lists.

For an early demo of our database design, see [DATABASE.md](Docs/DATABASE.md).

Our app was built using two primary tools: the Flutter Cross-Platform Framework and Google Firebase.

The Flutter framework is a software development kit that we used to build our app and make it work on Android and iOS devices. 
It took care of all our cross-platform compatibility needs and provided the tools we needed to build the app’s UI.

Flutter runs on the Dart programming language, which makes up the majority of the project's codebase. We wrote Dart code to
utilize Flutter's UI tools and for the business logic and overall functionality of our core features.

Google’s Firebase is a backend-as-a-service platform with many backend services for mobile apps. 
We made use of Cloud Firestore for our real-time, NoSQL cloud database, and Firebase Authentication for our user account and authentication needs.
For a more in-depth look at how we used Firebase Authentication for *HouseHeld's* authentication flow, see  [AUTHENTICATION.md](Docs/AUTHENTICATION.md).

# Discussion & Future Work

In its finished state, *HouseHeld* gives every member of a household one shared place to effectively track their responsibilities and items.

Visible, shared tasks replace the guessing and assumptions about who does more, supporting accountability and fewer conflicts.

The ability to easily to keep track of all household items keeps every household member informed on what’s available and what needs to be purchased.

Future work for *HouseHeld* could include features that were proposed, but were considered out-of-scope 
for this semester-long senior project, such as:

- Budgeting & expenses tracker
- Recipe tracker
- Task distribution statistics
- Task swapping and random assignment
- Shared calendar
- Offline reliability
- Push notifications
- Home screen widgets for Android and iOS
- Quality of life and UX improvements

Please note that *HouseHeld* was developed for a senior capstone project and was not released publicly.
Currently, *HouseHeld* is **not** available for download on any digital store front and any versions of
the app that may be currently available have been published without the permission of the developers of *HouseHeld*.

---

&copy; 2026 Angel Castillo, Alejandro Escobar, Wendy Hielo Escobedo. All Rights Reserved.
