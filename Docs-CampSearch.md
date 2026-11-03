# CampSearch.kt

> Generated automatically from the KDoc comments in [`CampSearch.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampSearch.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## class CampSearch

```kotlin
class CampSearch
```

Provides search and filtering functionality for campsite listings.
Works on a list already loaded from Firestore, so it has no Firebase code
and can be unit tested (see CampSearchTest).

Used for US 01.01.01 and US 01.01.02.

Outstanding issues: filterByDates expects dates in YYYY-MM-DD form; a
badly formatted date saved in Firestore would make it crash.

### fun searchCampsites

```kotlin
fun searchCampsites(campsites: List<CampsiteModel>, query: String): List<CampsiteModel>
```

Searches campsites by name, campground name, or location.
US 01.01.01


**Parameters**

- `campsites`: the campsites to search
- `query`: the text to look for (not case sensitive)

**Returns**

- the campsites whose name, campground or location contains the query

### fun filterCampsites

```kotlin
fun filterCampsites(
    campsites: List<CampsiteModel>,
    location: String,
    guests: Int?
): List<CampsiteModel>
```

Filters campsites by location and required guest capacity.
An empty location or null guest count means no filter.
US 01.01.02


**Parameters**

- `campsites`: the campsites to filter
- `location`: text the campsite's location must contain, or "" for any
- `guests`: how many people must fit, or null for any

**Returns**

- the campsites that match both filters

### fun filterByDates

```kotlin
fun filterByDates(
    campsites: List<CampsiteModel>,
    startDate: LocalDate,
    endDate: LocalDate
): List<CampsiteModel>
```

Filtering by dates: keeps the campsites that are available for the whole
stay, i.e. one of their available date ranges covers check-in to check-out.
US 01.01.02


**Parameters**

- `campsites`: the campsites to filter
- `startDate`: check-in date
- `endDate`: check-out date; must be after startDate

**Returns**

- the campsites available for the whole stay, or an empty list if endDate is not after startDate
