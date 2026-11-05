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
