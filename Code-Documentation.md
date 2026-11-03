# Code Documentation

Documentation for all 35 Kotlin source files in the app (111 documented classes, functions and properties), taken from the KDoc comments in the code. This page is rebuilt automatically on every push to `main` by `.github/workflows/wiki-code-docs.yml`, so it always matches the current code. To change it, edit the comments in the code, not this page.

The same documentation as a full Dokka website: **https://cmput301f26vector.github.io/vector-grid/**

## Contents

- [Models and logic](#models-and-logic)
  - [Admin.kt](#adminkt): An administrator account, who can look after every entrant, owner and campsite in the app (planned from the CRC cards).
  - [AllCampsites.kt](#allcampsiteskt): A list of every campsite in the app, used by `Admin`.
  - [AllEntrants.kt](#allentrantskt): A list of every entrant profile in the app, used by `Admin`.
  - [AllOwners.kt](#allownerskt): A list of every campsite owner in the app, used by `Admin`.
  - [CampSearch.kt](#campsearchkt): Provides search and filtering functionality for campsite listings.
  - [CampsiteForm.kt](#campsiteformkt): Everything the owner has typed on the Register Campsite screen (US 02.01.01, US 02.01.02).
  - [CampsiteModel.kt](#campsitemodelkt): Model for one campsite listing.
  - [EntrantProfile.kt](#entrantprofilekt): An entrant's profile, saved in the Firestore "Users" collection under their user id (see EntrantAuthManager).
  - [Lottery.kt](#lotterykt): Model for a campsite lottery.
  - [Owner.kt](#ownerkt): A campsite owner's account details, saved in the Firestore "Users" collection when they sign up (see SignUpScreen).
- [Firebase and data access](#firebase-and-data-access)
  - [CampsiteRepository.kt](#campsiterepositorykt): Saves and loads campsites in the Firestore "campsites" collection.
  - [EntrantAuthManager.kt](#entrantauthmanagerkt): Signs entrants in with their device, with no username or password (Firebase anonymous sign-in), and makes sure each entrant has a profile in the Firestore "Users" collection with role "entrant".
  - [FirebaseConnectionTesting.kt](#firebaseconnectiontestingkt): Checks that the app can reach Firestore by writing a small test document to "connectionTest/testDocument", then prints whether it worked.
  - [FirebaseSecurity.kt](#firebasesecuritykt): The app's Firebase connections, shared by every screen.
  - [LotteryRepository.kt](#lotteryrepositorykt): Saves and loads lotteries in the Firestore "lotteries" collection.
- [Screens and UI](#screens-and-ui)
  - [AuthGate.kt](#authgatekt): Decides which screen to show, starting with WelcomeScreen
  - [BrowseCampsitesScreenUI.kt](#browsecampsitesscreenuikt): Displays campsite listings with search and filtering.
  - [CampsiteDetailedView.kt](#campsitedetailedviewkt): The full campsite details screen, styled like the mockup: a green "Details" header with a back arrow, then a card with the campsite's rating, name, location, description, services, price per night, a calendar and a Join lottery / Join waitlist button.
  - [CampsiteDetailsActivity.kt](#campsitedetailsactivitykt): Opens the campsite details screen for one campsite.
  - [CampsiteSummaryView.kt](#campsitesummaryviewkt): The small campsite summary card: rating, name, location, available dates and a "days left in lottery" badge.
  - [CampsiteView.kt](#campsiteviewkt): Shows a campsite's user rating as stars, on both the summary and detailed cards.
  - [EntrantHomeScreenClass.kt](#entranthomescreenclasskt): Screen opened by "Create Account" on the owner login screen.
  - [EntrantHomeScreenUI.kt](#entranthomescreenuikt): Displays the entrant home screen.
  - [LoginScreenUI.kt](#loginscreenuikt): The campsite owner login screen: email and password, SIGN IN and Create Account.
  - [LotteryEntrantsScreen.kt](#lotteryentrantsscreenkt): Loads the newest lottery for a campsite, draws its winners if registration has closed, looks up the entrants' names and shows them.
  - [LotteryUI.kt](#lotteryuikt): Loads the active lottery for a campsite and lets the signed in entrant join or leave its waiting list.
  - [MainActivity.kt](#mainactivitykt): The screen the app opens on.
  - [OwnerHomeScreenUI.kt](#ownerhomescreenuikt): _No KDoc yet._
  - [RegisterCampsiteScreen.kt](#registercampsitescreenkt): Register Campsite screen for the campsite owner (US 02.01.01, US 02.01.02).
  - [RegisteredCampsitesScreen.kt](#registeredcampsitesscreenkt): Registered Campsites screen for the campsite owner (US 02.03.01).
  - [SignUpScreenUI.kt](#signupscreenuikt): The campsite owner sign-up screen: first name, last name, email and password.
  - [Welcome Screen.kt](#welcome-screenkt): The first screen of the app: choose to continue as an Entrant or as a Campsite Owner.
- [Theme](#theme)
  - [Color.kt](#colorkt): Main colour for dark mode (Android Studio default).
  - [Theme.kt](#themekt): The app's Material 3 theme, wrapped around every screen in MainActivity.
  - [Type.kt](#typekt): The app's text styles, used by Project_halfwayTheme.

---

## Models and logic

_Classes that hold the app's data and rules. They have no screens._

### Admin.kt

An administrator account, who can look after every entrant, owner and campsite in the app (planned from the CRC cards). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Admin.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### class Admin

```kotlin
class Admin (
    private val Name:String,
    private val Password:String,
    private val EmailAddress:String,
    private val profilePicURL: String,
    private val allEntrants: AllEntrants,
    private val allOwnersClass: AllOwners,
    private val allCampsitesClass: AllCampsites
)
```

An administrator account, who can look after every entrant, owner and
campsite in the app (planned from the CRC cards).

Outstanding issues: not used by any screen yet and not saved to Firestore.
The password is stored as plain text; real sign-in should go through
Firebase Authentication instead of keeping a password here.


**Properties**

- `Name`: the admin's name
- `Password`: the admin's password (see outstanding issues)
- `EmailAddress`: the admin's email address
- `profilePicURL`: link to the admin's profile picture
- `allEntrants`: every entrant profile the admin can manage
- `allOwnersClass`: every campsite owner the admin can manage
- `allCampsitesClass`: every campsite the admin can manage

</details>

### AllCampsites.kt

A list of every campsite in the app, used by `Admin`. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AllCampsites.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### class AllCampsites

```kotlin
class AllCampsites
```

A list of every campsite in the app, used by `Admin`.

Outstanding issues: only kept in memory and not used by any screen yet;
campsites are actually stored in Firestore through CampsiteRepository.
allCampsites returns the list itself, so callers can change it directly.

##### val allCampsites

```kotlin
val allCampsites: MutableList<CampsiteModel>
```

Every campsite added so far.

##### fun addCampsite

```kotlin
fun addCampsite(newCampsite:CampsiteModel)
```

Adds a campsite to the list.


**Parameters**

- `newCampsite`: the campsite to add

</details>

### AllEntrants.kt

A list of every entrant profile in the app, used by `Admin`. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AllEntrants.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### class AllEntrants

```kotlin
class AllEntrants
```

A list of every entrant profile in the app, used by `Admin`.

Outstanding issues: only kept in memory and not used by any screen yet;
entrant profiles are actually stored in the Firestore "Users" collection.

##### val profiles

```kotlin
val profiles: List<EntrantProfile>
```

Every entrant profile added so far. Read only.

##### fun addProfile

```kotlin
fun addProfile(newProfile:EntrantProfile)
```

Adds an entrant profile to the list.


**Parameters**

- `newProfile`: the profile to add

</details>

### AllOwners.kt

A list of every campsite owner in the app, used by `Admin`. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AllOwners.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### class AllOwners

```kotlin
class AllOwners
```

A list of every campsite owner in the app, used by `Admin`.

Outstanding issues: only kept in memory and not used by any screen yet;
owners are actually stored in the Firestore "Users" collection.
allOwners returns the list itself, so callers can change it directly.

##### val allOwners

```kotlin
val allOwners: MutableList<Owner>
```

Every owner added so far.

##### fun addOwner

```kotlin
fun addOwner(campsiteOwner: Owner)
```

Adds a campsite owner to the list.


**Parameters**

- `campsiteOwner`: the owner to add

</details>

### CampSearch.kt

Provides search and filtering functionality for campsite listings. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampSearch.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### class CampSearch

```kotlin
class CampSearch
```

Provides search and filtering functionality for campsite listings.
Works on a list already loaded from Firestore, so it has no Firebase code
and can be unit tested (see CampSearchTest).

Used for US 01.01.01 and US 01.01.02.

Outstanding issues: filterByDates expects dates in YYYY-MM-DD form; a
badly formatted date saved in Firestore would make it crash.

##### fun searchCampsites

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

##### fun filterCampsites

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

##### fun filterByDates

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

</details>

### CampsiteForm.kt

Everything the owner has typed on the Register Campsite screen (US 02.01.01, US 02.01.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteForm.kt))

<details>
<summary>Show details (7 documented declarations)</summary>

#### data class CampsiteForm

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

##### fun firstError

```kotlin
fun firstError(): String?
```

Checks the form, top to bottom.


**Returns**

- the message to show for the first problem found, or null if the form is good to save

##### fun toCampsite

```kotlin
fun toCampsite(ownerId: String): CampsiteModel
```

Builds the campsite to save. Only call this when firstError() is null.


**Parameters**

- `ownerId`: uid of the signed in campsite owner

**Returns**

- a new CampsiteModel with no id yet (Firestore gives it one when saved)

##### companion object Companion

```kotlin
companion object
```

Helpers for turning the screen's input (comma separated text, calendar
dates) into the values a CampsiteModel stores.

##### fun splitList

```kotlin
fun splitList(text: String): List<String>
```

Splits comma separated text into a clean list.
"Power, ,Water " becomes ["Power", "Water"].

##### fun millisToDate

```kotlin
fun millisToDate(millis: Long): String
```

Turns a date picked on the Material 3 calendar into YYYY-MM-DD.
The calendar gives midnight UTC in milliseconds, so we read it in UTC
(the same way BrowseCampsitesScreenUI does for the entrant filter).

##### fun dateRange

```kotlin
fun dateRange(startMillis: Long, endMillis: Long): Map<String, String>
```

Builds one available date range in the shape Firestore and CampSearch use.

</details>

### CampsiteModel.kt

Model for one campsite listing. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteModel.kt))

<details>
<summary>Show details (16 documented declarations)</summary>

#### class CampsiteModel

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

##### fun getUserRating

```kotlin
public fun getUserRating() : Double
```

Returns the average rating given by users.

##### fun getCampsiteName

```kotlin
public fun getCampsiteName() : String
```

Returns the campsite's name, for example "Site 56A".

##### fun getCampsiteLocation

```kotlin
public fun getCampsiteLocation() : String
```

Returns the town or area where the campsite is, for example "Edmonton, AB".

##### fun getCampgroundName

```kotlin
public fun getCampgroundName() : String
```

Returns the name of the campground this campsite belongs to.

##### fun getOccupancy

```kotlin
public fun getOccupancy() : Int
```

Returns the maximum number of people the campsite holds.

##### fun getDescription

```kotlin
public fun getDescription() : String
```

Returns the owner's description of the campsite.

##### fun getImageUrl

```kotlin
public fun getImageUrl() : String
```

Returns the link to the campsite's picture, or an empty string if there is none yet.

##### fun getLatitude

```kotlin
public fun getLatitude() : Double
```

Returns the latitude of the campsite's map pin. It is 0.0 until the owner sets the pin.

##### fun getLongitude

```kotlin
public fun getLongitude() : Double
```

Returns the longitude of the campsite's map pin. It is 0.0 until the owner sets the pin.

##### fun getId

```kotlin
public fun getId() : String
```

Returns the campsite's Firestore document id, or "" if it hasn't been saved yet.

##### fun getOwnerId

```kotlin
public fun getOwnerId() : String
```

Returns the user id of the owner who listed the campsite.

##### fun getType

```kotlin
public fun getType() : String
```

Returns the kind of site, for example "Tent site".

##### fun getServices

```kotlin
public fun getServices() : List<String>
```

Returns the services the site offers, for example "Power" or "Non-potable water".

##### fun getPricePerNight

```kotlin
public fun getPricePerNight() : Double
```

Returns the price per night in dollars. It is 0.0 if the owner didn't set one.

##### fun getTags

```kotlin
public fun getTags() : List<String>
```

Returns the owner's tags for this campsite, e.g. "Lakeside". Empty if none.

</details>

### EntrantProfile.kt

An entrant's profile, saved in the Firestore "Users" collection under their user id (see EntrantAuthManager). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantProfile.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### data class EntrantProfile

```kotlin
data class EntrantProfile (
    val Name: String,
    val EmailAddress:String,
    val PhoneNumber: String,
    val ProfilePicture:String,
    val uid:String
)
```

An entrant's profile, saved in the Firestore "Users" collection under
their user id (see EntrantAuthManager).

Used for US 01.09.01 (device sign-in) and the entrant profile stories.

Outstanding issues: a new device sign-in starts with every field blank
until the entrant fills in their profile.


**Properties**

- `Name`: the entrant's name ("" until they add it)
- `EmailAddress`: the entrant's email address (optional)
- `PhoneNumber`: the entrant's phone number (optional)
- `ProfilePicture`: link to their profile picture, or "" if none
- `uid`: their Firebase Authentication user id

</details>

### Lottery.kt

Model for a campsite lottery. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Lottery.kt))

<details>
<summary>Show details (15 documented declarations)</summary>

#### class Lottery

```kotlin
class Lottery(
    val id: String,
    val campsiteId: String,
    val startDate: Long,
    val endDate: Long,
    waitingList: List<String> = emptyList(),
    val numberOfWinners: Int = 1,
    winners: List<String> = emptyList(),
    notSelected: List<String> = emptyList(),
    isDrawn: Boolean = false,
    val bookingStartDate: Long = 0L,
    val bookingEndDate: Long = 0L,
    val waitlistCapacity: Int? = null
)
```

Model for a campsite lottery.

An owner opens a lottery for one campsite for a period of time (startDate to endDate).
While it is open, entrants can join or leave its waiting list.
After it ends, winners are drawn at random from the waiting list.

Used for US 01.01.06, US 01.02.01, US 01.02.02, US 02.04.03, US 02.04.04,
US 02.04.05, US 02.04.07 and US 02.05.01.

Outstanding issues: the owner screen for creating a lottery is not done yet
(US 02.04.01, 02.04.02), so for now test lotteries are added by hand in the
Firestore console. That screen can check the owner's choices with
firstSettingsError(). Winners and non-winners are recorded but not notified
yet (US 01.03.01, 01.03.02).


**Properties**

- `id`: the Firestore document id of this lottery
- `campsiteId`: id of the campsite this lottery is for
- `startDate`: when registration opens, in milliseconds (US 02.04.03)
- `endDate`: when registration closes, in milliseconds (US 02.04.03)
- `numberOfWinners`: how many entrants the draw picks (US 02.04.05)
- `bookingStartDate`: first day the winners can stay, in milliseconds, or 0 if the owner has not set a booking period (US 02.04.04)
- `bookingEndDate`: last day the winners can stay, in milliseconds, or 0 if not set (US 02.04.04)
- `waitlistCapacity`: most entrants allowed on the waiting list, or null for no limit (US 02.04.07)

##### var isDrawn

```kotlin
var isDrawn: Boolean
```

True once the winners have been drawn. Only drawWinners can change it.

##### val winners

```kotlin
val winners: List<String>
```

Entrant ids picked by the draw. Read only.

##### val notSelected

```kotlin
val notSelected: List<String>
```

Entrant ids that joined but were not picked. Read only.

##### val waitingList

```kotlin
val waitingList: List<String>
```

The entrant ids on the waiting list. Read only, use join/leave to change it.

##### fun isActive

```kotlin
fun isActive(now: Long): Boolean
```

Checks if the lottery is open right now.


**Parameters**

- `now`: the current time in milliseconds

**Returns**

- true if now is between the start and end date

##### fun isOnWaitingList

```kotlin
fun isOnWaitingList(entrantId: String): Boolean
```

Checks if an entrant is already on the waiting list.


**Parameters**

- `entrantId`: the entrant's id

**Returns**

- true if they are on the list

##### fun joinWaitingList

```kotlin
fun joinWaitingList(entrantId: String, now: Long): Boolean
```

Adds an entrant to the waiting list.
You can't join if the lottery is not active, if you already joined,
or if the waiting list is full (US 02.04.07).


**Parameters**

- `entrantId`: the entrant's id
- `now`: the current time in milliseconds

**Returns**

- true if they got added, false if not

##### fun isWaitlistFull

```kotlin
fun isWaitlistFull(): Boolean
```

Checks if the waiting list has reached the owner's limit (US 02.04.07).


**Returns**

- true if there is a limit and the list is at it; always false with no limit

##### fun firstSettingsError

```kotlin
fun firstSettingsError(
    now: Long = System.currentTimeMillis(),
    zone: ZoneId = ZoneId.systemDefault()
): String?
```

Checks the owner's lottery settings, so the create-lottery screen can show
what is wrong before saving (US 02.04.03, 02.04.04, 02.04.05, 02.04.07).

Booking dates come from the calendar as midnight UTC, while registration
closes at an exact time, so the booking check compares calendar days
(registration's closing day in the owner's time zone) instead of
milliseconds. Booking may start on the day registration closes.

If the waiting list limit is smaller than the number of winners, that is
allowed: everyone on the list simply wins.


**Parameters**

- `now`: the current time in milliseconds; registration must close after it
- `zone`: the owner's time zone, used to find the day registration closes

**Returns**

- the message for the first problem found, or null if the settings are good

##### fun leaveWaitingList

```kotlin
fun leaveWaitingList(entrantId: String): Boolean
```

Removes an entrant from the waiting list.


**Parameters**

- `entrantId`: the entrant's id

**Returns**

- true if they got removed, false if they weren't on the list

##### fun getWaitingListSize

```kotlin
fun getWaitingListSize(): Int
```

**Returns**

- how many entrants are on the waiting list

##### fun getDaysLeft

```kotlin
fun getDaysLeft(now: Long): Int
```

Works out how many full days are left before the lottery closes.
Could be used for the "Days left in lottery" label on the summary card.


**Parameters**

- `now`: the current time in milliseconds

**Returns**

- days left, or 0 if it's already closed

##### fun isDrawDue

```kotlin
fun isDrawDue(now: Long): Boolean
```

Checks if it is time to draw: registration has closed and nobody
has drawn this lottery yet.


**Parameters**

- `now`: the current time in milliseconds

**Returns**

- true if drawWinners would do a draw right now

##### fun drawWinners

```kotlin
fun drawWinners(now: Long, random: Random = Random.Default): Boolean
```

Randomly picks numberOfWinners entrants from the waiting list (US 02.05.01).
If fewer people joined than there are winner spots, everyone wins.
Does nothing if the draw is not due yet, so it can never run twice.


**Parameters**

- `now`: the current time in milliseconds
- `random`: where the randomness comes from; tests pass Random(seed) so they always get the same winners

**Returns**

- true if a draw happened, false if it was not due

</details>

### Owner.kt

A campsite owner's account details, saved in the Firestore "Users" collection when they sign up (see SignUpScreen). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Owner.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### data class Owner

```kotlin
data class Owner (
    val Name:String,
    val EmailAddress:String,
    val ProfilePictureURL: String,
    val uid:String
)
```

A campsite owner's account details, saved in the Firestore "Users"
collection when they sign up (see SignUpScreen).

Outstanding issues: the campsites list is only kept in memory; the owner's
campsites are loaded from Firestore with CampsiteRepository.getByOwner.


**Properties**

- `Name`: the owner's name
- `EmailAddress`: the email address they sign in with
- `ProfilePictureURL`: link to their profile picture, or "" if none
- `uid`: their Firebase Authentication user id

##### val campsites

```kotlin
val campsites: List<CampsiteModel>
```

The campsites this owner has added. Read only; use addCampsite to add one.

##### fun addCampsite

```kotlin
fun addCampsite(newCampsite: CampsiteModel)
```

Adds a campsite to this owner's list.


**Parameters**

- `newCampsite`: the campsite to add

</details>

[Back to contents](#contents)

---

## Firebase and data access

_Code that signs users in and reads or writes Firestore._

### CampsiteRepository.kt

Saves and loads campsites in the Firestore "campsites" collection. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteRepository.kt))

<details>
<summary>Show details (7 documented declarations)</summary>

#### object CampsiteRepository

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

##### fun save

```kotlin
fun save(campsite: CampsiteModel, onDone: (Boolean) -> Unit = {})
```

Saves one campsite. A campsite with no id gets a new one from Firestore.


**Parameters**

- `campsite`: the campsite to save
- `onDone`: gets true once Firestore has saved it, or false if it failed. It is optional, so older calls like save(campsite) still work.

##### fun getAll

```kotlin
fun getAll(onResult: (List<CampsiteModel>) -> Unit)
```

Loads every campsite. Firestore answers later, so we pass in what to do with the list.


**Parameters**

- `onResult`: gets every campsite; not called if loading fails

##### fun getByOwner

```kotlin
fun getByOwner(ownerId: String, onResult: (List<CampsiteModel>) -> Unit)
```

Loads only the campsites that belong to one owner (for "my campsites").


**Parameters**

- `ownerId`: the owner's user id
- `onResult`: gets that owner's campsites; not called if loading fails

##### fun getById

```kotlin
fun getById(id: String, onResult: (CampsiteModel) -> Unit)
```

Loads one campsite by its id.


**Parameters**

- `id`: the campsite's Firestore document id
- `onResult`: gets the campsite; not called if it doesn't exist or loading fails

##### fun toMap

```kotlin
fun toMap(c: CampsiteModel): Map<String, Any>
```

Turns a campsite into name -> value pairs, which is how Firestore stores it.
The id is not included; it is the document's name.


**Parameters**

- `c`: the campsite

**Returns**

- the campsite's fields as a map

##### fun fromMap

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

</details>

### EntrantAuthManager.kt

Signs entrants in with their device, with no username or password (Firebase anonymous sign-in), and makes sure each entrant has a profile in the Firestore "Users" collection with role "entrant". ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantAuthManager.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### object EntrantAuthManager

```kotlin
object EntrantAuthManager
```

Signs entrants in with their device, with no username or password
(Firebase anonymous sign-in), and makes sure each entrant has a profile
in the Firestore "Users" collection with role "entrant".

Used for US 01.09.01 (entrants are identified by their device).

Outstanding issues: if the signed-in account's profile exists but its role
is not "entrant", neither onSuccess nor onFailure is called, so the screen
keeps showing "Loading...".

##### fun signIn

```kotlin
fun signIn(onSuccess: (FirebaseUser) -> Unit, onFailure: (String) -> Unit)
```

Signs the entrant in with this device. Reuses the device's existing
anonymous account if there is one, otherwise creates a new one, then
checks or creates the entrant's profile.


**Parameters**

- `onSuccess`: called with the signed-in user once their profile is ready
- `onFailure`: called with an error message if sign-in fails, or if a different (non-anonymous) account is already signed in

</details>

### FirebaseConnectionTesting.kt

Checks that the app can reach Firestore by writing a small test document to "connectionTest/testDocument", then prints whether it worked. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/FirebaseConnectionTesting.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

##### fun testFirebaseConnection

```kotlin
fun testFirebaseConnection()
```

Checks that the app can reach Firestore by writing a small test document
to "connectionTest/testDocument", then prints whether it worked.
For development only.

Outstanding issues: should be removed (or kept out of release builds)
once the team no longer needs it.

</details>

### FirebaseSecurity.kt

The app's Firebase connections, shared by every screen. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/FirebaseSecurity.kt))

<details>
<summary>Show details (5 documented declarations)</summary>

#### object FirebaseSecurity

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

##### val auth

```kotlin
val auth: FirebaseAuth by lazy
```

The entrant's Firebase login.

##### val db

```kotlin
val db: FirebaseFirestore by lazy
```

Firestore, signed in as the entrant.

##### val ownerAuth

```kotlin
val ownerAuth: FirebaseAuth by lazy
```

The campsite owner's Firebase login (email and password).

##### val ownerDb

```kotlin
val ownerDb: FirebaseFirestore by lazy
```

Firestore, signed in as the campsite owner.

</details>

### LotteryRepository.kt

Saves and loads lotteries in the Firestore "lotteries" collection. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryRepository.kt))

<details>
<summary>Show details (11 documented declarations)</summary>

#### object LotteryRepository

```kotlin
object LotteryRepository
```

Saves and loads lotteries in the Firestore "lotteries" collection.
Each lottery document looks like this:
```
  campsiteId : "abc123"
  startDate  : timestamp (or a number in milliseconds)
  endDate    : timestamp (or a number in milliseconds)
  waitingList: ["entrantUid1", "entrantUid2", ...]
  numberOfWinners: 2               (missing means 1)
  winners    : ["entrantUid2"]     (filled in by the draw)
  notSelected: ["entrantUid1"]     (filled in by the draw)
  drawn      : true                (missing means false)
  bookingStartDate: timestamp or ms (missing means not set, US 02.04.04)
  bookingEndDate  : timestamp or ms (missing means not set, US 02.04.04)
  waitlistCapacity: 50              (missing means no limit, US 02.04.07)
```

For joining and leaving we use arrayUnion / arrayRemove so two people at the
same time don't overwrite each other. Joining a lottery with a waiting list
limit uses a transaction instead, so the limit holds. The draw also uses a
transaction so two phones can't both draw the same lottery.

Entrant-side functions use FirebaseSecurity.db (the entrant's login).
The owner-side functions added for US 02.05.01 and 02.09.01
(getLotteriesForCampsite, drawIfDue, getEntrantNames) use ownerDb.

Outstanding issues: no delete yet, and creating a lottery is only here so the
owner side can use it later. The draw runs when the owner opens the lottery's
waitlist screen after registration closes, not on a server timer (see drawIfDue).

##### fun save

```kotlin
fun save(lottery: Lottery, onDone: (Boolean) -> Unit = {})
```

Saves a lottery. If it has no id, Firestore makes a new one.


**Parameters**

- `lottery`: the lottery to save
- `onDone`: gets true once Firestore has saved it, or false if it failed. It is optional, so older calls like save(lottery) still work.

##### fun getActiveLottery

```kotlin
fun getActiveLottery(campsiteId: String, onResult: (Lottery?) -> Unit)
```

Finds the lottery that is open right now for a campsite.
Gives back null if there is none (or if loading failed).

##### fun joinWaitingList

```kotlin
fun joinWaitingList(lotteryId: String, entrantId: String, onDone: (Boolean) -> Unit)
```

Adds the entrant to the waiting list in Firestore.
onDone gets true if it worked, or false if it failed or the entrant
can't join (closed, already joined, or the waiting list is full).

Lotteries with no waiting list limit use a plain arrayUnion, which also
works offline (Firestore sends it when the phone reconnects).

Lotteries with a limit (US 02.04.07) use a transaction instead, so the
limit holds even if two people press Join at the same moment: Firestore
re-reads the list and starts over if someone else changed it first.
Transactions need a connection, so joining a limited lottery offline fails.

The phone's saved copy of the lottery (loaded when the screen opened) is
used to tell which kind it is. If there is no saved copy, the transaction
is used to be safe.

##### fun leaveWaitingList

```kotlin
fun leaveWaitingList(lotteryId: String, entrantId: String, onDone: (Boolean) -> Unit)
```

Removes the entrant from the waiting list in Firestore.
onDone gets true if it worked.

##### fun getLotteriesForCampsite

```kotlin
fun getLotteriesForCampsite(campsiteId: String, onResult: (List<Lottery>) -> Unit)
```

Loads every lottery for a campsite, open or closed (for the owner's screens).
Gives back an empty list if there are none (or if loading failed).

##### fun drawIfDue

```kotlin
fun drawIfDue(lotteryId: String, onDone: (Lottery?) -> Unit)
```

Draws the winners if registration has closed and nobody has drawn yet
(US 02.05.01). Safe to call every time a lottery screen opens.

Runs inside a Firestore transaction: Firestore re-reads the lottery,
and if another phone changed it at the same moment, it starts over.
So the second phone sees drawn = true and does nothing.

onDone gets the lottery as it is after this (drawn or not),
or null if it could not be loaded.

##### fun getEntrantNames

```kotlin
fun getEntrantNames(entrantIds: List<String>, onResult: (Map<String, String>) -> Unit)
```

Looks up the names of entrants from the "Users" collection (US 02.09.01).
Anyone without a name yet (device sign-in starts with a blank name)
is shown as "Entrant" plus the start of their id.

onResult gets a map of entrant id -> name to show, once every lookup is back.

##### fun nameToShow

```kotlin
fun nameToShow(entrantId: String, name: String?): String
```

The name to show for an entrant on the owner's lists.


**Parameters**

- `entrantId`: the entrant's uid
- `name`: the name saved in their profile, or null if there was none

**Returns**

- the name, or "Entrant" plus the first 6 letters of their id if it is blank

##### fun toMap

```kotlin
fun toMap(lottery: Lottery): Map<String, Any>
```

Lottery -> map so Firestore can store it. Dates are saved as milliseconds.
A booking date of 0 and a capacity of null mean "not set", so they are left out.


**Parameters**

- `lottery`: the lottery to store

**Returns**

- the lottery's fields as a map (the id is the document's name, not a field)

##### fun fromMap

```kotlin
fun fromMap(id: String, m: Map<String, Any>): Lottery
```

map -> Lottery. The id is the document name. Fields that older lotteries
don't have get safe defaults.


**Parameters**

- `id`: the Firestore document's name, used as the lottery id
- `m`: the document's data

**Returns**

- the lottery

</details>

[Back to contents](#contents)

---

## Screens and UI

_Jetpack Compose screens, cards and the activities that show them._

### AuthGate.kt

Decides which screen to show, starting with WelcomeScreen ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AuthGate.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun AuthGate

```kotlin
fun AuthGate()
```

Decides which screen to show, starting with WelcomeScreen:
- Entrant: signs in with the device (EntrantAuthManager), then shows the
```
  entrant home screen, which can open Browse Campsites
```
- Campsite Owner: shows LoginScreenUI, then OwnerHomeScreenUI after login

Used for US 01.09.01 and the owner login.

Outstanding issues: which screen is open is kept in memory only, so the app
goes back to the welcome screen when it is restarted. currentUser is tracked
but not used to skip the welcome screen yet.

</details>

### BrowseCampsitesScreenUI.kt

Displays campsite listings with search and filtering. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/BrowseCampsitesScreenUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun BrowseCampsitesScreenUI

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

</details>

### CampsiteDetailedView.kt

The full campsite details screen, styled like the mockup: a green "Details" header with a back arrow, then a card with the campsite's rating, name, location, description, services, price per night, a calendar and a Join lottery / Join waitlist button. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteDetailedView.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun CampsiteDetailedCard

```kotlin
fun CampsiteDetailedCard(
    campsite: CampsiteModel,
    isLotteryActive: Boolean,
    onBackClick: () -> Unit,
    onJoinClick: () -> Unit
)
```

The full campsite details screen, styled like the mockup: a green "Details"
header with a back arrow, then a card with the campsite's rating, name,
location, description, services, price per night, a calendar and a
Join lottery / Join waitlist button.

Used for US 01.01.05 (view campsite details) and US 02.01.04 (owner views
their campsite's details).

Outstanding issues: the calendar is not built yet, and the Join button only
calls onJoinClick; it is not connected to LotterySection (US 01.01.06), so
entrants can't join a lottery from this screen yet.


**Parameters**

- `campsite`: the campsite to show
- `isLotteryActive`: true to show "Join lottery", false to show "Join waitlist"
- `onBackClick`: called when the back arrow is pressed
- `onJoinClick`: called when the Join button is pressed

#### fun CampsiteCalendar

```kotlin
fun CampsiteCalendar(modifier: Modifier = Modifier)
```

Calendar on the campsite details screen showing the campsite's available dates.

Outstanding issues: not built yet; it only prints a message for now.


**Parameters**

- `modifier`: layout options from the screen that shows it

</details>

### CampsiteDetailsActivity.kt

Opens the campsite details screen for one campsite. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteDetailsActivity.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### class CampsiteDetailsActivity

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

</details>

### CampsiteSummaryView.kt

The small campsite summary card: rating, name, location, available dates and a "days left in lottery" badge. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteSummaryView.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun CampsiteDescriptionCard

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

</details>

### CampsiteView.kt

Shows a campsite's user rating as stars, on both the summary and detailed cards. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteView.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun RatingStars

```kotlin
fun RatingStars(campsite : CampsiteModel)
```

Shows a campsite's user rating as stars, on both the summary and detailed cards.

Outstanding issues: not built yet, so it shows nothing for now.


**Parameters**

- `campsite`: the campsite whose rating to show

</details>

### EntrantHomeScreenClass.kt

Screen opened by "Create Account" on the owner login screen. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantHomeScreenClass.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### class EntrantHomeScreenClass

```kotlin
class EntrantHomeScreenClass : ComponentActivity()
```

Screen opened by "Create Account" on the owner login screen. It shows
SignUpScreen, and once the owner's account is created it shows
OwnerHomeScreenUI. Signing out goes back to MainActivity.

Outstanding issues: despite its name, this is the campsite owner sign-up
flow, not the entrant home screen (the entrant home screen is shown by
AuthGate). The old commented-out versions above could be removed.

</details>

### EntrantHomeScreenUI.kt

Displays the entrant home screen. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantHomeScreenUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun EntrantHomeScreenUI

```kotlin
fun EntrantHomeScreenUI(onExit: () -> Unit, onBrowseClick: () -> Unit = {})
```

Displays the entrant home screen.

Shows a welcome message, profile icon and Browse Campsites card.
Calls onBrowseClick when the user selects the card.
The entrant can also edit their name, email and phone number, or delete
their profile (US 01.07.03).

Outstanding issues: the profile icon does not open the profile screen yet.


**Parameters**

- `onExit`: called when SIGNOUT is pressed
- `onBrowseClick`: called when the Browse Campsites card is pressed

</details>

### LoginScreenUI.kt

The campsite owner login screen: email and password, SIGN IN and Create Account. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LoginScreenUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun LoginScreenUI

```kotlin
fun LoginScreenUI (onLoginSuccess: () -> Unit = {}, onBackClick: () -> Unit = {})
```

The campsite owner login screen: email and password, SIGN IN and
Create Account. Signs in through FirebaseSecurity.ownerAuth.

Outstanding issues: Create Account opens EntrantHomeScreenClass (the owner
sign-up screen) as a separate activity instead of going through AuthGate.
The old commented-out version at the top of the file could be removed.


**Parameters**

- `onLoginSuccess`: called after the owner signs in successfully
- `onBackClick`: called when the back arrow (or the phone's back button) is pressed, to return to the welcome screen

</details>

### LotteryEntrantsScreen.kt

Loads the newest lottery for a campsite, draws its winners if registration has closed, looks up the entrants' names and shows them. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryEntrantsScreen.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun LotteryEntrantsScreen

```kotlin
fun LotteryEntrantsScreen(campsiteId: String)
```

Loads the newest lottery for a campsite, draws its winners if registration
has closed, looks up the entrants' names and shows them.

Used for US 02.05.01 and US 02.09.01.

Outstanding issues: shows the campsite's newest lottery only, and nothing in
the app opens this screen yet (the owner home screen needs a button for it).


**Parameters**

- `campsiteId`: id of the owner's campsite

#### fun LotteryEntrantsList

```kotlin
fun LotteryEntrantsList(waitlistNames: List<String>, winnerNames: List<String>, isDrawn: Boolean)
```

Shows the WAITLIST and WINNERS tabs from the mockup.
Does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `waitlistNames`: names of everyone who joined the waitlist
- `winnerNames`: names of the entrants the draw picked
- `isDrawn`: true once the draw has happened

</details>

### LotteryUI.kt

Loads the active lottery for a campsite and lets the signed in entrant join or leave its waiting list. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryUI.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### fun LotterySection

```kotlin
fun LotterySection(campsiteId: String)
```

Loads the active lottery for a campsite and lets the signed in entrant
join or leave its waiting list.

Used for US 01.01.06, US 01.02.01 and US 01.02.02.

Outstanding issues: the campsite details screen (CampsiteDetailedCard) does
not show this section right now, so entrants can't reach it.


**Parameters**

- `campsiteId`: id of the campsite being looked at

#### fun LotteryButton

```kotlin
fun LotteryButton(
    isOnWaitingList: Boolean,
    waitingListSize: Int,
    daysLeft: Int,
    message: String,
    onJoin: () -> Unit,
    onLeave: () -> Unit
)
```

Shows the lottery info and the join / leave button.
Does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `isOnWaitingList`: true if the entrant already joined
- `waitingListSize`: how many people joined
- `daysLeft`: days until the lottery closes
- `message`: feedback text shown under the button
- `onJoin`: called when Join is pressed
- `onLeave`: called when Leave is pressed

#### fun LotteryButtonPreview

```kotlin
fun LotteryButtonPreview()
```

Android Studio preview of LotteryButton for an entrant who hasn't joined yet.

</details>

### MainActivity.kt

The screen the app opens on. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/MainActivity.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### class MainActivity

```kotlin
class MainActivity : ComponentActivity()
```

The screen the app opens on. It applies the app theme and shows AuthGate,
which picks the welcome, entrant or owner screens.

Outstanding issues: none known.

Android Studio preview of CampsiteDescriptionCard with a sample campsite.

Android Studio preview of CampsiteDetailedCard with a sample campsite.

</details>

### OwnerHomeScreenUI.kt

_No KDoc yet._ ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/OwnerHomeScreenUI.kt))

### RegisterCampsiteScreen.kt

Register Campsite screen for the campsite owner (US 02.01.01, US 02.01.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/RegisterCampsiteScreen.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun RegisterCampsiteScreen

```kotlin
fun RegisterCampsiteScreen(ownerId: String = "")
```

Register Campsite screen for the campsite owner (US 02.01.01, US 02.01.02).
The owner fills in the campsite's details and presses Save. CampsiteForm
checks what was typed and builds a CampsiteModel, then CampsiteRepository
stores it in Firestore so entrants can find it.

Outstanding issues: the Upload button from the mockup is not built yet, so
no image is saved. The map pin is typed in as latitude and longitude until
a map picker is built. The ownerId has to be passed in by the screen that
opens this one (the owner home screen).


**Parameters**

- `ownerId`: user id of the signed in campsite owner; saving is refused if blank

</details>

### RegisteredCampsitesScreen.kt

Registered Campsites screen for the campsite owner (US 02.03.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/RegisteredCampsitesScreen.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun RegisteredCampsitesScreen

```kotlin
fun RegisteredCampsitesScreen(ownerId: String = "")
```

Registered Campsites screen for the campsite owner (US 02.03.01).
Loads the owner's campsites from Firestore with CampsiteRepository and
shows them with RegisteredCampsitesList.

Outstanding issues: there is no loading message, so the screen looks empty
until Firestore answers. The + button from the mockup is not built yet.
The ownerId has to be passed in by the screen that opens this one.


**Parameters**

- `ownerId`: user id of the signed in campsite owner

#### fun RegisteredCampsitesList

```kotlin
fun RegisteredCampsitesList(campsites: List<CampsiteModel>)
```

Draws the title and one card for each campsite in the list.
If the list is empty it shows a short message instead.
It does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `campsites`: the owner's campsites to show

</details>

### SignUpScreenUI.kt

The campsite owner sign-up screen: first name, last name, email and password. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/SignUpScreenUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun SignUpScreen

```kotlin
fun SignUpScreen (onSignUpSuccess: () -> Unit = {})
```

The campsite owner sign-up screen: first name, last name, email and
password. Creates the owner's account through FirebaseSecurity.ownerAuth
and saves an Owner profile (role "owner") in the Firestore "Users"
collection.

Outstanding issues: the boxes are not checked before sending (e.g. blank
names), and if saving the profile to Firestore fails no message is shown.
The old commented-out version at the top of the file could be removed.


**Parameters**

- `onSignUpSuccess`: called once the account and profile are saved

</details>

### Welcome Screen.kt

The first screen of the app: choose to continue as an Entrant or as a Campsite Owner. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Welcome Screen.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun WelcomeScreen

```kotlin
fun WelcomeScreen(onEntrantClick: () -> Unit, onOwnerClick: () -> Unit)
```

The first screen of the app: choose to continue as an Entrant or as a
Campsite Owner. AuthGate decides what each button does.

Outstanding issues: none known.


**Parameters**

- `onEntrantClick`: called when Entrant is pressed (signs in with the device)
- `onOwnerClick`: called when Campsite Owner is pressed (opens the owner login)

</details>

[Back to contents](#contents)

---

## Theme

_Colours, text styles and the Material theme._

### Color.kt

Main colour for dark mode (Android Studio default). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ui/theme/Color.kt))

<details>
<summary>Show details (6 documented declarations)</summary>

#### val Purple80

```kotlin
val Purple80
```

Main colour for dark mode (Android Studio default).

#### val PurpleGrey80

```kotlin
val PurpleGrey80
```

Second colour for dark mode (Android Studio default).

#### val Pink80

```kotlin
val Pink80
```

Third colour for dark mode (Android Studio default).

#### val Purple40

```kotlin
val Purple40
```

Main colour for light mode (Android Studio default).

#### val PurpleGrey40

```kotlin
val PurpleGrey40
```

Second colour for light mode (Android Studio default).

#### val Pink40

```kotlin
val Pink40
```

Third colour for light mode (Android Studio default).

</details>

### Theme.kt

The app's Material 3 theme, wrapped around every screen in MainActivity. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ui/theme/Theme.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun Project_halfwayTheme

```kotlin
fun Project_halfwayTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
)
```

The app's Material 3 theme, wrapped around every screen in MainActivity.
Made by Android Studio: on Android 12 and newer it takes its colours from
the phone's wallpaper, otherwise it uses the purple colours in Color.kt.

Outstanding issues: not set up for the mockup yet, so screens use the
mockup green (0xff566C11) directly.


**Parameters**

- `darkTheme`: true to use dark colours (follows the phone's setting by default)
- `dynamicColor`: true to use the wallpaper colours on Android 12 and newer
- `content`: the screen to show inside the theme

</details>

### Type.kt

The app's text styles, used by Project_halfwayTheme. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ui/theme/Type.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### val Typography

```kotlin
val Typography
```

The app's text styles, used by Project_halfwayTheme. Only bodyLarge is
changed; every other style is the Material 3 default (Android Studio template).

</details>

[Back to contents](#contents)
