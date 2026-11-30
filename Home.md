# Welcome to the vector-grid wiki!

**Campsite reservation app for CMPUT 301 (Fall 2026), by team CMPUT301F26VECTOR.**

<img width="600" height="334" alt="WhatsApp Image 2026-10-20 at 15 42 41" src="https://github.com/user-attachments/assets/e18898af-f1c0-4038-ae6c-9c31e8d060fa" />

Campsites are vital to Alberta tourism. The province is home to five spectacular national parks, and people love to visit them. But campsites are hard to reserve, and harder still when they have to be booked far in advance. They are also spread out across many different websites and applications.

We are building [WorkInProg] a mobile application where people can reserve campsites that are popular and fill up fast. Our goal is to let people with limitations such as work or disability sign up fairly, without having to sit refreshing a webpage for a chance at a spot.

As per the project description, we do this with a lottery. A campsite owner posts one or more campsites for a block of time and opens a waiting list for a set period, such as a week. When that period ends, our system draws a set number of entrants, for example five, who can then reserve on a first-come, first-served basis. The system notifies the people who were chosen, and anyone who no longer wants to reserve is free to decline. The owner can monitor progress throughout and see the final list of everyone who reserved.

A lottery means you don't have to be first to get a chance to go. You only have to say you are interested, and if you are lucky you will be offered a spot. That gives people the time they need to sign up properly, without the pressure of time.

### Team Members:

| Name | GitHub Username | CCID |
| --- | --- | --- |
| Deepali Ladhar | dladh | dladhar |
| Khadijah Abubakari Mejida | meji41 | mejidaab |
| Marissa Jackson | mjaxin | mpjackso |
| Mirah Sayed | na862 | mirah |
| Parneet Kaur | parneet5 | parneet5 |
| Samarth Sathya Karthik | samarthsathyakarthik | sathyaka |
| Varun Talwar | VarunTalwar431 | vtalwar |

### Project Part 2 Deliverables

1. [[Product Backlog]] ([GitHub Issues](https://github.com/CMPUT301F26VECTOR/vector-grid/issues))
2. [[UI Mockups and Storyboards]]
3. [[CRC Cards]]
4. [Work Distribution](Work-Distribution#part-2)

### Project Part 3 Deliverables (Half-Way Checkpoint)

1. [Addressing Feedback](Home#addressing-feedback) (changes since Part 2)
2. [Code Base of Prototype](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway)
3. [Code Documentation](Code-Documentation) (generated from KDoc on every push to `main`; full site: [Dokka](https://cmput301f26vector.github.io/vector-grid/))
4. Test Cases ([unit tests](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway/app/src/test/java/com/example/project_halfway), [intent tests](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway/app/src/androidTest/java/com/example/project_halfway))
5. [Object-Oriented Design](UML-Class-Diagrams) (UML class diagram)
6. [[Product Backlog]] ([GitHub Issues](https://github.com/CMPUT301F26VECTOR/vector-grid/issues))
7. [[UI Mockups and Storyboards]]
8. [[Sprint Planning and Reviews]]
9. Demonstration (Due after software due date)
10. Tool Use ([Issues](https://github.com/CMPUT301F26VECTOR/vector-grid/issues), [Pull requests](https://github.com/CMPUT301F26VECTOR/vector-grid/pulls), [Commit history](https://github.com/CMPUT301F26VECTOR/vector-grid/commits/main), [Contributors](https://github.com/CMPUT301F26VECTOR/vector-grid/graphs/contributors))

### Project Part 4 Deliverables (Final Checkpoint)

1. [Addressing Feedback](Home#addressing-feedback) (changes since Part 3)
2. [Code Base of Prototype](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway) ([README](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/README.md), [developer guide](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/DEVELOPMENT.md))
3. [Code Documentation](Code-Documentation) (generated from KDoc on every push to `main`; full site: [Dokka](https://cmput301f26vector.github.io/vector-grid/))
4. Test Cases ([unit tests](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway/app/src/test/java/com/example/project_halfway), [intent tests](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway/app/src/androidTest/java/com/example/project_halfway))
5. [Object-Oriented Design](UML-Class-Diagrams) (UML class diagrams and design patterns)
6. [Product Backlog](Product-Backlog) ([GitHub Issues](https://github.com/CMPUT301F26VECTOR/vector-grid/issues?q=is%3Aissue), [Acceptance Evidence](Acceptance-Evidence))
7. [User Interface Mockups and Storyboards](UI-Mockups-and-Storyboards)
8. [Sprint Planning and Reviews](Sprint-Planning-and-Reviews)
9. [Demonstration](https://github.com/CMPUT301F26VECTOR/vector-grid#install) (live in the lab; how to install the app)
10. Tool Use ([Issues](https://github.com/CMPUT301F26VECTOR/vector-grid/issues?q=is%3Aissue), [Pull requests](https://github.com/CMPUT301F26VECTOR/vector-grid/pulls?q=is%3Apr), [Commit history](https://github.com/CMPUT301F26VECTOR/vector-grid/commits/main), [Contributors](https://github.com/CMPUT301F26VECTOR/vector-grid/graphs/contributors))

### Links

- [Repository](https://github.com/CMPUT301F26VECTOR/vector-grid)
- [Project Problem Description](https://ualberta-cmput301.github.io/projects/project_problem_descr.html)

### Addressing Feedback

#### Part 2 Feedback (addressed in Part 3)

- TA feedback: the Login and Sign Up mockups asked entrants for an email and password, which conflicts with US 01.09.01. The old Login and Sign Up are now the campsite owner's screens, the new Welcome screen sends entrants straight to their home (the device is their identity), and the storyboards follow that flow.

#### Part 3 Feedback (addressed in Part 4)

- Invalid emails such as `a@@b.ca` are refused when a profile is saved, with unit and UI tests.
- A lottery's booking period can't start before its registration closes, with a test.
- The [UML class diagrams](UML-Class-Diagrams) were redrawn from the code, and show that a lottery can cover several campsites.
- The [mockups and storyboards](UI-Mockups-and-Storyboards) were updated to match the final app.
- Commits on `main` name their user stories, and fixes come with tests.
- The [Acceptance Evidence](Acceptance-Evidence) page gives the evidence for each acceptance criterion of the stories marked Done.
