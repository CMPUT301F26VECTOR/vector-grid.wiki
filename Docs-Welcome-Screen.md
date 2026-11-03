# Welcome Screen.kt

> Generated automatically from the KDoc comments in [`Welcome Screen.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Welcome Screen.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun WelcomeScreen

```kotlin
fun WelcomeScreen(onEntrantClick: () -> Unit, onOwnerClick: () -> Unit)
```

The first screen of the app: choose to continue as an Entrant or as a
Campsite Owner. AuthGate decides what each button does.

Outstanding issues: none known.


**Parameters**

- `onEntrantClick`: called when Entrant is pressed (signs in with the device)
- `onOwnerClick`: called when Campsite Owner is pressed (opens the owner login)
