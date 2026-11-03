# RegisterCampsiteScreen.kt

> Generated automatically from the KDoc comments in [`RegisterCampsiteScreen.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/RegisterCampsiteScreen.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun RegisterCampsiteScreen

```kotlin
fun RegisterCampsiteScreen(ownerId: String = "")
```

Register Campsite screen for the campsite owner (US 02.01.01, US 02.01.02).
The owner fills in the campsite's details and presses Save. CampsiteForm
checks what was typed and builds a CampsiteModel, then CampsiteRepository
stores it in Firestore so entrants can find it.

Outstanding issues: the Upload button from the mockup is not built yet, so
no image is saved. The map pin is typed in as latitude and longitude until
a map picker is built. The ownerId has to be passed in by the screen that
opens this one (the owner home screen).


**Parameters**

- `ownerId`: user id of the signed in campsite owner; saving is refused if blank
