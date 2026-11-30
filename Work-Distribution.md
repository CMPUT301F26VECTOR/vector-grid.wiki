This page records who worked on each project deliverable and how AI tools were used. Every part uses the same layout:

1. **Work by deliverable:** the members who worked on each one. Names are in alphabetical order, not in order of contribution.
2. **Work by member:** each member's user stories and other work. User story numbers leave out "US". *Shared* means the story has more than one member.
3. **AI assistance:** one entry per member and tool, with the tool, human credit, role and prompts. Each member writes their own.

**Contents:** [Part 2](#part-2) · [Part 3](#part-3) · [Part 4](#part-4)

## Part 2

### Work by deliverable

| Deliverable | Team members |
|---|---|
| [Product Backlog](Product-Backlog) | Mirah Sayed, Parneet Kaur, Samarth Sathya Karthik |
| [UI Mockups and Storyboards](UI-Mockups-and-Storyboards) | Marissa Jackson, Varun Talwar |
| [CRC Cards](CRC-Cards) | Deepali Ladhar, Khadijah Abubakari Mejida |

### Work by member

| Team member | Work |
|---|---|
| Deepali Ladhar | CRC Cards |
| Khadijah Abubakari Mejida | CRC Cards |
| Marissa Jackson | UI Mockups and Storyboards |
| Mirah Sayed | Product Backlog |
| Parneet Kaur | Product Backlog |
| Samarth Sathya Karthik | Product Backlog |
| Varun Talwar | UI Mockups and Storyboards |

### AI assistance

#### Samarth Sathya Karthik: Claude

**Tool:**
> Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. Used through Claude in Chrome on October 20, 2026, by Samarth Sathya Karthik. https://claude.ai

**Human credit:**
> All UI mockups and storyboards were designed by **humans**. All story points, risk levels and half-way checkpoint choices in the Product Backlog were set by **humans**.

**Role of the AI tool:**
> 1. **UI Mockups and Storyboards:** Claude was used to move the existing Figma design onto the [UI Mockups and Storyboards](https://github.com/CMPUT301F26VECTOR/vector-grid/wiki/UI-Mockups-and-Storyboards) page. It exported each screen and storyboard from the October 18, 2026, 10:13 PM version of the Figma file, uploaded the images to GitHub and arranged them on the page. Claude did not create or change any of the designs. At user request, it also checked whether a later version of the Figma file was different for accuracy.
> 2. **Product Backlog and GitHub issues:** Claude was used to synchronize the [GitHub issues](https://github.com/CMPUT301F26VECTOR/vector-grid/issues) with the [Product Backlog](https://github.com/CMPUT301F26VECTOR/vector-grid/wiki/Product-Backlog) table. It copied the story points, risk and half-way checkpoint values from the table into the Estimate section of all 60 user story issues, corrected the user story ID of issue #10 from US 01.03.01 to US 01.03.02 to match the table, and added a note to every issue stating that the Product Backlog table is taken as correct if the two ever differ. Claude did not choose or change any of the estimates.

**Prompts given:**

*UI Mockups and Storyboards*

> 1. The *UI Mockups and Storyboards* wiki page shows the entire Figma design as one large image, which wiki readers cannot read. Recommend the best way to copy the design to the GitHub wiki while keeping its image quality, diagrams and accuracy, and making it readable.
> 2. Before starting, give a step-by-step plan for review.
> 3. Carry out the plan. Do not save any changes to the wiki page, and provide a preview for review before saving.
> 4. Is it possible to embed the Figma file or a PDF viewer directly in a GitHub wiki page?
> 5. Export a vector PDF of the full design and link it on the page.
> 6. Use the October 18, 2026, 10:13 PM version of the Figma file.
> 7. A teammate reported that parts of the Entrant sequence diagram were no longer visible after an October 19 change. Compare that version with the October 18 version and report whether the difference is significant.

*Product Backlog and GitHub issues*

> 1. Check all the deliverables for Project Part 2 and make sure everything is there.
> 2. Fill in all the issues one by one so they match the Product Backlog table. Add a small note at the end of every issue saying that the estimates in the issue will always be a copy of the ones in the Product Backlog table, and that in case of inconsistency, the figures in the Product Backlog table will be taken as correct.
> 3. Fix the issue number inconsistency so that it matches in both places.

## Part 3

### Work by deliverable

| Deliverable | Team members |
|---|---|
| Addressing Feedback (changes since Part 2) | Samarth Sathya Karthik |
| [Code Base of Prototype](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway) | Deepali Ladhar, Khadijah Abubakari Mejida, Marissa Jackson, Mirah Sayed, Parneet Kaur, Samarth Sathya Karthik, Varun Talwar |
| [Code Documentation](Code-Documentation) | Deepali Ladhar, Khadijah Abubakari Mejida, Marissa Jackson, Mirah Sayed, Parneet Kaur, Samarth Sathya Karthik, Varun Talwar |
| Test Cases ([unit tests](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway/app/src/test/java/com/example/project_halfway), [intent tests](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway/app/src/androidTest/java/com/example/project_halfway)) | Deepali Ladhar, Khadijah Abubakari Mejida, Parneet Kaur, Samarth Sathya Karthik, Varun Talwar |
| [Object-Oriented Design](UML-Class-Diagrams) (UML class diagram) | Samarth Sathya Karthik, Varun Talwar |
| [Product Backlog](Product-Backlog) ([GitHub Issues](https://github.com/CMPUT301F26VECTOR/vector-grid/issues)) | Deepali Ladhar, Mirah Sayed, Parneet Kaur, Samarth Sathya Karthik |
| [UI Mockups and Storyboards](UI-Mockups-and-Storyboards) | Marissa Jackson, Samarth Sathya Karthik, Varun Talwar |
| [Sprint Planning and Reviews](Sprint-Planning-and-Reviews) | Deepali Ladhar |
| Demonstration | Deepali Ladhar, Khadijah Abubakari Mejida, Marissa Jackson, Mirah Sayed, Parneet Kaur, Samarth Sathya Karthik, Varun Talwar |
| Tool Use ([Issues](https://github.com/CMPUT301F26VECTOR/vector-grid/issues), [PRs](https://github.com/CMPUT301F26VECTOR/vector-grid/pulls), [Commits](https://github.com/CMPUT301F26VECTOR/vector-grid/commits/main), [Contributors](https://github.com/CMPUT301F26VECTOR/vector-grid/graphs/contributors)) | Deepali Ladhar, Khadijah Abubakari Mejida, Marissa Jackson, Mirah Sayed, Parneet Kaur, Samarth Sathya Karthik, Varun Talwar |

### Work by member

| Team member | User stories and other work |
|---|---|
| Deepali Ladhar | 01.01.01, 01.01.02, 01.01.03; unit tests; Sprint Planning and Reviews |
| Khadijah Abubakari Mejida | 02.01.01, 02.03.01, 02.04.01, 02.04.02; campsite model and repository; UI tests |
| Marissa Jackson | 01.01.04, 02.10.01 (started); campsite summary cards, rating display and date ranges; mockups |
| Mirah Sayed | 01.01.05, 01.01.06 (shared), 01.02.01 (shared); campsite details and availability calendar |
| Parneet Kaur | 01.01.06 (shared), 01.02.01 (shared), 01.02.02, 01.07.03 (shared); profile and waitlist screens; unit and UI tests |
| Samarth Sathya Karthik | 02.01.04, 02.04.03, 02.04.04, 02.04.05, 02.04.07, 02.05.01, 02.09.01; Google Maps; UML; code documentation |
| Varun Talwar | 01.07.03 (shared), 01.08.01, 01.09.01, 01.11.01; authentication and its tests; UML; mockups |

### AI assistance

#### Deepali Ladhar: ChatGPT

**Tool:**
> OpenAI. (2026). ChatGPT (GPT-6). Used by Deepali Ladhar in November 2026. https://chatgpt.com

**Human credit:**
> Unit tests were reviewed, executed and verified manually.

**Role of the AI tool:**
> ChatGPT assisted with generating unit tests for `CampSearch.kt`, provided debugging suggestions .

**Prompts given:**
> 1. Generate unit tests for campsite searching and filtering, including edge cases.
> 2. Help troubleshoot errors encountered during testing.

#### Samarth Sathya Karthik: Claude

**Tool:**
> Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. Used through Claude Code in November 2026 (up to November 5, 2026) by Samarth Sathya Karthik. https://claude.ai

**Human credit:**
> All core architectural decisions, business logic, feature designs, and manual code testing were directed and verified by **humans**. All story point estimations and task progress decisions were set by **humans**.

**Role of the AI tool:**
> 1. **Planning and Progress Tracking:** Claude built and maintained dashboards to track the half-way checkpoint and Part 3 deliverables against course requirements. It synchronized the Product Backlog table with GitHub issues using `US XX.XX.XX` IDs, counting closed issues as complete and reopening incorrectly closed ones.
> 2. **Documentation and UML:** Claude diagnosed and resolved a GitHub Actions workflow issue to ensure Dokka automatically republishes the Code Documentation wiki page on pushes to `main`. It updated the CRC cards to align with the codebase, and authored the README section covering usage, testing, development setup, Google Maps API key configuration, and FAQs.
> 3. **Codebase Maintenance and Refactoring:** Claude renamed project files to ensure a single consistent naming convention while maintaining Gradle build stability. It refactored the app to use a unified green theme (`#566C11`) in PR #87, and resolved merge conflicts on PR #86 by cleaning conflict markers, preserving KDoc headers, and moving inline ChatGPT acknowledgements into KDoc comments without changing the wording.
> 4. **App Logo and Styling:** Claude adapted provided CamperMax logo code into reusable components (adjusting package names, private colors, and rounding tent corners) for the Welcome screen. It restyled the Welcome, Owner Login/Sign-up, Owner Home, Register Campsite, Entrant Home, App Policy & Guidelines, My Profile, and Campsite Details map button screens to match the Browse Campsites design scheme (green background, white headers, white cards). Additionally, it restored the missing "Open in Google Maps" label, set password inputs to masked text, reordered the App Policy placement below My Reservations & Entries, fixed status bar icon contrast on green screens, and capitalized the Save button.
> 5. **Technical Guidance:** Claude provided explanations regarding Google Maps API key distribution requirements for end-users and the mechanics of SHA-1 certificate fingerprinting.

**Prompts given:**

*Planning and progress tracking*

> 1. Build and update progress dashboards tracking the half-way checkpoint and all Part 3 deliverables against the course requirements.
> 2. Synchronize the Product Backlog table with the GitHub issues using the `US XX.XX.XX` format, reopening any issues that were closed by mistake.

*Documentation and UML*

> 1. Diagnose why the wiki's Code Documentation page is failing to update, and fix the GitHub Actions workflow so Dokka republishes on every push to `main`.
> 2. Update the CRC cards so they accurately match the current codebase.
> 3. Write the README instructions for using, testing, and developing the app, including Google Maps API key setup and the FAQ section.

*Codebase work*

> 1. Rename files across the project to adhere to a unified naming convention while maintaining Gradle build and sync integrity.
> 2. Apply the primary green theme (`#566C11`) across the entire codebase in PR #87.
> 3. Resolve the merge conflicts on PR #86: remove leftover conflict markers, retain all KDoc headers, and preserve the original ChatGPT acknowledgements inside the KDoc blocks.

*App logo and consistent styling*

> 1. Adapt the provided CamperMax logo code to fit our project and set it as the Welcome screen logo.
> 2. Restyle the following screens to match the Browse Campsites look (green background, white headers, white panels/cards): Welcome, Owner Login, Owner Sign-Up, Owner Home, Register Campsite, Entrant Home, App Policy and Guidelines, My Profile, and the map buttons on Campsite Details.
> 3. Fix the following UI issues: restore the missing "Open in Google Maps" label, hide password text behind dots on login/sign-up, position App Policy below My Reservations & Entries, ensure status bar icons are visible against green backgrounds, and capitalize the "Save" button text.

*Other help*

> 1. Explain why app users do not need to provide their own Google Maps API key, and how SHA-1 certificate fingerprints work for API key restriction.

## Part 4

### Work by deliverable

| Deliverable | Team members |
|---|---|
| [Addressing Feedback](Home#addressing-feedback) (changes since Part 3) | Deepali Ladhar, Samarth Sathya Karthik |
| [Code Base of Prototype](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway) | Deepali Ladhar, Khadijah Abubakari Mejida, Marissa Jackson, Mirah Sayed, Parneet Kaur, Samarth Sathya Karthik, Varun Talwar |
| [Code Documentation](Code-Documentation) | Deepali Ladhar, Khadijah Abubakari Mejida, Marissa Jackson, Mirah Sayed, Parneet Kaur, Samarth Sathya Karthik, Varun Talwar |
| Test Cases ([unit tests](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway/app/src/test/java/com/example/project_halfway), [intent tests](https://github.com/CMPUT301F26VECTOR/vector-grid/tree/main/Project_halfway/app/src/androidTest/java/com/example/project_halfway)) | Deepali Ladhar, Khadijah Abubakari Mejida, Marissa Jackson, Mirah Sayed, Parneet Kaur, Samarth Sathya Karthik, Varun Talwar|
| [Object-Oriented Design](UML-Class-Diagrams) (UML class diagrams) | Parneet Kaur, Samarth Sathya Karthik |
| [Product Backlog](Product-Backlog) ([GitHub Issues](https://github.com/CMPUT301F26VECTOR/vector-grid/issues?q=is%3Aissue), [Acceptance Evidence](Acceptance-Evidence)) | Khadijah Abubakari Mejida, Parneet Kaur, Samarth Sathya Karthik |
| [UI Mockups and Storyboards](UI-Mockups-and-Storyboards) | Samarth Sathya Karthik (Figma diagrams, wiki page) |
| [Sprint Planning and Reviews](Sprint-Planning-and-Reviews) | Deepali Ladhar |
| Demonstration | Deepali Ladhar, Khadijah Abubakari Mejida, Marissa Jackson, Mirah Sayed, Parneet Kaur, Samarth Sathya Karthik, Varun Talwar [confirm after the demo] |
| Tool Use ([Issues](https://github.com/CMPUT301F26VECTOR/vector-grid/issues), [PRs](https://github.com/CMPUT301F26VECTOR/vector-grid/pulls), [Commits](https://github.com/CMPUT301F26VECTOR/vector-grid/commits/main), [Contributors](https://github.com/CMPUT301F26VECTOR/vector-grid/graphs/contributors)) | Deepali Ladhar, Khadijah Abubakari Mejida, Marissa Jackson, Mirah Sayed, Parneet Kaur, Samarth Sathya Karthik, Varun Talwar |
| WOW factor: Map view ([WOW 01](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/131)) | Samarth Sathya Karthik, Marissa Jackson |
| WOW factor: Messaging system ([WOW 02](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/132)) | Khadijah Abubakari Mejida, Marissa Jackson |

### Work by member

| Team member | User stories and other work |
|---|---|
| Deepali Ladhar | 01.04.01, 01.04.02, 01.04.03, 01.05.01, 01.06.01 (shared), 01.07.01; unit and UI tests for booking, confirmation and cancellation; Sprint Planning and Reviews |
| Khadijah Abubakari Mejida | 01.13.02, 01.14.01, 02.04.08, 03.09.01 (shared), 03.10.01 (shared), WOW 02 (shared); created the six additional user story issues; unit and UI tests for reviews, ratings and messages |
| Marissa Jackson | 02.05.01 (shared), 02.10.01, 02.10.02, 02.12.01, WOW 02 (shared); messaging screens for entrants and owners; message tests |
| Mirah Sayed | 01.06.01 (shared), 01.06.02, 01.13.01, 02.08.01, 02.11.01; integrated reservation and review features (PRs 110, 114, 122 and 127); tests for ratings, rejection and campsite rules |
| Parneet Kaur | 01.03.01, 01.03.02, 01.05.02, 01.07.02, 01.10.01, 01.12.01, 03.08.01 (shared), 03.12.01 (shared); unit and UI tests for notifications, CSV and QR codes; CRC cards and UML updates |
| Samarth Sathya Karthik | 02.01.02, 02.01.03, 02.02.01, 02.04.06, 02.05.01 (shared), 02.06.01, 02.07.01, 02.07.02, 02.07.03, 03.11.01 (shared), WOW 01; integration fixes and regression tests; README and developer guide; UML; wiki pages |
| Varun Talwar | 01.08.02, 03.01.01 to 03.07.01, 03.08.01 (shared), 03.09.01 (shared), 03.10.01 (shared), 03.11.01 (shared), 03.12.01 (shared); admin screens and repository; profile images |

### AI assistance

#### Samarth Sathya Karthik: Claude

**Tool:**
> Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. Used through Claude Code and Claude in Chrome in November 2026 (up to November 30, 2026) by Samarth Sathya Karthik. https://claude.ai

**Human credit:**
> All feature, scope and design decisions were made by humans. Samarth Sathya Karthik directed the work, chose the WOW factor (Map view) and how it should behave, decided how lotteries are drawn and which acceptance criteria to keep, reviewed plans and results. Samarth found and reported bugs by using the app, managed the Firebase and Google Maps setup and the APK, gathered feedback from the TA and teammates, and coordinated merges with the team.

**Role of the AI tool:**
> 1. **Code:** wrote and fixed parts of the Part 4 code, including admin access, owner screens, booking, messaging, notifications, the reservations CSV and Map view, and helped merge branches and fix builds.
> 2. **Tests and documentation:** wrote unit and UI tests and KDoc comments, ran the tests, and drafted the README and developer guide.
> 3. **UML:** generated the class diagrams from the code.
> 4. **Wiki and GitHub:** drafted the Acceptance Evidence, WOW factor and Work Distribution pages, added links, and edited and ticked acceptance criteria as directed.
> 5. **UI Mockups and Storyboards:** helped transfer the Figma screens to the wiki and edited the exported images to show every screen as implemented, as the note on that page says.

**Prompts given:**
> 1. Check the UML diagram against the codebase and ensure consistency.
> 2. Fix the remaining acceptance criteria and add tests.
> 3. UI bug fixes.
> 4. Show past messages again, and notify entrants of owners' messages.
> 5. Open the lottery offer from a win's notification, and add total cost to the CSV.
> 6. Draft the acceptance evidence from the tests and code.

### AI assistance
#### Varun Talwar: OpenAI ChatGPT

**Tool:**
OpenAI. (2026). ChatGPT (GPT-6.2) [Large language model]. [https://chatgpt.com/](https://chatgpt.com/?utm_source=chatgpt.com) 
used from November 6,2026 to November 30, 2026

**Human credit:**
All ideas and ways to separate the classes and designs were from the user and LLM was used for syntax, functions required for firebase, storage, Authentication pages, plugins required to implement the import statements. There was also help provided by the TA members for implementing the functions like Authentication.

**Role of the AI tool:**
> 1. **Code:** helped to debug and explained how to implement the ideas for admin repository, Storage of the images, profile pictures and also the event listeners for the database. It has also provided help for understanding of the syntax of firebase firestore instances and image picker. Also, it was used for getting to know the plugins required for the features to be implemented. LLM was also used to implement the database rules on the firebase which were coded in Javascript. These rules for storage and firebase database were provided by the LLM.

**Prompts given:**
>1. Provide me a syntax for firebase and event listeners also make a roadmap how can be implemented, 2026-11-14
>2. Provide me the syntax, dependencies and make a roadmap how to implement, 2026-11-11
>3. provide me the syntax, dependencies needed for image picker and how to upload, remove and update the profile picture, 2026-11-11
>4. Help me to update the database rules and storage bucket rules on firebase console, how can I make them not expire, 2026-11-20

  
#### AI Assistance – Deepali Ladhar

**Tool:**
> OpenAI. (2026). ChatGPT [Large language model]. Used by Deepali Ladhar in November 2026. https://chatgpt.com

**Human credit:**
> Feature implementation and test cases were reviewed, executed and verified manually. Sprint documentation was reviewed and corrected to accurately reflect individual contributions and team progress.

**Role of the AI tool:**
> 1. **Code and Testing:** Assisted with debugging and drafting test cases for reservation functionality.
> 2. **Sprint Planning and Reviews:** Assisted with organizing and formatting documentation based on team discussions and GitHub records.

**Prompts given (summarized):**
> 1. Help troubleshoot implementation and testing errors.
> 2. Suggest test cases for reservation functionality.
> 3. Organize and format sprint documentation using the provided information and GitHub records.
> 4. Review sprint documentation for accuracy and consistency.


#### Khadijah Abubakari Mejida

**Tool:**
> Anthropic. (2026). Claude (Sonnet 5.5) [Large language model]. Used by Khadijah Abubakari Mejida in November 2026. https://claude.ai/

**Human credit:**
> I designed, implemented and tested my five Part 4 user stories: US 02.04.08 (multiple campsites in one lottery), US 03.09.01 (admin removes ratings), US 03.10.01 (admin removes reviews), US 01.13.02 (entrant posts a review) and US 01.14.01 (entrant messages the owner). I decided how each screen should look and behave, tested the functionality on the emulator, manually verified Firestore data and cleaned up test data. I also wrote my own test cases, managed pull requests and contributed to updating the Product Backlog.

**Role of the AI tool:**
> 1. **Debugging:** Assisted with understanding build errors.

**Prompts given (summarized):**
> 1. Why is the build failing?

#### Marissa Jackson

**Tool:**
> Google. (2026). Gemini (Hydrogen) [Large language model]. Used by Marissa Jackson in November 2026. https://gemini.google.com/app

**Human credit:**
> I implemented [US 02.10.01: As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery.](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/47). I did the entire issue manually, save for the function that sends the HTTP request. I reviewed and debugged the code that was provided for me.

**Role of the AI tool:**
> 1. Building and sending JSON for notification services.

**Prompts given (summarized):**
> 1. How do I implement FCM topic messaging with Firebase FCM HTTP V1 API?

#### Mirah Sayed

**Tool:**
> Google. (2026). Gemini (Hydrogen) [Large language model]. Used by Mirah Sayed in November 2026. https://gemini.google.com/app

**Human credit:**
> I designed, implemented and tested my five Part 4 user stories: US 01.06.01 and US 01.06.02 (I separated the active from the past reservations, added a button to view more details about reservation), US 03.09.01 (admin removes ratings), US 01.13.01 (entrant gives ratings), US 02.08.01 (owner can reject reservation and entrant is notified) and US 02.11.01 (entrants must agree to rules and policies before reservation). I decided the UML design for each screen relevant to my user stories, helper functions required , and the overall logic for functions. I wrote my own test cases, and managed pul requests. 
**Role of the AI tool:**

> 1.** Testing:** Assisted with drafting dummy objects, (eg. campsiteModels) for time management purposes.
> 2.** Debugging:** Assisted with understanding build errors, or when a test fails.
> 3.** Documentation:** Wrote and assisted with headers for each functions. Helped clean code (eg. compressing for loops)

**Prompts given (summarized):**
> 1. Complete the test by filling in the required parameters.
> 2. Why is the file failing to compile? is there an issue with Syntax?
> 3. Given the specific format [insert agreed format] , write the header for each of the following functions.
> 4. Point out redundant code used in this function.





