# CampsiteModel.kt

> Generated automatically from the KDoc comments in [`CampsiteModel.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteModel.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## class CampsiteModel

```kotlin
class CampsiteModel (
    private val campsiteName : String,
    private val campgroundName : String,
    private val location : String,
    private val longitude: Double,
    private val latitude: Double,
    private val occupancy: Int,
    private val userRating: Double,
    private val description: String,
    private val imageUrl : String,
    private val id: String = "",
    private val ownerId: String = "",
    private val type: String = "",
    private val services: List<String> = emptyList(),
    private val pricePerNight: Double = 0.0,
    val availableDateRanges: List<Map<String, String>> = emptyList(),
    private val tags: List<String> = emptyList()
)
```

Model for one campsite listing.
Holds the campsite's data, read through the getter functions.
Latitude and longitude come from the owner's map pin (US 02.01.02).
Saving and loading is done in CampsiteRepository.

Outstanding issues: image upload is not built yet.


**Properties**

- `availableDateRanges`: the dates the campsite can be booked, as maps with "start" and "end" in YYYY-MM-DD form (not lottery registration dates)

### fun getUserRating

```kotlin
public fun getUserRating() : Double
```

Returns the average rating given by users.

### fun getCampsiteName

```kotlin
public fun getCampsiteName() : String
```

Returns the campsite's name, for example "Site 56A".

### fun getCampsiteLocation

```kotlin
public fun getCampsiteLocation() : String
```

Returns the town or area where the campsite is, for example "Edmonton, AB".

### fun getCampgroundName

```kotlin
public fun getCampgroundName() : String
```

Returns the name of the campground this campsite belongs to.

### fun getOccupancy

```kotlin
public fun getOccupancy() : Int
```

Returns the maximum number of people the campsite holds.

### fun getDescription

```kotlin
public fun getDescription() : String
```

Returns the owner's description of the campsite.

### fun getImageUrl

```kotlin
public fun getImageUrl() : String
```

Returns the link to the campsite's picture, or an empty string if there is none yet.

### fun getLatitude

```kotlin
public fun getLatitude() : Double
```

Returns the latitude of the campsite's map pin. It is 0.0 until the owner sets the pin.

### fun getLongitude

```kotlin
public fun getLongitude() : Double
```

Returns the longitude of the campsite's map pin. It is 0.0 until the owner sets the pin.

### fun getId

```kotlin
public fun getId() : String
```

Returns the campsite's Firestore document id, or "" if it hasn't been saved yet.

### fun getOwnerId

```kotlin
public fun getOwnerId() : String
```

Returns the user id of the owner who listed the campsite.

### fun getType

```kotlin
public fun getType() : String
```

Returns the kind of site, for example "Tent site".

### fun getServices

```kotlin
public fun getServices() : List<String>
```

Returns the services the site offers, for example "Power" or "Non-potable water".

### fun getPricePerNight

```kotlin
public fun getPricePerNight() : Double
```

Returns the price per night in dollars. It is 0.0 if the owner didn't set one.

### fun getTags

```kotlin
public fun getTags() : List<String>
```

Returns the owner's tags for this campsite, e.g. "Lakeside". Empty if none.
