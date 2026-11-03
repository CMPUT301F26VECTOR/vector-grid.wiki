# EntrantAuthManager.kt

> Generated automatically from the KDoc comments in [`EntrantAuthManager.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantAuthManager.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## object EntrantAuthManager

```kotlin
object EntrantAuthManager
```

Signs entrants in with their device, with no username or password
(Firebase anonymous sign-in), and makes sure each entrant has a profile
in the Firestore "Users" collection with role "entrant".

Used for US 01.09.01 (entrants are identified by their device).

Outstanding issues: if the signed-in account's profile exists but its role
is not "entrant", neither onSuccess nor onFailure is called, so the screen
keeps showing "Loading...".

### fun signIn

```kotlin
fun signIn(onSuccess: (FirebaseUser) -> Unit, onFailure: (String) -> Unit)
```

Signs the entrant in with this device. Reuses the device's existing
anonymous account if there is one, otherwise creates a new one, then
checks or creates the entrant's profile.


**Parameters**

- `onSuccess`: called with the signed-in user once their profile is ready
- `onFailure`: called with an error message if sign-in fails, or if a different (non-anonymous) account is already signed in
