# AllCampsites.kt

> Generated automatically from the KDoc comments in [`AllCampsites.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AllCampsites.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## class AllCampsites

```kotlin
class AllCampsites
```

A list of every campsite in the app, used by `Admin`.

Outstanding issues: only kept in memory and not used by any screen yet;
campsites are actually stored in Firestore through CampsiteRepository.
allCampsites returns the list itself, so callers can change it directly.

### val allCampsites

```kotlin
val allCampsites: MutableList<CampsiteModel>
```

Every campsite added so far.

### fun addCampsite

```kotlin
fun addCampsite(newCampsite:CampsiteModel)
```

Adds a campsite to the list.


**Parameters**

- `newCampsite`: the campsite to add
