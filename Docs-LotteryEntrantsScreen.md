# LotteryEntrantsScreen.kt

> Generated automatically from the KDoc comments in [`LotteryEntrantsScreen.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryEntrantsScreen.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun LotteryEntrantsScreen

```kotlin
fun LotteryEntrantsScreen(campsiteId: String)
```

Loads the newest lottery for a campsite, draws its winners if registration
has closed, looks up the entrants' names and shows them.

Used for US 02.05.01 and US 02.09.01.

Outstanding issues: shows the campsite's newest lottery only, and nothing in
the app opens this screen yet (the owner home screen needs a button for it).


**Parameters**

- `campsiteId`: id of the owner's campsite

## fun LotteryEntrantsList

```kotlin
fun LotteryEntrantsList(waitlistNames: List<String>, winnerNames: List<String>, isDrawn: Boolean)
```

Shows the WAITLIST and WINNERS tabs from the mockup.
Does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `waitlistNames`: names of everyone who joined the waitlist
- `winnerNames`: names of the entrants the draw picked
- `isDrawn`: true once the draw has happened
