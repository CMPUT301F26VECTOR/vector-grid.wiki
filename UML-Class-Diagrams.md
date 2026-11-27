Project Part 3 deliverable: the object-oriented design of vector-grid as a UML class diagram, with key attributes, methods and notes. The design is still evolving, so the diagram is labelled with the commit it was drawn from.

**Current snapshot:** `main` @ `9b653ce`, 5 November 2026

## Model classes

![UML class diagram of the vector-grid model classes](https://github.com/user-attachments/assets/d0b33157-3749-4e8b-a490-57fc9a5bf6d8)

**[⬇ Download the full-size diagram (PNG, 4696 × 2782 px)](https://github.com/user-attachments/assets/d0b33157-3749-4e8b-a490-57fc9a5bf6d8)**

### Legend

| Notation | Meaning |
| --- | --- |
| Solid box | Class that exists in the code |
| Grey dashed box, «planned» | Not built yet, or built but not used yet |
| Diamond | Aggregation |
| Open arrow | Association (a link by Firestore id) |
| Dashed open arrow | Dependency |

### Key design notes

- **Links are Firestore ids, not object references.** `CampsiteModel.ownerId` → `Owner.uid`, `Lottery.campsiteId` → `CampsiteModel.id`, and `waitingList` / `winners` / `notSelected` hold entrant uids.
- **Users.** `EntrantProfile` and `Owner` are both stored in `Users/{uid}` and are told apart by `role` (`"entrant"` or `"owner"`).
- **Campsites.** `CampsiteModel` is read-only (getters only) and is stored in `campsites/{id}`.
- **Lottery.** `drawWinners()` picks `numberOfWinners` entrants at random from `waitingList`; `winners` and `notSelected` are both subsets of `waitingList`. The draw runs when the owner opens the waitlist screen (`LotteryRepository.drawIfDue`), not on a timer. Each lottery covers one campsite.
- **Planned classes.** The grey dashed classes are either in the code but not used yet (the admin classes, for US 03.01.01 to 03.12.01) or planned for the second half (such as `Reservation` and `Availability`).

The user stories each class supports are listed in the notes on the diagram.



## Parneet Part 4: Notifications, CSV, QR code and admin logs

**Current snapshot:** `main` @ `3293a39`, 26 November 2026

<img width="2020" height="1483" alt="UML_Parneet_Part4" src="https://github.com/user-attachments/assets/9d3adfa2-e747-46f1-90f0-7c88f3e95c6c" />

**[✏️ Edit the diagram in draw.io (.drawio file)](https://github.com/user-attachments/files/35490645/UML_Parneet_Part4.drawio)**

**[⬇ Download the full-size diagram (PNG, 2020 × 1483 px)](https://github.com/user-attachments/assets/9d3adfa2-e747-46f1-90f0-7c88f3e95c6c)**

### Legend

| Notation | Meaning |
| --- | --- |
| Solid box | Class that exists in the code |
| Grey box | Class that already existed (made by a teammate or in Part 3), shown for context |
| Yellow note | Design note, with the user stories it covers |
| Solid open arrow | Association (saves and loads by Firestore id) |
| Dashed open arrow | Dependency |

### Key design notes

- **Notifications are Firestore documents.** Every notification is saved in `notifications/{id}`. `LotteryRepository.drawIfDue` saves `"won"` and `"notSelected"`, and `ReservationRepository.save()` now saves `"reserved"`. `EntrantNotification` reads all of these types and gives each one a title and a text.
- **Pop-ups.** `NotificationWatcher` sits on the entrant home screen and listens to the entrant's notifications. `PhoneNotifier` shows a pop-up for each new one while the app is open. Nothing pops up if the entrant turned notifications off (`NotificationsOff` in `Users/{uid}`).
- **CSV.** `ReservationCsv` makes one row per reservation, with its status. Cancelled reservations show `"cancelled"` and their cancel date. `NotificationsScreen` saves the file where the entrant picks.
- **QR code.** A campsite QR code holds `campermax://campsite/{id}`. `QrScanner` uses the Google code scanner, `CampsiteQr` reads the id, and `CampsiteDetailsActivity` opens the campsite with the Join button (`LotterySection`).
- **Admin logs.** `NotificationLogsUI` shows every notification (US 03.08.01), or only owner messages from `notification_logs` (US 03.12.01). Both are read with `FirebaseSecurity.adminDB`.

The user stories each class supports are listed in the notes on the diagram.

