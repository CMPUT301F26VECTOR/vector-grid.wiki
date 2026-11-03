# AllOwners.kt

> Generated automatically from the KDoc comments in [`AllOwners.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AllOwners.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## class AllOwners

```kotlin
class AllOwners
```

A list of every campsite owner in the app, used by `Admin`.

Outstanding issues: only kept in memory and not used by any screen yet;
owners are actually stored in the Firestore "Users" collection.
allOwners returns the list itself, so callers can change it directly.

### val allOwners

```kotlin
val allOwners: MutableList<Owner>
```

Every owner added so far.

### fun addOwner

```kotlin
fun addOwner(campsiteOwner: Owner)
```

Adds a campsite owner to the list.


**Parameters**

- `campsiteOwner`: the owner to add
