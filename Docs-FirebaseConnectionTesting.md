# FirebaseConnectionTesting.kt

> Generated automatically from the KDoc comments in [`FirebaseConnectionTesting.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/FirebaseConnectionTesting.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

### fun testFirebaseConnection

```kotlin
fun testFirebaseConnection()
```

Checks that the app can reach Firestore by writing a small test document
to "connectionTest/testDocument", then prints whether it worked.
For development only.

Outstanding issues: should be removed (or kept out of release builds)
once the team no longer needs it.
