# CampsiteRepository.kt

> Generated automatically from the KDoc comments in [`CampsiteRepository.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteRepository.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## object CampsiteRepository

```kotlin
object CampsiteRepository
```

Saves and loads campsites in the Firestore "campsites" collection.
Uses the shared connection in FirebaseSecurity.

Used for US 02.01.01 (register a campsite), US 02.03.01 (owner's campsites)
and the entrant browse and search stories.

Outstanding issues: no delete or update yet; errors are only printed;
getById gives no answer if the id doesn't exist; not tested against the
real database.

### fun save

```kotlin
fun save(campsite: CampsiteModel, onDone: (Boolean) -> Unit = {})
```

Saves one campsite. A campsite with no id gets a new one from Firestore.


**Parameters**

- `campsite`: the campsite to save
- `onDone`: gets true once Firestore has saved it, or false if it failed. It is optional, so older calls like save(campsite) still work.

### fun getAll

```kotlin
fun getAll(onResult: (List<CampsiteModel>) -> Unit)
```

Loads every campsite. Firestore answers later, so we pass in what to do with the list.


**Parameters**

- `onResult`: gets every campsite; not called if loading fails

### fun getByOwner

```kotlin
fun getByOwner(ownerId: String, onResult: (List<CampsiteModel>) -> Unit)
```

Loads only the campsites that belong to one owner (for "my campsites").


**Parameters**

- `ownerId`: the owner's user id
- `onResult`: gets that owner's campsites; not called if loading fails

### fun getById

```kotlin
fun getById(id: String, onResult: (CampsiteModel) -> Unit)
```

Loads one campsite by its id.


**Parameters**

- `id`: the campsite's Firestore document id
- `onResult`: gets the campsite; not called if it doesn't exist or loading fails

### fun toMap

```kotlin
fun toMap(c: CampsiteModel): Map<String, Any>
```

Turns a campsite into name -> value pairs, which is how Firestore stores it.
The id is not included; it is the document's name.


**Parameters**

- `c`: the campsite

**Returns**

- the campsite's fields as a map

### fun fromMap

```kotlin
fun fromMap(id: String, m: Map<String, Any>): CampsiteModel
```

Builds a campsite back from name -> value pairs. Missing values become
blanks or zeros.


**Parameters**

- `id`: the Firestore document's name, used as the campsite id
- `m`: the document's data

**Returns**

- the campsite
