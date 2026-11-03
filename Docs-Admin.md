# Admin.kt

> Generated automatically from the KDoc comments in [`Admin.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Admin.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## class Admin

```kotlin
class Admin (
    private val Name:String,
    private val Password:String,
    private val EmailAddress:String,
    private val profilePicURL: String,
    private val allEntrants: AllEntrants,
    private val allOwnersClass: AllOwners,
    private val allCampsitesClass: AllCampsites
)
```

An administrator account, who can look after every entrant, owner and
campsite in the app (planned from the CRC cards).

Outstanding issues: not used by any screen yet and not saved to Firestore.
The password is stored as plain text; real sign-in should go through
Firebase Authentication instead of keeping a password here.


**Properties**

- `Name`: the admin's name
- `Password`: the admin's password (see outstanding issues)
- `EmailAddress`: the admin's email address
- `profilePicURL`: link to the admin's profile picture
- `allEntrants`: every entrant profile the admin can manage
- `allOwnersClass`: every campsite owner the admin can manage
- `allCampsitesClass`: every campsite the admin can manage
