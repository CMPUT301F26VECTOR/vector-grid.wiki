# CampsiteDetailedView.kt

> Generated automatically from the KDoc comments in [`CampsiteDetailedView.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteDetailedView.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun CampsiteDetailedCard

```kotlin
fun CampsiteDetailedCard(
    campsite: CampsiteModel,
    isLotteryActive: Boolean,
    onBackClick: () -> Unit,
    onJoinClick: () -> Unit
)
```

The full campsite details screen, styled like the mockup: a green "Details"
header with a back arrow, then a card with the campsite's rating, name,
location, description, services, price per night, a calendar and a
Join lottery / Join waitlist button.

Used for US 01.01.05 (view campsite details) and US 02.01.04 (owner views
their campsite's details).

Outstanding issues: the calendar is not built yet, and the Join button only
calls onJoinClick; it is not connected to LotterySection (US 01.01.06), so
entrants can't join a lottery from this screen yet.


**Parameters**

- `campsite`: the campsite to show
- `isLotteryActive`: true to show "Join lottery", false to show "Join waitlist"
- `onBackClick`: called when the back arrow is pressed
- `onJoinClick`: called when the Join button is pressed

## fun CampsiteCalendar

```kotlin
fun CampsiteCalendar(modifier: Modifier = Modifier)
```

Calendar on the campsite details screen showing the campsite's available dates.

Outstanding issues: not built yet; it only prints a message for now.


**Parameters**

- `modifier`: layout options from the screen that shows it
