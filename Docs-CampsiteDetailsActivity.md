# CampsiteDetailsActivity.kt

> Generated automatically from the KDoc comments in [`CampsiteDetailsActivity.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteDetailsActivity.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## class CampsiteDetailsActivity

```kotlin
class CampsiteDetailsActivity : ComponentActivity()
```

Opens the campsite details screen for one campsite.
Start it with an Intent and put "campsiteId" and "campsiteName" as extras.

Used for US 01.01.05 and US 01.01.06.

Outstanding issues: only the id and name are passed in for now. Once
CampsiteRepository is on main we can load the whole campsite with getById.
This activity is not listed in AndroidManifest.xml yet, so it can't be
started until it is added there.
