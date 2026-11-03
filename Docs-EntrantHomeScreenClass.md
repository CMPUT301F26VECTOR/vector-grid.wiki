# EntrantHomeScreenClass.kt

> Generated automatically from the KDoc comments in [`EntrantHomeScreenClass.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantHomeScreenClass.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## class EntrantHomeScreenClass

```kotlin
class EntrantHomeScreenClass : ComponentActivity()
```

Screen opened by "Create Account" on the owner login screen. It shows
SignUpScreen, and once the owner's account is created it shows
OwnerHomeScreenUI. Signing out goes back to MainActivity.

Outstanding issues: despite its name, this is the campsite owner sign-up
flow, not the entrant home screen (the entrant home screen is shown by
AuthGate). The old commented-out versions above could be removed.
