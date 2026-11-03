# AuthGate.kt

> Generated automatically from the KDoc comments in [`AuthGate.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AuthGate.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun AuthGate

```kotlin
fun AuthGate()
```

Decides which screen to show, starting with WelcomeScreen:
- Entrant: signs in with the device (EntrantAuthManager), then shows the
```
  entrant home screen, which can open Browse Campsites
```
- Campsite Owner: shows LoginScreenUI, then OwnerHomeScreenUI after login

Used for US 01.09.01 and the owner login.

Outstanding issues: which screen is open is kept in memory only, so the app
goes back to the welcome screen when it is restarted. currentUser is tracked
but not used to skip the welcome screen yet.
