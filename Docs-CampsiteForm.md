# CampsiteForm.kt

> Generated automatically from the KDoc comments in [`CampsiteForm.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteForm.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## data class CampsiteForm

```kotlin
data class CampsiteForm(
    val name: String = "",
    val campgroundName: String = "",
    val location: String = "",
    val description: String = "",
    val occupancy: String = "",
    val type: String = "",
    val services: String = "",
    val tags: String = "",
    val pricePerNight: String = "",
    val latitude: String = "",
    val longitude: String = "",
    val availableDates: List<Map<String, String>> = emptyList()
)
```

Everything the owner has typed on the Register Campsite screen
(US 02.01.01, US 02.01.02).

The screen keeps each field as plain text while the owner types. This class
checks that text and turns it into a CampsiteModel. It has no Android or
Firebase code in it, so it can be unit tested on the computer.

Outstanding issues: image upload is not built yet, so imageUrl is saved as
"". Latitude and longitude are typed in by hand until the map pin picker
is built.


**Properties**

- `name`: the campsite's name, e.g. "Site 56A" (required)
- `campgroundName`: the campground the site belongs to
- `location`: town or area, e.g. "Edmonton, AB" (required)
- `description`: the owner's description of the campsite
- `occupancy`: most people the site holds, typed as text (required, 1 or more)
- `type`: the kind of site, e.g. "Tent site"
- `services`: comma separated, e.g. "Power, Non-potable water"
- `tags`: comma separated, e.g. "Lakeside, Pet friendly"
- `pricePerNight`: price per night in dollars, typed as text (optional, 0 or more)
- `latitude`: map pin latitude, typed as text (optional, -90 to 90)
- `longitude`: map pin longitude, typed as text (optional, -180 to 180)
- `availableDates`: date ranges as maps with "start" and "end" in YYYY-MM-DD form, the same shape CampSearch.filterByDates reads

### fun firstError

```kotlin
fun firstError(): String?
```

Checks the form, top to bottom.


**Returns**

- the message to show for the first problem found, or null if the form is good to save

### fun toCampsite

```kotlin
fun toCampsite(ownerId: String): CampsiteModel
```

Builds the campsite to save. Only call this when firstError() is null.


**Parameters**

- `ownerId`: uid of the signed in campsite owner

**Returns**

- a new CampsiteModel with no id yet (Firestore gives it one when saved)

### companion object Companion

```kotlin
companion object
```

Helpers for turning the screen's input (comma separated text, calendar
dates) into the values a CampsiteModel stores.

### fun splitList

```kotlin
fun splitList(text: String): List<String>
```

Splits comma separated text into a clean list.
"Power, ,Water " becomes ["Power", "Water"].

### fun millisToDate

```kotlin
fun millisToDate(millis: Long): String
```

Turns a date picked on the Material 3 calendar into YYYY-MM-DD.
The calendar gives midnight UTC in milliseconds, so we read it in UTC
(the same way BrowseCampsitesScreenUI does for the entrant filter).

### fun dateRange

```kotlin
fun dateRange(startMillis: Long, endMillis: Long): Map<String, String>
```

Builds one available date range in the shape Firestore and CampSearch use.
