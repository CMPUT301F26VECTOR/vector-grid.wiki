# EntrantProfile.kt

> Generated automatically from the KDoc comments in [`EntrantProfile.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantProfile.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## data class EntrantProfile

```kotlin
data class EntrantProfile (
    val Name: String,
    val EmailAddress:String,
    val PhoneNumber: String,
    val ProfilePicture:String,
    val uid:String
)
```

An entrant's profile, saved in the Firestore "Users" collection under
their user id (see EntrantAuthManager).

Used for US 01.09.01 (device sign-in) and the entrant profile stories.

Outstanding issues: a new device sign-in starts with every field blank
until the entrant fills in their profile.


**Properties**

- `Name`: the entrant's name ("" until they add it)
- `EmailAddress`: the entrant's email address (optional)
- `PhoneNumber`: the entrant's phone number (optional)
- `ProfilePicture`: link to their profile picture, or "" if none
- `uid`: their Firebase Authentication user id
