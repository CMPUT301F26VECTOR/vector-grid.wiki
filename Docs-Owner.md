# Owner.kt

> Generated automatically from the KDoc comments in [`Owner.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Owner.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## data class Owner

```kotlin
data class Owner (
    val Name:String,
    val EmailAddress:String,
    val ProfilePictureURL: String,
    val uid:String
)
```

A campsite owner's account details, saved in the Firestore "Users"
collection when they sign up (see SignUpScreen).

Outstanding issues: the campsites list is only kept in memory; the owner's
campsites are loaded from Firestore with CampsiteRepository.getByOwner.


**Properties**

- `Name`: the owner's name
- `EmailAddress`: the email address they sign in with
- `ProfilePictureURL`: link to their profile picture, or "" if none
- `uid`: their Firebase Authentication user id

### val campsites

```kotlin
val campsites: List<CampsiteModel>
```

The campsites this owner has added. Read only; use addCampsite to add one.

### fun addCampsite

```kotlin
fun addCampsite(newCampsite: CampsiteModel)
```

Adds a campsite to this owner's list.


**Parameters**

- `newCampsite`: the campsite to add
