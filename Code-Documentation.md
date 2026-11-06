# Code Documentation

Documentation for all 59 Kotlin source files in the app (226 documented classes, functions and properties), taken from the KDoc comments in the code. This page is rebuilt automatically on every push to `main` by `.github/workflows/wiki-code-docs.yml`, so it always matches the current code. To change it, edit the comments in the code, not this page.

The same documentation as a full Dokka website: **https://cmput301f26vector.github.io/vector-grid/**

## Contents

- [Models and logic](#models-and-logic)
  - [Admin.kt](#adminkt): An administrator account, who can look after every entrant, owner, campsite and uploaded image in the app (planned from the CRC cards).
  - [AllCampsites.kt](#allcampsiteskt): A list of every campsite in the app, used by `Admin`.
  - [AllEntrants.kt](#allentrantskt): A list of every entrant profile in the app, used by `Admin`.
  - [AllOwners.kt](#allownerskt): A list of every campsite owner in the app, used by `Admin`.
  - [AppPolicyAndGuidelines.kt](#apppolicyandguidelineskt): The entrant's App Policy and Guidelines screen (US 01.11.01): the account, lottery and reservation rules, opened from the entrant home.
  - [CampermaxLogo.kt](#campermaxlogokt): Dark navy background.
  - [CampSearch.kt](#campsearchkt): Provides search and filtering functionality for campsite listings.
  - [CampsiteForm.kt](#campsiteformkt): Everything the owner has typed on the Register Campsite screen (US 02.01.01, US 02.01.02).
  - [CampsiteMapPreview.kt](#campsitemappreviewkt): Centre of Alberta, where maps start when there is no pin yet.
  - [CampsiteModel.kt](#campsitemodelkt): Model for one campsite listing.
  - [EntrantProfile.kt](#entrantprofilekt): An entrant's profile, saved in the Firestore "Users" collection under their user id (see EntrantAuthManager).
  - [GoogleMapsLinks.kt](#googlemapslinkskt): Opens the Google Maps app for things this app doesn't build by itself: directions to a campsite, and showing its pin in Google Maps (US 01.01.05, 02.01.04).
  - [LocationPickerDialog.kt](#locationpickerdialogkt): The map the picker draws: a function given the current pin (or null) and a callback for when the owner picks a new point.
  - [Lottery.kt](#lotterykt): Model for a campsite lottery.
  - [LotteryResultNotification.kt](#lotteryresultnotificationkt): A message telling an entrant how a lottery draw went for them: they won, or they weren't selected (US 02.05.01, and the start of US 01.03.01 and US 01.03.02).
  - [LotteryResultsTab.kt](#lotteryresultstabkt): The Lottery tab of My Reservations & Entries: the entrant's draw results (US 02.05.01).
  - [LotterySettingsForm.kt](#lotterysettingsformkt): What the owner has entered in LotterySettingsForm, before it becomes a Lottery.
  - [NotificationSendingServices.kt](#notificationsendingserviceskt): Created with the assistance of Google, Gemini Prompt: "How do I send a topic notification with FCM API V1 in Kotlin?"
  - [Owner.kt](#ownerkt): A campsite owner's account details, saved in the Firestore "Users" collection when they sign up (see SignUpScreen).
  - [ProfileValidator.kt](#profilevalidatorkt): Checks the entrant's profile info before it is saved.
  - [Reservation.kt](#reservationkt): A lottery winner's reservation: the campsite and the nights they picked (US 02.04.04, and the start of US 01.04.01).
  - [ReverseGeocoder.kt](#reversegeocoderkt): Turns a dropped map pin into a readable place name, such as "Banff, Alberta", for the location picker (US 02.01.02).
- [Firebase and data access](#firebase-and-data-access)
  - [CampsiteFirebaseMessagingService.kt](#campsitefirebasemessagingservicekt): Firebase notification service.
  - [CampsiteRepository.kt](#campsiterepositorykt): Saves and loads campsites in the Firestore "campsites" collection.
  - [EntrantAuthManager.kt](#entrantauthmanagerkt): Signs entrants in with their device, with no username or password (Firebase anonymous sign-in), and makes sure each entrant has a profile in the Firestore "Users" collection with role "entrant".
  - [FirebaseSecurity.kt](#firebasesecuritykt): The app's Firebase connections, shared by every screen.
  - [LotteryRepository.kt](#lotteryrepositorykt): Saves and loads lotteries in the Firestore "lotteries" collection.
  - [ReservationRepository.kt](#reservationrepositorykt): Saves and loads lottery winners' reservations in the Firestore "reservations" collection (US 02.04.04), and loads the draw notifications for an entrant from the "notifications" collection (US 02.05.01).
- [Screens and UI](#screens-and-ui)
  - [AppScreenStyle.kt](#appscreenstylekt): _No KDoc yet._
  - [AuthGate.kt](#authgatekt): Decides which screen to show, starting with WelcomeScreen
  - [BrowseCampsitesScreenUI.kt](#browsecampsitesscreenuikt): Displays campsite listings with search and filtering.
  - [CampsiteDetailedView.kt](#campsitedetailedviewkt): The full campsite details screen, styled like the mockup: a green "Details" header with a back arrow, then a card with the campsite's rating, name, location, the photo (when there is one), a Google Map with the campsite's pin (with Directions and Open in Google Maps buttons), rating, description, services, price per night, a calendar and a Join lottery / Join waitlist button.
  - [CampsiteDetailsActivity.kt](#campsitedetailsactivitykt): Opens the campsite details screen for one campsite.
  - [CampsiteSummaryView.kt](#campsitesummaryviewkt): The campsite summary card: name, rating, campground and location, number of guests, price, available dates and, when there is one, the open lottery (US 01.01.03, US 01.01.04).
  - [CampsiteView.kt](#campsiteviewkt): Shows a campsite's rating as stars on the details card: the average of the entrants' ratings (US 01.01.04), the same number the summary card shows.
  - [CreateLotteryScreen.kt](#createlotteryscreenkt): Create Lottery screen for one of the owner's campsites (US 02.04.01).
  - [EntrantHomeScreenClass.kt](#entranthomescreenclasskt): Screen opened by "Create Account" on the owner login screen.
  - [EntrantHomeScreenUI.kt](#entranthomescreenuikt): Displays the entrant home screen.
  - [EntrantNotificationsScreen.kt](#entrantnotificationsscreenkt): Displays to entrants a list of their past notifications.
  - [EntrantProfileActivity.kt](#entrantprofileactivitykt): Opens the entrant's profile page (EntrantProfileScreen).
  - [EntrantProfileScreen.kt](#entrantprofilescreenkt): The entrant's profile page, opened by the profile icon on the home screen.
  - [LoginScreenUI.kt](#loginscreenuikt): The campsite owner login screen: the CamperMax logo, then a white panel with email and password, SIGN IN and Create Account, on the app's green (the same look as Browse Campsites).
  - [LotteryCampsitesScreen.kt](#lotterycampsitesscreenkt): Loads the newest lottery for a campsite and the names of its campsites, and lets the owner remove one before registration opens (US 02.04.02).
  - [LotteryEntrantsScreen.kt](#lotteryentrantsscreenkt): Loads every lottery for a campsite and shows the newest one first; when the campsite has more than one, the owner can pick which to see (US 02.09.01).
  - [LotteryUI.kt](#lotteryuikt): Loads the active lottery for a campsite and lets the signed in entrant join or leave its waiting list.
  - [MainActivity.kt](#mainactivitykt): The screen the app opens on.
  - [MyEntriesActivity.kt](#myentriesactivitykt): Opens the "My Reservations & Entries" screen (MyEntriesScreen).
  - [MyEntriesScreen.kt](#myentriesscreenkt): The "My Reservations & Entries" screen from our mockups (entrant screen 9).
  - [NotificationPermissionsUI.kt](#notificationpermissionsuikt): Prompts a dialogue box asking the user to enable push notifications if not already enabled on the device.
  - [OwnerHomeScreenUI.kt](#ownerhomescreenuikt): The campsite owner's home screen: a welcome line and cards for the owner's screens, in the app's green look (the same as Browse Campsites and the entrant home).
  - [OwnerNotifyEntrantsUI.kt](#ownernotifyentrantsuikt): _No KDoc yet._
  - [OwnerScreens.kt](#ownerscreenskt): Shows whichever campsite owner screen is open and moves between them: the owner home, Register Campsite (US 02.01.01, US 02.01.02), My Campsites (US 02.03.01), one campsite's details and editing them (US 02.01.04), changing its map location with LocationPickerDialog (US 02.01.03), its lottery's waitlist and winners (US 02.05.01, US 02.09.01) and Create Lottery (US 02.04.01, US 02.04.03, US 02.04.04, US 02.04.05, US 02.04.07).
  - [RegisterCampsiteScreen.kt](#registercampsitescreenkt): Register Campsite screen for the campsite owner (US 02.01.01, US 02.01.02).
  - [RegisteredCampsitesScreen.kt](#registeredcampsitesscreenkt): Registered Campsites screen for the campsite owner (US 02.03.01).
  - [SignUpScreenUI.kt](#signupscreenuikt): The campsite owner sign-up screen: the CamperMax logo, then a white panel with first name, last name, email and password, on the app's green (the same look as Browse Campsites).
  - [WelcomeScreen.kt](#welcomescreenkt): The first screen of the app: the CamperMax logo, then a choice to continue as an Entrant or as a Campsite Owner.
- [Theme](#theme)
  - [Color.kt](#colorkt): Main colour for dark mode (Android Studio default).
  - [Theme.kt](#themekt): The app's Material 3 theme, wrapped around every screen in MainActivity.
  - [Type.kt](#typekt): The app's text styles, used by Project_halfwayTheme.

---

## Models and logic

_Classes that hold the app's data and rules. They have no screens._

### Admin.kt

An administrator account, who can look after every entrant, owner, campsite and uploaded image in the app (planned from the CRC cards). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Admin.kt))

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

An administrator account, who can look after every entrant, owner,
campsite and uploaded image in the app (planned from the CRC cards).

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

### AppPolicyAndGuidelines.kt

The entrant's App Policy and Guidelines screen (US 01.11.01): the account, lottery and reservation rules, opened from the entrant home. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AppPolicyAndGuidelines.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun AppPolicyAndGuidelines

```kotlin
fun AppPolicyAndGuidelines(onBack: () -> Unit)
```

The entrant's App Policy and Guidelines screen (US 01.11.01): the account,
lottery and reservation rules, opened from the entrant home. Uses the app's
green look (the same as Browse Campsites).

Outstanding issues: the rules are short placeholders, not the final policy.


**Parameters**

- `onBack`: called when the back arrow, Go back or the phone's back button is pressed, to return to the entrant home

</details>

### CampermaxLogo.kt

Dark navy background. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampermaxLogo.kt))

<details>
<summary>Show details (9 documented declarations)</summary>

##### val DarkBg

```kotlin
val DarkBg
```

Dark navy background.

##### val GridGreen

```kotlin
val GridGreen
```

Emerald for the grid, the tent opening and the corner nodes.

##### val TentOrange

```kotlin
val TentOrange
```

Orange tent outline.

##### val FireYellow

```kotlin
val FireYellow
```

Yellow campfire.

##### val OffWhite

```kotlin
val OffWhite
```

Off-white app name.

##### val MutedText

```kotlin
val MutedText
```

Muted grey for the "BY VECTOR-GRID" line.

#### fun CampermaxLogoMark

```kotlin
fun CampermaxLogoMark(modifier: Modifier = Modifier, size: Dp = 160.dp)
```

The logo mark on its own: grid, tent, campfire and corner nodes. It has a
transparent background, so it can sit on any dark surface.


**Parameters**

- `modifier`: modifier for the drawing area
- `size`: width and height of the mark

#### fun CampermaxLogoTile

```kotlin
fun CampermaxLogoTile(modifier: Modifier = Modifier, size: Dp = 140.dp)
```

The mark on a dark navy rounded tile, the same as the launcher icon, so it
stands out on the green screens.


**Parameters**

- `modifier`: modifier for the tile
- `size`: width and height of the tile

#### fun CampermaxLogo

```kotlin
fun CampermaxLogo(
    modifier: Modifier = Modifier,
    tileSize: Dp = 140.dp,
    nameSize: Int = 32,
    nameColor: Color = LogoColors.OffWhite,
    taglineColor: Color = LogoColors.MutedText
)
```

The full logo: the tile, then "CAMPERMAX" and "BY VECTOR-GRID" under it.


**Parameters**

- `modifier`: modifier for the column holding the logo
- `tileSize`: size of the navy tile holding the mark
- `nameSize`: font size of "CAMPERMAX"; the tagline scales with it
- `nameColor`: colour of "CAMPERMAX"
- `taglineColor`: colour of "BY VECTOR-GRID"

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
<summary>Show details (8 documented declarations)</summary>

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

It is also used to edit a saved campsite (US 02.01.04): fromCampsite fills
the form in, and toCampsite keeps the campsite's id, photo and ratings.

Outstanding issues: image upload is not built yet, so a new campsite's
imageUrl is saved as "".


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
fun toCampsite(ownerId: String, existing: CampsiteModel? = null): CampsiteModel
```

Builds the campsite to save. Only call this when firstError() is null.


**Parameters**

- `ownerId`: uid of the signed in campsite owner
- `existing`: the campsite being edited (US 02.01.04), or null for a new one. Its id, photo and ratings are kept, since the form doesn't change them.

**Returns**

- the campsite to save; a new one has no id yet (Firestore gives it one)

##### companion object Companion

```kotlin
companion object
```

Helpers for turning the screen's input (comma separated text, calendar
dates) into the values a CampsiteModel stores.

##### fun fromCampsite

```kotlin
fun fromCampsite(campsite: CampsiteModel): CampsiteForm
```

Fills the form in from a saved campsite, so the owner can edit it
(US 02.01.04). Numbers become text the way the owner would type them,
and a campsite without a map pin gets empty latitude and longitude.


**Parameters**

- `campsite`: the campsite to edit

**Returns**

- the form with the campsite's current details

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

### CampsiteMapPreview.kt

Centre of Alberta, where maps start when there is no pin yet. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteMapPreview.kt))

<details>
<summary>Show details (5 documented declarations)</summary>

#### val ALBERTA_CENTER

```kotlin
val ALBERTA_CENTER
```

Centre of Alberta, where maps start when there is no pin yet.

#### val LocalShowRealMaps

```kotlin
val LocalShowRealMaps
```

Whether to draw real Google Maps. It is true in the app. UI tests set it to false
(with CompositionLocalProvider) so they draw MapPlaceholder instead, and don't
depend on Google Play services or an API key.

#### fun mapPosition

```kotlin
fun CampsiteModel.mapPosition(): LatLng?
```

Gives the campsite's map position, or null if the owner hasn't put it on the map.


**Returns**

- the campsite's latitude and longitude, or null

#### fun CampsiteMapPreview

```kotlin
fun CampsiteMapPreview(
    position: LatLng?,
    modifier: Modifier = Modifier,
    zoom: Float = 12f,
    onClick: () -> Unit = {}
)
```

A small map that can't be moved, with one pin. It uses Google's Lite mode, a cheap
still image of the map. Shows "No location yet" when `position` is null.


**Parameters**

- `position`: where the pin goes, or null if there is no location
- `modifier`: sets the size of the map
- `zoom`: how close in the map starts (higher is closer)
- `onClick`: called when the map is tapped

#### fun MapPlaceholder

```kotlin
fun MapPlaceholder(modifier: Modifier = Modifier, label: String = "Map preview")
```

Stands in for a map in Android Studio's preview pane and in UI tests, where real
maps can't be drawn.


**Parameters**

- `modifier`: sets the size of the box
- `label`: the text under the pin icon

</details>

### CampsiteModel.kt

Model for one campsite listing. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteModel.kt))

<details>
<summary>Show details (22 documented declarations)</summary>

#### class CampsiteModel

```kotlin
class CampsiteModel (private val campsiteName : String, private val campgroundName : String, private val location : String, private val longitude: Double, private val latitude: Double, private val occupancy: Int, private val userRating: Double = 0.0, private val description: String, private val imageUrl : String, private val id: String = "", private val ownerId: String = "", private val type: String = "", private val services: List<String> = emptyList(), private val pricePerNight: Double = 0.0, private val availableDateRanges: List<Map<String, String>> = emptyList(), private val tags: List<String> = emptyList(),
```

Model for one campsite listing.
Holds the campsite's data, read through the getter functions.
Latitude and longitude come from the pin the owner drops on a Google Map
(US 02.01.02); both are 0.0 when there is no pin (see hasMapLocation).
Saving and loading is done in CampsiteRepository.

Outstanding issues: image upload is not built yet, and entrants can't give
a rating yet (US 01.13.01), so ratings only come from Firestore.


**Properties**

- `availableDateRanges`: the dates the campsite can be booked, as maps with "start" and "end" in YYYY-MM-DD form (not lottery registration dates)

##### fun getUserRating

```kotlin
public fun getUserRating() : Double
```

Returns the single rating number stored on the campsite. Older campsites
were made with one; the cards now show getAverageRating() instead.

##### fun getRatings

```kotlin
public fun getRatings() : List<Double>
```

Returns every rating entrants have given this campsite. Empty if none.

##### fun getRatingCount

```kotlin
public fun getRatingCount() : Int
```

Returns how many entrants have rated this campsite.

##### fun getAverageRating

```kotlin
public fun getAverageRating() : Double
```

Returns the average of the entrants' ratings (US 01.01.04), or 0.0 when
nobody has rated the campsite yet. The summary card and the details page
both use this, so they always show the same rating.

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

##### fun getAvailableDateRangesString

```kotlin
public fun getAvailableDateRangesString() : String
```

Returns a string that contains all the ranges in which a campsite is available to be
booked. This depends on the map keys in availableDateRanges being called "start"
and "end". Returns "No available dates found." if list is empty.

##### fun getAvailableDateRanges

```kotlin
public fun getAvailableDateRanges() : List<Map<String, String>>
```

Returns availableDateRanges attribute.

##### fun hasMapLocation

```kotlin
public fun hasMapLocation() : Boolean
```

Tells whether the owner has put this campsite on the map. A campsite saved
without a map pin has latitude and longitude both 0.0, so that counts as no
location (no real campsite is at 0, 0, which is in the Atlantic Ocean).


**Returns**

- true if the campsite has a map location

</details>

### EntrantProfile.kt

An entrant's profile, saved in the Firestore "Users" collection under their user id (see EntrantAuthManager). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantProfile.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### data class EntrantProfile

```kotlin
data class EntrantProfile (
    val Name: String,
    val EmailAddress: String,
    val PhoneNumber: String,
    val ProfilePicture: String,
    val uid: String,
    val fcmToken: String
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
- `fcmToken`: The user's FCM token. Corresponds uniquely to a user's device. For notification services.

</details>

### GoogleMapsLinks.kt

Opens the Google Maps app for things this app doesn't build by itself: directions to a campsite, and showing its pin in Google Maps (US 01.01.05, 02.01.04). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/GoogleMapsLinks.kt))

<details>
<summary>Show details (6 documented declarations)</summary>

#### object GoogleMapsLinks

```kotlin
object GoogleMapsLinks
```

Opens the Google Maps app for things this app doesn't build by itself: directions to a
campsite, and showing its pin in Google Maps (US 01.01.05, 02.01.04).

Uses Google's documented "Maps URLs" format, so it needs no extra API or billing,
and it switches to a browser when the Maps app isn't installed.
Based on GoogleMapsLinks in the team's vector-maps-demo project.

Outstanding issues: directions always use driving mode.

##### fun directionsUrl

```kotlin
fun directionsUrl(destLat: Double, destLng: Double, travelMode: String = "driving"): String
```

Builds a link that asks Google Maps for a route from the user's position to a place.


**Parameters**

- `destLat`: latitude of the destination
- `destLng`: longitude of the destination
- `travelMode`: "driving", "walking", "bicycling" or "transit"

**Returns**

- the Maps URL

##### fun pinUrl

```kotlin
fun pinUrl(lat: Double, lng: Double): String
```

Builds a link that shows a pin at a place in Google Maps.


**Parameters**

- `lat`: latitude of the place
- `lng`: longitude of the place

**Returns**

- the Maps URL

##### fun openDirections

```kotlin
fun openDirections(context: Context, destination: LatLng)
```

Opens Google Maps with directions to a place.


**Parameters**

- `context`: used to start the Maps app or browser
- `destination`: where to go

##### fun openPin

```kotlin
fun openPin(context: Context, position: LatLng)
```

Opens Google Maps with a pin at a place.


**Parameters**

- `context`: used to start the Maps app or browser
- `position`: where to put the pin

#### fun formatLatLng

```kotlin
fun formatLatLng(lat: Double, lng: Double): String
```

Writes coordinates as text, for example "51.19130, -115.53670". It always uses a dot
for decimals, whatever the phone's language is.


**Parameters**

- `lat`: the latitude
- `lng`: the longitude

**Returns**

- the coordinates with 5 decimal places

</details>

### LocationPickerDialog.kt

The map the picker draws: a function given the current pin (or null) and a callback for when the owner picks a new point. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LocationPickerDialog.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### val LocalLocationPickerMap

```kotlin
val LocalLocationPickerMap
```

The map the picker draws: a function given the current pin (or null) and a callback
for when the owner picks a new point. In the app it is a real Google Map. UI tests
replace it (with CompositionLocalProvider) with a fake map, so they can "pick" a
point without Google Play services.

#### fun LocationPickerDialog

```kotlin
fun LocationPickerDialog(
    initial: LatLng?,
    title: String = "Select location",
    onSave: (LatLng, String) -> Unit,
    onDismiss: () -> Unit
)
```

Full-screen pop-up for choosing a campsite's location on a map.


**Parameters**

- `initial`: the pin to start with, or null to start with no pin over Alberta
- `title`: the heading at the top, e.g. "Select location"
- `onSave`: called with the chosen point and its place name (or its coordinates when no name was found) when the owner presses Save
- `onDismiss`: called when the owner goes back without saving

#### fun GoogleLocationPickerMap

```kotlin
fun GoogleLocationPickerMap(picked: LatLng?, onPick: (LatLng) -> Unit)
```

The real Google Map used by the picker. Tapping or long-pressing moves the pin there,
and dragging the pin reports where it was let go.


**Parameters**

- `picked`: the current pin, or null for no pin
- `onPick`: called with the new point whenever the owner picks one

</details>

### Lottery.kt

Model for a campsite lottery. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Lottery.kt))

<details>
<summary>Show details (21 documented declarations)</summary>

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
    val waitlistCapacity: Int? = null,
    campsiteIds: List<String> = listOf(campsiteId)
)
```

Model for a campsite lottery.

An owner opens a lottery for one or more campsites for a period of time (startDate to endDate).
While it is open, entrants can join or leave its waiting list.
After it ends, winners are drawn at random from the waiting list.

Used for US 01.01.06, US 01.02.01, US 01.02.02, US 02.04.03, US 02.04.04,
US 02.04.05, US 02.04.07, US 02.04.02 and US 02.05.01.

Outstanding issues: Winners can only reserve inside the booking period
(isWithinBookingPeriod, US 02.04.04).


**Properties**

- `id`: the Firestore document id of this lottery
- `campsiteId`: id of the first campsite this lottery is for
- `campsiteIds`: ids of every campsite in this lottery; the first one is also campsiteId (US 02.04.02)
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

##### val campsiteIds

```kotlin
val campsiteIds: List<String>
```

Ids of every campsite offered in this lottery. Read only, use removeCampsite to change it.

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

##### fun isWinner

```kotlin
fun isWinner(entrantId: String): Boolean
```

Checks if an entrant won this lottery's draw.


**Parameters**

- `entrantId`: the entrant's id

**Returns**

- true once the draw has happened and they are one of the winners

##### fun isWithinBookingPeriod

```kotlin
fun isWithinBookingPeriod(stayStart: Long, stayEnd: Long): Boolean
```

Checks that a winner's chosen stay is inside the booking period
(US 02.04.04). Dates come from the calendar as midnight UTC, so whole
days are compared. With no booking period set, any stay is allowed.


**Parameters**

- `stayStart`: the first night, in milliseconds (midnight UTC)
- `stayEnd`: the last day, in milliseconds (midnight UTC)

**Returns**

- true if the stay starts and ends inside the booking period and doesn't end before it starts

##### fun isBookableDay

```kotlin
fun isBookableDay(day: Long): Boolean
```

Checks if one calendar day can be picked when reserving (US 02.04.04),
so the calendar can grey out days outside the booking period.


**Parameters**

- `day`: a day from the calendar, in milliseconds (midnight UTC)

**Returns**

- true if it's inside the booking period, or there is no period

##### fun leaveWaitingList

```kotlin
fun leaveWaitingList(entrantId: String): Boolean
```

Removes an entrant from the waiting list.


**Parameters**

- `entrantId`: the entrant's id

**Returns**

- true if they got removed, false if they weren't on the list

##### fun removeCampsite

```kotlin
fun removeCampsite(idToRemove: String, now: Long): Boolean
```

Takes a campsite out of the lottery (US 02.04.02). Only allowed before
registration opens, and a lottery must keep at least one campsite.


**Parameters**

- `idToRemove`: the id of the campsite to remove
- `now`: the current time in milliseconds

**Returns**

- true if it got removed, false if not

##### fun getWaitingListSize

```kotlin
fun getWaitingListSize(): Int
```

**Returns**

- how many entrants are on the waiting list

##### fun getLotteryId

```kotlin
fun getLotteryId(): String
```

**Returns**

- lotteryId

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

### LotteryResultNotification.kt

A message telling an entrant how a lottery draw went for them: they won, or they weren't selected (US 02.05.01, and the start of US 01.03.01 and US 01.03.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryResultNotification.kt))

<details>
<summary>Show details (10 documented declarations)</summary>

#### data class LotteryResultNotification

```kotlin
data class LotteryResultNotification(
    val id: String = "",
    val entrantId: String,
    val lotteryId: String,
    val campsiteId: String,
    val type: String,
    val message: String,
    val sentAt: Long
)
```

A message telling an entrant how a lottery draw went for them: they won,
or they weren't selected (US 02.05.01, and the start of US 01.03.01 and
US 01.03.02). The draw makes one for every entrant on the waiting list,
and the entrant sees them on the Lottery tab of My Reservations & Entries.

Stored in the Firestore "notifications" collection with type "won" or
"notSelected", so other kinds of notification (such as the owner's
messages, US 02.10.01) can share the collection with their own type.

Outstanding issues: these are shown inside the app only; there are no
phone (push) notifications yet.


**Properties**

- `id`: the Firestore document id, or "" before it is saved
- `entrantId`: who the notification is for
- `lotteryId`: the lottery that was drawn
- `campsiteId`: the lottery's campsite, so the screen can show its name
- `type`: "won" or "notSelected"
- `message`: the text the entrant reads
- `sentAt`: when it was made, in milliseconds

##### fun isWin

```kotlin
fun isWin(): Boolean
```

True if this tells the entrant they won the lottery.

##### companion object Companion

```kotlin
companion object
```

Helpers for making and storing draw notifications.

##### val TYPE_WON

```kotlin
const val TYPE_WON
```

Type of a notification for a winner.

##### val TYPE_NOT_SELECTED

```kotlin
const val TYPE_NOT_SELECTED
```

Type of a notification for an entrant who wasn't picked.

##### val WON_MESSAGE

```kotlin
const val WON_MESSAGE
```

Text for winners.

##### val NOT_SELECTED_MESSAGE

```kotlin
const val NOT_SELECTED_MESSAGE
```

Text for entrants who weren't picked.

##### fun forDraw

```kotlin
fun forDraw(lottery: Lottery, now: Long): List<LotteryResultNotification>
```

Makes one notification for every entrant in a drawn lottery: winners
get a "won" one and everyone else a "notSelected" one (US 02.05.01).


**Parameters**

- `lottery`: a lottery whose winners have been drawn
- `now`: the time to put on the notifications, in milliseconds

**Returns**

- the notifications, or an empty list if the lottery isn't drawn

##### fun toMap

```kotlin
fun toMap(n: LotteryResultNotification): Map<String, Any>
```

Turns a notification into Firestore name -> value pairs (the id is
the document's name, so it isn't included).

##### fun fromMap

```kotlin
fun fromMap(id: String, m: Map<String, Any>): LotteryResultNotification
```

Builds a notification back from a Firestore document's data.
Missing values become blanks or zero.

</details>

### LotteryResultsTab.kt

The Lottery tab of My Reservations & Entries: the entrant's draw results (US 02.05.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryResultsTab.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### fun LotteryResultsTab

```kotlin
fun LotteryResultsTab()
```

The Lottery tab of My Reservations & Entries: the entrant's draw results
(US 02.05.01). Each result says whether they won. A winner can press
Reserve dates and pick their stay, but only inside the lottery's booking
period (US 02.04.04); the reservation is then shown on the card.

Outstanding issues: a reservation can't be changed or cancelled yet
(US 01.07.01), and multi-campsite lotteries aren't supported (US 01.04.02).

#### fun LotteryResultCard

```kotlin
fun LotteryResultCard(
    campsiteName: String,
    message: String,
    isWin: Boolean,
    reservedText: String?,
    onReserve: () -> Unit
)
```

One draw result: the campsite, whether the entrant won, and for a winner
either their reserved dates or a Reserve dates button. Does not talk to
Firestore, so it can be tested on its own.


**Parameters**

- `campsiteName`: name of the lottery's campsite
- `message`: the notification text
- `isWin`: true if the entrant won
- `reservedText`: e.g. "Reserved: 2026-11-10 to 2026-11-12", or null if not reserved yet
- `onReserve`: called when Reserve dates is pressed

#### fun ReserveDatesDialog

```kotlin
fun ReserveDatesDialog(
    entrantId: String,
    lotteryId: String,
    onDismiss: () -> Unit,
    onReserved: (Reservation) -> Unit
)
```

Calendar pop-up for a winner to pick their stay (US 02.04.04). Loads the
lottery first, then only lets the winner pick days inside its booking
period; Reserve stays off until a valid stay is picked.


**Parameters**

- `entrantId`: the winner's id
- `lotteryId`: the lottery they won
- `onDismiss`: called when Cancel is pressed
- `onReserved`: called with the saved reservation

</details>

### LotterySettingsForm.kt

What the owner has entered in LotterySettingsForm, before it becomes a Lottery. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotterySettingsForm.kt))

<details>
<summary>Show details (9 documented declarations)</summary>

#### data class LotterySettings

```kotlin
data class LotterySettings(
    val registrationStart: Long? = null,
    val registrationEnd: Long? = null,
    val bookingStart: Long? = null,
    val bookingEnd: Long? = null,
    val numberOfWinners: String = "1",
    val waitlistCapacity: String = ""
)
```

What the owner has entered in LotterySettingsForm, before it becomes a Lottery.
Has no Android or Firebase code, so it can be unit tested (see LotterySettingsFormTest).

Dates are the values a Material date picker gives: midnight UTC of the
picked day, in milliseconds, or null if not picked yet. The two numbers are
kept as the text the owner typed, so the boxes can be empty or half typed.

Used for US 02.04.03, US 02.04.04, US 02.04.05 and US 02.04.07.

Outstanding issues: registration opens at the start of its first day and
closes at the end of its last day; the owner can't pick a time of day.


**Properties**

- `registrationStart`: first day entrants can join the waiting list
- `registrationEnd`: last day entrants can join the waiting list
- `bookingStart`: first day winners can stay, or null for no booking period
- `bookingEnd`: last day winners can stay, or null for no booking period
- `numberOfWinners`: text in the "Number of winners" box
- `waitlistCapacity`: text in the "Waiting list limit" box; empty means no limit

##### fun toLottery

```kotlin
fun toLottery(
    campsiteId: String,
    id: String = "",
    zone: ZoneId = ZoneId.systemDefault(),
    campsiteIds: List<String> = listOf(campsiteId)
): Lottery
```

Builds the Lottery these settings describe.
Registration runs from the start of its first day to the end of its last
day in the owner's time zone. Text that isn't a whole number becomes a
value that firstSettingsError() rejects.


**Parameters**

- `campsiteId`: id of the campsite the lottery is for
- `id`: Firestore id; leave empty so LotteryRepository.save makes a new one
- `zone`: the owner's time zone
- `campsiteIds`: ids of every campsite in the lottery; the first is the main one

**Returns**

- a new Lottery with an empty waiting list

##### fun firstError

```kotlin
fun firstError(
    now: Long = System.currentTimeMillis(),
    zone: ZoneId = ZoneId.systemDefault()
): String?
```

Checks the settings, using the same rules as Lottery.firstSettingsError().


**Parameters**

- `now`: the current time in milliseconds
- `zone`: the owner's time zone

**Returns**

- a message to show the owner, or null if the settings can be saved

##### companion object Companion

```kotlin
companion object
```

Turns date picker values into times and text; used by the form and by toLottery.

##### fun startOfDay

```kotlin
fun startOfDay(pickerMillis: Long, zone: ZoneId): Long
```

The picked day (midnight UTC) as the start of that day in the owner's zone.

##### fun endOfDay

```kotlin
fun endOfDay(pickerMillis: Long, zone: ZoneId): Long
```

The picked day (midnight UTC) as the last millisecond of that day in the owner's zone.

##### fun describe

```kotlin
fun describe(start: Long?, end: Long?): String
```

A picked range as text, e.g. "Nov 3, 2026 to Nov 10, 2026", or "Not set".

#### fun LotterySettingsForm

```kotlin
fun LotterySettingsForm(
    settings: LotterySettings,
    onSettingsChange: (LotterySettings) -> Unit,
    modifier: Modifier = Modifier
)
```

The lottery settings part of the create-lottery screen: registration period,
optional booking period, number of winners and optional waiting list limit.
It only shows and edits the settings; the screen that uses it keeps them
and decides when to save, for example:

```
var settings by remember { mutableStateOf(LotterySettings()) }
LotterySettingsForm(settings, onSettingsChange = { settings = it })
Button(onClick = {
```
    val error = settings.firstError()
    if (error == null) {
        LotteryRepository.save(settings.toLottery(campsiteId)) { worked -> ... }
    }
```
}) { Text("Save") }
```

Used for US 02.04.03, US 02.04.04, US 02.04.05 and US 02.04.07.

Outstanding issues: it is used by CreateLotteryScreen, which was written
only to test it; the full create-lottery screen (US 02.04.01, US 02.04.02)
is Mejida's to complete.


**Parameters**

- `settings`: what the owner has entered so far
- `onSettingsChange`: called with the new settings whenever the owner changes something
- `modifier`: layout options from the screen that uses the form

#### fun LotterySettingsFormPreview

```kotlin
fun LotterySettingsFormPreview()
```

Android Studio preview of LotterySettingsForm with a registration period picked.

</details>

### NotificationSendingServices.kt

Created with the assistance of Google, Gemini Prompt: "How do I send a topic notification with FCM API V1 in Kotlin?" ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/NotificationSendingServices.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun notifyWaitlist

```kotlin
fun notifyWaitlist(context: Context, lotteryId: String, title: String, message: String)
```

Created with the assistance of Google, Gemini
Prompt: "How do I send a topic notification with FCM API V1 in Kotlin?"

**Parameters**

- `lotteryId`: 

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

### ProfileValidator.kt

Checks the entrant's profile info before it is saved. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ProfileValidator.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### object ProfileValidator

```kotlin
object ProfileValidator
```

Checks the entrant's profile info before it is saved.

Used for US 01.07.03 (update name, email and phone number on the profile).
Name is needed. Email and phone are optional (a new device sign-in starts
with them blank), but if they are filled in they have to look right.

Outstanding issues: none known.

##### fun checkInfo

```kotlin
fun checkInfo(name: String, email: String, phone: String): String?
```

Checks the name, email and phone number.


**Parameters**

- `name`: the entrant's name
- `email`: the entrant's email, can be blank
- `phone`: the entrant's phone number, can be blank

**Returns**

- null if everything is ok, or a message saying what's wrong

##### fun isValidEmail

```kotlin
fun isValidEmail(email: String): Boolean
```

Simple email check, needs something@something.something with no spaces.


**Parameters**

- `email`: the email to check

**Returns**

- true if it looks like an email

##### fun isValidPhone

```kotlin
fun isValidPhone(phone: String): Boolean
```

Phone has to be 10 digits. Spaces, dashes and brackets are allowed,
so 780-555-1234 and (780) 555 1234 both work.


**Parameters**

- `phone`: the phone number to check

**Returns**

- true if it is a 10 digit phone number

</details>

### Reservation.kt

A lottery winner's reservation: the campsite and the nights they picked (US 02.04.04, and the start of US 01.04.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Reservation.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### data class Reservation

```kotlin
data class Reservation(
    val id: String = "",
    val entrantId: String,
    val lotteryId: String,
    val campsiteId: String,
    val startDate: String,
    val endDate: String,
    val createdAt: Long
)
```

A lottery winner's reservation: the campsite and the nights they picked
(US 02.04.04, and the start of US 01.04.01). The dates must be inside the
lottery's booking period; Lottery.isWithinBookingPeriod checks that.

Stored in the Firestore "reservations" collection by ReservationRepository.

Outstanding issues: reservations can't be cancelled or listed on the
Reservations tab yet (US 01.06.01, 01.07.01).


**Properties**

- `id`: the Firestore document id, or "" before it is saved
- `entrantId`: the winner who reserved
- `lotteryId`: the lottery they won
- `campsiteId`: the campsite they reserved
- `startDate`: first night, as YYYY-MM-DD
- `endDate`: last day, as YYYY-MM-DD
- `createdAt`: when it was made, in milliseconds

##### companion object Companion

```kotlin
companion object
```

Helpers for storing reservations in Firestore.

##### fun toMap

```kotlin
fun toMap(r: Reservation): Map<String, Any>
```

Turns a reservation into Firestore name -> value pairs (without the id).

##### fun fromMap

```kotlin
fun fromMap(id: String, m: Map<String, Any>): Reservation
```

Builds a reservation back from a Firestore document's data.

</details>

### ReverseGeocoder.kt

Turns a dropped map pin into a readable place name, such as "Banff, Alberta", for the location picker (US 02.01.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ReverseGeocoder.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### object ReverseGeocoder

```kotlin
object ReverseGeocoder
```

Turns a dropped map pin into a readable place name, such as "Banff, Alberta", for the
location picker (US 02.01.02). Uses Android's built-in Geocoder, which is free and
needs no extra Google API.
Based on ReverseGeocoder in the team's vector-maps-demo project.

Outstanding issues: the Geocoder sometimes finds nothing, especially on emulators,
so callers show the coordinates instead.

##### fun describe

```kotlin
suspend fun describe(context: Context, latLng: LatLng): String?
```

Looks up a place name for a point on the map.


**Parameters**

- `context`: any context; only its application context is kept
- `latLng`: the point to look up

**Returns**

- a name like "Banff, Alberta", or null if none was found

</details>

[Back to contents](#contents)

---

## Firebase and data access

_Code that signs users in and reads or writes Firestore._

### CampsiteFirebaseMessagingService.kt

Firebase notification service. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteFirebaseMessagingService.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### class CampsiteFirebaseMessagingService

```kotlin
class CampsiteFirebaseMessagingService : FirebaseMessagingService()
```

Firebase notification service.
Class structure adapted from:
https://firebase.blog/posts/2023/08/adding-fcm-to-jetpack-compose-app/

Outstanding issues: None known.

##### fun createNotificationChannel

```kotlin
fun createNotificationChannel(context: Context)
```

Creates a notification channel that allows users to manage their notification preferences
on their device. Required on API 26+.
Adapted from
https://github.com/android/snippets/blob/b160bad98c32bcd4caad9a887add19fc28979284/compose/snippets/src/main/java/com/example/compose/snippets/notifications/NotificationsSnippets.kt#L549-L559

Outstanding issues: I believe we will have to adapt this function in the future to create
multiple notification channels for messaging and other notification types. Right now
we have only one default notification channel.


**Parameters**

- `context`: - Object required for accessing Android notification manager

##### fun onMessageReceived

```kotlin
override fun onMessageReceived(remoteMessage: RemoteMessage)
```

Adapted from
https://firebase.blog/posts/2023/08/adding-fcm-to-jetpack-compose-app/

Outstanding issues: N/A


**Parameters**

- `remoteMessage`: 

</details>

### CampsiteRepository.kt

Saves and loads campsites in the Firestore "campsites" collection. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteRepository.kt))

<details>
<summary>Show details (8 documented declarations)</summary>

#### object CampsiteRepository

```kotlin
object CampsiteRepository
```

Saves and loads campsites in the Firestore "campsites" collection.
Uses the shared connection in FirebaseSecurity.

Used for US 02.01.01 (register a campsite), US 02.03.01 (owner's campsites)
and the entrant browse and search stories.

Outstanding issues: no delete yet, and the only update is updateLocation; only save and getAll report
failures, the other loads just print them; getById gives no answer if the
id doesn't exist; not tested against the real database.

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
fun getAll(onFailure: (String) -> Unit = {}, onResult: (List<CampsiteModel>) -> Unit)
```

Loads every campsite. Firestore answers later, so we pass in what to do with the list.

onFailure comes first on purpose: a block written after the brackets,
getAll { list -> ... }, always goes to the last parameter, so older calls
written that way still mean onResult.


**Parameters**

- `onFailure`: gets Firestore's error message if loading fails; optional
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

##### fun updateLocation

```kotlin
fun updateLocation(id: String, latitude: Double, longitude: Double, onDone: (Boolean) -> Unit)
```

Moves a campsite's map pin, changing only its latitude and longitude
(US 02.01.03). Everything else about the campsite stays the same.


**Parameters**

- `id`: the campsite's Firestore document id
- `latitude`: the new latitude
- `longitude`: the new longitude
- `onDone`: gets true once Firestore has saved it, or false if it failed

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

It has three steps: signIn starts sign-in, createAnonymousAccount signs a new
device in without a password or email, and ensureProfile reuses the entrant's
existing profile (the same Firebase uid) instead of making a second one.

Used for US 01.09.01 (entrants are identified by their device).

**AI assistance (Varun Talwar):** made with OpenAI ChatGPT and the resources the
TA provided by email, on 2026-10-22. The create anonymous account and ensure
profile steps were Varun's ideas and were implemented with that help; ChatGPT
also helped add the listeners, which were a great help for debugging. ChatGPT
was shown his code and helped him modify it. Prompt: "help me with my sigIn,
create anonymous account and ensure profile functions with the code I have
already written for them"

Outstanding issues: if the signed-in account's profile exists but its role
is not "entrant", neither onSuccess nor onFailure is called, so the screen
keeps showing "Loading...".

##### fun signIn

```kotlin
fun signIn(onSuccess: (FirebaseUser) -> Unit, onFailure: (String) -> Unit)
```

Signs the entrant in with this device. Reuses the device's existing
anonymous account if there is one, otherwise creates a new one, then
checks or creates the entrant's profile. See the AI assistance note on
EntrantAuthManager.


**Parameters**

- `onSuccess`: called with the signed-in user once their profile is ready
- `onFailure`: called with an error message if sign-in fails, or if a different (non-anonymous) account is already signed in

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
- auth / db: the entrant's login (anonymous device sign-in) and Firestore connection
- ownerAuth / ownerDb: the campsite owner's login (email and password) and
```
  Firestore connection, using a second Firebase app named "OwnerApp"
```

The admin will get a separate session in the same way in a later part.

**AI assistance (Varun Talwar):** made with the help of OpenAI ChatGPT on
2026-10-21, for the syntax and the setup around it. Creating two instances of
the same database, so that the entrant and the campsite owner have different
sessions (and the admin can be added next), was Varun's idea; ChatGPT was shown
his code and helped him modify it. Prompt: "can you provide me syntax and of how
to have two differnt sessions with what i have implemented so far for this
project and how implement this context"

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
<summary>Show details (14 documented declarations)</summary>

#### object LotteryRepository

```kotlin
object LotteryRepository
```

Saves and loads lotteries in the Firestore "lotteries" collection.
Each lottery document looks like this:
```
  campsiteId : "abc123"
```
 campsiteIds: ["abc123", "def456"]  (every campsite in the lottery, US 02.04.02)
```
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
(getLotteriesForCampsite, drawIfDue, getEntrantNames) and for US 02.04.02
(updateCampsites) use ownerDb.

When the draw happens it also writes a "won" or "notSelected" notification
for every entrant (LotteryResultNotification, US 02.05.01).

Outstanding issues: no delete yet. Lotteries are created through save from
CreateLotteryScreen (US 02.04.01, US 02.04.02).
The draw runs when the owner opens the lottery's waitlist screen after
registration closes, not on a server timer (see drawIfDue).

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

##### fun getById

```kotlin
fun getById(lotteryId: String, onResult: (Lottery?) -> Unit)
```

Loads one lottery through the entrant's login, for example so a winner
can see its booking period (US 02.04.04).


**Parameters**

- `lotteryId`: the lottery's id
- `onResult`: gets the lottery, or null if it couldn't be loaded

##### fun removeFromAllWaitingLists

```kotlin
fun removeFromAllWaitingLists(entrantId: String, onDone: (Boolean) -> Unit)
```

Takes an entrant off every lottery waiting list they are on, used when
they delete their profile (US 01.08.01). All the changes are sent
together in one batch.


**Parameters**

- `entrantId`: the entrant's id
- `onDone`: gets true once every list is updated (or there were none), false if loading or saving failed

##### fun getLotteriesForCampsite

```kotlin
fun getLotteriesForCampsite(campsiteId: String, onResult: (List<Lottery>) -> Unit)
```

Loads every lottery for a campsite, open or closed (for the owner's screens).
Gives back an empty list if there are none (or if loading failed).

##### fun updateCampsites

```kotlin
fun updateCampsites(lotteryId: String, campsiteIds: List<String>, onDone: (Boolean) -> Unit)
```

Saves the list of campsites a lottery is for (US 02.04.02), for example after
the owner removes one. Only the campsite fields are written, so the waiting
list and the draw are left as they are.


**Parameters**

- `lotteryId`: the Firestore id of the lottery
- `campsiteIds`: the campsites the lottery has now; the first is the main one
- `onDone`: gets true once Firestore has saved it, or false if it failed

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

### ReservationRepository.kt

Saves and loads lottery winners' reservations in the Firestore "reservations" collection (US 02.04.04), and loads the draw notifications for an entrant from the "notifications" collection (US 02.05.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ReservationRepository.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### object ReservationRepository

```kotlin
object ReservationRepository
```

Saves and loads lottery winners' reservations in the Firestore
"reservations" collection (US 02.04.04), and loads the draw notifications
for an entrant from the "notifications" collection (US 02.05.01).
Uses the entrant's login (FirebaseSecurity.db).

Outstanding issues: no cancel or delete yet (US 01.07.01).

##### fun save

```kotlin
fun save(reservation: Reservation, onDone: (Reservation?) -> Unit)
```

Saves a new reservation.


**Parameters**

- `reservation`: the reservation to save
- `onDone`: gets the saved reservation (with its id), or null if saving failed

##### fun getForEntrant

```kotlin
fun getForEntrant(entrantId: String, onResult: (List<Reservation>) -> Unit)
```

Loads every reservation an entrant has made.


**Parameters**

- `entrantId`: the entrant's id
- `onResult`: gets the reservations; empty if there are none or loading failed

##### fun getNotifications

```kotlin
fun getNotifications(entrantId: String, onResult: (List<LotteryResultNotification>) -> Unit)
```

Loads an entrant's lottery result notifications, newest first.


**Parameters**

- `entrantId`: the entrant's id
- `onResult`: gets the notifications; empty if there are none or loading failed

</details>

[Back to contents](#contents)

---

## Screens and UI

_Jetpack Compose screens, cards and the activities that show them._

### AppScreenStyle.kt

_No KDoc yet._ ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AppScreenStyle.kt))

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
- Campsite Owner: shows LoginScreenUI, then the owner's screens
```
  (OwnerScreens, starting at the owner home) after login
```

Used for US 01.09.01 and the owner login.

**AI assistance (Varun Talwar):** made in collaboration with OpenAI ChatGPT on
2026-10-18. Having one file that navigates to the entrant or the campsite owner
screens was Varun's idea, and ChatGPT helped with the implementation: it was shown
his code and helped him modify it. Prompt: "How can I design an Authentication
page where we can navigate using two buttons with entrant and campsite owners give
me a roadmap"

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
US 01.01.05 - Tapping a campsite card opens its details.
US 01.01.06, 01.02.01, 01.02.02 - The details show LotterySection, so the
entrant can join or leave that campsite's lottery waitlist.

Campsite data is retrieved from Firestore. If loading fails, a message
replaces the loading spinner.

Outstanding issues: the tapped campsite is kept in memory only, so turning
the phone goes back to the list. The phone's back button closes the details
but is not handled on the list itself.


**Parameters**

- `onBackClick`: Returns to Entrant Home.
- `onFilterClick`: Optional callback when filters are opened.

</details>

### CampsiteDetailedView.kt

The full campsite details screen, styled like the mockup: a green "Details" header with a back arrow, then a card with the campsite's rating, name, location, the photo (when there is one), a Google Map with the campsite's pin (with Directions and Open in Google Maps buttons), rating, description, services, price per night, a calendar and a Join lottery / Join waitlist button. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteDetailedView.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### fun CampsiteDetailedCard

```kotlin
fun CampsiteDetailedCard(
    campsite: CampsiteModel,
    isLotteryActive: Boolean,
    onBackClick: () -> Unit,
    onJoinClick: () -> Unit,
    actionArea: (@Composable () -> Unit)? = null
)
```

The full campsite details screen, styled like the mockup: a green "Details"
header with a back arrow, then a card with the campsite's rating, name,
location, the photo (when there is one), a Google Map with the campsite's
pin (with Directions and Open in Google Maps buttons), rating, description, services, price per night, a calendar
and a Join lottery / Join waitlist button.

Used for US 01.01.05 (view campsite details) and US 02.01.04 (owner views
their campsite's details).

The bottom of the card is an "action area". A screen can fill it with its
own content: Browse puts LotterySection there so entrants can join the
lottery (US 01.01.06), and the owner's screens put a View waitlist button
there. With no actionArea, the card shows its Join button.

Outstanding issues: the Join button on its own only calls onJoinClick.


**Parameters**

- `campsite`: the campsite to show
- `isLotteryActive`: true to show "Join lottery", false to show "Join waitlist"
- `onBackClick`: called when the back arrow is pressed
- `onJoinClick`: called when the Join button is pressed
- `actionArea`: content to show instead of the Join button, or null to show the Join button

#### fun CampsiteCalendar

```kotlin
fun CampsiteCalendar(
    modifier: Modifier = Modifier,
    availableDateRanges: List<Map<String, String>> = emptyList()
)
```

Calendar component for the campsite details screen showing available dates.

Displays date ranges set by the campsite owner (US 01.01.05).
Highlights the start, end, and intermediate dates of available ranges.


**Parameters**

- `availableDateRanges`: list of date range maps containing "start" and "end" date strings (YYYY-MM-DD)
- `modifier`: layout options from the screen that shows it

#### fun CampsiteMapSection

```kotlin
fun CampsiteMapSection(campsite: CampsiteModel)
```

The map part of the details card: a small Google Map with the campsite's pin, and
Directions and Open in Google Maps buttons (US 01.01.05, 02.01.04). A campsite
with no map location shows "No location yet" and no buttons.


**Parameters**

- `campsite`: the campsite whose location to show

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

The campsite summary card: name, rating, campground and location, number of guests, price, available dates and, when there is one, the open lottery (US 01.01.03, US 01.01.04). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteSummaryView.kt))

<details>
<summary>Show details (6 documented declarations)</summary>

#### fun CampsiteDescriptionCard

```kotlin
fun CampsiteDescriptionCard(
    campsite: CampsiteModel,
    onClick: () -> Unit = {},
    lotteryText: String? = null
)
```

The campsite summary card: name, rating, campground and location, number of
guests, price, available dates and, when there is one, the open lottery
(US 01.01.03, US 01.01.04). Shared by the entrant's Browse screen and the
owner's Registered Campsites list. The card fills the width it is given, so
the list decides the spacing around it.

The rating is the average of the entrants' ratings, or "No ratings yet"
(US 01.01.04), the same value the details page shows.

Outstanding issues: entrants can't give ratings in the app yet (US 01.13.01).


**Parameters**

- `campsite`: the campsite to show
- `onClick`: called when the card is tapped. The screen showing the card decides what opens: Browse opens the entrant's details, My Campsites opens the owner's details.
- `lotteryText`: text for the lottery tag, e.g. "Lottery closes in 5 days", or null to show no tag (no open lottery, or a screen that doesn't load it)

#### fun ratingText

```kotlin
fun ratingText(rating: Double): String
```

Text for the compact rating on the card.


**Parameters**

- `rating`: the campsite's rating, 0.0 when it has none

**Returns**

- "No ratings yet" for no rating, otherwise the rating with one decimal, e.g. "4.0"

#### fun placeText

```kotlin
fun placeText(campsite: CampsiteModel): String
```

The campground and location on one line, e.g. "Whistlers Campground · Jasper, AB".


**Parameters**

- `campsite`: the campsite to describe

**Returns**

- just the location when there is no campground name

#### fun guestsText

```kotlin
fun guestsText(occupancy: Int): String
```

How many guests the campsite holds, e.g. "1 guest" or "6 guests".


**Parameters**

- `occupancy`: the campsite's maximum occupancy

**Returns**

- the text for the card

#### fun priceText

```kotlin
fun priceText(price: Double): String
```

The price per night, e.g. "$38.50 / night".


**Parameters**

- `price`: the price in dollars

**Returns**

- the text for the card

#### fun datesText

```kotlin
fun datesText(ranges: List<Map<String, String>>): String
```

The first available date range, plus how many more there are, e.g.
"2027-07-02 to 2027-07-09 (+1 more)".


**Parameters**

- `ranges`: the campsite's available date ranges, as "start" and "end" maps

**Returns**

- "No dates yet" when there are none

</details>

### CampsiteView.kt

Shows a campsite's rating as stars on the details card: the average of the entrants' ratings (US 01.01.04), the same number the summary card shows. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteView.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### fun RatingStars

```kotlin
fun RatingStars(campsite : CampsiteModel)
```

Shows a campsite's rating as stars on the details card: the average of the
entrants' ratings (US 01.01.04), the same number the summary card shows.
Displays 5 stars in total, and fully fills stars based on the floor of the
rating. Displays a half star if the fractional part is 0.5 or higher,
otherwise it stays empty. Shows "No ratings yet" when nobody has rated it.

Outstanding issues: none known.


**Parameters**

- `campsite`: the campsite whose rating is to shown

#### fun ratingCountText

```kotlin
fun ratingCountText(count: Int): String
```

How many ratings a campsite has, e.g. "1 rating" or "3 ratings".


**Parameters**

- `count`: the number of ratings

**Returns**

- the text to show next to the stars

#### fun CampsiteImage

```kotlin
fun CampsiteImage(url: String, modifier: Modifier = Modifier)
```

The campsite's photo, loaded from its imageUrl (US 01.01.05, 02.01.04).
Shows nothing when the campsite has no photo, or while it loads, or if it
can't be loaded, so the details card never shows a broken picture.

Outstanding issues: owners can't upload a photo yet, so only campsites
with an imageUrl set in Firestore have one.


**Parameters**

- `url`: the photo's web address; blank means no photo
- `modifier`: layout options from the card that shows it

#### fun CampsiteDescription

```kotlin
fun CampsiteDescription(description: String)
```

The owner's description of the campsite under an "About this campsite"
heading, or "No description yet." when the owner left it empty
(US 01.01.05, 02.01.04).


**Parameters**

- `description`: the campsite's description

</details>

### CreateLotteryScreen.kt

Create Lottery screen for one of the owner's campsites (US 02.04.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CreateLotteryScreen.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun CreateLotteryScreen

```kotlin
fun CreateLotteryScreen(
    campsiteId: String,
    campsiteName: String = "",
    ownerId: String = "",
    initialCampsites: List<CampsiteModel> = emptyList(),
    initialSettings: LotterySettings = LotterySettings(),
    save: (Lottery, (Boolean) -> Unit) -> Unit = { lottery,
    onDone -> LotteryRepository.save(lottery, onDone) }
)
```

Create Lottery screen for one of the owner's campsites (US 02.04.01).
The owner sets the registration period, the optional booking period, the
number of winners and the optional waiting list limit with
LotterySettingsForm, then presses Save. The settings are checked with
LotterySettings.firstError() and the new lottery is stored with
LotteryRepository.save. Entrants then see it on the campsite's details.

Also used for US 02.04.03, US 02.04.04, US 02.04.05 and US 02.04.07.

Outstanding issues: Save is turned off after one lottery is created, so the
owner has to go back and open the screen again to create another.


**Parameters**

- `campsiteId`: id of the campsite the lottery is for; saving is refused if blank
- `campsiteName`: name shown in the title so the owner knows which campsite it is for
- `ownerId`: id of the signed-in owner, used to load their campsites; blank means no list
- `initialCampsites`: campsites to show right away (tests use this instead of Firestore)
- `initialSettings`: what the form starts with; empty by default
- `save`: stores the lottery and reports whether it worked; LotteryRepository.save by default, and replaced in tests so they don't need Firestore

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
SignUpScreen, and once the owner's account is created it shows the
owner's screens (OwnerScreens). Signing out goes back to MainActivity.

**AI assistance (Varun Talwar):** connecting the sign-up screen to the next
home screen was implemented with OpenAI ChatGPT's help on 2026-10-25.
Prompt: "can help me to connect my code to next home screen"

Outstanding issues: despite its name, this is the campsite owner sign-up
flow, not the entrant home screen (the entrant home screen is shown by
AuthGate).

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

Shows a welcome message, profile icon, the entrant's details and cards for
Browse Campsites, My Reservations & Entries and App Policy and Guidelines,
in the app's green look (the same as Browse Campsites).
Calls onBrowseClick when the user selects the card.
The entrant can also edit their name, email and phone number, checked with
ProfileValidator (US 01.07.03), or delete their profile, which also takes
them off every lottery waiting list (US 01.08.01).

The profile icon opens the profile page (EntrantProfileActivity). The
details reload whenever the home comes back into view, so edits made on
that page show here straight away.

Outstanding issues: none known.


**Parameters**

- `onExit`: called when SIGNOUT is pressed
- `onBrowseClick`: called when the Browse Campsites card is pressed

</details>

### EntrantNotificationsScreen.kt

Displays to entrants a list of their past notifications. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantNotificationsScreen.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun EntrantNotificationsScreen

```kotlin
public fun EntrantNotificationsScreen(onBack: () -> Unit)
```

Displays to entrants a list of their past notifications.


**Parameters**

- `onBack`: called when back button is pressed

</details>

### EntrantProfileActivity.kt

Opens the entrant's profile page (EntrantProfileScreen). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantProfileActivity.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### class EntrantProfileActivity

```kotlin
class EntrantProfileActivity : ComponentActivity()
```

Opens the entrant's profile page (EntrantProfileScreen). Started by the
profile icon on the entrant home screen. The back arrow closes it and goes
back to the home screen.

Used for US 01.07.03.

Outstanding issues: none known.

</details>

### EntrantProfileScreen.kt

The entrant's profile page, opened by the profile icon on the home screen. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantProfileScreen.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### fun EntrantProfileScreen

```kotlin
fun EntrantProfileScreen(onBackClick: () -> Unit)
```

The entrant's profile page, opened by the profile icon on the home screen.
Shows the entrant's name, email and phone number from the Firestore "Users"
collection and lets them update it. Uses the app's green look (the same as
Browse Campsites): a white title with a back arrow and a white panel.

Used for US 01.07.03. Uses the same "Users" fields as EntrantAuthManager
and the home screen ("Name", "EmailAddress", "PhoneNumber").

Outstanding issues: the profile picture can't be changed yet.


**Parameters**

- `onBackClick`: called when the back arrow is pressed

#### fun ProfileEditForm

```kotlin
fun ProfileEditForm(
    name: String,
    email: String,
    phone: String,
    onSave: (String, String, String) -> Unit,
    onCancel: () -> Unit
)
```

The text boxes for editing the profile. They start filled in with the
current values. Save checks the input with ProfileValidator first and only
calls onSave if it's ok. Does not talk to Firestore, so it can be tested
on its own.


**Parameters**

- `name`: current name
- `email`: current email
- `phone`: current phone number
- `onSave`: called with the new name, email and phone when they are valid
- `onCancel`: called when Back is pressed

#### fun ProfileEditFormPreview

```kotlin
fun ProfileEditFormPreview()
```

Android Studio preview of the edit profile boxes.

</details>

### LoginScreenUI.kt

The campsite owner login screen: the CamperMax logo, then a white panel with email and password, SIGN IN and Create Account, on the app's green (the same look as Browse Campsites). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LoginScreenUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun LoginScreenUI

```kotlin
fun LoginScreenUI (onLoginSuccess: () -> Unit = {}, onBackClick: () -> Unit = {})
```

The campsite owner login screen: the CamperMax logo, then a white panel with
email and password, SIGN IN and Create Account, on the app's green (the same
look as Browse Campsites). Signs in through FirebaseSecurity.ownerAuth.

**AI assistance (Varun Talwar):**
- The title text style was made with OpenAI ChatGPT on 2026-10-21.
```
  Prompt: "how can i improve this font style". (On 2026-11-05 that title
  was replaced by the CamperMax logo.)
```
- The sign-in call and its listeners were made with OpenAI ChatGPT and the
```
  resources the TA provided, on 2026-10-25. Prompt: "help me with syntax and
  listeners for signin firebase"
```

Outstanding issues: Create Account opens EntrantHomeScreenClass (the owner
sign-up screen) as a separate activity instead of going through AuthGate.


**Parameters**

- `onLoginSuccess`: called after the owner signs in successfully
- `onBackClick`: called when the back arrow (or the phone's back button) is pressed, to return to the welcome screen

</details>

### LotteryCampsitesScreen.kt

Loads the newest lottery for a campsite and the names of its campsites, and lets the owner remove one before registration opens (US 02.04.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryCampsitesScreen.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun LotteryCampsitesScreen

```kotlin
fun LotteryCampsitesScreen(campsiteId: String)
```

Loads the newest lottery for a campsite and the names of its campsites, and
lets the owner remove one before registration opens (US 02.04.02).

The rule (not after registration opens, never the last campsite) is in
Lottery.removeCampsite. The change is saved with LotteryRepository.updateCampsites.


**Parameters**

- `campsiteId`: id of the owner's campsite whose lottery is shown

#### fun LotteryCampsitesList

```kotlin
fun LotteryCampsitesList(
    campsites: List<Pair<String, String>>,
    registrationStarted: Boolean,
    message: String,
    onRemove: (String) -> Unit
)
```

Shows the campsites of a lottery, each with a Remove button.
Does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `campsites`: every campsite in the lottery as (id, name)
- `registrationStarted`: true once registration has opened; Remove is turned off then
- `message`: what to show under the list ("Saving...", errors)
- `onRemove`: called with the campsite's id when the owner presses Remove

</details>

### LotteryEntrantsScreen.kt

Loads every lottery for a campsite and shows the newest one first; when the campsite has more than one, the owner can pick which to see (US 02.09.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryEntrantsScreen.kt))

<details>
<summary>Show details (5 documented declarations)</summary>

#### fun LotteryEntrantsScreen

```kotlin
fun LotteryEntrantsScreen(campsiteId: String)
```

Loads every lottery for a campsite and shows the newest one first; when the
campsite has more than one, the owner can pick which to see (US 02.09.01).
Draws the chosen lottery's winners if registration has closed (US 02.05.01),
looks up the entrants' names and shows them. Opened from the owner's
campsite details (View waitlist and winners).

Outstanding issues: none known.


**Parameters**

- `campsiteId`: id of the owner's campsite

#### fun LotteryPicker

```kotlin
fun LotteryPicker(labels: List<String>, selectedIndex: Int, onPick: (Int) -> Unit)
```

A row of chips, one per lottery, for choosing which waiting list to show
(US 02.09.01). Does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `labels`: text for each chip, e.g. "Nov 1 to Nov 21, 2026"
- `selectedIndex`: which chip is selected
- `onPick`: called with the index of the chip the owner taps

#### fun newestFirst

```kotlin
fun newestFirst(lotteries: List<Lottery>): List<Lottery>
```

Puts a campsite's lotteries in order, the one that closes last first.


**Parameters**

- `lotteries`: the campsite's lotteries in any order

**Returns**

- the same lotteries, newest first

#### fun lotteryLabel

```kotlin
fun lotteryLabel(lottery: Lottery, zone: ZoneId = ZoneId.systemDefault()): String
```

A short name for a lottery: its registration period, e.g.
"Nov 1 to Nov 21, 2026" (US 02.09.01).


**Parameters**

- `lottery`: the lottery
- `zone`: the time zone to show the dates in; the phone's by default

**Returns**

- the label for the lottery's chip

#### fun LotteryEntrantsList

```kotlin
fun LotteryEntrantsList(
    lottery: Lottery,
    waitlistNames: List<String>,
    winnerNames: List<String>,
    isDrawn: Boolean
)
```

Shows the WAITLIST and WINNERS tabs from the mockup.
Does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `waitlistNames`: names of everyone who joined the waitlist
- `winnerNames`: names of the entrants the draw picked
- `isDrawn`: true once the draw has happened Users on Waitlist" button on waitlist tab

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

Used for US 01.01.06, US 01.02.01 and US 01.02.02. Shown on the entrant's
campsite details: Browse puts it in CampsiteDetailedCard's action area.

Outstanding issues: lotteries can only be added in the Firestore console
until the owner's create-lottery screen exists.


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

### MyEntriesActivity.kt

Opens the "My Reservations & Entries" screen (MyEntriesScreen). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/MyEntriesActivity.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### class MyEntriesActivity

```kotlin
class MyEntriesActivity : ComponentActivity()
```

Opens the "My Reservations & Entries" screen (MyEntriesScreen). Started by
the "My Reservations & Entries" card on the entrant home screen. The back
arrow closes it.

Used for US 01.02.01 and US 01.02.02.

Outstanding issues: none known.

</details>

### MyEntriesScreen.kt

The "My Reservations & Entries" screen from our mockups (entrant screen 9). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/MyEntriesScreen.kt))

<details>
<summary>Show details (9 documented declarations)</summary>

#### fun MyEntriesScreen

```kotlin
fun MyEntriesScreen(onBackClick: () -> Unit)
```

The "My Reservations & Entries" screen from our mockups (entrant screen 9).
It has three tabs: Reservations, Waitlisted and Lottery.

The Waitlisted tab is done: it lists every lottery waiting list the entrant
is on, how many days are left, and a Leave Waitlist button. Unsubscribes user from FCM
topic when a waitlist is left.
Used for US 01.02.01 (see the waiting lists I joined) and
US 01.02.02 (leave a waiting list).

The Lottery tab (LotteryResultsTab) shows the entrant's draw results, and
lets a winner reserve dates inside the booking period (US 02.05.01,
US 02.04.04).

Outstanding issues: the Reservations tab (US 01.06.01, 01.06.02, 01.07.01)
is not done yet, it just shows a message for now.


**Parameters**

- `onBackClick`: called when the back arrow is pressed

#### fun WaitlistedTab

```kotlin
fun WaitlistedTab()
```

The Waitlisted tab. Loads the lotteries the signed in entrant has joined
and shows a WaitlistCard for each one.

#### fun WaitlistCard

```kotlin
fun WaitlistCard(campsiteName: String, daysText: String, waitingListSize: Int, onLeave: () -> Unit)
```

One waitlist card: campsite name, days left, how many people joined and
a Leave Waitlist button. Does not talk to Firestore, so it can be tested
on its own.


**Parameters**

- `campsiteName`: name of the campsite
- `daysText`: text like "Lottery closes in 3 days"
- `waitingListSize`: how many people are on the waiting list
- `onLeave`: called when Leave Waitlist is pressed

#### object WaitlistHelper

```kotlin
object WaitlistHelper
```

Small helper functions for the Waitlisted tab. Kept apart from the UI so
they can be unit tested.

##### fun waitlistsFor

```kotlin
fun waitlistsFor(entrantId: String, lotteries: List<Lottery>): List<Lottery>
```

Picks the lotteries the entrant is still waiting on (on the waiting
list and not drawn yet), closing soonest first.


**Parameters**

- `entrantId`: the entrant's id
- `lotteries`: the lotteries to look through

**Returns**

- the entrant's waitlists, sorted by end date

##### fun bookingPeriodText

```kotlin
fun bookingPeriodText(lottery: Lottery): String
```

The booking period as text, e.g. "2026-11-10 to 2026-11-24", or
"any dates" when the owner didn't set one (US 02.04.04).


**Parameters**

- `lottery`: the lottery

**Returns**

- the text for the reserve calendar

##### fun reservedText

```kotlin
fun reservedText(reservation: Reservation): String
```

Text for a winner's reservation, e.g. "Reserved: 2026-11-10 to 2026-11-12".


**Parameters**

- `reservation`: the reservation

**Returns**

- the text for the result card

##### fun daysLeftText

```kotlin
fun daysLeftText(lottery: Lottery, now: Long): String
```

Text for how long is left before the lottery closes.


**Parameters**

- `lottery`: the lottery
- `now`: the current time in milliseconds

**Returns**

- e.g. "Lottery closes in 3 days", "Lottery closes today" or "Lottery has closed"

#### fun WaitlistCardPreview

```kotlin
fun WaitlistCardPreview()
```

Android Studio preview of a waitlist card.

</details>

### NotificationPermissionsUI.kt

Prompts a dialogue box asking the user to enable push notifications if not already enabled on the device. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/NotificationPermissionsUI.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun RequestNotificationPermissionDialog

```kotlin
fun RequestNotificationPermissionDialog()
```

Prompts a dialogue box asking the user to enable push notifications if not already enabled
on the device. Displays the Android "Allow <App> to send you notifications?" box on confirm.

Adapted from
https://firebase.blog/posts/2023/08/adding-fcm-to-jetpack-compose-app/

Outstanding issues: N/A

#### fun PermissionDialogueCard

```kotlin
fun PermissionDialogueCard(
    onDismissRequest: () -> Unit,
    onConfirmation: () -> Unit,
    dialogTitle: String,
    dialogText: String,
    confirmText: String
)
```

Displays a dialogue card that can be confirmed or dismissed.
Adapted from
https://developer.android.com/develop/ui/compose/components/dialog

Outstanding issues: N/A

</details>

### OwnerHomeScreenUI.kt

The campsite owner's home screen: a welcome line and cards for the owner's screens, in the app's green look (the same as Browse Campsites and the entrant home). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/OwnerHomeScreenUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun OwnerHomeScreenUI

```kotlin
fun OwnerHomeScreenUI(
    onSignOut: () -> Unit,
    onRegisterClick: () -> Unit = {},
    onMyCampsitesClick: () -> Unit = {}
)
```

The campsite owner's home screen: a welcome line and cards for the owner's
screens, in the app's green look (the same as Browse Campsites and the
entrant home). OwnerScreens decides what each card opens.

Used for US 02.01.01 (Register a Campsite) and US 02.03.01 (My Campsites).

Outstanding issues: the mockup's owner home also lists the owner's lotteries;
that part is not built yet. A replacement should keep these callbacks so the
cards still open the right screens.


**Parameters**

- `onSignOut`: called when Sign Out is pressed
- `onRegisterClick`: called when Register a Campsite is pressed
- `onMyCampsitesClick`: called when My Campsites is pressed

</details>

### OwnerNotifyEntrantsUI.kt

_No KDoc yet._ ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/OwnerNotifyEntrantsUI.kt))

### OwnerScreens.kt

Shows whichever campsite owner screen is open and moves between them: the owner home, Register Campsite (US 02.01.01, US 02.01.02), My Campsites (US 02.03.01), one campsite's details and editing them (US 02.01.04), changing its map location with LocationPickerDialog (US 02.01.03), its lottery's waitlist and winners (US 02.05.01, US 02.09.01) and Create Lottery (US 02.04.01, US 02.04.03, US 02.04.04, US 02.04.05, US 02.04.07). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/OwnerScreens.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun OwnerScreens

```kotlin
fun OwnerScreens(ownerId: String, onSignOut: () -> Unit)
```

Shows whichever campsite owner screen is open and moves between them: the
owner home, Register Campsite (US 02.01.01, US 02.01.02), My Campsites
(US 02.03.01), one campsite's details and editing them (US 02.01.04), changing its map
location with LocationPickerDialog (US 02.01.03), its lottery's
waitlist and winners (US 02.05.01, US 02.09.01) and Create Lottery
(US 02.04.01, US 02.04.03, US 02.04.04, US 02.04.05, US 02.04.07).

It works like AuthGate: one variable holds the name of the open screen, and
each screen gets callbacks that change it. The back arrows and the phone's
back button go one step back, as ownerBackTarget says.

Outstanding issues: which screen is open is kept in memory only, so turning
the phone or restarting the app returns to the owner home.


**Parameters**

- `ownerId`: user id of the signed in owner; saved on new campsites and used to load My Campsites
- `onSignOut`: called when the owner presses Sign Out on the owner home

#### fun ownerBackTarget

```kotlin
fun ownerBackTarget(screen: String): String
```

Says which owner screen the back arrow or the phone's back button leads to.
Details goes back to My Campsites, the waitlist, Create Lottery, the
lottery's campsites and Edit go back to details, and everything else goes
back to the owner home.


**Parameters**

- `screen`: the name of the screen that is open now

**Returns**

- the name of the screen to go back to

</details>

### RegisterCampsiteScreen.kt

Register Campsite screen for the campsite owner (US 02.01.01, US 02.01.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/RegisterCampsiteScreen.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun RegisterCampsiteScreen

```kotlin
fun RegisterCampsiteScreen(
    ownerId: String = "",
    onBackClick: (() -> Unit)? = null,
    existing: CampsiteModel? = null,
    onSaved: (CampsiteModel) -> Unit = {}
)
```

Register Campsite screen for the campsite owner (US 02.01.01, US 02.01.02).
The owner fills in the campsite's details and presses Save. CampsiteForm
checks what was typed and builds a CampsiteModel, then CampsiteRepository
stores it in Firestore so entrants can find it.

The campsite's map location is chosen by dropping a pin on a Google Map in
LocationPickerDialog. It is optional: a campsite saved without a pin shows
"No location yet" on its details.

Outstanding issues: the Upload button from the mockup is not built yet, so
no image is saved. The ownerId has to be passed in by the screen that
opens this one (the owner home screen).

The screen uses the app's green look from Browse Campsites: a white title
with a back arrow, the boxes in a white panel, and a white Save button.

The same screen edits a saved campsite (US 02.01.04): pass it as existing,
and the boxes start filled in with its details, the title says
"Edit Campsite", and Save updates it instead of making a new one.


**Parameters**

- `ownerId`: user id of the signed in campsite owner; saving is refused if blank
- `onBackClick`: called when the back arrow is pressed; null shows no arrow
- `existing`: the campsite to edit, or null to register a new one
- `onSaved`: called with the saved campsite after an edit is saved

</details>

### RegisteredCampsitesScreen.kt

Registered Campsites screen for the campsite owner (US 02.03.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/RegisteredCampsitesScreen.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun RegisteredCampsitesScreen

```kotlin
fun RegisteredCampsitesScreen(ownerId: String = "", onCampsiteClick: (CampsiteModel) -> Unit = {})
```

Registered Campsites screen for the campsite owner (US 02.03.01).
Loads the owner's campsites from Firestore with CampsiteRepository and
shows them with RegisteredCampsitesList.

Outstanding issues: there is no loading message, so the screen looks empty
until Firestore answers. The + button from the mockup is not built yet.
The ownerId has to be passed in by the screen that opens this one.


**Parameters**

- `ownerId`: user id of the signed in campsite owner
- `onCampsiteClick`: called with the campsite the owner taps; the screen that shows this list decides what opens (OwnerScreens opens its details)

#### fun RegisteredCampsitesList

```kotlin
fun RegisteredCampsitesList(
    campsites: List<CampsiteModel>,
    onCampsiteClick: (CampsiteModel) -> Unit = {}
)
```

Draws the title and one card for each campsite in the list.
If the list is empty it shows a short message instead.
It does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `campsites`: the owner's campsites to show
- `onCampsiteClick`: called with the campsite whose card is tapped

</details>

### SignUpScreenUI.kt

The campsite owner sign-up screen: the CamperMax logo, then a white panel with first name, last name, email and password, on the app's green (the same look as Browse Campsites). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/SignUpScreenUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun SignUpScreen

```kotlin
fun SignUpScreen (onSignUpSuccess: () -> Unit = {}, onBackClick: (() -> Unit)? = null)
```

The campsite owner sign-up screen: the CamperMax logo, then a white panel
with first name, last name, email and password, on the app's green (the
same look as Browse Campsites). Creates the owner's account through FirebaseSecurity.ownerAuth
and saves an Owner profile (role "owner") in the Firestore "Users"
collection.

**AI assistance (Varun Talwar):**
- OpenAI ChatGPT was used for the title text style. (On 2026-11-05 that
```
  title was replaced by the CamperMax logo.)
```
- Creating the owner's Firebase account and its listeners was implemented with
```
  OpenAI ChatGPT on 2026-10-24. Prompt: "Provide the firebase syntax for
  creating a user and aslo how to add listeners"
```

Outstanding issues: the boxes are not checked before sending (e.g. blank
names), and if saving the profile to Firestore fails no message is shown.


**Parameters**

- `onSignUpSuccess`: called once the account and profile are saved
- `onBackClick`: called when the back arrow is pressed; null shows no arrow

</details>

### WelcomeScreen.kt

The first screen of the app: the CamperMax logo, then a choice to continue as an Entrant or as a Campsite Owner. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/WelcomeScreen.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun WelcomeScreen

```kotlin
fun WelcomeScreen(onEntrantClick: () -> Unit, onOwnerClick: () -> Unit)
```

The first screen of the app: the CamperMax logo, then a choice to continue
as an Entrant or as a Campsite Owner. AuthGate decides what each button does.

**AI assistance (Varun Talwar):** OpenAI ChatGPT was used for the button click
handling on 2026-10-24. Prompt: "how can improve my code to have click"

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
