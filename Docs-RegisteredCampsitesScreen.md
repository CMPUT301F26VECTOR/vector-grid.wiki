# RegisteredCampsitesScreen.kt

> Generated automatically from the KDoc comments in [`RegisteredCampsitesScreen.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/RegisteredCampsitesScreen.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun RegisteredCampsitesScreen

```kotlin
fun RegisteredCampsitesScreen(ownerId: String = "")
```

Registered Campsites screen for the campsite owner (US 02.03.01).
Loads the owner's campsites from Firestore with CampsiteRepository and
shows them with RegisteredCampsitesList.

Outstanding issues: there is no loading message, so the screen looks empty
until Firestore answers. The + button from the mockup is not built yet.
The ownerId has to be passed in by the screen that opens this one.


**Parameters**

- `ownerId`: user id of the signed in campsite owner

## fun RegisteredCampsitesList

```kotlin
fun RegisteredCampsitesList(campsites: List<CampsiteModel>)
```

Draws the title and one card for each campsite in the list.
If the list is empty it shows a short message instead.
It does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `campsites`: the owner's campsites to show
