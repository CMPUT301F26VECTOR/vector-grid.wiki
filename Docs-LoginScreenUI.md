# LoginScreenUI.kt

> Generated automatically from the KDoc comments in [`LoginScreenUI.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LoginScreenUI.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun LoginScreenUI

```kotlin
fun LoginScreenUI (onLoginSuccess: () -> Unit = {}, onBackClick: () -> Unit = {})
```

The campsite owner login screen: email and password, SIGN IN and
Create Account. Signs in through FirebaseSecurity.ownerAuth.

Outstanding issues: Create Account opens EntrantHomeScreenClass (the owner
sign-up screen) as a separate activity instead of going through AuthGate.
The old commented-out version at the top of the file could be removed.


**Parameters**

- `onLoginSuccess`: called after the owner signs in successfully
- `onBackClick`: called when the back arrow (or the phone's back button) is pressed, to return to the welcome screen
