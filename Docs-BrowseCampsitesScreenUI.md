# BrowseCampsitesScreenUI.kt

> Generated automatically from the KDoc comments in [`BrowseCampsitesScreenUI.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/BrowseCampsitesScreenUI.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun BrowseCampsitesScreenUI

```kotlin
fun BrowseCampsitesScreenUI(onBackClick: () -> Unit = {}, onFilterClick: () -> Unit = {})
```

Displays campsite listings with search and filtering.

US 01.01.01 - Search by name, campground, or location.
US 01.01.02 - Filter by location, occupancy, and dates.
US 01.01.03 - Display matching campsite listings.

Campsite data is retrieved from Firestore.

Outstanding issues: tapping a campsite card does not open its details yet,
and if loading from Firestore fails the screen keeps showing the loading
message (CampsiteRepository.getAll does not report failures).


**Parameters**

- `onBackClick`: Returns to Entrant Home.
- `onFilterClick`: Optional callback when filters are opened.
