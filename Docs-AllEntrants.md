# AllEntrants.kt

> Generated automatically from the KDoc comments in [`AllEntrants.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AllEntrants.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## class AllEntrants

```kotlin
class AllEntrants
```

A list of every entrant profile in the app, used by `Admin`.

Outstanding issues: only kept in memory and not used by any screen yet;
entrant profiles are actually stored in the Firestore "Users" collection.

### val profiles

```kotlin
val profiles: List<EntrantProfile>
```

Every entrant profile added so far. Read only.

### fun addProfile

```kotlin
fun addProfile(newProfile:EntrantProfile)
```

Adds an entrant profile to the list.


**Parameters**

- `newProfile`: the profile to add
