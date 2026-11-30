# Sprint Planning and Reviews

The team communicated through Discord, weekly lab meetings and GitHub. GitHub issues, commits and pull requests were used to track individual responsibilities, implementation progress and integration.

## Sprint 1: October 19–25, 2026

**Communication:** Discord group discussions  
**Lab Date:** October 20, 2026

### Sprint Objectives

- Discuss the application structure and shared components.
- Identify dependencies between Entrant, Campsite Owner and Admin functionality.
- Prepare for the implementation of the halfway checkpoint user stories.

### Discussion

During this week, team members discussed the application's structure and shared their opinions on how development should be organized.

The main topics included:

- Responsibilities for shared classes.
- Firebase integration and application data.
- Coordination between different user roles.
- Dependencies between shared components.

This was an initial planning discussion. Individual user story assignments were not finalized during this meeting.

### Sprint Review

| **Team Member** | **Recorded Progress** |
| --- | --- |
| Samarth | Set up GitHub workflows for backlog summaries and estimate synchronization. |
| Varun | Began implementing application classes and sign-in/sign-up screens. |
| Deepali, Parneet, Marissa, Mirah and Khadijah | Participated in initial planning and preparation for development. |

**Next Steps:** Finalize work distribution and begin implementing the halfway checkpoint user stories.

---

## Sprint 2: October 26–November 1, 2026

**Meeting:** Weekly lab meeting with TA mentor  
**Communication:** Discord and GitHub

### Discussion

During this week's meeting, we asked our TA for suggestions on distributing development work and clarified how device authentication should work in the application.

We also discussed how different screens would connect and how users would navigate between them.

### Decisions and Work Distribution

| **Team Members** | **Main Responsibilities** |
| --- | --- |
| Varun and Samarth | Firebase integration and device authentication |
| Deepali and Parneet | Entrant functionality |
| Khadijah, Marissa and Mirah | Campsite Owner functionality |

As development progressed, members also contributed to shared functionality across different user roles.

### Individual Work and Sprint Review

| **Team Member** | **User Stories / Responsibilities** | **Progress and Outcomes** |
| --- | --- | --- |
| Deepali | US 01.01.01, 01.01.02, 01.01.03 | Implemented campsite searching, filtering and browsing. Firestore testing remained pending. |
| Varun | US 01.07.03, 01.09.01, 01.11.01 | Continued authentication and profile development. |
| Parneet | US 01.01.06, 01.02.01, 01.02.02 | Implemented joining and leaving lottery waitlists. |
| Marissa | US 01.01.04 | Developed the campsite summary component and campsite model structure. |
| Samarth | Shared components, Firebase and lottery functionality | Continued responsibility for shared functionality and integration. |
| Mirah | US 01.01.05, 01.01.06, 01.02.01 | Campsite details and lottery-related functionality carried into the next sprint. |
| Khadijah | US 02.01.01, 02.03.01 | Updated CampsiteModel and implemented CampsiteRepository with unit tests. |

### Sprint Outcome

The shared campsite model, Firebase repository, entrant browsing functionality and lottery waitlist functionality formed the foundation of the application.

The remaining screens, authentication, lottery settings and integration work were carried forward to Sprint 3.

---

## Sprint 3: November 2–6, 2026

**Meeting:** Weekly lab meeting with TA mentor  
**Communication:** Discord and GitHub

### Sprint Objectives

- Complete the halfway checkpoint user stories.
- Integrate individual features into the main branch.
- Test implemented functionality.
- Complete the required documentation.

### TA Feedback

During the lab meeting, our TA gave general feedback and emphasized that the features implemented and presented during the demonstration should work properly.

### Individual Work and Sprint Review

| **Team Member** | **User Stories / Responsibilities** | **Progress and Outcomes** |
| --- | --- | --- |
| Deepali | US 01.01.01, 01.01.02, 01.01.03; Sprint Planning and Reviews | Search, filtering and browsing issues were closed. Prepared sprint documentation. |
| Varun | US 01.07.03, 01.08.01, 01.09.01, 01.11.01 | Implemented authentication, profile management, app policies and authentication tests. |
| Parneet | US 01.01.06, 01.02.01, 01.02.02, 01.07.03 | Integrated entrant profiles and waitlist management. Updated code documentation. |
| Marissa | US 01.01.04, 02.10.01 | Improved campsite summary cards, rating display, available date ranges and owner notification functionality. |
| Samarth | US 02.01.04, 02.04.03, 02.04.04, 02.04.05, 02.04.07, 02.05.01, 02.09.01; UML and code documentation | Worked on lottery settings, waitlists, lottery draws, Google Maps, navigation and documentation. |
| Mirah | US 01.01.05, 01.01.06, 01.02.01 | Developed campsite details and integrated the campsite availability calendar. |
| Khadijah | US 02.01.01, 02.03.01, 02.04.01, 02.04.02 | Implemented campsite registration, registered campsite lists, lottery creation and multiple-campsite lotteries. |

### Sprint Outcome

All 22 user stories marked for the halfway checkpoint were closed on GitHub by the end of this sprint.

The team prepared the application and documentation for the halfway checkpoint. Remaining functionality, including reservations, notifications, administration and further integration, was carried forward to Part 4.

The subsequent halfway checkpoint feedback identified areas requiring further testing, corrections to UML multiplicities and more consistent documentation of individual sprint assignments.

---

## Sprint 4: November 16–22, 2026

**Meeting:** Weekly lab meeting with TA mentor  
**Communication:** Discord and GitHub

### Sprint Objectives

- Distribute the remaining Part 4 user stories.
- Begin implementing reservation, notification and admin functionality.
- Address issues identified during the halfway checkpoint.
- Review additional project requirements.

### Discussion and Decisions

The team continued development according to the remaining user stories. Members communicated their progress through Discord and discussed dependencies between their features.

Six additional user stories were added to the product backlog during this sprint, increasing the total number of user stories from 60 to 66.

### Individual User Story Assignments

The following table records the Part 4 responsibilities based on the GitHub issue assignments and development history.

| **Team Member** | **Assigned User Stories** |
| --- | --- |
| Deepali | 01.04.01, 01.04.02, 01.04.03, 01.05.01, 01.06.01 (shared), 01.07.01 |
| Varun | 03.01.01, 03.02.01, 03.03.01, 03.04.01, 03.05.01, 03.06.01, 03.07.01, 03.08.01 (shared), 03.11.01 (shared), 03.12.01 (shared) |
| Parneet | 01.03.01, 01.03.02, 01.05.02, 01.07.02, 01.10.01, 01.12.01, 03.08.01 (shared), 03.12.01 (shared) |
| Marissa | 02.05.01 (shared), 02.10.01, 02.10.02, 02.12.01 |
| Samarth | 02.01.02, 02.01.03, 02.02.01, 02.04.06, 02.05.01 (shared), 02.06.01, 02.07.01, 02.07.02, 02.07.03, 03.11.01 (shared) |
| Mirah | 01.06.01 (shared), 01.06.02, 01.13.01, 02.08.01, 02.11.01 |
| Khadijah | Additional user stories and campsite lottery integration |

### Additional User Stories

| **User Story** | **Description** | **Assigned Members** |
| --- | --- | --- |
| 02.04.08 | Multiple-campsite lotteries involving different owners | Khadijah |
| 03.09.01 | Admin removal of ratings | Varun and Khadijah |
| 03.10.01 | Admin removal of reviews | Varun and Khadijah |
| 01.13.02 | Entrant campsite reviews | Khadijah |
| 01.14.01 | Entrant messaging campsite owner | Khadijah |
| 01.08.02 | Entrant profile image management | Varun |

### Sprint Review

| Team Member | Progress and Outcomes |
| --- | --- |
| Deepali | Implemented declining reservation offers, confirmation before declining and displaying declined status to campsite owners. Added UI tests and closed US 01.04.03. |
| Varun | Implemented admin campsite browsing and removal, profile browsing and removal, image browsing and removal, campsite owner removal and entrant profile image management (US 03.01.01, 03.02.01, 03.03.01, 03.04.01, 03.05.01, 03.06.01, 03.07.01, 01.08.02). Further improvements were carried forward to Sprint 5. |
| Parneet | Responsible for entrant notifications, reservation and cancellation confirmations, QR code scanning and admin logs. Implementation was carried forward to Sprint 5. |
| Marissa | Worked on integrating owner notification functionality with the main branch (US 02.10.01). |
| Samarth | Implemented campsite image upload, campsite editing, lottery editing, booked dates and active, past and cancelled reservation lists (US 02.01.02, 02.01.03, 02.04.06, 02.06.01, 02.07.01, 02.07.02, 02.07.03). Added unit and UI tests. Further improvements were carried forward to Sprint 5. |
| Mirah | Implemented owner reservation rejection and campsite rules agreement before reservation confirmation (US 02.08.01, 02.11.01). |
| Khadijah | Created six additional user story issues and merged reservation decline functionality and UI tests. |
### Sprint Outcome

Development of Part 4 features was underway. The decline reservation offer story was closed while other features were implemented or remained in progress.

The remaining user stories, additional requirements and integration testing were carried forward to Sprint 5.

---

## Sprint 5: November 23–30, 2026

**Lab Date:** November 24, 2026  
**Communication:** Discord, weekly lab meeting and GitHub

### Sprint Objectives

- Complete the remaining original and newly added user stories.
- Integrate individual contributions.
- Perform unit, UI and manual testing.
- Update project documentation.
- Prepare the final application demonstration.

### TA Feedback and Discussion

During the lab meeting, we asked our TA about the requirements for the Part 4 demonstration. The TA clarified that the team should demonstrate the live application within three minutes and decide beforehand which user stories they want to demonstrate.

We also discussed US 02.04.08, which allows campsite owners to include campsites belonging to other owners in a multiple-campsite lottery.

The team asked the TA whether permission from other campsite owners was required before including their campsites. The TA explained that this implementation decision was left to the team.

### Decisions

The team decided not to implement a separate permission request process. Instead, campsite owners can remove their own campsite from a lottery before the registration period begins.

Based on the clarification provided in the Canvas discussion, the team implemented an option for admins to force a lottery draw. Once the registration period ends, the lottery is automatically drawn the next time the respective campsite owner opens the application. Admins can also manually trigger a lottery draw for demonstration purposes.

The team continued communicating through Discord to coordinate the remaining implementation, testing and integration work.

### Individual Work and Sprint Review

| **Team Member** | **User Stories** | **Progress and Outcomes** |
| --- | --- | --- |
| Deepali | 01.04.01, 01.04.02, 01.05.01, 01.06.01 (shared), 01.07.01 | Implemented available reservation dates, multiple-campsite booking, reservation confirmation and cancellation. Contributed to active reservation functionality. |
| Varun | 03.01.01, 03.02.01, 03.03.01, 03.04.01, 03.05.01, 03.06.01, 03.07.01, 03.08.01 (shared), 03.09.01 (shared), 03.10.01 (shared), 03.11.01 (shared), 03.12.01 (shared), 01.08.02 | Completed remaining admin and entrant updates, including profile image management and administrative functionality. |
| Parneet | 01.03.01, 01.03.02, 01.05.02, 01.07.02, 01.10.01, 01.12.01, 03.08.01 (shared), 03.12.01 (shared) | Implemented lottery win/loss notifications, notification opt-out, reservation and cancellation confirmations, CSV downloads, QR scanning and admin logs. |
| Marissa | 02.05.01 (shared), 02.10.01, 02.10.02, 02.12.01 | Completed owner notifications, sent notification history and owner-to-entrant messaging. |
| Samarth | 02.01.02, 02.01.03, 02.02.01, 02.04.06, 02.05.01 (shared), 02.06.01, 02.07.01, 02.07.02, 02.07.03, 03.11.01 (shared) | Finalized owner and lottery functionality, admin role access, QR codes, map view, regression fixes, additional tests and code documentation. |
| Mirah | 01.06.01 (shared), 01.06.02, 01.13.01, 02.08.01, 02.11.01 | Completed active and past reservation displays, campsite ratings and integration of reservation-related features. |
| Khadijah | 02.04.08, 03.09.01 (shared), 03.10.01 (shared), 01.13.02, 01.14.01 | Implemented cross-owner multiple-campsite lotteries, entrant reviews, admin review and rating removal, entrant messaging and booking integration. |

### WOW Factor – Additional Enhancement

During the final sprint, Samarth and Marissa implemented an interactive map that allows entrants to discover campsites near their current location. Entrants can select a radius between 10 and 1000 km, view nearby campsites on the map and browse them in order of distance. Unit tests and UI tests were also added for this enhancement.

Khadijah and Marissa implemented the second WOW factor, a messaging system between entrants and campsite owners.

### Testing and Integration

Team members added unit tests and UI tests for their implemented functionality and worked together to resolve integration issues.

Additional regression tests and fixes were added during final integration.

| Checkpoint | User Stories | Closed Issues |
| --- | ---: | ---: |
| Halfway checkpoint | 22 | 22 |
| Final checkpoint, including additional stories | 44 | 44 |
| **Total required user stories** | **66** | **66** |
| WOW Factors (optional enhancements) | 2 | 2 |

All 66 required user story issues and the two additional WOW Factor enhancements were marked closed by the final checkpoint.

The team integrated its contributions into the main branch and prepared the application for the final checkpoint and live demonstration.

### AI Acknowledgment

ChatGPT (OpenAI) was used to assist with drafting, organizing and formatting the Sprint Planning and Reviews documentation based on team discussions, GitHub records and information provided by Deepali Ladhar. The generated content was reviewed, corrected and verified by Deepali Ladhar before finalization.