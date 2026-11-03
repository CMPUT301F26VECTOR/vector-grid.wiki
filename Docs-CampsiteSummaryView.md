# CampsiteSummaryView.kt

> Generated automatically from the KDoc comments in [`CampsiteSummaryView.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteSummaryView.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun CampsiteDescriptionCard

```kotlin
fun CampsiteDescriptionCard(campsite : CampsiteModel)
```

The small campsite summary card: rating, name, location, available dates and
a "days left in lottery" badge. Shared by the entrant's browse screen and
the owner's Registered Campsites list.

Outstanding issues: tapping the card does not open the detailed view yet,
the available dates line is a placeholder, and the days-left badge always
shows 6.


**Parameters**

- `campsite`: the campsite to show
