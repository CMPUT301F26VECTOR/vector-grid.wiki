# SignUpScreenUI.kt

> Generated automatically from the KDoc comments in [`SignUpScreenUI.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/SignUpScreenUI.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun SignUpScreen

```kotlin
fun SignUpScreen (onSignUpSuccess: () -> Unit = {})
```

The campsite owner sign-up screen: first name, last name, email and
password. Creates the owner's account through FirebaseSecurity.ownerAuth
and saves an Owner profile (role "owner") in the Firestore "Users"
collection.

Outstanding issues: the boxes are not checked before sending (e.g. blank
names), and if saving the profile to Firestore fails no message is shown.
The old commented-out version at the top of the file could be removed.


**Parameters**

- `onSignUpSuccess`: called once the account and profile are saved
