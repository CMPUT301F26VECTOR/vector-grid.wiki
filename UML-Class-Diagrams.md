Project Part 4 deliverable: the object-oriented design of vector-grid as a UML class diagram, with key attributes, methods and notes. The diagram has three pages (Model, Control and Data, UI) and is labelled with the commit it was drawn from.

**Current snapshot:** `main` @ `c8e46e6`, 29 November 2026

## 1. Model classes

![UML class diagram: model classes](https://github.com/user-attachments/assets/cf83e10c-c9ff-4434-9748-309f87e1beec)

**[⬇ Download the full-size diagram: model classes (PNG, 11968 × 9260 px)](https://github.com/user-attachments/assets/cf83e10c-c9ff-4434-9748-309f87e1beec)**

## 2. Control and data classes

![UML class diagram: control and data classes](https://github.com/user-attachments/assets/db9d09f3-35a2-4181-b1bc-c5d6a0c3a8c8)

**[⬇ Download the full-size diagram: control and data classes (PNG, 13024 × 8804 px)](https://github.com/user-attachments/assets/db9d09f3-35a2-4181-b1bc-c5d6a0c3a8c8)**

## 3. Activities and screens

![UML class diagram: activities and screens](https://github.com/user-attachments/assets/2e3eb5d2-e852-4c27-9e8b-d9b45dc30695)

**[⬇ Download the full-size diagram: activities and screens (PNG, 14128 × 3816 px)](https://github.com/user-attachments/assets/2e3eb5d2-e852-4c27-9e8b-d9b45dc30695)**

## Legend

| Notation | Meaning |
| --- | --- |
| Solid box | Class the app uses (on page 3, an activity or composable) |
| Grey dashed box, «unused» | In the code, but no screen uses it |
| Diamond | Aggregation |
| Open arrow (pages 1 and 2) | Association (on page 1, by Firestore id, with multiplicity) |
| Dashed open arrow | Dependency |
| Arrow on page 3 | Calls or starts, in code (including through small helper composables) |
| `+` / `-` | Public / private |
| `{static}` | Companion object member |

Page 2 shows public members only. On that page, an arrow from a group's border means one or more of its classes use the other end.

## Key design notes

### Model

- **Links are Firestore ids, not object references.** `CampsiteModel.ownerId` matches `Owner.uid`. `Lottery.campsiteIds`, `waitingList`, `winners` and `notSelected` hold ids, as do the links from `Reservation`, `Review` and `Message`. `Owner.campsites` is filled in memory only; screens use `CampsiteRepository.getByOwner`.
- **Users.** Entrants, owners and admins are stored in `Users/{uid}` and told apart by role (`"entrant"`, `"owner"` or `"admin"`). Entrants sign in with their device (US 01.09.01).
- **Lotteries.** A lottery covers one or more campsites, which may belong to different owners (US 02.04.02, 02.04.08); `campsiteId` is the main one. A campsite can be in many lotteries.
- **Draws.** `drawWinners()` picks `numberOfWinners` entrants at random. It runs when an owner signs in or opens the waitlist, or when an admin presses Draw now (`forceDraw`). There is no server timer (US 02.05.01).
- **Reservations.** The status is `"active"`, `"cancelled"` (by the entrant) or `"rejected"` (by the owner). A reservation is past when its end date is before today (US 01.04.01 to 01.07.01, 02.07.01 to 02.08.01, 02.11.01).
- **Ratings and messages.** Ratings are kept in `CampsiteModel.ratings` (US 01.13.01). A message's `senderId` is the entrant's id, or the reservation's id when the owner wrote it (US 01.14.01, 02.12.01).
- **Notifications.** Two classes read the `notifications` collection: `LotteryResultNotification` for draw results and offer status, and `EntrantNotification` for everything the entrant is shown.
- **Unused classes.** `Admin`, `AllEntrants`, `AllOwners` and `AllCampsites` are not used by any screen. Admin data comes from Firestore through `AdminRepository`.

### Control and data

- **Singleton.** Every `«object»` has one instance for the whole app.
- **Repository.** The repositories keep Firestore out of the model classes and the rules.
- **Observer.** Firestore listeners (`NotificationRepository.listenForEntrant`, `ReservationRepository.listenForCampsiteReservations`, and `AdminRepository.retrieveAllEntrants`, `retrieveAllOwners` and `retrieveAllProfiles`) and Compose state update the screens.
- **Dependency injection by parameter.** Screens take load, save and delete functions, so tests run without Firebase.
- **Sessions.** Every repository gets its session from `FirebaseSecurity`: `db` (entrant), `ownerDb` (owner) or `adminDB` (admin). `AdminAccess.actingAsUser` makes the first two give the admin's session (US 03.11.01).
- **Rules without Firebase.** The classes in the rules and forms group have no Android or Firestore code, so they are unit tested directly.
- **Admin removal.** `AdminRemoval` works out how lotteries change and `AdminRepository` saves the changes (US 03.01.01, 03.07.01).

### UI

- **Start.** `MainActivity` shows `AuthGate`, which picks the first screen: welcome, entrant, owner login or admin login. It also shows the entrant or owner screens for an admin acting as a user (US 03.11.01).
- **Admin.** `AdminLoginScreenUI` lets in only accounts with the `"admin"` role. `NotificationLogsUI` shows all notifications, or only owner messages.
- **Links not drawn as arrows.** `OwnerScreens` and `CampsiteListUI` show `CampsiteDetailedCard`, `OwnerReservationsScreen` opens `MessagingScreen` (US 02.12.01), and `EntrantHomeScreenClass` returns to `MainActivity`.

The diagram's notes list the user stories for many of these classes.
