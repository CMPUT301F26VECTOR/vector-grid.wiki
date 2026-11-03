# FirebaseSecurity.kt

> Generated automatically from the KDoc comments in [`FirebaseSecurity.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/FirebaseSecurity.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## object FirebaseSecurity

```kotlin
object FirebaseSecurity
```

The app's Firebase connections, shared by every screen.

There are two separate logins so an entrant and a campsite owner can be
signed in at the same time on one phone:
- auth / db: the entrant's login (device sign-in) and Firestore connection
- ownerAuth / ownerDb: the campsite owner's login (email and password) and
```
  Firestore connection, using a second Firebase app named "OwnerApp"
```

Outstanding issues: none known.

### val auth

```kotlin
val auth: FirebaseAuth by lazy
```

The entrant's Firebase login.

### val db

```kotlin
val db: FirebaseFirestore by lazy
```

Firestore, signed in as the entrant.

### val ownerAuth

```kotlin
val ownerAuth: FirebaseAuth by lazy
```

The campsite owner's Firebase login (email and password).

### val ownerDb

```kotlin
val ownerDb: FirebaseFirestore by lazy
```

Firestore, signed in as the campsite owner.
