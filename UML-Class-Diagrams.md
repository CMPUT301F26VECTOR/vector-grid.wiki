Project Part 4 deliverable: the object-oriented design of vector-grid as a UML class diagram, with key attributes, methods and notes. The diagram has three pages (Model, Control and Data, UI) and is labelled with the commit it was drawn from.

**Current snapshot:** `main` @ `d918f5a`, 30 November 2026

**Editable source (Google Drive, comment access):** https://drive.google.com/file/d/1Xea8Bz0MFscQpDGnlWL1mHB396q6pzGo/view?usp=sharing

## 1. Model classes

![UML class diagram: model classes](https://github.com/user-attachments/assets/cd9ac2ae-1d33-4e83-a53f-0070ad32c23c)

**[⬇ Download the full-size diagram: model classes (PNG, 8976 × 7077 px)](https://github.com/user-attachments/assets/cd9ac2ae-1d33-4e83-a53f-0070ad32c23c)**

## 2. Control and data classes

![UML class diagram: control and data classes](https://github.com/user-attachments/assets/a7c310f7-b5a9-4dbc-81c2-09d2a2a225bf)

**[⬇ Download the full-size diagram: control and data classes (PNG, 9774 × 6771 px)](https://github.com/user-attachments/assets/a7c310f7-b5a9-4dbc-81c2-09d2a2a225bf)**

## 3. Activities and screens

![UML class diagram: activities and screens](https://github.com/user-attachments/assets/4f19bbea-5921-4e29-b3e1-fd55008e075b)

**[⬇ Download the full-size diagram: activities and screens (PNG, 10596 × 2862 px)](https://github.com/user-attachments/assets/4f19bbea-5921-4e29-b3e1-fd55008e075b)**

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
- **Ratings and messages.** Ratings are kept in `CampsiteModel.ratings` (US 01.13.01). A message's `senderId` is the entrant's id, or the reservation's id when the owner wrote it. An owner's message also makes an `EntrantNotification`, and the admin logs list it (US 01.14.01, 02.12.01, 03.12.01).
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
- **File-level functions.** `lotterySentTo` names the lottery loaded by `LotteryRepository.getByIdsForOwner` (US 02.10.02). `loadOptedOut` is used by `MessageRepository.saveFromOwner`, so entrants who opted out are not notified (US 02.12.01).

### UI

- **Start.** `MainActivity` shows `AuthGate`, which picks the first screen: welcome, entrant, owner login or admin login. It also shows the entrant or owner screens for an admin acting as a user (US 03.11.01).
- **Admin.** `AdminLoginScreenUI` lets in only accounts with the `"admin"` role. `NotificationLogsUI` shows all notifications, or only owner messages.
- **Links not drawn as arrows.** `OwnerScreens` and `CampsiteListUI` show `CampsiteDetailedCard`, `OwnerReservationsScreen` opens `MessagingScreen` (US 02.12.01), and `EntrantHomeScreenClass` returns to `MainActivity`.
- **Lottery wins.** Tapping a win, in a pop-up (`PhoneNotifier.intentFor`) or on `NotificationsScreen`, opens `MyEntriesActivity` on the Lottery tab with that win first. Other pop-ups open `NotificationsActivity` (US 01.03.01).

The diagram's notes list the user stories for many of these classes.
