# LotteryUI.kt

> Generated automatically from the KDoc comments in [`LotteryUI.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryUI.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun LotterySection

```kotlin
fun LotterySection(campsiteId: String)
```

Loads the active lottery for a campsite and lets the signed in entrant
join or leave its waiting list.

Used for US 01.01.06, US 01.02.01 and US 01.02.02.

Outstanding issues: the campsite details screen (CampsiteDetailedCard) does
not show this section right now, so entrants can't reach it.


**Parameters**

- `campsiteId`: id of the campsite being looked at

## fun LotteryButton

```kotlin
fun LotteryButton(
    isOnWaitingList: Boolean,
    waitingListSize: Int,
    daysLeft: Int,
    message: String,
    onJoin: () -> Unit,
    onLeave: () -> Unit
)
```

Shows the lottery info and the join / leave button.
Does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `isOnWaitingList`: true if the entrant already joined
- `waitingListSize`: how many people joined
- `daysLeft`: days until the lottery closes
- `message`: feedback text shown under the button
- `onJoin`: called when Join is pressed
- `onLeave`: called when Leave is pressed

## fun LotteryButtonPreview

```kotlin
fun LotteryButtonPreview()
```

Android Studio preview of LotteryButton for an entrant who hasn't joined yet.
