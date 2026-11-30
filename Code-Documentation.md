# Code Documentation

Documentation for all 115 Kotlin source files in the app (505 documented classes, functions and properties), taken from the KDoc comments in the code. This page is rebuilt automatically on every push to `main` by `.github/workflows/wiki-code-docs.yml`, so it always matches the current code. To change it, edit the comments in the code, not this page.

The same documentation as a full Dokka website: **https://cmput301f26vector.github.io/vector-grid/**

## Contents

- [Models and logic](#models-and-logic)
  - [ActiveReservationsTab.kt](#activereservationstabkt): Displays the entrant's active reservations (US 01.06.01) and, under them, the past ones (US 01.06.02).
  - [Admin.kt](#adminkt): An administrator account, who can look after every entrant, owner, campsite and uploaded image in the app (planned from the CRC cards).
  - [AdminAccess.kt](#adminaccesskt): The answer to "may this account open the admin screens?" (US 03.11.01).
  - [AdminProfile.kt](#adminprofilekt): Any account on the admin's list of profiles (US 03.05.01).
  - [AdminRemoval.kt](#adminremovalkt): Works out how lotteries change when an admin removes campsites (US 03.01.01, 03.07.01).
  - [AllCampsites.kt](#allcampsiteskt): A list of every campsite in the app, used by `Admin`.
  - [AllEntrants.kt](#allentrantskt): A list of every entrant profile in the app, used by `Admin`.
  - [AllOwners.kt](#allownerskt): A list of every campsite owner in the app, used by `Admin`.
  - [AppPolicyAndGuidelines.kt](#apppolicyandguidelineskt): Default rules and policies for campsites when an owner has not specified custom rules.
  - [BookCampsiteDialog.kt](#bookcampsitedialogkt): US 01.04.02 - Displays the booking details before the entrant confirms their reservation.
  - [BookingRules.kt](#bookingruleskt): Decides which days a winner can reserve and says why a booking can't go on yet (US 01.04.01, 01.05.01, 02.11.01).
  - [CampermaxLogo.kt](#campermaxlogokt): Dark navy background.
  - [CampSearch.kt](#campsearchkt): Provides search and filtering functionality for campsite listings.
  - [CampsiteForm.kt](#campsiteformkt): Everything the owner has typed on the Register Campsite screen (US 02.01.01, US 02.01.02).
  - [CampsiteImageUploader.kt](#campsiteimageuploaderkt): Uploads a campsite's optional image to Firebase Storage (US 02.01.02).
  - [CampsiteMapPreview.kt](#campsitemappreviewkt): Centre of Alberta, where maps start when there is no pin yet.
  - [CampsiteModel.kt](#campsitemodelkt): Model for one campsite listing.
  - [CampsiteSelectionDialog.kt](#campsiteselectiondialogkt): US 01.04.02 - Allows a lottery winner to view all campsites and select one to check availability.
  - [CancellationConfirmationDialog.kt](#cancellationconfirmationdialogkt): Confirms reservation cancellation (US 01.07.01).
  - [ComposeMessageComponent.kt](#composemessagecomponentkt): A box where the entrant or the campsite owner writes a message about a reservation, with a Send button (US 01.14.01, 02.12.01).
  - [DateAvailability.kt](#dateavailabilitykt): Checks whether a selected date range is available.
  - [DeviceLocation.kt](#devicelocationkt): The answer to "where is this phone?" (WOW factor: Map view).
  - [EntrantNotification.kt](#entrantnotificationkt): A notification saved in the Firestore "notifications" collection.
  - [EntrantProfile.kt](#entrantprofilekt): An entrant's profile, saved in the Firestore "Users" collection under their user id (see EntrantAuthManager).
  - [GoogleMapsLinks.kt](#googlemapslinkskt): Opens the Google Maps app for things this app doesn't build by itself: directions to a campsite, and showing its pin in Google Maps (US 01.01.05, 02.01.04).
  - [ImageAdmin.kt](#imageadminkt): One uploaded image on the admin's image list (US 03.03.01, 03.06.01), and where the link to it is saved.
  - [LocationPickerDialog.kt](#locationpickerdialogkt): The map the picker draws: a function given the current pin (or null) and a callback for when the owner picks a new point.
  - [Lottery.kt](#lotterykt): Model for a campsite lottery.
  - [LotteryResultNotification.kt](#lotteryresultnotificationkt): A message telling an entrant how a lottery draw went for them: they won, or they weren't selected (US 02.05.01, and the start of US 01.03.01 and US 01.03.02).
  - [LotteryResultsTab.kt](#lotteryresultstabkt): The Lottery tab of My Reservations & Entries: the entrant's draw results (US 02.05.01).
  - [LotterySettingsForm.kt](#lotterysettingsformkt): What the owner has entered in LotterySettingsForm, before it becomes a Lottery.
  - [Message.kt](#messagekt): One message between an entrant and the campsite owner about a reservation (US 01.14.01, 02.12.01).
  - [NearbyCampsites.kt](#nearbycampsiteskt): A campsite and how far it is from the entrant (WOW factor: Map view).
  - [NotificationSendingServices.kt](#notificationsendingserviceskt): Sends an owner's notification to everyone on a lottery's waitlist (US 02.10.01).
  - [Owner.kt](#ownerkt): A campsite owner's account details, saved in the Firestore "Users" collection when they sign up (see SignUpScreen).
  - [OwnerAccess.kt](#owneraccesskt): Signs campsite owners in and makes their accounts.
  - [PhoneNotifier.kt](#phonenotifierkt): Shows notifications as pop-ups on the phone, like "You won the lottery!".
  - [ProfileValidator.kt](#profilevalidatorkt): Checks the entrant's profile details before they are saved.
  - [QrImageReader.kt](#qrimagereaderkt): Finds the QR code in a picture, so an entrant can import a screenshot or photo of a campsite's code instead of using the camera (US 02.02.01).
  - [RatingSection.kt](#ratingsectionkt): The rating part of the entrant's campsite details (US 01.13.01).
  - [Reservation.kt](#reservationkt): A lottery winner's reservation: the campsite and the nights they picked (US 02.04.04, and the start of US 01.04.01).
  - [ReservationConfirmationDialog.kt](#reservationconfirmationdialogkt): Displays successful reservation details (US 01.05.01).
  - [ReservationCsv.kt](#reservationcsvkt): Makes the text for a CSV file with the entrant's reservations, so they can download it and open it in Excel or Google Sheets.
  - [ReverseGeocoder.kt](#reversegeocoderkt): Turns a dropped map pin into a readable place name, such as "Banff, Alberta", for the location picker (US 02.01.02).
  - [Review.kt](#reviewkt): A review an entrant writes for a campsite (US 01.13.02).
  - [ReviewSection.kt](#reviewsectionkt): The review part of the entrant's campsite details screen (US 01.13.02).
- [Firebase and data access](#firebase-and-data-access)
  - [AdminLotteryRepository.kt](#adminlotteryrepositorykt): Lets the admin load every lottery and draw one now (US 02.05.01).
  - [AdminRatingRepository.kt](#adminratingrepositorykt): Lets the admin load campsites and remove one rating from a campsite (US 03.09.01).
  - [AdminRepository.kt](#adminrepositorykt): Loads and removes campsites, profiles and images for the admin screens, using the admin session (FirebaseSecurity.adminDB and adminStorage).
  - [AdminReviewRepository.kt](#adminreviewrepositorykt): Lets the admin load and delete entrant reviews (US 03.10.01).
  - [CampsiteFirebaseMessagingService.kt](#campsitefirebasemessagingservicekt): Firebase notification service.
  - [CampsiteRepository.kt](#campsiterepositorykt): Saves and loads campsites in the Firestore "campsites" collection.
  - [EntrantAuthManager.kt](#entrantauthmanagerkt): Signs entrants in with their device, with no username or password (Firebase anonymous sign-in), and makes sure each entrant has a profile in the Firestore "Users" collection with role "entrant".
  - [FirebaseSecurity.kt](#firebasesecuritykt): The app's Firebase connections, shared by every screen.
  - [LotteryRepository.kt](#lotteryrepositorykt): Saves and loads lotteries in the Firestore "lotteries" collection.
  - [MessageRepository.kt](#messagerepositorykt): Saves messages between entrants and campsite owners in the Firestore "messages" collection (US 01.14.01, 02.12.01).
  - [NotificationRepository.kt](#notificationrepositorykt): Saves and loads notifications in the Firestore "notifications" collection.
  - [RatingRepository.kt](#ratingrepositorykt): Lets an entrant rate a campsite they stayed at (US 01.13.01).
  - [ReservationRepository.kt](#reservationrepositorykt): Saves and loads lottery winners' reservations in the Firestore "reservations" collection (US 02.04.04), and loads the draw notifications for an entrant from the "notifications" collection (US 02.05.01).
  - [ReviewRepository.kt](#reviewrepositorykt): Saves reviews in the Firestore "reviews" collection (US 01.13.02).
- [Screens and UI](#screens-and-ui)
  - [AdminHomeScreen.kt](#adminhomescreenkt): Admin home: cards for every admin screen, and for using the app as an entrant or a campsite owner with the admin's own account (US 03.11.01), in the same green look as the entrant and owner homes.
  - [AdminLoginUI.kt](#adminloginuikt): Admin login screen.
  - [AdminLotteriesScreen.kt](#adminlotteriesscreenkt): Admin screen that lists every lottery and lets the admin draw one now (US 02.05.01).
  - [AdminProfilesScreen.kt](#adminprofilesscreenkt): Admin screen that lists every profile with its role; pressing one opens its details (US 03.05.01).
  - [AdminRatingsScreen.kt](#adminratingsscreenkt): Admin screen that shows the ratings of every campsite and lets the admin remove one rating (US 03.09.01).
  - [AdminReviewsScreen.kt](#adminreviewsscreenkt): Admin screen that lists every review and lets the admin remove one (US 03.10.01).
  - [AdminScreenStyle.kt](#adminscreenstylekt): _No KDoc yet._
  - [AppScreenStyle.kt](#appscreenstylekt): _No KDoc yet._
  - [AuthGate.kt](#authgatekt): Decides which screen to show, starting with WelcomeScreen
  - [BookedDatesScreen.kt](#bookeddatesscreenkt): Booked dates screen for one of the owner's campsites (US 02.06.01).
  - [BrowseCampsitesScreenUI.kt](#browsecampsitesscreenuikt): Displays campsite listings with search and filtering.
  - [CampsiteCardForListUI.kt](#campsitecardforlistuikt): One campsite on the admin's campsite list, with a delete button that asks first.
  - [CampsiteDetailedView.kt](#campsitedetailedviewkt): The full campsite details screen, styled like the mockup: a green "Details" header with a back arrow, then a card with the campsite's rating, name, location, the photo (when there is one), a Google Map with the campsite's pin (with Directions and Open in Google Maps buttons), rating, description, services, price per night, a calendar and a Join lottery / Join waitlist button.
  - [CampsiteDetailsActivity.kt](#campsitedetailsactivitykt): Opens one campsite's details in its own screen.
  - [CampsiteListUI.kt](#campsitelistuikt): The admin's list of every campsite, where one can be deleted.
  - [CampsiteMapScreen.kt](#campsitemapscreenkt): Shown before the entrant has allowed the app to use their location.
  - [CampsiteQrScreen.kt](#campsiteqrscreenkt): QR code screen for one of the owner's campsites (US 02.02.01).
  - [CampsiteSummaryView.kt](#campsitesummaryviewkt): The campsite summary card: name, rating, campground and location, number of guests, price, available dates and, when there is one, the open lottery (US 01.01.03, US 01.01.04).
  - [CampsiteView.kt](#campsiteviewkt): Shows a campsite's rating as stars on the details card: the average of the entrants' ratings (US 01.01.04), the same number the summary card shows.
  - [CreateLotteryScreen.kt](#createlotteryscreenkt): Create Lottery screen for one of the owner's campsites (US 02.04.01).
  - [EditLotteryScreen.kt](#editlotteryscreenkt): Edit Lottery screen for one of the owner's campsites (US 02.04.06).
  - [EntrantCardForListUI.kt](#entrantcardforlistuikt): One entrant on the admin's list, with a delete button that asks first.
  - [EntrantHomeScreenClass.kt](#entranthomescreenclasskt): Screen opened by "Create Account" on the owner login screen.
  - [EntrantHomeScreenUI.kt](#entranthomescreenuikt): Displays the entrant home screen.
  - [EntrantProfileActivity.kt](#entrantprofileactivitykt): Opens the entrant's My Profile page (EntrantProfileScreen).
  - [EntrantProfileScreen.kt](#entrantprofilescreenkt): The entrant's profile page, opened by the profile icon on the home screen.
  - [ImagesListUI.kt](#imageslistuikt): The admin's list of every uploaded campsite and profile image, where one can be deleted.
  - [LoginScreenUI.kt](#loginscreenuikt): The campsite owner login screen: the CamperMax logo, then a white panel with email and password, SIGN IN and Create Account, on the app's green (the same look as Browse Campsites).
  - [LotteryCampsitesScreen.kt](#lotterycampsitesscreenkt): Loads the newest lottery for a campsite and the names of its campsites, and lets the owner remove one before registration opens (US 02.04.02).
  - [LotteryEntrantsScreen.kt](#lotteryentrantsscreenkt): Loads every lottery for a campsite and shows the newest one first; when the campsite has more than one, the owner can pick which to see (US 02.09.01).
  - [LotteryUI.kt](#lotteryuikt): The lottery part of the entrant's campsite details screen.
  - [MainActivity.kt](#mainactivitykt): The screen the app opens on.
  - [MessagingScreen.kt](#messagingscreenkt): The messages about one reservation, oldest first, with a box to write another (US 01.14.01, 02.12.01).
  - [MyEntriesActivity.kt](#myentriesactivitykt): Opens the "My Reservations & Entries" screen (MyEntriesScreen).
  - [MyEntriesScreen.kt](#myentriesscreenkt): The "My Reservations & Entries" screen from our mockups (entrant screen 9).
  - [NotificationLogsUI.kt](#notificationlogsuikt): The admin's log screens, opened from the admin home screen.
  - [NotificationsActivity.kt](#notificationsactivitykt): Opens the Notifications screen (NotificationsScreen).
  - [NotificationsScreen.kt](#notificationsscreenkt): The entrant's Notifications screen.
  - [OwnerCardUIforList.kt](#ownercarduiforlistkt): One owner on the admin's list, with a delete button that asks first.
  - [OwnerHomeScreenUI.kt](#ownerhomescreenuikt): The campsite owner's home screen: a welcome line and cards for the owner's screens, in the app's green look (the same as Browse Campsites and the entrant home).
  - [OwnerNotificationLogScreen.kt](#ownernotificationlogscreenkt): The list of notifications an owner has sent, opened from the owner home screen (US 02.10.02).
  - [OwnerNotifyEntrantsScreen.kt](#ownernotifyentrantsscreenkt): Screen where the owner writes a notification to everyone on a lottery's waitlist (US 02.10.01).
  - [OwnerProfileListUI.kt](#ownerprofilelistuikt): The admin's list of campsite owners, where one can be deleted.
  - [OwnerReservationsScreen.kt](#ownerreservationsscreenkt): Reservations screen for the campsite owner, with three tabs
  - [OwnerScreens.kt](#ownerscreenskt): Shows whichever campsite owner screen is open and moves between them: the owner home, Register Campsite (US 02.01.01, US 02.01.02), My Campsites (US 02.03.01), one campsite's details and editing them (US 02.01.04), changing its map location with LocationPickerDialog (US 02.01.03), its lottery's waitlist and winners (US 02.05.01, US 02.09.01) and Create Lottery (US 02.04.01, US 02.04.03, US 02.04.04, US 02.04.05, US 02.04.07).
  - [profilesListUI.kt](#profileslistuikt): The admin's list of entrants, where one can be deleted.
  - [RegisterCampsiteScreen.kt](#registercampsitescreenkt): Register Campsite screen for the campsite owner (US 02.01.01, US 02.01.02).
  - [RegisteredCampsitesScreen.kt](#registeredcampsitesscreenkt): Registered Campsites screen for the campsite owner (US 02.03.01).
  - [ScanQrActivity.kt](#scanqractivitykt): Shows ScanQrScreen in its own screen, opened from the entrant home, and opens CampsiteDetailsActivity for the scanned campsite (US 02.02.01, US 01.12.01).
  - [ScanQrScreen.kt](#scanqrscreenkt): Lets an entrant open a campsite from its QR code (US 02.02.01, US 01.12.01), either with the camera or by importing a picture of the code.
  - [SignUpScreenUI.kt](#signupscreenuikt): The campsite owner sign-up screen: the CamperMax logo, then a white panel with first name, last name, email and password, on the app's green (the same look as Browse Campsites).
  - [WelcomeScreen.kt](#welcomescreenkt): The first screen of the app: the CamperMax logo, then a choice to continue as an Entrant, a Campsite Owner or an Admin.
- [Theme](#theme)
  - [Color.kt](#colorkt): Main colour for dark mode (Android Studio default).
  - [Theme.kt](#themekt): The app's Material 3 theme, wrapped around every screen in MainActivity.
  - [Type.kt](#typekt): The app's text styles, used by Project_halfwayTheme.

---

## Models and logic

_Classes that hold the app's data and rules. They have no screens._

### ActiveReservationsTab.kt

Displays the entrant's active reservations (US 01.06.01) and, under them, the past ones (US 01.06.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ActiveReservationsTab.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### fun ActiveReservationsTab

```kotlin
fun ActiveReservationsTab(
    entrantId: String = FirebaseSecurity.auth.currentUser?.uid ?: "",
    loadReservations: (String, (List<Reservation>) -> Unit) -> Unit = { id,
    onResult -> ReservationRepository.getForEntrant(id, onResult) },
    loadCampsite: (String, (CampsiteModel) -> Unit) -> Unit = { id,
    onResult -> CampsiteRepository.getById(id, onResult = onResult) },
    cancel: (String, String, (Boolean) -> Unit) -> Unit = { id,
    entrant,
    onDone -> ReservationRepository.cancelReservation(id, entrant, onDone) }
)
```

Displays the entrant's active reservations (US 01.06.01) and, under them, the past
ones (US 01.06.02). Each opens its details, and an active one can be cancelled
(US 01.07.01).

Outstanding issues: None known.


**Parameters**

- `entrantId`: the signed in entrant's id, or "" if nobody is signed in
- `loadReservations`: loads the entrant's reservations; Firestore by default, replaced in tests
- `loadCampsite`: loads one campsite; Firestore by default, replaced in tests
- `cancel`: cancels a reservation (its id and the entrant's) and says whether it worked; Firestore by default, replaced in tests

#### fun ActiveReservationCard

```kotlin
fun ActiveReservationCard(
    reservation: Reservation,
    campsiteName: String,
    campsiteLocation: String = "",
    onCancel: () -> Unit,
    onViewDetails: () -> Unit = {}
)
```

Card displaying an active reservation with quick actions to view details or cancel.

- Shows the campsite name, optional location, start/end dates, guest count, and
```
  formatted total cost (when greater than zero).
```
- Provides a "View details" outlined button and a "Cancel" button, and opens
```
  reservation details when the card itself is tapped.
```


**Parameters**

- `reservation`: the active Reservation to display
- `campsiteName`: the display name of the reserved campsite
- `campsiteLocation`: optional location text for the campsite
- `onCancel`: called when the user taps the "Cancel" button
- `onViewDetails`: called when the card or "View details" button is pressed

#### fun PastReservationCard

```kotlin
fun PastReservationCard(
    reservation: Reservation,
    campsiteName: String,
    campsiteLocation: String,
    onViewDetails: () -> Unit = {}
)
```

Card displaying a past reservation for an entrant.

- Shows the campsite name, location, stay date range, optional guest count, and
```
  formatted total cost (when greater than zero).
```
- Includes a "View details" button and supports tapping the card to inspect full
```
  reservation and campsite information.
```


**Parameters**

- `reservation`: the completed Reservation to display
- `campsiteName`: the display name of the reserved campsite
- `campsiteLocation`: the location text for the campsite
- `onViewDetails`: called when the card or "View details" button is pressed

#### fun ReservationDetails

```kotlin
fun ReservationDetails(
    reservation: Reservation,
    campsiteName: String,
    campsiteLocation: String,
    campsite: CampsiteModel? = null,
    onDismiss: () -> Unit,
    onCancel: (() -> Unit)? = null
)
```

Dialog displaying full details of a reservation and its associated campsite.

- Shows campsite name, optional location, and campground name (when available),
```
  followed by check-in/check-out dates, guest count, total cost, and rules agreement.
```
- Also displays site type, amenities/services,
```
  nightly price, description, and campsite rules in a scrollable container.
```
- Always provides a "Close" button, and optionally shows a "Cancel reservation"
```
  action when onCancel.
```


**Parameters**

- `reservation`: the Reservation whose booking details are shown
- `campsiteName`: the display name of the reserved campsite
- `campsiteLocation`: location string for the campsite
- `campsite`: optional CampsiteModel supplying extra site specs, pricing, and rules
- `onDismiss`: called when the dialog is dismissed or "Close" is pressed
- `onCancel`: optional callback shown as "Cancel reservation" when cancellation is available

</details>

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

Not used by any screen; admins sign in with Firebase Authentication (see AdminAccess).

Outstanding issues: None known.


**Properties**

- `Name`: the admin's name
- `Password`: the admin's password
- `EmailAddress`: the admin's email address
- `profilePicURL`: link to the admin's profile picture
- `allEntrants`: every entrant profile the admin can manage
- `allOwnersClass`: every campsite owner the admin can manage
- `allCampsitesClass`: every campsite the admin can manage

</details>

### AdminAccess.kt

The answer to "may this account open the admin screens?" (US 03.11.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminAccess.kt))

<details>
<summary>Show details (11 documented declarations)</summary>

#### enum class AdminCheck

```kotlin
enum class AdminCheck
```

The answer to "may this account open the admin screens?" (US 03.11.01).

#### object AdminAccess

```kotlin
object AdminAccess
```

Decides who is an admin, and lets an admin use the entrant and campsite
owner screens with their admin account (US 03.11.01).

How the role check works:
1. The admin signs in with email and password on the admin login screen
```
   (FirebaseSecurity.adminAuth).
```
2. checkRole reads that account's document in the Firestore "Users"
```
   collection, from the server so an old saved copy can't be used.
```
3. Only the exact role "admin" opens the admin home. Any other role, a
```
   missing profile, or a failed read signs the account out again and shows
   a message (signInAsAdmin). Owners have role "owner" and entrants have
   role "entrant", so neither can see the admin features.
```

How an admin acts as an entrant or an owner: the app has three Firebase
sessions (see FirebaseSecurity). While actingAsUser is true, the entrant and
owner sessions both give back the admin's session, so every screen works
unchanged with the admin's own user id. It is only on between startActing
and stopActing, and the phone's own entrant login is never touched.

An admin is made by setting role "admin" on the account's "Users" document in the Firebase
console.

Outstanding issues: the check runs on the phone, so the Firestore security rules must enforce
the role too.

##### val ROLE_ADMIN

```kotlin
const val ROLE_ADMIN
```

The role an admin's "Users" document must have.

##### var actingAsUser

```kotlin
var actingAsUser: Boolean
```

True while an admin is using the entrant or owner screens.

##### fun startActing

```kotlin
fun startActing()
```

Starts using the admin's session on the entrant and owner screens.

##### fun stopActing

```kotlin
fun stopActing()
```

Goes back to the normal entrant and owner sessions.

##### fun session

```kotlin
fun <T> session(normal: () -> T, admin: () -> T): T
```

Picks which session a screen gets.


**Parameters**

- `normal`: gives the entrant's or owner's own session
- `admin`: gives the admin's session

**Returns**

- the admin's session while actingAsUser, otherwise the normal one

##### fun isAdminRole

```kotlin
fun isAdminRole(role: String?): Boolean
```

Tells whether a role is the admin role.


**Parameters**

- `role`: the role in the account's profile, or null if it has none

**Returns**

- true only for exactly "admin"

##### fun checkRole

```kotlin
fun checkRole(
    uid: String?,
    loadRole: (String, (Result<String?>) -> Unit) -> Unit = ::loadRoleFromFirestore,
    onResult: (AdminCheck) -> Unit
)
```

Checks whether a signed in account is an admin.


**Parameters**

- `uid`: the account's id, or null if nobody is signed in
- `loadRole`: reads the role; gets a success with the role (or null if there is none) or a failure. Firestore by default, replaced in tests
- `onResult`: gets the answer

##### fun signInAsAdmin

```kotlin
fun signInAsAdmin(email: String, password: String, onDone: (String?) -> Unit)
```

Signs in on the admin login screen and checks the role. An account that
isn't an admin is signed out again.


**Parameters**

- `email`: the admin's email
- `password`: the admin's password
- `onDone`: gets null once the admin is in, or a message to show

##### fun messageFor

```kotlin
fun messageFor(check: AdminCheck): String?
```

The message for a check's answer.


**Parameters**

- `check`: the answer

**Returns**

- the text for the login screen, or null when the account is allowed

</details>

### AdminProfile.kt

Any account on the admin's list of profiles (US 03.05.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminProfile.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### data class AdminProfile

```kotlin
data class AdminProfile(
    val uid: String,
    val name: String,
    val email: String,
    val phone: String,
    val role: String
)
```

Any account on the admin's list of profiles (US 03.05.01).

Outstanding issues: None known.


**Properties**

- `uid`: the account's id
- `name`: the person's name, or ""
- `email`: their email, or ""
- `phone`: their phone number, or ""
- `role`: "entrant", "owner" or "admin", or "" if it isn't set

##### fun roleLabel

```kotlin
fun roleLabel(): String
```

The role to show, e.g. "Campsite owner".

##### companion object Companion

```kotlin
companion object
```

Builds profiles from Firestore.

##### fun fromMap

```kotlin
fun fromMap(uid: String, m: Map<String, Any>): AdminProfile
```

Builds a profile from a "Users" document. Missing values become "".


**Parameters**

- `uid`: the document's id
- `m`: the document's data

**Returns**

- the profile

</details>

### AdminRemoval.kt

Works out how lotteries change when an admin removes campsites (US 03.01.01, 03.07.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminRemoval.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### object AdminRemoval

```kotlin
object AdminRemoval
```

Works out how lotteries change when an admin removes campsites (US 03.01.01,
03.07.01). It has no Firestore code, so it is unit tested; AdminRepository saves
what it says.

Outstanding issues: None known.

##### fun lotteryChanges

```kotlin
fun lotteryChanges(lottery: Lottery, removed: Set<String>, now: Long): Map<String, Any>
```

The fields to change on one lottery when campsites are removed.

A lottery that is already drawn keeps its results. One that still has other
campsites goes on with those. One with none left is closed: nobody is on its
waitlist and it is never drawn.


**Parameters**

- `lottery`: the lottery
- `removed`: ids of the campsites being removed
- `now`: the current time in milliseconds

**Returns**

- field name -> new value, or an empty map if nothing changes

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

Not used by any screen; campsites are stored in Firestore through CampsiteRepository.

Outstanding issues: None known.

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

Not used by any screen; entrants are stored in the Firestore "Users" collection.

Outstanding issues: None known.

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

Not used by any screen; owners are stored in the Firestore "Users" collection.

Outstanding issues: None known.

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

Default rules and policies for campsites when an owner has not specified custom rules. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AppPolicyAndGuidelines.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### val DEFAULT_CAMPSITE_RULES

```kotlin
val DEFAULT_CAMPSITE_RULES
```

Default rules and policies for campsites when an owner has not specified custom rules.

#### fun AppPolicyAndGuidelines

```kotlin
fun AppPolicyAndGuidelines(onBack: () -> Unit)
```

The entrant's App Policy and Guidelines screen (US 01.11.01): the account,
lottery and reservation rules, opened from the entrant home. Uses the app's
green look (the same as Browse Campsites).

Outstanding issues: None known.


**Parameters**

- `onBack`: called when the back arrow, Go back or the phone's back button is pressed, to return to the entrant home

</details>

### BookCampsiteDialog.kt

US 01.04.02 - Displays the booking details before the entrant confirms their reservation. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/BookCampsiteDialog.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun BookCampsiteDialog

```kotlin
fun BookCampsiteDialog(
    campsite: CampsiteModel,
    reservation: Reservation,
    nights: Long,
    subtotal: Double,
    gst: Double,
    saving: Boolean,
    error: String,
    onBook: () -> Unit,
    onBack: () -> Unit
)
```

US 01.04.02 - Displays the booking details
before the entrant confirms their reservation.

Outstanding issues: None known.


**Parameters**

- `campsite`: the campsite being reserved
- `reservation`: the reservation that is about to be saved
- `nights`: how many nights are charged
- `subtotal`: the price before tax
- `gst`: the tax
- `saving`: true while it is being saved; turns the buttons off
- `error`: shown under the total, or "" for none
- `onBook`: called when Book now is pressed
- `onBack`: called when Back is pressed

</details>

### BookingRules.kt

Decides which days a winner can reserve and says why a booking can't go on yet (US 01.04.01, 01.05.01, 02.11.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/BookingRules.kt))

<details>
<summary>Show details (6 documented declarations)</summary>

#### object BookingRules

```kotlin
object BookingRules
```

Decides which days a winner can reserve and says why a booking can't go on yet
(US 01.04.01, 01.05.01, 02.11.01). It has no Android or Firestore code, so it is
unit tested. Days are in milliseconds at midnight UTC, as the calendar gives them.

Outstanding issues: None known.

##### val NO_FREE_DAYS

```kotlin
const val NO_FREE_DAYS
```

Shown when no day can be reserved at all.

##### fun canPick

```kotlin
fun canPick(
    lottery: Lottery,
    ranges: List<Map<String, String>>,
    reservations: List<Reservation>,
    day: Long,
    today: LocalDate
): Boolean
```

Checks whether one day can be picked.


**Parameters**

- `lottery`: the lottery that was won
- `ranges`: the dates the owner made the campsite available; empty means any
- `reservations`: the campsite's reservations
- `day`: the day
- `today`: the first day that can be reserved

**Returns**

- true if it can be picked

##### fun firstFreeDay

```kotlin
fun firstFreeDay(
    lottery: Lottery,
    ranges: List<Map<String, String>>,
    reservations: List<Reservation>,
    today: LocalDate
): Long?
```

Finds the first day that can be picked, so the calendar can open on it.


**Parameters**

- `lottery`: the lottery that was won
- `ranges`: the dates the owner made the campsite available; empty means any
- `reservations`: the campsite's reservations
- `today`: the first day that can be reserved

**Returns**

- the day, or null if there is none

##### fun dateProblem

```kotlin
fun dateProblem(
    lottery: Lottery,
    ranges: List<Map<String, String>>,
    reservations: List<Reservation>,
    start: Long?,
    end: Long?,
    today: LocalDate
): String?
```

Says what is wrong with the chosen days.


**Parameters**

- `lottery`: the lottery that was won
- `ranges`: the dates the owner made the campsite available; empty means any
- `reservations`: the campsite's reservations
- `start`: the first day, or null if it isn't chosen
- `end`: the last day, or null if it isn't chosen
- `today`: the first day that can be reserved

**Returns**

- the message, or null if the days can be reserved

##### fun guestProblem

```kotlin
fun guestProblem(guests: String, maximum: Int, rulesAgreed: Boolean): String?
```

Says what is missing after the days are chosen.


**Parameters**

- `guests`: what the entrant typed
- `maximum`: the most guests the campsite allows
- `rulesAgreed`: true if they agreed to the rules

**Returns**

- the message, or null if the booking can go on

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
<summary>Show details (9 documented declarations)</summary>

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
    val availableDates: List<Map<String, String>> = emptyList(),
    val imageUrl: String? = null,
    val rules: String = ""
)
```

Everything the owner has typed on the Register Campsite screen
(US 02.01.01, US 02.01.02).

The screen keeps each field as plain text while the owner types. This class
checks that text and turns it into a CampsiteModel. It has no Android or
Firebase code in it, so it can be unit tested on the computer.

It is also used to edit a saved campsite (US 02.01.04): fromCampsite fills
the form in, and toCampsite keeps the campsite's id, photo and ratings.

The optional campsite image (US 02.01.02) is uploaded by
CampsiteImageUploader; the form only keeps the link it gives back.
canEdit makes sure an owner only edits their own campsites (US 02.01.03).

Outstanding issues: None known.

**AI assistance (Samarth Sathya Karthik):** the imageUrl field and canEdit
were implemented using Claude AI; Samarth tested them and checked that they work.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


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
- `imageUrl`: link to the uploaded campsite image (US 02.01.02), "" for no image, or null to keep whatever image the campsite already has
- `rules`: the campsite's rules and policies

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

##### fun canEdit

```kotlin
fun canEdit(campsite: CampsiteModel, ownerId: String): Boolean
```

Tells whether an owner may edit a campsite (US 02.01.03): only the
owner who registered it can.


**Parameters**

- `campsite`: the campsite to edit
- `ownerId`: user id of the signed in owner

**Returns**

- true if ownerId is not blank and is the campsite's owner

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

### CampsiteImageUploader.kt

Uploads a campsite's optional image to Firebase Storage (US 02.01.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteImageUploader.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### object CampsiteImageUploader

```kotlin
object CampsiteImageUploader
```

Uploads a campsite's optional image to Firebase Storage (US 02.01.02).

The owner picks a picture on the Register / Edit Campsite screen. This puts
it in Storage at campsite_images/<ownerId>/<time>.jpg, signed in as the
owner, and gives back a download link. The link is saved in the campsite's
imageUrl, and CampsiteImage shows it to entrants on the details screen.

Not used by any screen. It needs Firebase Storage, which needs the Blaze plan.

Outstanding issues: None known.

**AI assistance (Samarth Sathya Karthik):** this code was implemented using
Claude AI; Samarth tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

##### fun pathFor

```kotlin
fun pathFor(ownerId: String, time: Long): String
```

Where in Storage an owner's picture goes. The time in the name keeps
every upload separate, so a new picture never overwrites an old one.


**Parameters**

- `ownerId`: user id of the signed in owner
- `time`: the current time in milliseconds

**Returns**

- e.g. "campsite_images/owner1/1767225600000.jpg"

##### fun upload

```kotlin
fun upload(picture: Uri, ownerId: String, onDone: (String?) -> Unit)
```

Uploads one picture and gets its download link.


**Parameters**

- `picture`: the picture the owner picked on the phone
- `ownerId`: user id of the signed in owner
- `onDone`: gets the download link, or null if the upload failed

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
<summary>Show details (24 documented declarations)</summary>

#### class CampsiteModel

```kotlin
class CampsiteModel (private val campsiteName : String, private val campgroundName : String, private val location : String, private val longitude: Double, private val latitude: Double, private val occupancy: Int, private val userRating: Double = 0.0, private val description: String, private val imageUrl : String, private val id: String = "", private val ownerId: String = "", private val type: String = "", private val services: List<String> = emptyList(), private val pricePerNight: Double = 0.0, private val availableDateRanges: List<Map<String, String>> = emptyList(), private val tags: List<String> = emptyList(),
```

Model for one campsite listing.
Holds the campsite's data, read through the getter functions.
Latitude and longitude come from the pin the owner drops on a Google Map
(US 02.01.02); both are 0.0 when there is no pin (see hasMapLocation).
Saving and loading is done in CampsiteRepository.

Outstanding issues: None known.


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

##### fun getRules

```kotlin
fun getRules(): String
```

Returns the campsite's custom rules if set by the owner,
otherwise returns the app's default campsite rules.

##### fun getFinalRules

```kotlin
fun getFinalRules(): String
```

Returns the rules the owner typed, or "" if they typed none. Used for saving and editing.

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

### CampsiteSelectionDialog.kt

US 01.04.02 - Allows a lottery winner to view all campsites and select one to check availability. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteSelectionDialog.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun CampsiteSelectionDialog

```kotlin
fun CampsiteSelectionDialog(
    campsiteIds: List<String>,
    onSelect: (String) -> Unit,
    onDismiss: () -> Unit
)
```

US 01.04.02 - Allows a lottery winner to view
all campsites and select one to check availability.

Outstanding issues: None known.


**Parameters**

- `campsiteIds`: the lottery's campsites
- `onSelect`: called with the chosen campsite's id
- `onDismiss`: called when Back is pressed

</details>

### CancellationConfirmationDialog.kt

Confirms reservation cancellation (US 01.07.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CancellationConfirmationDialog.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun CancellationConfirmationDialog

```kotlin
fun CancellationConfirmationDialog(
    campsiteName: String,
    onConfirm: () -> Unit,
    onDismiss: () -> Unit
)
```

Confirms reservation cancellation (US 01.07.01).

Outstanding issues: None known.


**Parameters**

- `campsiteName`: the reserved campsite's name
- `onConfirm`: called when Cancel reservation is pressed
- `onDismiss`: called when Keep reservation is pressed

</details>

### ComposeMessageComponent.kt

A box where the entrant or the campsite owner writes a message about a reservation, with a Send button (US 01.14.01, 02.12.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ComposeMessageComponent.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun ComposeMessageComponent

```kotlin
fun ComposeMessageComponent(
    reservationId: String,
    isOwner: Boolean,
    senderId: String = if (isOwner) reservationId else FirebaseSecurity.auth.currentUser?.uid ?: "",
    send: (Message, (Boolean) -> Unit) -> Unit = { message,
    onDone -> MessageRepository.save(message, if (isOwner) FirebaseSecurity.ownerDb else FirebaseSecurity.db, onDone) }
)
```

A box where the entrant or the campsite owner writes a message about a
reservation, with a Send button (US 01.14.01, 02.12.01).

`senderId` and `send` have defaults that use Firebase, so tests can pass fakes.

Outstanding issues: None known.


**Parameters**

- `reservationId`: the reservation the message is about
- `isOwner`: true when the campsite owner is writing
- `senderId`: who is writing: the reservation's id for an owner, or the signed-in entrant's id
- `send`: saves the message and reports true or false when it is done

</details>

### DateAvailability.kt

Checks whether a selected date range is available. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/DateAvailability.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### fun isDateRangeAvailable

```kotlin
fun isDateRangeAvailable(
    startDate: String,
    endDate: String,
    reservations: List<Reservation>
): Boolean
```

Checks whether a selected date range is available.
US 01.04.01

Cancelled and rejected reservations do not block dates.
Start and end dates are inclusive.

Only looks at reservations; isOfferedByOwner looks at the owner's dates.

Outstanding issues: None known.


**Parameters**

- `startDate`: first day of the stay, as YYYY-MM-DD
- `endDate`: last day of the stay, as YYYY-MM-DD
- `reservations`: the campsite's reservations

**Returns**

- true if no reservation overlaps the stay; false if it ends before it starts

#### fun isOfferedByOwner

```kotlin
fun isOfferedByOwner(startDate: String, endDate: String, ranges: List<Map<String, String>>): Boolean
```

Checks that the owner made the campsite available for every day of a stay (US 01.04.01).
A campsite whose owner set no dates is available on any day.


**Parameters**

- `startDate`: first day of the stay, as YYYY-MM-DD
- `endDate`: last day of the stay, as YYYY-MM-DD
- `ranges`: the campsite's available dates, each with "start" and "end"

**Returns**

- true if every day is inside one of the ranges; false if the stay ends before it starts

#### fun isBlockedBy

```kotlin
fun isBlockedBy(wanted: Reservation, others: List<Reservation>): Boolean
```

Says whether another reservation stops this one from being made (US 01.04.01).
Used right before saving and again right after.


**Parameters**

- `wanted`: the reservation being made
- `others`: reservations at the same campsite, or by the same entrant

**Returns**

- true if one that isn't called off overlaps it at the same campsite, or already uses the entrant's win in the same lottery

</details>

### DeviceLocation.kt

The answer to "where is this phone?" (WOW factor: Map view). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/DeviceLocation.kt))

<details>
<summary>Show details (8 documented declarations)</summary>

#### interface LocationResult

```kotlin
sealed interface LocationResult
```

The answer to "where is this phone?" (WOW factor: Map view).

##### data class Found

```kotlin
data class Found(val latitude: Double, val longitude: Double) : LocationResult
```

The phone's position.


**Properties**

- `latitude`: its latitude
- `longitude`: its longitude

##### object TurnedOff

```kotlin
data object TurnedOff : LocationResult
```

Location is turned off in the phone's settings.

##### object NotFound

```kotlin
data object NotFound : LocationResult
```

Location is on, but no position came in time.

#### object DeviceLocation

```kotlin
object DeviceLocation
```

Gets the phone's position from Android's own location service (WOW factor: Map view).
The position is only given to the caller; it is never saved or sent to Firebase.

Outstanding issues: None known.

##### val PERMISSIONS

```kotlin
val PERMISSIONS
```

The permissions to ask for. Android lets the entrant allow only the approximate one.

##### fun hasPermission

```kotlin
fun hasPermission(context: Context): Boolean
```

Says whether the app may use the location, precise or approximate.


**Parameters**

- `context`: the screen that wants it

**Returns**

- true if either permission is allowed

##### fun find

```kotlin
fun find(context: Context, onResult: (LocationResult) -> Unit): () -> Unit
```

Finds the phone's position once. Call it only when hasPermission is true.


**Parameters**

- `context`: the screen that wants it
- `onResult`: gets the position or why there is none, on the main thread

**Returns**

- call it to stop looking, for example when the screen closes

</details>

### EntrantNotification.kt

A notification saved in the Firestore "notifications" collection. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantNotification.kt))

<details>
<summary>Show details (27 documented declarations)</summary>

#### data class EntrantNotification

```kotlin
data class EntrantNotification(
    val id: String = "",
    val entrantId: String,
    val campsiteId: String,
    val type: String,
    val message: String,
    val sentAt: Long,
    val senderId: String = "",
    val lotteryId: String = ""
)
```

A notification saved in the Firestore "notifications" collection.

The lottery draw already saves "won" and "notSelected" notifications.
This class can read those and also the other types: "reserved",
"cancelled", "rejected" and "ownerMessage". The entrant's Notifications
screen, the phone pop-ups and the admin logs all use this class.

Used for US 01.03.01, US 01.03.02, US 01.05.02, US 01.07.02, US 03.08.01 and US 03.12.01.

**AI assistance (Parneet Kaur):** this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

Owner messages (US 02.10.01) are saved in a different collection,
"notification_logs", and messages about a reservation (US 02.12.01) in "messages".
The admin logs turn both into this class too, with type "ownerMessage"
(see NotificationRepository).

Outstanding issues: None known.


**Properties**

- `id`: the Firestore document id ("" if not saved yet)
- `entrantId`: the entrant who gets the notification
- `campsiteId`: the campsite it is about
- `type`: the kind of notification, like "won" or "reserved"
- `message`: the text that was saved (can be empty)
- `sentAt`: when it was sent, in milliseconds
- `senderId`: the owner who sent it (only for owner messages)
- `lotteryId`: the lottery it is about ("" if not known)

##### fun isOwnerMessage

```kotlin
fun isOwnerMessage(): Boolean
```

True if a campsite owner sent this message.

##### fun isWin

```kotlin
fun isWin(): Boolean
```

True if the entrant won a lottery, so there is an offer to open (US 01.03.01).

##### fun title

```kotlin
fun title(): String
```

The title shown on top of the notification.

##### fun text

```kotlin
fun text(): String
```

The text shown to the user. If no text was saved, a default text is used.

##### fun sentAtText

```kotlin
fun sentAtText(): String
```

The time it was sent, like "2026-11-23 14:05".

##### companion object Companion

```kotlin
companion object
```

The notification types and some helper functions.

##### val TYPE_WON

```kotlin
const val TYPE_WON
```

The entrant won the lottery.

##### val TYPE_NOT_SELECTED

```kotlin
const val TYPE_NOT_SELECTED
```

The entrant was not picked in the lottery.

##### val TYPE_RESERVED

```kotlin
const val TYPE_RESERVED
```

The entrant reserved dates at a campsite.

##### val TYPE_CANCELLED

```kotlin
const val TYPE_CANCELLED
```

The entrant's reservation was cancelled.

##### val TYPE_REJECTED

```kotlin
const val TYPE_REJECTED
```

The campsite owner cancelled the reservation.

##### val TYPE_OWNER_MESSAGE

```kotlin
const val TYPE_OWNER_MESSAGE
```

A message from a campsite owner.

##### fun titleFor

```kotlin
fun titleFor(type: String): String
```

Gets the title for a type of notification.


**Parameters**

- `type`: the notification type

**Returns**

- the title, or "Notification" if the type is unknown

##### fun defaultTextFor

```kotlin
fun defaultTextFor(type: String): String
```

Gets the default text for a type, used when no text was saved.


**Parameters**

- `type`: the notification type

**Returns**

- the default text, or "" if there is none

##### fun forReservation

```kotlin
fun forReservation(reservation: Reservation, now: Long): EntrantNotification
```

Makes a "reserved" notification for a new reservation (US 01.05.02).


**Parameters**

- `reservation`: the new reservation
- `now`: the current time in milliseconds

**Returns**

- the notification

##### fun forCancellation

```kotlin
fun forCancellation(reservation: Reservation, now: Long): EntrantNotification
```

Makes a "cancelled" notification to confirm a cancellation (US 01.07.02).


**Parameters**

- `reservation`: the cancelled reservation
- `now`: the current time in milliseconds

**Returns**

- the notification

##### fun forOwnerMessage

```kotlin
fun forOwnerMessage(
    message: Message,
    entrantId: String,
    campsiteId: String,
    ownerId: String,
    optedOut: Set<String>?
): EntrantNotification?
```

Makes the notification that tells an entrant the owner messaged them about
their reservation (US 02.12.01).


**Parameters**

- `message`: the owner's message
- `entrantId`: the entrant who made the reservation
- `campsiteId`: the reserved campsite
- `ownerId`: the owner who wrote it
- `optedOut`: entrants who turned notifications off, or null if it couldn't be checked

**Returns**

- the notification, or null if the entrant shouldn't get one

##### fun timeText

```kotlin
fun timeText(millis: Long): String
```

Changes a time in milliseconds into text like "2026-11-23 14:05".


**Parameters**

- `millis`: the time in milliseconds

**Returns**

- the time as text, or "" if the time is 0

##### fun toMap

```kotlin
fun toMap(n: EntrantNotification): Map<String, Any>
```

Puts the notification into a map so it can be saved in Firestore.
The id is not saved because it is the document name.


**Parameters**

- `n`: the notification

**Returns**

- the map to save

##### fun fromMap

```kotlin
fun fromMap(id: String, m: Map<String, Any>): EntrantNotification
```

Makes a notification from a Firestore document.
Anything missing becomes "" or 0.


**Parameters**

- `id`: the document id
- `m`: the document data

**Returns**

- the notification

#### object NotificationHelper

```kotlin
object NotificationHelper
```

Helper functions for lists of notifications: which ones should pop up on
the phone, sorting them, and picking the owner messages for the admin.

Used for US 01.03.01, US 01.03.02, US 01.10.01, US 03.08.01 and US 03.12.01.

**AI assistance (Parneet Kaur):** this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

Outstanding issues: None known.

##### fun toPopUp

```kotlin
fun toPopUp(
    list: List<EntrantNotification>,
    lastShown: Long,
    optedOut: Boolean
): List<EntrantNotification>
```

Finds the notifications that should pop up on the phone. These are the
ones sent after the last one we showed. If the entrant turned
notifications off, nothing pops up (US 01.10.01).


**Parameters**

- `list`: the entrant's notifications
- `lastShown`: the time of the last notification we showed
- `optedOut`: true if the entrant turned notifications off

**Returns**

- the new notifications, oldest first

##### fun newestFirst

```kotlin
fun newestFirst(list: List<EntrantNotification>): List<EntrantNotification>
```

Sorts notifications so the newest one is first.


**Parameters**

- `list`: the notifications

**Returns**

- the sorted list

##### fun ownerMessagesOnly

```kotlin
fun ownerMessagesOnly(list: List<EntrantNotification>): List<EntrantNotification>
```

Keeps only the messages sent by campsite owners (US 03.12.01).


**Parameters**

- `list`: all notifications

**Returns**

- only the owner messages, newest first

##### fun ownerReservationMessages

```kotlin
fun ownerReservationMessages(
    messages: List<Message>,
    reservations: Map<String, Reservation>,
    owners: Map<String, String>
): List<EntrantNotification>
```

Turns the messages owners wrote about reservations (US 02.12.01) into owner
messages for the admin logs (US 03.12.01). What entrants wrote is left out.


**Parameters**

- `messages`: every message, from owners and entrants
- `reservations`: reservation id to reservation
- `owners`: campsite id to its owner's id

**Returns**

- the owners' messages, newest first. The entrant, campsite and owner are "" if the reservation was deleted, or the message was saved before reservations had threads

##### fun nameOrId

```kotlin
fun nameOrId(names: Map<String, String>, id: String): String
```

Gets the name for an id. If there is no name, the id is shown instead.
Used by the admin logs.


**Parameters**

- `names`: a map of id to name
- `id`: the id to look up

**Returns**

- the name, the id, or "-" if the id is empty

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

Outstanding issues: None known.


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

Outstanding issues: None known.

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

### ImageAdmin.kt

One uploaded image on the admin's image list (US 03.03.01, 03.06.01), and where the link to it is saved. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ImageAdmin.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### data class ImageAdmin

```kotlin
data class ImageAdmin (
    val documentId: String,
    val imageURL:String,
    val collection: String,
    val field:String,
    val label: String = ""
)
```

One uploaded image on the admin's image list (US 03.03.01, 03.06.01), and where
the link to it is saved.

Outstanding issues: None known.


**Properties**

- `documentId`: the campsite's or profile's Firestore id
- `imageURL`: the image's download link
- `collection`: "campsites" or "Users"
- `field`: the field that holds the link
- `label`: what it belongs to, e.g. "Campsite: Site 56A"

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
<summary>Show details (18 documented declarations)</summary>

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
    campsiteIds: List<String> = listOf(campsiteId),
    val name: String = ""
)
```

Model for a campsite lottery.

How it works:
- An owner opens a lottery for one or more campsites, with a registration period.
- While registration is open, entrants can join or leave the waiting list.
- After registration closes, the winners are drawn at random from the waiting list.
- Winners then reserve their stay inside the booking period, if the owner set one.

Used for US 01.01.06, 01.02.01, 01.02.02 (entrant side) and
US 02.04.02, 02.04.03, 02.04.04, 02.04.05, 02.04.07, 02.05.01 (owner side).

Outstanding issues: None known.

**AI assistance (Parneet Kaur):** part of this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


**Properties**

- `id`: the Firestore document id of this lottery
- `campsiteId`: id of the first campsite in this lottery
- `campsiteIds`: ids of every campsite in this lottery, starting with campsiteId (US 02.04.02)
- `startDate`: when registration opens, in milliseconds (US 02.04.03)
- `endDate`: when registration closes, in milliseconds (US 02.04.03)
- `numberOfWinners`: how many entrants the draw picks (US 02.04.05)
- `bookingStartDate`: first day winners can stay, in milliseconds, or 0 if not set (US 02.04.04)
- `bookingEndDate`: last day winners can stay, in milliseconds, or 0 if not set (US 02.04.04)
- `waitlistCapacity`: most entrants allowed on the waiting list, or null for no limit (US 02.04.07)
- `name`: the name the owner gave the lottery, or "" for none (US 02.04.06)

**Parameters**

- `waitingList`: ids of the entrants already on the waiting list (empty for a new lottery)
- `winners`: ids picked by the draw (empty until the draw happens)
- `notSelected`: ids that joined but were not picked (empty until the draw happens)
- `isDrawn`: true if the winners were already drawn

##### fun isActive

```kotlin
fun isActive(now: Long): Boolean
```

Checks if registration is open right now.


**Parameters**

- `now`: the current time in milliseconds

**Returns**

- true if now is between startDate and endDate

##### fun getLotteryId

```kotlin
fun getLotteryId(): String
```

Returns Firestore document ID.


**Returns**

- Firestore document ID.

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

Adds an entrant to the waiting list (US 01.02.01).

Nothing is added if the id is blank, registration is not open, the
entrant already joined, or the waiting list is full (US 02.04.07).


**Parameters**

- `entrantId`: the entrant's id
- `now`: the current time in milliseconds

**Returns**

- true if they were added, false if not

##### fun isWaitlistFull

```kotlin
fun isWaitlistFull(): Boolean
```

Checks if the waiting list has reached the owner's limit (US 02.04.07).


**Returns**

- true if there is a limit and the list is at it, false if there is no limit

##### fun firstSettingsError

```kotlin
fun firstSettingsError(
    now: Long = System.currentTimeMillis(),
    zone: ZoneId = ZoneId.systemDefault()
): String?
```

Checks the owner's lottery settings, so the create-lottery screen can say
what is wrong before saving.

Checked in this order:
- registration period is set, ends after it starts, and closes in the future
- booking period has both dates or neither, ends on or after it starts, and starts after the day registration closes
- at least 1 winner
- waiting list limit is at least 1, or empty

Booking dates come from the calendar as midnight UTC, so they are compared
as calendar days. A waiting list limit smaller than the number of winners
is allowed: everyone on the list simply wins.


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

Checks that a winner's chosen stay is inside the booking period (US 02.04.04).

Whole calendar days are compared. With no booking period set, any stay is allowed.


**Parameters**

- `stayStart`: the first night, in milliseconds (midnight UTC)
- `stayEnd`: the last day, in milliseconds (midnight UTC)

**Returns**

- true if the stay doesn't end before it starts and fits inside the booking period

##### fun isBookableDay

```kotlin
fun isBookableDay(day: Long): Boolean
```

Checks if one calendar day can be picked when reserving (US 02.04.04).
The calendar uses it to grey out days outside the booking period.


**Parameters**

- `day`: a day from the calendar, in milliseconds (midnight UTC)

**Returns**

- true if it's inside the booking period, or there is no period

##### fun leaveWaitingList

```kotlin
fun leaveWaitingList(entrantId: String): Boolean
```

Removes an entrant from the waiting list (US 01.02.02).


**Parameters**

- `entrantId`: the entrant's id

**Returns**

- true if they were removed, false if they weren't on the list

##### fun removeCampsite

```kotlin
fun removeCampsite(idToRemove: String, now: Long): Boolean
```

Takes a campsite out of the lottery (US 02.04.02).

Only allowed before registration opens, and the lottery must keep at
least one campsite.


**Parameters**

- `idToRemove`: the id of the campsite to remove
- `now`: the current time in milliseconds

**Returns**

- true if it was removed, false if not

##### fun getWaitingListSize

```kotlin
fun getWaitingListSize(): Int
```

Counts the entrants on the waiting list.


**Returns**

- how many entrants are on the waiting list

##### fun getDaysLeft

```kotlin
fun getDaysLeft(now: Long): Int
```

Works out how many full days are left before registration closes.

Shown on the details screen (LotteryButton) and on the Waitlisted tab
(WaitlistHelper.daysLeftText).


**Parameters**

- `now`: the current time in milliseconds

**Returns**

- full days left, or 0 if registration has closed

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

Everyone else goes to notSelected. If fewer people joined than there are
winner spots, everyone wins. Does nothing if the draw is not due, so it
can never run twice.


**Parameters**

- `now`: the current time in milliseconds
- `random`: where the randomness comes from; tests pass Random(seed) to get the same winners

**Returns**

- true if a draw happened, false if it was not due

##### fun canForceDraw

```kotlin
fun canForceDraw(now: Long): Boolean
```

Checks if an admin can draw this lottery now, without waiting for
registration to close or for the owner (US 02.05.01).


**Parameters**

- `now`: the current time in milliseconds

**Returns**

- true if registration has opened, somebody has joined and nobody has drawn yet

##### fun forceDraw

```kotlin
fun forceDraw(now: Long, random: Random = Random.Default): Boolean
```

Draws the winners now, the same random way as drawWinners (US 02.05.01).
If registration is still open, the caller also has to save now as its
end, so nobody can join after the draw.


**Parameters**

- `now`: the current time in milliseconds
- `random`: where the randomness comes from

**Returns**

- true if a draw happened, false if canForceDraw says no

</details>

### LotteryResultNotification.kt

A message telling an entrant how a lottery draw went for them: they won, or they weren't selected (US 02.05.01, and the start of US 01.03.01 and US 01.03.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryResultNotification.kt))

<details>
<summary>Show details (13 documented declarations)</summary>

#### data class LotteryResultNotification

```kotlin
data class LotteryResultNotification(
    val id: String = "",
    val entrantId: String,
    val lotteryId: String,
    val campsiteId: String,
    val type: String,
    val message: String,
    val sentAt: Long,
    val offerStatus: String = "pending"
)
```

A message telling an entrant how a lottery draw went for them: they won,
or they weren't selected (US 02.05.01, and the start of US 01.03.01 and
US 01.03.02). The draw makes one for every entrant on the waiting list,
and the entrant sees them on the Lottery tab of My Reservations & Entries.

Stored in the Firestore "notifications" collection with type "won" or
"notSelected", so other kinds of notification (such as the owner's
messages, US 02.10.01) can share the collection with their own type.

Outstanding issues: None known.


**Properties**

- `id`: the Firestore document id, or "" before it is saved
- `entrantId`: who the notification is for
- `lotteryId`: the lottery that was drawn
- `campsiteId`: the lottery's campsite, so the screen can show its name
- `type`: "won" or "notSelected"
- `message`: the text the entrant reads
- `sentAt`: when it was made, in milliseconds
- `offerStatus`: whether the winner's reservation offer is pending, accepted, or declined (US 01.04.03)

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

##### val OFFER_PENDING

```kotlin
const val OFFER_PENDING
```

The winner has not responded to their reservation offer yet.

##### val OFFER_ACCEPTED

```kotlin
const val OFFER_ACCEPTED
```

The winner has accepted their reservation offer.

##### val OFFER_DECLINED

```kotlin
const val OFFER_DECLINED
```

The winner has declined their reservation offer (US 01.04.03).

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
<summary>Show details (6 documented declarations)</summary>

#### fun LotteryResultsTab

```kotlin
fun LotteryResultsTab(offerLotteryId: String = "")
```

The Lottery tab of My Reservations & Entries: the entrant's draw results
(US 02.05.01). Each result says whether they won. A winner can press
Reserve dates and pick their stay, but only inside the lottery's booking
period (US 02.04.04); the reservation is then shown on the card.

An entrant with a reservation can also write a message to the campsite
owner from it (US 01.14.01, see MessagingScreen).

Supports campsite selection, date availability, offer decline,
booking review and reservation confirmation.

Outstanding issues: None known.


**Parameters**

- `offerLotteryId`: the lottery whose result is shown first, when its notification was tapped, or ""

#### fun DeclineOfferConfirmationDialog

```kotlin
fun DeclineOfferConfirmationDialog(
    decliningInProgress: Boolean,
    onDismiss: () -> Unit,
    onConfirm: () -> Unit
)
```

Confirmation dialog for declining a winning lottery offer.
US 01.04.03 - Acceptance Criterion 2.


**Parameters**

- `decliningInProgress`: true while saving the decline
- `onDismiss`: called when the entrant keeps the offer
- `onConfirm`: called when the entrant confirms declining

#### fun LotteryResultCard

```kotlin
fun LotteryResultCard(
    campsiteName: String,
    message: String,
    isWin: Boolean,
    reservedText: String?,
    offerStatus: String = LotteryResultNotification.OFFER_PENDING,
    onDecline: () -> Unit = {},
    onReserve: () -> Unit = {},
    messageArea: @Composable () -> Unit = {}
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
- `offerStatus`: the winner's reservation offer status (US 01.04.03)
- `onReserve`: called when Reserve dates is pressed
- `onDecline`: called when Decline offer is pressed (US 01.04.03)
- `messageArea`: shown under the reserved dates, for writing to the owner (US 01.14.01)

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

#### fun BookingForm

```kotlin
fun BookingForm(
    lottery: Lottery,
    campsite: CampsiteModel,
    reservations: List<Reservation>,
    entrantId: String,
    campsiteId: String,
    onDismiss: () -> Unit,
    onReserved: (Reservation) -> Unit,
    today: LocalDate = LocalDate.now(),
    initialStart: Long? = null,
    initialEnd: Long? = null,
    save: (Reservation, (Reservation?) -> Unit) -> Unit = ReservationRepository::save
)
```

Reserving a stay, in three steps: the days, then guests and rules, then a review
(US 01.04.01, 01.04.02, 01.05.01, 02.11.01). Each step says what is missing while
its button is off. Does not load anything, so it can be tested on its own.

Outstanding issues: None known.


**Parameters**

- `lottery`: the lottery the entrant won
- `campsite`: the campsite to reserve
- `reservations`: the campsite's reservations
- `entrantId`: the winner's id
- `campsiteId`: the campsite's id
- `onDismiss`: called when Cancel is pressed
- `onReserved`: called with the saved reservation
- `today`: the first day that can be reserved
- `initialStart`: first day already picked, in milliseconds (midnight UTC), for tests
- `initialEnd`: last day already picked, in milliseconds (midnight UTC), for tests
- `save`: saves the reservation, or gives null; Firestore by default, replaced in tests

#### fun offerFirst

```kotlin
fun offerFirst(
    results: List<LotteryResultNotification>,
    lotteryId: String
): List<LotteryResultNotification>
```

Puts one lottery's results first, and leaves the rest in order (US 01.03.01).


**Parameters**

- `results`: the entrant's lottery results
- `lotteryId`: the lottery to put first, or "" for none

**Returns**

- the same results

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
    val waitlistCapacity: String = "",
    val name: String = ""
)
```

What the owner has entered in LotterySettingsForm, before it becomes a Lottery.
Has no Android or Firebase code, so it can be unit tested (see LotterySettingsFormTest).

Dates are the values a Material date picker gives: midnight UTC of the
picked day, in milliseconds, or null if not picked yet. The two numbers are
kept as the text the owner typed, so the boxes can be empty or half typed.

Used for US 02.04.03, US 02.04.04, US 02.04.05 and US 02.04.07.

Outstanding issues: None known.


**Properties**

- `registrationStart`: first day entrants can join the waiting list
- `registrationEnd`: last day entrants can join the waiting list
- `bookingStart`: first day winners can stay, or null for no booking period
- `bookingEnd`: last day winners can stay, or null for no booking period
- `numberOfWinners`: text in the "Number of winners" box
- `waitlistCapacity`: text in the "Waiting list limit" box; empty means no limit
- `name`: text in the "Lottery name" box; empty means no name (US 02.04.06)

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

Outstanding issues: None known.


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

### Message.kt

One message between an entrant and the campsite owner about a reservation (US 01.14.01, 02.12.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Message.kt))

<details>
<summary>Show details (5 documented declarations)</summary>

#### class Message

```kotlin
class Message(
    val id: String = "",
    val reservationId: String,
    val senderId: String,
    val text: String,
    val createdAt: Long
)
```

One message between an entrant and the campsite owner about a reservation
(US 01.14.01, 02.12.01).

Saved in the Firestore "messages" collection by MessageRepository, one
document per message. The owner is found through the campsite, so no owner id
is stored here.

Outstanding issues: None known.


**Properties**

- `id`: the Firestore document id, or "" before it is saved
- `reservationId`: the reservation the message is about
- `senderId`: the user who sent the message. If the user is a campsite owner, this is set equal to the reservationId
- `text`: what they wrote
- `createdAt`: when it was written, in milliseconds

##### fun firstError

```kotlin
fun firstError(): String?
```

Checks the message before it is sent.


**Returns**

- the first problem found, or null if the message is fine

##### fun turnMessageTimeIntoReadableString

```kotlin
fun turnMessageTimeIntoReadableString() : String
```

Returns when it was written, in the phone's time zone, e.g. "2026-11-29 14:05:00 MST".

##### companion object Companion

```kotlin
companion object
```

The limit on a message's length.

##### val MAX_LENGTH

```kotlin
const val MAX_LENGTH
```

The longest message allowed.

</details>

### NearbyCampsites.kt

A campsite and how far it is from the entrant (WOW factor: Map view). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/NearbyCampsites.kt))

<details>
<summary>Show details (9 documented declarations)</summary>

#### data class NearbyCampsite

```kotlin
data class NearbyCampsite(val campsite: CampsiteModel, val distanceKm: Double)
```

A campsite and how far it is from the entrant (WOW factor: Map view).

Outstanding issues: None known.


**Properties**

- `campsite`: the campsite
- `distanceKm`: how far it is, in kilometres

#### object NearbyCampsites

```kotlin
object NearbyCampsites
```

Finds the campsites near a position (WOW factor: Map view). It has no Android or
Firestore code, so it is unit tested.

Outstanding issues: None known.

##### val RADIUS_CHOICES_KM

```kotlin
val RADIUS_CHOICES_KM
```

The radiuses the entrant can choose, in kilometres.

##### val DEFAULT_RADIUS_KM

```kotlin
const val DEFAULT_RADIUS_KM
```

The radius the map starts with, in kilometres.

##### fun distanceKm

```kotlin
fun distanceKm(
    fromLatitude: Double,
    fromLongitude: Double,
    toLatitude: Double,
    toLongitude: Double
): Double
```

The straight-line distance between two positions (the haversine formula).


**Parameters**

- `fromLatitude`: the first position's latitude
- `fromLongitude`: the first position's longitude
- `toLatitude`: the second position's latitude
- `toLongitude`: the second position's longitude

**Returns**

- the distance in kilometres

##### fun within

```kotlin
fun within(
    campsites: List<CampsiteModel>,
    latitude: Double,
    longitude: Double,
    radiusKm: Double
): List<NearbyCampsite>
```

Keeps the campsites inside the radius, nearest first. A campsite exactly on the
radius is kept, and one with no map location is left out.


**Parameters**

- `campsites`: every campsite
- `latitude`: the entrant's latitude
- `longitude`: the entrant's longitude
- `radiusKm`: the radius in kilometres

**Returns**

- the campsites inside it, with their distances

##### fun withoutLocation

```kotlin
fun withoutLocation(campsites: List<CampsiteModel>): Int
```

Counts the campsites that can't be on the map.


**Parameters**

- `campsites`: every campsite

**Returns**

- how many have no map location

##### fun distanceText

```kotlin
fun distanceText(km: Double): String
```

A distance as text.


**Parameters**

- `km`: the distance in kilometres

**Returns**

- e.g. "Less than 1 km away", "4.2 km away" or "128 km away"

##### fun countText

```kotlin
fun countText(count: Int, radiusKm: Int): String
```

How many campsites were found, as text.


**Parameters**

- `count`: how many are inside the radius
- `radiusKm`: the radius in kilometres

**Returns**

- e.g. "4 campsites within 100 km"

</details>

### NotificationSendingServices.kt

Sends an owner's notification to everyone on a lottery's waitlist (US 02.10.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/NotificationSendingServices.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### fun notifyWaitlist

```kotlin
fun notifyWaitlist(lottery: Lottery, title: String, message: String, onDone: (Int?) -> Unit)
```

Sends an owner's notification to everyone on a lottery's waitlist (US 02.10.01).

Each entrant gets a notification saved in "notifications", which their phone pops
up while the app is open (NotificationWatcher) and lists on their Notifications
screen. An entrant who turned notifications off is skipped (US 01.10.01). One copy
is saved in "notification_logs" with who sent it and when. It is all written in
one batch, so it is either all sent or not at all, and no key file is needed.

Outstanding issues: None known.


**Parameters**

- `lottery`: the lottery
- `title`: the notification's title
- `message`: the notification's text
- `onDone`: gets how many entrants it was sent to, or null if it failed

#### fun ownerNotificationError

```kotlin
fun ownerNotificationError(title: String, message: String): String?
```

Checks what the owner typed.


**Parameters**

- `title`: the notification's title
- `message`: the notification's text

**Returns**

- a message to show, or null if it can be sent

#### fun ownerNotifications

```kotlin
fun ownerNotifications(
    lottery: Lottery,
    optedOut: Set<String>,
    senderId: String,
    title: String,
    message: String,
    now: Long
): List<EntrantNotification>
```

Makes one notification for each entrant on the waitlist who hasn't opted out.


**Parameters**

- `lottery`: the lottery
- `optedOut`: ids of entrants who turned notifications off
- `senderId`: the owner's id
- `title`: the notification's title
- `message`: the notification's text
- `now`: the current time in milliseconds

**Returns**

- the notifications to save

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

Outstanding issues: None known.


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

### OwnerAccess.kt

Signs campsite owners in and makes their accounts. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/OwnerAccess.kt))

<details>
<summary>Show details (7 documented declarations)</summary>

#### object OwnerAccess

```kotlin
object OwnerAccess
```

Signs campsite owners in and makes their accounts. Checks what was typed first,
because Firebase throws on blank text, and refuses accounts whose profile was removed.

Used for US 02.01.01, and US 03.07.01 (a removed owner can't sign in again).

Outstanding issues: this is checked on the phone only.

##### val ROLE_OWNER

```kotlin
const val ROLE_OWNER
```

The role an owner's "Users" document has.

##### fun loginError

```kotlin
fun loginError(email: String, password: String): String?
```

Checks what was typed on the login screen.


**Parameters**

- `email`: the email
- `password`: the password

**Returns**

- a message to show, or null if it can be sent

##### fun signUpError

```kotlin
fun signUpError(firstName: String, lastName: String, email: String, password: String): String?
```

Checks what was typed on the sign-up screen.


**Parameters**

- `firstName`: the first name
- `lastName`: the last name
- `email`: the email
- `password`: the password; Firebase needs at least 6 characters

**Returns**

- a message for the first problem, or null if it can be sent

##### fun profileError

```kotlin
fun profileError(hasProfile: Boolean): String?
```

Says whether an account may use the owner screens.

Only accounts made with an email can get this far, because entrants sign in with
their device. So the role isn't checked: an admin can be an owner too (US 03.11.01),
and owner accounts made before Nov 2, 2026 were saved with role "entrant". An
account with no profile was removed by an admin (US 03.07.01).


**Parameters**

- `hasProfile`: true if the account has a "Users" document

**Returns**

- a message to show, or null if it may

##### fun signIn

```kotlin
fun signIn(email: String, password: String, onDone: (String?) -> Unit)
```

Signs an owner in. An account with no profile is signed out again.


**Parameters**

- `email`: the owner's email
- `password`: the owner's password
- `onDone`: gets null once they are in, or a message to show

##### fun signUp

```kotlin
fun signUp(
    firstName: String,
    lastName: String,
    email: String,
    password: String,
    onDone: (String?) -> Unit
)
```

Makes an owner's account and profile. If the profile can't be saved, the
account is removed again so the email can be reused.


**Parameters**

- `firstName`: the first name
- `lastName`: the last name
- `email`: the email
- `password`: the password
- `onDone`: gets null once both are made, or a message to show

</details>

### PhoneNotifier.kt

Shows notifications as pop-ups on the phone, like "You won the lottery!". ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/PhoneNotifier.kt))

<details>
<summary>Show details (9 documented declarations)</summary>

#### object PhoneNotifier

```kotlin
object PhoneNotifier
```

Shows notifications as pop-ups on the phone, like "You won the lottery!".

NotificationWatcher (below) watches the entrant's notifications in
Firestore while the app is open and shows a pop-up for each new one.
If the entrant turned notifications off, nothing pops up (US 01.10.01).
Tapping a win opens its lottery offer, and any other pop-up the Notifications screen.

Used for US 01.03.01, US 01.03.02 and US 01.10.01.

**AI assistance (Parneet Kaur):** this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

Pop-ups show while the app is open; the others are on the Notifications screen.

Outstanding issues: None known.

##### val CHANNEL_ID

```kotlin
const val CHANNEL_ID
```

The id of our notification channel.

##### fun createChannel

```kotlin
fun createChannel(context: Context)
```

Makes the notification channel. Android 8 and up needs this before
showing pop-ups. It is ok to call this more than once.


**Parameters**

- `context`: the app context

##### fun hasPermission

```kotlin
fun hasPermission(context: Context): Boolean
```

Checks if we are allowed to show pop-ups. Android 13 and up asks the
user first. Older phones always allow it.


**Parameters**

- `context`: the app context

**Returns**

- true if pop-ups are allowed

##### fun intentFor

```kotlin
fun intentFor(context: Context, n: EntrantNotification): Intent
```

Picks what tapping a notification opens: the lottery offer for a win
(US 01.03.01), and the Notifications screen for anything else.


**Parameters**

- `context`: the app context
- `n`: the notification

**Returns**

- the intent that opens the screen

##### fun show

```kotlin
fun show(context: Context, n: EntrantNotification)
```

Shows one notification as a pop-up. Does nothing if we don't have permission.


**Parameters**

- `context`: the app context
- `n`: the notification to show

##### fun lastShown

```kotlin
fun lastShown(context: Context, entrantId: String): Long
```

Gets the time of the last notification we showed to this entrant,
so the same one doesn't pop up twice.


**Parameters**

- `context`: the app context
- `entrantId`: the entrant's id

**Returns**

- the time in milliseconds, or 0 if we never showed one

##### fun saveLastShown

```kotlin
fun saveLastShown(context: Context, entrantId: String, time: Long)
```

Saves the time of the last notification we showed to this entrant.


**Parameters**

- `context`: the app context
- `entrantId`: the entrant's id
- `time`: the time in milliseconds

#### fun NotificationWatcher

```kotlin
fun NotificationWatcher()
```

Put this on the entrant home screen. It asks for permission to show
notifications (Android 13 and up), and then shows a pop-up for every new
notification the entrant gets, unless they turned notifications off.

The first time it runs, it just marks the old notifications as seen so
they don't all pop up at once.

</details>

### ProfileValidator.kt

Checks the entrant's profile details before they are saved. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ProfileValidator.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### object ProfileValidator

```kotlin
object ProfileValidator
```

Checks the entrant's profile details before they are saved.

What it checks:
- The name is not empty.
- The email looks like something@something.something with one @, if it is filled in.
- The phone number has 10 digits, if it is filled in.

Email and phone are optional because a new device sign-in starts with them blank.
ProfileEditForm calls checkInfo when Save is pressed.

Used for US 01.07.03 (update name, email and phone number).

Outstanding issues: None known.

**AI assistance (Parneet Kaur):** part of this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

##### fun checkInfo

```kotlin
fun checkInfo(name: String, email: String, phone: String): String?
```

Checks the name, email and phone number, in that order.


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

Checks that an email looks right.

It needs exactly one @ with something before it, and a dot with something
on both sides after it, with no spaces. For example a@b.com works but a@b
and a@@b.ca don't. The parts between dots can't be empty, so a@b..ca and
a@.b.ca don't work either.


**Parameters**

- `email`: the email to check

**Returns**

- true if it looks like an email

##### fun isValidPhone

```kotlin
fun isValidPhone(phone: String): Boolean
```

Checks that a phone number has exactly 10 digits.

Spaces, dashes and brackets are allowed, so 780-555-1234 and
(780) 555 1234 both work. Any other character makes it invalid.


**Parameters**

- `phone`: the phone number to check

**Returns**

- true if it is a 10 digit phone number

</details>

### QrImageReader.kt

Finds the QR code in a picture, so an entrant can import a screenshot or photo of a campsite's code instead of using the camera (US 02.02.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/QrImageReader.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### object QrImageReader

```kotlin
object QrImageReader
```

Finds the QR code in a picture, so an entrant can import a screenshot or
photo of a campsite's code instead of using the camera (US 02.02.01).

Uses the ZXing core library (Apache 2.0, https://github.com/zxing/zxing),
the same one CampsiteQrScreen draws the codes with.

Outstanding issues: None known.

##### fun read

```kotlin
suspend fun read(context: Context, picture: Uri): String?
```

Opens a picture the entrant picked and reads its QR code, off the main thread.


**Parameters**

- `context`: used to open the picture
- `picture`: the picked picture

**Returns**

- the text in the code, or null if the picture has none or can't be opened

##### fun readPixels

```kotlin
fun readPixels(pixels: IntArray, width: Int, height: Int): String?
```

Reads a QR code from a picture's pixels. Light codes on a dark
background are tried too. It has no Android code, so it is unit tested.


**Parameters**

- `pixels`: the colours, row by row, as 0xAARRGGBB
- `width`: pixels in one row
- `height`: number of rows

**Returns**

- the text in the code, or null if there is no readable code

##### fun sampleSizeFor

```kotlin
fun sampleSizeFor(width: Int, height: Int): Int
```

How much to shrink a picture, as a power of two.


**Parameters**

- `width`: the picture's width
- `height`: the picture's height

**Returns**

- 1 for no change, 2 for half size, and so on

</details>

### RatingSection.kt

The rating part of the entrant's campsite details (US 01.13.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/RatingSection.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun RatingSection

```kotlin
fun RatingSection(
    campsiteId: String,
    onRated: () -> Unit = {},
    entrantId: String = FirebaseSecurity.auth.currentUser?.uid ?: "",
    loadReservations: (String, (List<Reservation>) -> Unit) -> Unit = { id,
    onResult -> ReservationRepository.getForEntrant(id, onResult) },
    save: (String, Int, (Boolean) -> Unit) -> Unit = { id,
    stars,
    onDone -> RatingRepository.add(id, stars, onDone = onDone) }
)
```

The rating part of the entrant's campsite details (US 01.13.01). It only shows
for an entrant with a past stay at the campsite, and each stay is rated once.

Outstanding issues: None known.


**Parameters**

- `campsiteId`: id of the campsite being rated
- `onRated`: called after a rating is saved, so the average can be loaded again
- `entrantId`: id of the signed-in entrant; blank means nobody is signed in
- `loadReservations`: loads the entrant's reservations; Firestore by default, replaced in tests
- `save`: saves the stars and says whether it worked; Firestore by default, replaced in tests

</details>

### Reservation.kt

A lottery winner's reservation: the campsite and the nights they picked (US 02.04.04, and the start of US 01.04.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Reservation.kt))

<details>
<summary>Show details (10 documented declarations)</summary>

#### data class Reservation

```kotlin
data class Reservation(
    val id: String = "",
    val entrantId: String,
    val lotteryId: String,
    val campsiteId: String,
    val startDate: String,
    val endDate: String,
    val createdAt: Long,
    val status: String = STATUS_ACTIVE,
    val cancelledAt: Long = 0L,
    val guests: Int = 0,
    val rulesAgreed: Boolean = false,
    val totalCost: Double = 0.0
)
```

A lottery winner's reservation: the campsite and the nights they picked
(US 02.04.04, and the start of US 01.04.01). The dates must be inside the
lottery's booking period; Lottery.isWithinBookingPeriod checks that.

Stored in the Firestore "reservations" collection by ReservationRepository.

The owner sorts reservations into three lists (US 02.07.01, 02.07.02,
02.07.03) with isActive, isPast and isCancelled, and the booked dates
calendar (US 02.06.01) leaves cancelled ones out.

How status works: every reservation starts as "active". When an entrant
cancels (US 01.07.01) the code that does it should set status to "cancelled",
and when the owner rejects it (US 02.08.01) status should be "rejected".
Both should also set cancelledAt to the time it happened.

Outstanding issues: None known.

**AI assistance (Samarth Sathya Karthik):** the status, cancelledAt and guests
fields and the isActive, isPast and isCancelled helpers were implemented using
Claude AI; Samarth tested them and checked that they work.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


**Properties**

- `id`: the Firestore document id, or "" before it is saved
- `entrantId`: the winner who reserved
- `lotteryId`: the lottery they won
- `campsiteId`: the campsite they reserved
- `startDate`: first night, as YYYY-MM-DD
- `endDate`: last day, as YYYY-MM-DD
- `createdAt`: when it was made, in milliseconds
- `status`: "active", "cancelled" (the entrant cancelled) or "rejected" (the owner rejected it)
- `cancelledAt`: when it was cancelled or rejected, in milliseconds, or 0 if it wasn't
- `guests`: how many people are coming, or 0 if the entrant didn't say
- `rulesAgreed`: true if entrant agrees to the campsite rules, false if they do not agree

##### fun isCancelled

```kotlin
fun isCancelled(): Boolean
```

Tells whether the reservation was called off, either by the entrant
cancelling it or by the owner rejecting it (US 02.07.03).


**Returns**

- true if the status is "cancelled" or "rejected"

##### fun isPast

```kotlin
fun isPast(today: String): Boolean
```

Tells whether the stay is over (US 02.07.02): it was not cancelled and
its last day is before today.

Dates are YYYY-MM-DD text, so comparing the text is the same as
comparing the dates ("2026-06-03" < "2026-06-10").


**Parameters**

- `today`: today's date as YYYY-MM-DD

**Returns**

- true if it is a past stay

##### fun isActive

```kotlin
fun isActive(today: String): Boolean
```

Tells whether the stay is still coming up or happening now
(US 02.07.01): it was not cancelled and its last day is today or later.


**Parameters**

- `today`: today's date as YYYY-MM-DD

**Returns**

- true if it is an active reservation

##### companion object Companion

```kotlin
companion object
```

Helpers for storing reservations in Firestore.

##### val STATUS_ACTIVE

```kotlin
const val STATUS_ACTIVE
```

A reservation that is still on. Missing status in Firestore means this.

##### val STATUS_CANCELLED

```kotlin
const val STATUS_CANCELLED
```

The entrant cancelled the reservation (US 01.07.01).

##### val STATUS_REJECTED

```kotlin
const val STATUS_REJECTED
```

The owner rejected the reservation (US 02.08.01).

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
Older reservations have no status, cancelledAt or guests, so those
become "active", 0 and 0.

</details>

### ReservationConfirmationDialog.kt

Displays successful reservation details (US 01.05.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ReservationConfirmationDialog.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun ReservationConfirmationDialog

```kotlin
fun ReservationConfirmationDialog(
    reservation: Reservation,
    campsiteName: String,
    onDismiss: () -> Unit
)
```

Displays successful reservation details (US 01.05.01).

Outstanding issues: None known.


**Parameters**

- `reservation`: the saved reservation
- `campsiteName`: the reserved campsite's name
- `onDismiss`: called when OK is pressed

</details>

### ReservationCsv.kt

Makes the text for a CSV file with the entrant's reservations, so they can download it and open it in Excel or Google Sheets. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ReservationCsv.kt))

<details>
<summary>Show details (7 documented declarations)</summary>

#### object ReservationCsv

```kotlin
object ReservationCsv
```

Makes the text for a CSV file with the entrant's reservations, so they
can download it and open it in Excel or Google Sheets.

Each reservation is one row and shows its status, so the file shows the
entrant's reservations (US 01.05.02) and also which ones were cancelled
(US 01.07.02).

Used for US 01.05.02 and US 01.07.02.

**AI assistance (Parneet Kaur):** this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

Outstanding issues: None known.

##### val HEADER

```kotlin
const val HEADER
```

The first line of the file with the column names.

##### fun build

```kotlin
fun build(reservations: List<Reservation>, campsiteNames: Map<String, String>): String
```

Makes the whole CSV text: the header and then one line for each reservation.


**Parameters**

- `reservations`: the entrant's reservations
- `campsiteNames`: a map of campsite id to campsite name

**Returns**

- the CSV text

##### fun row

```kotlin
fun row(r: Reservation, campsiteName: String): String
```

Makes one line of the file for one reservation.


**Parameters**

- `r`: the reservation
- `campsiteName`: the campsite name

**Returns**

- the line

##### fun costText

```kotlin
fun costText(cost: Double): String
```

Writes a cost with two decimals and no dollar sign, so a spreadsheet reads it as a number.


**Parameters**

- `cost`: the total cost, or 0 for a reservation saved before costs were kept

**Returns**

- the cost, like "126.00", or "" if it isn't known

##### fun clean

```kotlin
fun clean(value: String): String
```

Makes a value safe to put in a CSV file. If it has a comma, a quote or
a new line, it is put inside quotes, and quotes inside it are doubled.


**Parameters**

- `value`: the value

**Returns**

- the safe value

##### fun fileName

```kotlin
fun fileName(today: String): String
```

The file name to use when saving, like "my_reservations_2026-11-23.csv".


**Parameters**

- `today`: today's date as "yyyy-MM-dd"

**Returns**

- the file name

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

Outstanding issues: None known.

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

### Review.kt

A review an entrant writes for a campsite (US 01.13.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Review.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### class Review

```kotlin
class Review(
    val id: String = "",
    val campsiteId: String,
    val entrantId: String,
    val text: String,
    val createdAt: Long
)
```

A review an entrant writes for a campsite (US 01.13.02).

Each review is its own document in the "reviews" collection, so a single
review can be removed later without touching the others (US 03.10.01).

Outstanding issues: None known.


**Properties**

- `id`: the Firestore document id of this review, or "" before it is saved
- `campsiteId`: id of the campsite being reviewed
- `entrantId`: id of the entrant who wrote it
- `text`: what the entrant wrote
- `createdAt`: when it was posted, in milliseconds

##### fun firstError

```kotlin
fun firstError(): String?
```

Checks the review before it is saved, so the screen can say what is wrong.

Checked in this order: the campsite and entrant are known, the text is
not blank, and the text is at most MAX_LENGTH characters.


**Returns**

- the message for the first problem found, or null if the review is good

##### val MAX_LENGTH

```kotlin
const val MAX_LENGTH
```

The most characters a review can have.

</details>

### ReviewSection.kt

The review part of the entrant's campsite details screen (US 01.13.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ReviewSection.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun ReviewSection

```kotlin
fun ReviewSection(
    campsiteId: String,
    entrantId: String = FirebaseSecurity.auth.currentUser?.uid ?: "",
    save: (Review, (Boolean) -> Unit) -> Unit = { review,
    onDone -> ReviewRepository.save(review, onDone) }
)
```

The review part of the entrant's campsite details screen (US 01.13.02).

The entrant types a review and presses Post review. The review is checked
with Review.firstError and saved with ReviewRepository.save. Browse puts it
in CampsiteDetailedCard's action area, under the lottery section.

Outstanding issues: None known.


**Parameters**

- `campsiteId`: id of the campsite being reviewed
- `entrantId`: id of the signed-in entrant; blank means nobody is signed in
- `save`: stores the review and reports whether it worked; ReviewRepository.save by default, and replaced in tests so they don't need Firestore

</details>

[Back to contents](#contents)

---

## Firebase and data access

_Code that signs users in and reads or writes Firestore._

### AdminLotteryRepository.kt

Lets the admin load every lottery and draw one now (US 02.05.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminLotteryRepository.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### object AdminLotteryRepository

```kotlin
object AdminLotteryRepository
```

Lets the admin load every lottery and draw one now (US 02.05.01). Uses the
admin session, FirebaseSecurity.adminDB, like the rest of the admin code.

Outstanding issues: None known.

##### fun getAll

```kotlin
fun getAll(onResult: (List<Lottery>, Map<String, String>) -> Unit, onError: (String) -> Unit)
```

Loads every lottery and the names of the campsites.


**Parameters**

- `onResult`: gets the lotteries in adminLotteryOrder, and campsite id to name
- `onError`: gets a message to show if loading failed

##### fun drawNow

```kotlin
fun drawNow(lotteryId: String, onDone: (Boolean) -> Unit)
```

Draws one lottery now, see LotteryRepository.forceDraw.


**Parameters**

- `lotteryId`: the lottery's id
- `onDone`: gets true if its winners are drawn, false if not

#### fun adminLotteryOrder

```kotlin
fun adminLotteryOrder(lotteries: List<Lottery>): List<Lottery>
```

The order on the admin's list: lotteries still to be drawn first, then the
ones that close last first.


**Parameters**

- `lotteries`: lotteries in any order

**Returns**

- the same lotteries in order

</details>

### AdminRatingRepository.kt

Lets the admin load campsites and remove one rating from a campsite (US 03.09.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminRatingRepository.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### object AdminRatingRepository

```kotlin
object AdminRatingRepository
```

Lets the admin load campsites and remove one rating from a campsite (US 03.09.01).

Ratings are stored as a list of numbers on the campsite document, so removing
one means saving the list again without that entry.

Outstanding issues: ratings do not record who gave them, so the admin removes
a rating by its place in the list; if a rating is added at the same moment,
the list is overwritten.

##### fun withoutRating

```kotlin
fun withoutRating(ratings: List<Double>, index: Int): List<Double>
```

Gives the ratings without one of them. A bad index changes nothing.


**Parameters**

- `ratings`: the campsite's ratings
- `index`: which rating to leave out

**Returns**

- the other ratings, in the same order

##### fun getCampsites

```kotlin
fun getCampsites(onResult: (List<CampsiteModel>) -> Unit, onError: (String) -> Unit)
```

Loads every campsite using the admin database.


**Parameters**

- `onResult`: gets every campsite
- `onError`: gets a message to show if loading failed

##### fun removeRating

```kotlin
fun removeRating(campsite: CampsiteModel, index: Int, onDone: (Boolean) -> Unit)
```

Saves the campsite's ratings list again without one rating.


**Parameters**

- `campsite`: the campsite whose rating is removed
- `index`: which of its ratings to remove
- `onDone`: gets true once it is saved, false if it failed

</details>

### AdminRepository.kt

Loads and removes campsites, profiles and images for the admin screens, using the admin session (FirebaseSecurity.adminDB and adminStorage). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminRepository.kt))

<details>
<summary>Show details (10 documented declarations)</summary>

#### object AdminRepository

```kotlin
object AdminRepository
```

Loads and removes campsites, profiles and images for the admin screens, using
the admin session (FirebaseSecurity.adminDB and adminStorage).

Used for US 03.01.01 to 03.07.01.

Outstanding issues: removing many things at once is limited to 500 changes, and
a removed person's Firebase login isn't deleted (that needs a server).

##### fun campsitedelete

```kotlin
fun campsitedelete(campsiteId: String, onDone: (Boolean) -> Unit)
```

Deletes one campsite, and closes its lotteries (US 03.01.01, see AdminRemoval).


**Parameters**

- `campsiteId`: the campsite's id
- `onDone`: gets true once it is all saved, false if it failed

##### fun deleteOwner

```kotlin
fun deleteOwner(uid: String, onDone: (Boolean) -> Unit)
```

Deletes a campsite owner with their campsites, and closes those campsites'
lotteries (US 03.07.01).


**Parameters**

- `uid`: the owner's id
- `onDone`: gets true once it is all saved, false if it failed

##### fun retrieveAllProfiles

```kotlin
fun retrieveAllProfiles(onList: (List<AdminProfile>) -> Unit): ListenerRegistration
```

Follows every profile, whatever its role (US 03.05.01).


**Parameters**

- `onList`: gets every profile now, and again whenever one changes

**Returns**

- call remove() on it to stop following

##### fun retrieveAllEntrants

```kotlin
fun retrieveAllEntrants(Output: (List<EntrantProfile>) -> Unit): ListenerRegistration
```

Follows the list of entrants (US 03.05.01). A loading error gives nothing.


**Parameters**

- `Output`: gets every entrant now, and again whenever one changes

**Returns**

- call remove() on it to stop following

##### fun retrieveAllOwners

```kotlin
fun retrieveAllOwners(output: (List<Owner>) -> Unit): ListenerRegistration
```

Follows the list of campsite owners (US 03.05.01). A loading error gives nothing.


**Parameters**

- `output`: gets every owner now, and again whenever one changes

**Returns**

- call remove() on it to stop following

##### fun deleteUser

```kotlin
fun deleteUser(uid: String, onDone: (Boolean) -> Unit)
```

Deletes an entrant's profile and takes them off every waitlist, in one batch (US 03.02.01).


**Parameters**

- `uid`: the entrant's id
- `onDone`: gets true once it is all saved, false if it failed

##### fun gettingAllImages

```kotlin
fun gettingAllImages(onResult: (List<ImageAdmin>) -> Unit, onError: (String) -> Unit)
```

Loads every profile picture and campsite image (US 03.06.01).


**Parameters**

- `onResult`: gets every image, profile pictures first
- `onError`: gets a message to show if loading failed

##### fun imageLabel

```kotlin
fun imageLabel(kind: String, name: String?, id: String): String
```

What an image belongs to, e.g. "Campsite: Site 56A" (US 03.06.01).


**Parameters**

- `kind`: "Campsite" or "Profile"
- `name`: the campsite's or person's name, if there is one
- `id`: its Firestore id, shown when there is no name

**Returns**

- the text for the image list

##### fun ImageDelete

```kotlin
fun ImageDelete(image: ImageAdmin, onSuccess: ()->Unit, onError:(String)->Unit)
```

Deletes one image from Storage, then clears the link to it (US 03.03.01).


**Parameters**

- `image`: the image to delete
- `onSuccess`: called once both are done
- `onError`: gets a message to show if either failed

</details>

### AdminReviewRepository.kt

Lets the admin load and delete entrant reviews (US 03.10.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminReviewRepository.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### object AdminReviewRepository

```kotlin
object AdminReviewRepository
```

Lets the admin load and delete entrant reviews (US 03.10.01).

It uses the admin database like the rest of the admin code. Reviews are
saved by `ReviewRepository` (US 01.13.02), one document per review, so
removing one review only deletes that one document.

Outstanding issues: None known.

##### fun getAll

```kotlin
fun getAll(onResult: (List<Review>) -> Unit, onError: (String) -> Unit)
```

Loads every review, newest first.


**Parameters**

- `onResult`: gets every review
- `onError`: gets a message to show if loading failed

##### fun delete

```kotlin
fun delete(reviewId: String, onDone: (Boolean) -> Unit)
```

Deletes one review.


**Parameters**

- `reviewId`: the review's id
- `onDone`: gets true once it is deleted, false if it failed

</details>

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

Outstanding issues: None known.


**Parameters**

- `context`: - Object required for accessing Android notification manager

##### fun onMessageReceived

```kotlin
override fun onMessageReceived(remoteMessage: RemoteMessage)
```

Adapted from
https://firebase.blog/posts/2023/08/adding-fcm-to-jetpack-compose-app/ and
https://medium.com/@suraj.bahadur2/firebase-notifications-in-background-foreground-in-android-c658254d4619

Outstanding issues: None known.


**Parameters**

- `remoteMessage`: 

</details>

### CampsiteRepository.kt

Saves and loads campsites in the Firestore "campsites" collection. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteRepository.kt))

<details>
<summary>Show details (10 documented declarations)</summary>

#### object CampsiteRepository

```kotlin
object CampsiteRepository
```

Saves and loads campsites in the Firestore "campsites" collection.
Saving, moving the pin and getByOwner use the owner's login (ownerDb), so they
work on a phone where no entrant has signed in. getAll and getById use the
entrant's login unless the caller passes another one.

Used for US 02.01.01 (register a campsite), US 02.03.01 (owner's campsites)
and the entrant browse and search stories.

Outstanding issues: None known.

##### fun save

```kotlin
fun save(campsite: CampsiteModel, onDone: (Boolean) -> Unit = {})
```

Saves one campsite. A campsite with no id gets a new one from Firestore.


**Parameters**

- `campsite`: the campsite to save
- `onDone`: gets true once Firestore has saved it, or false if it failed. It is optional, so older calls like save(campsite) still work.

##### fun fieldsToSave

```kotlin
fun fieldsToSave(campsite: CampsiteModel): Map<String, Any>
```

The fields to write: all of them for a new campsite, and everything but the
ratings for one that is already saved.


**Parameters**

- `campsite`: the campsite to save

**Returns**

- field name -> value

##### fun getAll

```kotlin
fun getAll(
    onFailure: (String) -> Unit = {},
    db: FirebaseFirestore = FirebaseSecurity.db,
    onResult: (List<CampsiteModel>) -> Unit
)
```

Loads every campsite. Firestore answers later, so we pass in what to do with the list.

onFailure comes first on purpose: a block written after the brackets,
getAll { list -> ... }, always goes to the last parameter, so older calls
written that way still mean onResult.


**Parameters**

- `onFailure`: gets Firestore's error message if loading fails; optional
- `db`: the session to load with; the entrant's by default
- `onResult`: gets every campsite; not called if loading fails

##### fun getByOwner

```kotlin
fun getByOwner(ownerId: String, onFailure: () -> Unit = {}, onResult: (List<CampsiteModel>) -> Unit)
```

Loads only the campsites that belong to one owner (for "my campsites").


**Parameters**

- `ownerId`: the owner's user id
- `onFailure`: called if loading fails; optional
- `onResult`: gets that owner's campsites; not called if loading fails

##### fun getById

```kotlin
fun getById(
    id: String,
    db: FirebaseFirestore = FirebaseSecurity.db,
    onMissing: () -> Unit = {},
    onResult: (CampsiteModel) -> Unit
)
```

Loads one campsite by its id.


**Parameters**

- `id`: the campsite's Firestore document id
- `db`: the session to load with; the entrant's by default
- `onMissing`: called if it doesn't exist or loading fails; optional
- `onResult`: gets the campsite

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

##### fun addRating

```kotlin
fun addRating(campsiteId: String, rating: Double, onDone: (Boolean) -> Unit)
```

Adds a new rating (1-5 stars) to a campsite, as the entrant (US 01.13.01). It is
added to the list as saved at that moment, so ratings given at once are all kept.


**Parameters**

- `campsiteId`: the campsite document id
- `rating`: the rating score (1 to 5)
- `onDone`: called with true if successful, false otherwise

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

Outstanding issues: None known.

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
<summary>Show details (6 documented declarations)</summary>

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

- adminAuth / adminDB / adminStorage: the admin's login and connections, in a
```
  third Firebase app named "AdminPart"
```

While an admin acts as an entrant or owner (AdminAccess.actingAsUser,
US 03.11.01), auth, db, ownerAuth, ownerDb and ownerStorage give back the
admin's session instead. The device's entrant login stays signed in underneath.

**AI assistance (Varun Talwar):** made with the help of OpenAI ChatGPT on
2026-10-21, for the syntax and the setup around it. Creating two instances of
the same database, so that the entrant and the campsite owner have different
sessions (and the admin can be added next), was Varun's idea; ChatGPT was shown
his code and helped him modify it. Prompt: "can you provide me syntax and of how
to have two differnt sessions with what i have implemented so far for this
project and how implement this context"

Outstanding issues: None known.

##### val auth

```kotlin
val auth: FirebaseAuth
```

The entrant's Firebase login, or the admin's while an admin acts as a user.

##### val db

```kotlin
val db: FirebaseFirestore
```

Firestore, signed in as the entrant, or as the admin while an admin acts as a user.

##### val ownerAuth

```kotlin
val ownerAuth: FirebaseAuth
```

The campsite owner's Firebase login (email and password), or the admin's while an admin acts as a user.

##### val ownerDb

```kotlin
val ownerDb: FirebaseFirestore
```

Firestore, signed in as the campsite owner, or as the admin while an admin acts as a user.

##### val ownerStorage

```kotlin
val ownerStorage: FirebaseStorage
```

Storage, signed in as the campsite owner, or as the admin while an admin acts as a user.

</details>

### LotteryRepository.kt

Saves and loads lotteries in the Firestore "lotteries" collection. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryRepository.kt))

<details>
<summary>Show details (18 documented declarations)</summary>

#### object LotteryRepository

```kotlin
object LotteryRepository
```

Saves and loads lotteries in the Firestore "lotteries" collection.

What a lottery document looks like:

```
    campsiteId       : "abc123"                 first campsite
    campsiteIds      : ["abc123", "def456"]     every campsite (US 02.04.02)
    startDate        : timestamp or ms          registration opens
    endDate          : timestamp or ms          registration closes
    waitingList      : ["uid1", "uid2", ...]
    numberOfWinners  : 2                        missing means 1
    winners          : ["uid2"]                 filled in by the draw
    notSelected      : ["uid1"]                 filled in by the draw
    drawn            : true                     missing means false
    bookingStartDate : timestamp or ms          missing means not set (US 02.04.04)
    bookingEndDate   : timestamp or ms          missing means not set (US 02.04.04)
    waitlistCapacity : 50                       missing means no limit (US 02.04.07)
    name             : "Summer weekend"         missing means no name (US 02.04.06)
```

How two people at once are handled:
- Join and leave use arrayUnion / arrayRemove, so nobody overwrites anyone else.
- Joining uses a transaction, so nobody joins a closed lottery and a limit holds.
- The draw uses a transaction too, so two phones can't both draw the same lottery.
- The draw also writes a "won" or "notSelected" notification for every entrant (LotteryResultNotification).

Which login is used:
- Entrant side (join, leave, getById, removeFromAllWaitingLists) uses FirebaseSecurity.db.
- Owner side (save, getLotteriesForCampsite, updateCampsites, drawIfDue, getEntrantNames) uses ownerDb.

Used for US 01.01.06, 01.02.01, 01.02.02, 01.08.01 (entrant side) and
US 02.04.01, 02.04.02, 02.04.04, 02.04.07, 02.05.01, 02.09.01 (owner side).

When the draw runs (US 02.05.01):
- drawDueForOwner: when an owner signs in, every lottery of theirs that is due
- drawIfDue: when the owner opens a lottery's waitlist screen
- forceDraw: when an admin presses Draw now on AdminLotteriesScreen
All three use the same random draw, records and notifications, in a transaction.

Outstanding issues: there is no server timer, so a due draw waits until its owner or an admin
opens the app.


**AI assistance (Parneet Kaur):** part of this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

##### fun save

```kotlin
fun save(lottery: Lottery, onDone: (Boolean) -> Unit = {})
```

Saves a lottery as the owner (US 02.04.01). If it has no id, Firestore makes a new one.


**Parameters**

- `lottery`: the lottery to save
- `onDone`: gets true once it is saved, false if it failed (optional, so save(lottery) still works)

##### fun getActiveLottery

```kotlin
fun getActiveLottery(campsiteId: String, onResult: (Lottery?) -> Unit)
```

Finds the lottery that is open right now for a campsite (US 01.01.06).

Looks at lotteries whose campsiteId or campsiteIds has this campsite.


**Parameters**

- `campsiteId`: the campsite's id
- `onResult`: gets the open lottery, or null if there is none or loading failed

##### fun joinWaitingList

```kotlin
fun joinWaitingList(lotteryId: String, entrantId: String, onDone: (Boolean) -> Unit)
```

Adds the entrant to the waiting list in Firestore (US 01.02.01).

It runs in a transaction that reads the lottery again, so nobody can join after
it closes or is drawn, and a limit (US 02.04.07) holds even if two people press
Join at once. It needs a connection.


**Parameters**

- `lotteryId`: the lottery's id
- `entrantId`: the entrant's id
- `onDone`: gets true if they joined, false if it failed or they can't join (closed, drawn, already joined, or the list is full)

##### fun leaveWaitingList

```kotlin
fun leaveWaitingList(lotteryId: String, entrantId: String, onDone: (Boolean) -> Unit)
```

Removes the entrant from the waiting list in Firestore (US 01.02.02).


**Parameters**

- `lotteryId`: the lottery's id
- `entrantId`: the entrant's id
- `onDone`: gets true if it worked, false if it failed

##### fun getById

```kotlin
fun getById(lotteryId: String, onResult: (Lottery?) -> Unit)
```

Loads one lottery, for example so a winner can see its booking period (US 02.04.04).


**Parameters**

- `lotteryId`: the lottery's id
- `onResult`: gets the lottery, or null if it couldn't be loaded

##### fun removeFromAllWaitingLists

```kotlin
fun removeFromAllWaitingLists(entrantId: String, onDone: (Boolean) -> Unit)
```

Takes an entrant off every waiting list they are on, when they delete
their profile (US 01.08.01).

All the changes are sent together in one batch.


**Parameters**

- `entrantId`: the entrant's id
- `onDone`: gets true once every list is updated (or there were none), false if it failed

##### fun getLotteriesForCampsite

```kotlin
fun getLotteriesForCampsite(campsiteId: String, onResult: (List<Lottery>) -> Unit)
```

Loads every lottery for a campsite, open or closed, for the owner's screens (US 02.09.01).


**Parameters**

- `campsiteId`: the campsite's id
- `onResult`: gets the lotteries, or an empty list if there are none or loading failed

##### fun updateCampsites

```kotlin
fun updateCampsites(lotteryId: String, campsiteIds: List<String>, onDone: (Boolean) -> Unit)
```

Saves which campsites a lottery is for, for example after the owner removes one (US 02.04.02).

Only the campsite fields are written, so the waiting list and the draw stay the same.


**Parameters**

- `lotteryId`: the lottery's id
- `campsiteIds`: the campsites the lottery has now; the first one is the main one
- `onDone`: gets true once it is saved, false if it failed

##### fun drawIfDue

```kotlin
fun drawIfDue(lotteryId: String, onDone: (Lottery?) -> Unit)
```

Draws the winners if registration has closed and nobody has drawn yet (US 02.05.01).

Safe to call every time a lottery screen opens. It runs in a transaction,
so if two phones try at the same moment, the second one sees drawn = true
and does nothing. The "won" / "notSelected" notifications are written in
the same transaction.


**Parameters**

- `lotteryId`: the lottery's id
- `onDone`: gets the lottery after this (drawn or not), or null if it couldn't be loaded

##### fun drawDueForOwner

```kotlin
fun drawDueForOwner(
    ownerId: String,
    loadCampsites: (String, (List<CampsiteModel>) -> Unit) -> Unit = { id,
    onResult -> CampsiteRepository.getByOwner(id, onResult = onResult) },
    loadLotteries: (String, (List<Lottery>) -> Unit) -> Unit = { id,
    onResult -> getLotteriesForCampsite(id, onResult) },
    draw: (String) -> Unit = { id -> drawIfDue(id) {} }
)
```

Draws every lottery of an owner whose registration has closed, when the
owner signs in (US 02.05.01). Each one goes through drawIfDue, so it is
recorded and notified the same way and can't be drawn twice.


**Parameters**

- `ownerId`: the signed in owner's id
- `loadCampsites`: loads the owner's campsites; Firestore by default, replaced in tests
- `loadLotteries`: loads a campsite's lotteries; Firestore by default, replaced in tests
- `draw`: draws one lottery; drawIfDue by default, replaced in tests

##### fun dueLotteries

```kotlin
fun dueLotteries(lotteries: List<Lottery>, now: Long): List<Lottery>
```

Picks the lotteries whose draw is due: registration has closed and nobody
has drawn yet. Ones with no closing date saved are left alone.


**Parameters**

- `lotteries`: lotteries in any order
- `now`: the current time in milliseconds

**Returns**

- the ones to draw

##### fun forceDraw

```kotlin
fun forceDraw(lotteryId: String, db: FirebaseFirestore, onDone: (Lottery?) -> Unit)
```

Draws a lottery now, for the admin's Draw now button (US 02.05.01). Works
like drawIfDue, with the same random draw, records and notifications. If
registration is still open, it also closes at this moment.


**Parameters**

- `lotteryId`: the lottery's id
- `db`: the database session to draw with (the admin's)
- `onDone`: gets the lottery after this (its isDrawn says whether it was drawn), or null if it couldn't be loaded or saved

##### fun getByIdsForOwner

```kotlin
fun getByIdsForOwner(lotteryIds: List<String>, onResult: (Map<String, Lottery?>) -> Unit)
```

Loads lotteries by id as the owner, so the owner's sent notifications can
say which lottery each one went to (US 02.10.02).


**Parameters**

- `lotteryIds`: the lotteries to load; blank and repeated ids are skipped
- `onResult`: gets lottery id to lottery once every lookup is back. A deleted lottery is null, and one that failed to load is left out.

##### fun getEntrantNames

```kotlin
fun getEntrantNames(entrantIds: List<String>, onResult: (Map<String, String>) -> Unit)
```

Looks up entrants' names in the "Users" collection, for the owner's waitlist screen (US 02.09.01).

Anyone without a name yet is shown as "Entrant" plus the start of their id.


**Parameters**

- `entrantIds`: the entrants to look up
- `onResult`: gets a map of entrant id to the name to show, once every lookup is back

##### fun nameToShow

```kotlin
fun nameToShow(entrantId: String, name: String?): String
```

Picks the name to show for an entrant on the owner's lists.


**Parameters**

- `entrantId`: the entrant's id
- `name`: the name saved in their profile, or null if there is none

**Returns**

- the name, or "Entrant" plus the first 6 letters of their id if it is blank

##### fun toMap

```kotlin
fun toMap(lottery: Lottery): Map<String, Any>
```

Turns a lottery into a map that Firestore can store.

Dates are saved as milliseconds. Booking dates of 0 and a capacity of null
mean "not set", so they are left out.


**Parameters**

- `lottery`: the lottery to store

**Returns**

- the lottery's fields (the id is the document's name, not a field)

##### fun fromMap

```kotlin
fun fromMap(id: String, m: Map<String, Any>): Lottery
```

Turns a Firestore document back into a lottery.

Fields that older lotteries don't have get safe defaults.


**Parameters**

- `id`: the document's name, used as the lottery id
- `m`: the document's data

**Returns**

- the lottery

</details>

### MessageRepository.kt

Saves messages between entrants and campsite owners in the Firestore "messages" collection (US 01.14.01, 02.12.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/MessageRepository.kt))

<details>
<summary>Show details (7 documented declarations)</summary>

#### object MessageRepository

```kotlin
object MessageRepository
```

Saves messages between entrants and campsite owners in the Firestore "messages"
collection (US 01.14.01, 02.12.01). Uses the entrant's login unless the caller
passes the owner's (FirebaseSecurity.ownerDb).

One document per message, so the owner's story can show or remove a single
message later.

Outstanding issues: None known.

##### fun save

```kotlin
fun save(
    message: Message,
    db: FirebaseFirestore = FirebaseSecurity.db,
    onDone: (Boolean) -> Unit = {}
)
```

Saves one message.


**Parameters**

- `message`: the message to save
- `db`: the session to save with; the entrant's by default
- `onDone`: gets true once Firestore has saved it, or false if it failed

##### fun saveFromOwner

```kotlin
fun saveFromOwner(
    message: Message,
    entrantId: String,
    campsiteId: String,
    ownerId: String = FirebaseSecurity.ownerAuth.currentUser?.uid ?: "",
    saveMessage: (Message, (Boolean) -> Unit) -> Unit = { m,
    done -> save(m, FirebaseSecurity.ownerDb, done) },
    loadOff: (List<String>, (Set<String>?) -> Unit) -> Unit = ::loadOptedOut,
    notify: (EntrantNotification) -> Unit = { n -> saveNotificationAsOwner(n) },
    onDone: (Boolean) -> Unit = {}
)
```

Saves a message from the owner, then notifies the entrant unless they turned
notifications off (US 02.12.01, 01.10.01). A message that was saved still counts
as sent if the notification fails.


**Parameters**

- `message`: the message to save
- `entrantId`: the entrant who made the reservation; nobody is notified if it is ""
- `campsiteId`: the reserved campsite
- `ownerId`: the owner's id; whoever is signed in as the owner by default
- `saveMessage`: saves the message; Firestore by default, replaced in tests
- `loadOff`: finds who turned notifications off; Firestore by default, replaced in tests
- `notify`: saves the notification; Firestore by default, replaced in tests
- `onDone`: gets true once Firestore has saved the message, or false if it failed

##### fun toMap

```kotlin
fun toMap(m: Message): Map<String, Any>
```

Turns a message into name -> value pairs. The id is the document's name, so it is left out.


**Parameters**

- `m`: the message

**Returns**

- the message's fields as a map

##### fun fromMap

```kotlin
fun fromMap(id: String, m: Map<String, Any>): Message
```

Builds a message back from a Firestore document's data. Missing values become blanks or zero.


**Parameters**

- `id`: the Firestore document's name
- `m`: the document's data

**Returns**

- the message

##### fun getMessageThread

```kotlin
fun getMessageThread(
    reservationId: String,
    lotteryId: String = "",
    entrantId: String = "",
    db: FirebaseFirestore = FirebaseSecurity.db,
    onResult: (List<Message>?) -> Unit
)
```

Loads the messages about one reservation, oldest first. They are sorted here, so
Firestore needs no extra index. If the older messages can't be loaded, the rest
are still given.


**Parameters**

- `reservationId`: the reservation
- `lotteryId`: the lottery that was won, to find the entrant's older messages, or ""
- `entrantId`: the entrant who made the reservation, or ""
- `db`: the session to load with; the entrant's by default
- `onResult`: gets the messages, or null if loading failed

##### fun mergeThread

```kotlin
fun mergeThread(current: List<Message>, older: List<Message>, entrantId: String): List<Message>
```

Puts a reservation's messages together with the entrant's older ones. Older ones
were saved under the lottery's id, which every winner shares, so only the ones this
entrant wrote are kept.


**Parameters**

- `current`: the messages saved under the reservation
- `older`: the messages saved under its lottery
- `entrantId`: the entrant who made the reservation

**Returns**

- the messages, oldest first, each once

</details>

### NotificationRepository.kt

Saves and loads notifications in the Firestore "notifications" collection. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/NotificationRepository.kt))

<details>
<summary>Show details (10 documented declarations)</summary>

#### object NotificationRepository

```kotlin
object NotificationRepository
```

Saves and loads notifications in the Firestore "notifications" collection.
It also saves the entrant's "NotificationsOff" setting in their "Users" document.

The entrant parts use FirebaseSecurity.db and the admin parts use
FirebaseSecurity.adminDB.

Used for US 01.03.01, US 01.03.02, US 01.05.02, US 01.07.02, US 01.10.01, US 03.08.01 and US 03.12.01.

**AI assistance (Parneet Kaur):** this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

Outstanding issues: None known.

##### fun send

```kotlin
fun send(n: EntrantNotification, onDone: (Boolean) -> Unit = {})
```

Saves a new notification for an entrant.


**Parameters**

- `n`: the notification to save
- `onDone`: gets true if it was saved, false if not

##### fun listenForEntrant

```kotlin
fun listenForEntrant(
    entrantId: String,
    onChange: (List<EntrantNotification>) -> Unit
): ListenerRegistration
```

Listens to an entrant's notifications. onChange is called right away,
and then again every time a notification is added.


**Parameters**

- `entrantId`: the entrant's id
- `onChange`: gets the entrant's notifications, newest first

**Returns**

- the listener (call remove() on it to stop listening)

##### fun isOptedOut

```kotlin
fun isOptedOut(uid: String, onResult: (Boolean) -> Unit)
```

Checks if the entrant turned notifications off (US 01.10.01).


**Parameters**

- `uid`: the entrant's id
- `onResult`: gets true if notifications are off, false if they are on

##### fun setOptedOut

```kotlin
fun setOptedOut(uid: String, off: Boolean, onDone: (Boolean) -> Unit)
```

Saves if the entrant wants notifications or not (US 01.10.01).


**Parameters**

- `uid`: the entrant's id
- `off`: true to turn notifications off, false to turn them on
- `onDone`: gets true if it was saved, false if not

##### fun getAllForAdmin

```kotlin
fun getAllForAdmin(onResult: (List<EntrantNotification>) -> Unit, onError: (String) -> Unit)
```

Loads every notification in the app for the admin log (US 03.08.01).
This is the app's notifications (lottery results, reservations,
cancellations) and the owner messages together.


**Parameters**

- `onResult`: gets all the notifications, newest first
- `onError`: gets an error message if loading failed. If only the owner messages failed, onResult is called first with the rest

##### fun getOwnerMessagesForAdmin

```kotlin
fun getOwnerMessagesForAdmin(
    onResult: (List<EntrantNotification>) -> Unit,
    onError: (String) -> Unit
)
```

Loads the messages campsite owners sent to entrants (US 03.12.01).
Messages to a waitlist are in the "notification_logs" collection (US 02.10.01)
and messages about a reservation are in "messages" (US 02.12.01). Each one is
changed into an EntrantNotification with type "ownerMessage".


**Parameters**

- `onResult`: gets the owner messages, newest first
- `onError`: gets an error message if loading failed. If only the messages about reservations failed, onResult is called first with the rest

##### fun loadNamesForAdmin

```kotlin
fun loadNamesForAdmin(onResult: (Map<String, String>) -> Unit)
```

Loads the names of users and campsites, so the admin log can show
names instead of ids.


**Parameters**

- `onResult`: gets a map of id to name

##### fun getSentNotificationsForOwner

```kotlin
fun getSentNotificationsForOwner(
    onResult: (List<EntrantNotification>) -> Unit,
    onError: (String) -> Unit,
    ownerId: String
)
```

Loads the messages one campsite owner sent to entrants (US 02.10.02).
Owners' messages are saved in the "notification_logs" collection
(US 02.10.01), so each one is changed into an EntrantNotification
with type "ownerMessage".


**Parameters**

- `onResult`: gets the owner messages, newest first
- `onError`: gets an error message if loading failed
- `ownerId`: the owner whose messages to load

##### fun loadNamesForOwner

```kotlin
fun loadNamesForOwner(onResult: (Map<String, String>) -> Unit)
```

Loads the names of users and campsites, so the owner log can show
names instead of ids.


**Parameters**

- `onResult`: gets a map of id to name

</details>

### RatingRepository.kt

Lets an entrant rate a campsite they stayed at (US 01.13.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/RatingRepository.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### object RatingRepository

```kotlin
object RatingRepository
```

Lets an entrant rate a campsite they stayed at (US 01.13.01). Ratings are kept
as a list of numbers on the campsite, which its average is worked out from.

Outstanding issues: None known.

##### fun stayToRate

```kotlin
fun stayToRate(
    reservations: List<Reservation>,
    campsiteId: String,
    today: String,
    alreadyRated: Set<String>
): Reservation?
```

Finds a stay the entrant may rate: at this campsite, over, and not called off.


**Parameters**

- `reservations`: the entrant's reservations
- `campsiteId`: the campsite's id
- `today`: today's date as YYYY-MM-DD
- `alreadyRated`: ids of reservations that were rated before

**Returns**

- the latest such reservation, or null if there is none

##### fun add

```kotlin
fun add(
    campsiteId: String,
    stars: Int,
    db: FirebaseFirestore = FirebaseSecurity.db,
    onDone: (Boolean) -> Unit
)
```

Adds a rating in a transaction, so two at once are both kept.


**Parameters**

- `campsiteId`: the campsite's id
- `stars`: from 1 to 5
- `db`: the session to save with; the entrant's by default
- `onDone`: gets true once it is saved, false if it failed or stars is out of range

</details>

### ReservationRepository.kt

Saves and loads lottery winners' reservations in the Firestore "reservations" collection (US 02.04.04), and loads the draw notifications for an entrant from the "notifications" collection (US 02.05.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ReservationRepository.kt))

<details>
<summary>Show details (12 documented declarations)</summary>

#### object ReservationRepository

```kotlin
object ReservationRepository
```

Saves and loads lottery winners' reservations in the Firestore
"reservations" collection (US 02.04.04), and loads the draw notifications
for an entrant from the "notifications" collection (US 02.05.01).
Uses the entrant's login (FirebaseSecurity.db).

The owner loads the reservations for their campsites with getForCampsites
(US 02.06.01, 02.07.01, 02.07.02, 02.07.03).

Outstanding issues: if the phone loses its connection between saving a
reservation and checking it again, an overlapping one could stay.

##### fun declineOffer

```kotlin
fun declineOffer(notificationId: String, entrantId: String, onDone: (Boolean) -> Unit)
```

Declines a winner's reservation offer (US 01.04.03).

Updates the offer status in Firestore without changing the lottery result.
Only the signed-in winner can decline their own pending offer.


**Parameters**

- `notificationId`: the Firestore document id of the winning notification
- `entrantId`: the entrant declining the offer
- `onDone`: true if the offer was declined, false otherwise

##### fun cancelReservation

```kotlin
fun cancelReservation(reservationId: String, entrantId: String, onDone: (Boolean) -> Unit)
```

Cancels an entrant's active reservation (US 01.07.01).
Only the signed-in entrant can cancel their own reservation.


**Parameters**

- `reservationId`: the reservation's id
- `entrantId`: the signed in entrant's id
- `onDone`: gets true once it is cancelled, false if it failed or isn't allowed

##### fun save

```kotlin
fun save(reservation: Reservation, onDone: (Reservation?) -> Unit)
```

Saves a new reservation. The dates are checked on the server before and after
saving, so two winners can't keep the same dates, and a win is used only once.
If two save at the same moment, at least one of them is removed again.


**Parameters**

- `reservation`: the reservation to save
- `onDone`: gets the saved reservation (with its id), or null if it is blocked or saving failed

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

##### fun getOfferStatusesForLottery

```kotlin
fun getOfferStatusesForLottery(lotteryId: String, onResult: (Map<String, String>) -> Unit)
```

Loads the winning offer statuses for one lottery (US 01.04.03).

The campsite owner uses these statuses to see which winners declined their offers. The lottery's winners are not changed.


**Parameters**

- `lotteryId`: the selected lottery's Firestore id
- `onResult`: maps entrant ids to their offer statuses

##### fun getForCampsite

```kotlin
fun getForCampsite(campsiteId: String, onResult: (List<Reservation>?) -> Unit)
```

Loads reservations for a campsite so entrants can
see which dates are already booked (US 01.04.01).


**Parameters**

- `campsiteId`: the campsite's id
- `onResult`: gets its reservations that aren't called off, or null if loading failed

##### fun listenForCampsiteReservations

```kotlin
fun listenForCampsiteReservations(
    campsiteId: String,
    onResult: (List<Reservation>?) -> Unit
): com.google.firebase.firestore.ListenerRegistration?
```

Listens for reservation changes for one campsite.
US 01.04.01 - Available dates update when others book.

Returns null if Firestore cannot load availability.
 AI assistance (Deepali Ladhar):
 This function was implemented with the help of OpenAI ChatGPT.
 ChatGPT assisted with the Firestore snapshot listener syntax
 and real-time reservation availability updates (US 01.04.01).
 Deepali reviewed and verified the implementation.

 OpenAI. (2026). ChatGPT [Large language model].
 https://chatgpt.com/


**Parameters**

- `campsiteId`: the campsite's id
- `onResult`: gets its reservations that aren't called off now and after every change, or null if loading failed

**Returns**

- call remove() on it to stop listening; null if campsiteId is blank

##### fun hasPastReservation

```kotlin
fun hasPastReservation(
    entrantId: String,
    campsiteId: String,
    today: String = java.time.LocalDate.now().toString(),
    onResult: (Boolean) -> Unit
)
```

Checks if an entrant has at least one past reservation at a given campsite.


**Parameters**

- `entrantId`: the entrant's user id
- `campsiteId`: the campsite id
- `today`: today's date as YYYY-MM-DD
- `onResult`: called with true if a past reservation exists, false otherwise

##### fun getForCampsites

```kotlin
fun getForCampsites(campsiteIds: List<String>, onResult: (List<Reservation>) -> Unit)
```

Loads every reservation for a list of campsites, as the campsite owner
(US 02.06.01, 02.07.01, 02.07.02, 02.07.03).

How it works: Firestore is asked once per campsite. Each answer is added
to one big list, and when the last campsite has answered, onResult gets
the whole list. A campsite that fails to load just adds nothing.

**AI assistance (Samarth Sathya Karthik):** this function was implemented
using Claude AI; Samarth tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


**Parameters**

- `campsiteIds`: ids of the owner's campsites
- `onResult`: gets every reservation for those campsites; empty if there are none

##### fun rejectReservation

```kotlin
fun rejectReservation(
    reservationId: String,
    entrantId: String,
    campsiteId: String,
    onDone: (Boolean) -> Unit
)
```

Rejects an active reservation by the campsite owner (US 02.08.01).
Updates the reservation status to "rejected", sets cancelledAt,
and sends a notification to the entrant.


**Parameters**

- `reservationId`: the reservation document id
- `entrantId`: the entrant who made the reservation
- `campsiteId`: the campsite id
- `onDone`: called with true if successful, false otherwise

</details>

### ReviewRepository.kt

Saves reviews in the Firestore "reviews" collection (US 01.13.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ReviewRepository.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### object ReviewRepository

```kotlin
object ReviewRepository
```

Saves reviews in the Firestore "reviews" collection (US 01.13.02).

What a review document looks like:

```
    campsiteId : "abc123"     the campsite being reviewed
    entrantId  : "uid1"       who wrote it
    text       : "Lovely."    what they wrote
    createdAt  : 1700000000   when it was posted, in milliseconds
```

Every review is its own document, so one review can be removed without
touching the others (US 03.10.01). Uses the entrant login, FirebaseSecurity.db.

Outstanding issues: None known.

##### fun save

```kotlin
fun save(review: Review, onDone: (Boolean) -> Unit = {})
```

Saves a review. If it has no id, Firestore makes a new one.


**Parameters**

- `review`: the review to save; call review.firstError() first
- `onDone`: gets true once it is saved, false if it failed

##### fun toMap

```kotlin
fun toMap(review: Review): Map<String, Any>
```

Turns a review into a map that Firestore can store.
The text is saved without the spaces at its ends.


**Parameters**

- `review`: the review to store

**Returns**

- the review's fields (the id is the document's name, not a field)

##### fun fromMap

```kotlin
fun fromMap(id: String, m: Map<String, Any>): Review
```

Turns a Firestore document back into a review. Missing fields become
blanks or 0.


**Parameters**

- `id`: the document's name, used as the review id
- `m`: the document's data

**Returns**

- the review

</details>

[Back to contents](#contents)

---

## Screens and UI

_Jetpack Compose screens, cards and the activities that show them._

### AdminHomeScreen.kt

Admin home: cards for every admin screen, and for using the app as an entrant or a campsite owner with the admin's own account (US 03.11.01), in the same green look as the entrant and owner homes. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminHomeScreen.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun AdminHomeScreen

```kotlin
fun AdminHomeScreen (
    onSignOut:()->Unit={},
    onUseAsEntrant: () -> Unit = {},
    onUseAsOwner: () -> Unit = {}
)
```

Admin home: cards for every admin screen, and for using the app as an
entrant or a campsite owner with the admin's own account (US 03.11.01), in
the same green look as the entrant and owner homes.

Outstanding issues: None known.


**Parameters**

- `onSignOut`: called when SIGN OUT is pressed
- `onUseAsEntrant`: called when Use App as Entrant is pressed
- `onUseAsOwner`: called when Use App as Campsite Owner is pressed

</details>

### AdminLoginUI.kt

Admin login screen. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminLoginUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun AdminLoginScreenUI

```kotlin
fun AdminLoginScreenUI (
    onLoginSuccess: () -> Unit = {},
    onBackClick: () -> Unit = {},
    signIn: (String, String, (String?) -> Unit) -> Unit = AdminAccess::signInAsAdmin
)
```

Admin login screen. The account has to have role "admin" to get past it
(US 03.11.01); AdminAccess explains how that is checked.

It has the same look as the owner login.

Outstanding issues: None known.


**Parameters**

- `onLoginSuccess`: called once an admin is signed in
- `onBackClick`: called when the back arrow (or the phone's back button) is pressed, to return to the welcome screen
- `signIn`: signs in and checks the role, giving null or a message; AdminAccess.signInAsAdmin by default, and replaced in tests

</details>

### AdminLotteriesScreen.kt

Admin screen that lists every lottery and lets the admin draw one now (US 02.05.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminLotteriesScreen.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### fun AdminLotteriesScreen

```kotlin
fun AdminLotteriesScreen(
    toback: () -> Unit = {},
    load: ((List<Lottery>, Map<String, String>) -> Unit, (String) -> Unit) -> Unit = AdminLotteryRepository::getAll,
    drawNow: (String, (Boolean) -> Unit) -> Unit = AdminLotteryRepository::drawNow
)
```

Admin screen that lists every lottery and lets the admin draw one now
(US 02.05.01). Draws normally happen on their own after registration closes
(LotteryRepository.drawDueForOwner and drawIfDue); this is for showing a draw
in a demo, or for a lottery whose owner hasn't opened the app.

Draw now shows once registration has opened, somebody has joined and nothing
is drawn. It asks first, then runs the same random draw as always: the same
records and notifications, in one transaction, once only. If registration is
still open it closes at that moment, so nobody can join afterwards. Only
accounts with role "admin" get here (AdminAccess).

To show the draw in a demo:
1. Beforehand, make a lottery with registration open and a booking period,
```
   with more entrants on the waitlist than winners.
```
2. Keep an entrant's phone on the entrant home, with notifications allowed.
3. A teammate signed in as the admin, off-screen: Lotteries > Draw now > Draw.
4. The winner opens My Reservations & Entries > Lottery to reserve dates.

Outstanding issues: None known.


**Parameters**

- `toback`: called to return to the admin home
- `load`: loads the lotteries and campsite names; Firestore by default, replaced in tests
- `drawNow`: draws one lottery and says whether it worked; Firestore by default, replaced in tests

#### fun AdminLotteriesList

```kotlin
fun AdminLotteriesList(
    lotteries: List<Lottery>,
    campsiteNames: Map<String, String>,
    message: String = "",
    drawing: Boolean = false,
    onDraw: (Lottery) -> Unit = {},
    now: Long = System.currentTimeMillis()
)
```

Only draws the list, so tests can use fake data.


**Parameters**

- `lotteries`: the lotteries, in the order to show them
- `campsiteNames`: campsite id to name
- `message`: shown above the list, or "" for none
- `drawing`: true while a draw is being saved; turns the buttons off
- `onDraw`: called with a lottery after the admin confirms
- `now`: the current time in milliseconds; tests pass a fixed time

#### fun lotteryStatus

```kotlin
fun lotteryStatus(lottery: Lottery, now: Long): String
```

A lottery's status for the admin's list.


**Parameters**

- `lottery`: the lottery
- `now`: the current time in milliseconds

**Returns**

- e.g. "Registration open" or "Drawn, 2 winners"

</details>

### AdminProfilesScreen.kt

Admin screen that lists every profile with its role; pressing one opens its details (US 03.05.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminProfilesScreen.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun AdminProfilesScreen

```kotlin
fun AdminProfilesScreen(
    toback: () -> Unit,
    listen: ((List<AdminProfile>) -> Unit) -> (() -> Unit) = { onList -> val listener = AdminRepository.retrieveAllProfiles(onList); { listener.remove() } }
)
```

Admin screen that lists every profile with its role; pressing one opens its
details (US 03.05.01). Removing is on the entrant and owner lists.

Outstanding issues: None known.


**Parameters**

- `toback`: called to return to the admin home
- `listen`: follows the list and gives back what stops it; Firestore by default, replaced in tests

</details>

### AdminRatingsScreen.kt

Admin screen that shows the ratings of every campsite and lets the admin remove one rating (US 03.09.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminRatingsScreen.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun AdminRatingsScreen

```kotlin
fun AdminRatingsScreen(toback: () -> Unit = {})
```

Admin screen that shows the ratings of every campsite and lets the admin
remove one rating (US 03.09.01). Loads from `AdminRatingRepository`; the
drawing is in `AdminRatingsList`.

Outstanding issues: None known.


**Parameters**

- `toback`: called when the admin taps the back arrow or Go Back

#### fun AdminRatingsList

```kotlin
fun AdminRatingsList(
    campsites: List<CampsiteModel>,
    message: String,
    onRemove: (CampsiteModel, Int) -> Unit
)
```

Only draws the campsites that have ratings, so tests can use fake data.


**Parameters**

- `campsites`: every campsite; ones with no ratings are left out
- `message`: shown above the list, or "" for none
- `onRemove`: called with the campsite and which of its ratings to remove

</details>

### AdminReviewsScreen.kt

Admin screen that lists every review and lets the admin remove one (US 03.10.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminReviewsScreen.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun AdminReviewsScreen

```kotlin
fun AdminReviewsScreen(toback: () -> Unit = {})
```

Admin screen that lists every review and lets the admin remove one (US 03.10.01).
Loads from `AdminReviewRepository`; the drawing is in `AdminReviewsList`.

Outstanding issues: None known.


**Parameters**

- `toback`: called when the admin taps the back arrow or Go Back

#### fun AdminReviewsList

```kotlin
fun AdminReviewsList(reviews: List<Review>, message: String, onRemove: (Review) -> Unit)
```

Only draws the reviews, so tests can use fake data.


**Parameters**

- `reviews`: the reviews, in the order to show them
- `message`: shown above the list, or "" for none
- `onRemove`: called with the review to remove

</details>

### AdminScreenStyle.kt

_No KDoc yet._ ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/AdminScreenStyle.kt))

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
- Admin: shows AdminLoginScreenUI, then the admin home for accounts with role
```
  "admin". From there the admin can open the entrant and owner screens with
  their own account (US 03.11.01, see AdminAccess)
```

Used for US 01.09.01 and the owner login.

**AI assistance (Varun Talwar):** made in collaboration with OpenAI ChatGPT on
2026-10-18. Having one file that navigates to the entrant or the campsite owner
screens was Varun's idea, and ChatGPT helped with the implementation: it was shown
his code and helped him modify it. Prompt: "How can I design an Authentication
page where we can navigate using two buttons with entrant and campsite owners give
me a roadmap"

Outstanding issues: None known.

</details>

### BookedDatesScreen.kt

Booked dates screen for one of the owner's campsites (US 02.06.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/BookedDatesScreen.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### fun BookedDatesScreen

```kotlin
fun BookedDatesScreen(
    campsite: CampsiteModel,
    onBackClick: () -> Unit = {},
    loadReservations: (CampsiteModel, (List<OwnerReservationRow>) -> Unit) -> Unit = { site,
    onResult -> ReservationRepository.getForCampsites(listOf(site.getId())) { reservations -> addNames(reservations, mapOf(site.getId() to site.getCampsiteName()), onResult) } }
)
```

Booked dates screen for one of the owner's campsites (US 02.06.01).

Shows a month calendar where every booked night has a green circle, with
arrows to move between months, and under it a list of the stays
("2026-06-03 to 2026-06-05 · Alex"). Cancelled and rejected reservations
are left out, so their dates show as free again. The reservations are loaded
again every time the screen opens, so new bookings and cancellations show up.

Outstanding issues: None known.

**AI assistance (Samarth Sathya Karthik):** this code was implemented using
Claude AI; Samarth tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


**Parameters**

- `campsite`: the campsite whose bookings to show
- `onBackClick`: called when the back arrow is pressed
- `loadReservations`: loads the campsite's reservations with names; Firestore by default, and replaced in tests

#### fun bookedDays

```kotlin
fun bookedDays(reservations: List<Reservation>): Set<String>
```

Works out every booked night from a list of reservations.
Each reservation books every day from its startDate to its endDate.
Cancelled and rejected reservations are skipped, so those days are free.

It has no Android code, so it is unit tested in BookedDatesTest.


**Parameters**

- `reservations`: the campsite's reservations

**Returns**

- the booked days as YYYY-MM-DD text

#### fun monthWeeks

```kotlin
fun monthWeeks(month: YearMonth): List<List<LocalDate?>>
```

Lays out one month as calendar rows of 7 days, Sunday first.
Empty spots before the 1st and after the last day are null.


**Parameters**

- `month`: the month to lay out

**Returns**

- a list of weeks; each week is 7 days or nulls

#### fun BookedDatesCalendar

```kotlin
fun BookedDatesCalendar(
    campsiteName: String,
    rows: List<OwnerReservationRow>,
    onBackClick: () -> Unit = {},
    startMonth: YearMonth = YearMonth.now()
)
```

Draws the booked dates screen. It does not talk to Firestore, so it can be
tested on its own (BookedDatesScreenTest).


**Parameters**

- `campsiteName`: shown in the title
- `rows`: the campsite's reservations with names
- `onBackClick`: called when the back arrow is pressed
- `startMonth`: the month shown first; the current month by default

</details>

### BrowseCampsitesScreenUI.kt

Displays campsite listings with search and filtering. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/BrowseCampsitesScreenUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun BrowseCampsitesScreenUI

```kotlin
fun BrowseCampsitesScreenUI(
    onBackClick: () -> Unit = {},
    onFilterClick: () -> Unit = {},
    loadCampsites: ((String) -> Unit, (List<CampsiteModel>) -> Unit) -> Unit = { onFailure,
    onResult -> CampsiteRepository.getAll(onFailure = onFailure, onResult = onResult) },
    loadLottery: (String, (Lottery?) -> Unit) -> Unit = LotteryRepository::getActiveLottery
)
```

Displays campsite listings with search and filtering.

US 01.01.01 - Search by name, campground, or location.
US 01.01.02 - Filter by location, occupancy, and dates.
US 01.01.03 - Display matching campsite listings.
US 01.01.05 - Tapping a campsite card opens its details.
WOW factor (Map view) - Opens CampsiteMapScreen, the campsites within a radius.
US 01.01.06, 01.02.01, 01.02.02 - The details show LotterySection, so the
entrant can join or leave that campsite's lottery waitlist.

Campsite data is retrieved from Firestore. If loading fails, a message
replaces the loading spinner.

Outstanding issues: None known.


**Parameters**

- `onBackClick`: Returns to Entrant Home.
- `onFilterClick`: Optional callback when filters are opened.
- `loadCampsites`: loads every campsite, or gives an error; Firestore by default, replaced in tests
- `loadLottery`: loads a campsite's open lottery, or null; Firestore by default, replaced in tests

</details>

### CampsiteCardForListUI.kt

One campsite on the admin's campsite list, with a delete button that asks first. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteCardForListUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun CampsiteCardUI

```kotlin
fun CampsiteCardUI (
    currentcampsite: CampsiteModel,
    ownerName: String = "",
    onClick: () -> Unit = {},
    onDelete: ()-> Unit
)
```

One campsite on the admin's campsite list, with a delete button that asks first.

Outstanding issues: None known.


**Parameters**

- `currentcampsite`: the campsite to show
- `ownerName`: the owner's name, or "" to show none
- `onClick`: called when the card is pressed, to open its details
- `onDelete`: called once the admin confirms

</details>

### CampsiteDetailedView.kt

The full campsite details screen, styled like the mockup: a green "Details" header with a back arrow, then a card with the campsite's rating, name, location, the photo (when there is one), a Google Map with the campsite's pin (with Directions and Open in Google Maps buttons), rating, description, services, price per night, a calendar and a Join lottery / Join waitlist button. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteDetailedView.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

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

Outstanding issues: None known.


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

#### fun CampsiteRatingSection

```kotlin
fun CampsiteRatingSection(campsite: CampsiteModel, entrantId: String?)
```

Renders the rating section on the campsite details view (US 01.13.01).
Entrants who have a past reservation at this campsite can rate it from 1 to 5 stars,
and the campsite's average rating updates after submission.

Outstanding issues: None known.


**Parameters**

- `campsite`: the campsite being viewed
- `entrantId`: the ID of the signed-in entrant, or null if none

</details>

### CampsiteDetailsActivity.kt

Opens one campsite's details in its own screen. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteDetailsActivity.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### class CampsiteDetailsActivity

```kotlin
class CampsiteDetailsActivity : ComponentActivity()
```

Opens one campsite's details in its own screen. It is started after the
entrant scans the campsite's QR code (see ScanQrScreen).

How to start it: use an Intent and put the campsite id in "campsiteId".

It loads the campsite from Firestore and shows the same details card as
Browse Campsites, with the LotterySection so the entrant can join the
waiting list right away.

Used for US 01.12.01 (and US 01.01.05, US 01.02.01 through the details card).

**AI assistance (Parneet Kaur):** this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

Outstanding issues: None known.

##### fun onCreate

```kotlin
override fun onCreate(savedInstanceState: Bundle?)
```

Gets the campsite id from the Intent, loads the campsite and shows it.
The back arrow closes the screen.


**Parameters**

- `savedInstanceState`: saved state from Android (not used)

</details>

### CampsiteListUI.kt

The admin's list of every campsite, where one can be deleted. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteListUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun CampsiteListUI

```kotlin
fun CampsiteListUI (
    toback: ()->Unit,
    load: ((List<CampsiteModel>) -> Unit) -> Unit = { CampsiteRepository.getAll(db = FirebaseSecurity.adminDB, onResult = it) },
    delete: (String, (Boolean) -> Unit) -> Unit = AdminRepository::campsitedelete,
    loadNames: ((Map<String, String>) -> Unit) -> Unit = NotificationRepository::loadNamesForAdmin
)
```

The admin's list of every campsite, where one can be deleted.

Outstanding issues: None known.


**Parameters**

- `toback`: called to return to the admin home
- `load`: loads every campsite; Firestore by default, replaced in tests
- `delete`: deletes a campsite by id and says whether it worked; Firestore by default, replaced in tests
- `loadNames`: loads user id -> name, to show owners; Firestore by default, replaced in tests

</details>

### CampsiteMapScreen.kt

Shown before the entrant has allowed the app to use their location. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteMapScreen.kt))

<details>
<summary>Show details (6 documented declarations)</summary>

#### val LOCATION_NEEDED

```kotlin
const val LOCATION_NEEDED
```

Shown before the entrant has allowed the app to use their location.

#### val LOCATION_OFF

```kotlin
const val LOCATION_OFF
```

Shown when location is turned off in the phone's settings.

#### val LOCATION_NOT_FOUND

```kotlin
const val LOCATION_NOT_FOUND
```

Shown when the phone couldn't find its position.

#### fun CampsiteMapScreen

```kotlin
fun CampsiteMapScreen(
    campsites: List<CampsiteModel>,
    onBackClick: () -> Unit,
    onCampsiteClick: (CampsiteModel) -> Unit,
    radiusKm: Int = NearbyCampsites.DEFAULT_RADIUS_KM,
    onRadiusChange: (Int) -> Unit = {},
    loading: Boolean = false,
    loadError: String = "",
    locationAllowed: (() -> Boolean)? = null,
    askForLocation: (((Boolean) -> Unit) -> Unit)? = null,
    findLocation: (((LocationResult) -> Unit) -> (() -> Unit))? = null,
    map: @Composable (LocationResult.Found, Int, List<NearbyCampsite>, (CampsiteModel) -> Unit) -> Unit = { position,
    radius,
    nearby,
    onOpen -> NearbyMap(position, radius, nearby, onOpen) }
)
```

The entrant's map of campsites within a radius of their phone (WOW factor: Map view).
The entrant picks the radius; the map shows their position, the radius and a pin for
each campsite inside it, and the list under it has the distances, nearest first.
Browse Campsites opens it.

It asks for the location permission when it opens. The position is kept in memory
only while the screen is open.

The map needs a Google Maps key in local.properties (see DEVELOPMENT.md); the list works
without one.

Outstanding issues: None known.


**Parameters**

- `campsites`: every campsite
- `onBackClick`: called when the back arrow or the phone's back button is pressed
- `onCampsiteClick`: called with the campsite the entrant opens
- `radiusKm`: the chosen radius in kilometres
- `onRadiusChange`: called with the radius the entrant picks
- `loading`: true while the campsites are loading
- `loadError`: shown instead of the count if the campsites couldn't be loaded, or ""
- `locationAllowed`: says whether the app may use the location; Android's answer when null
- `askForLocation`: asks for the permission and gives the answer; Android's dialog when null
- `findLocation`: finds the phone and gives back what stops it; DeviceLocation when null
- `map`: draws the map from the position, radius and campsites; a Google Map by default, replaced in tests

#### fun NearbyMap

```kotlin
fun NearbyMap(
    position: LocationResult.Found,
    radiusKm: Int,
    nearby: List<NearbyCampsite>,
    onOpen: (CampsiteModel) -> Unit
)
```

The map on CampsiteMapScreen: the entrant in blue, the radius as a circle, and a red
pin for each campsite. Pressing a pin shows its name, and pressing the name opens it.
Tests and previews get a placeholder (see LocalShowRealMaps).

Outstanding issues: None known.


**Parameters**

- `position`: where the entrant is
- `radiusKm`: the radius in kilometres
- `nearby`: the campsites inside it
- `onOpen`: called with the campsite whose name is pressed

#### fun radiusBounds

```kotlin
fun radiusBounds(center: LatLng, radiusKm: Int): LatLngBounds
```

The box around a circle, so the map can zoom to fit it.


**Parameters**

- `center`: the middle of the circle
- `radiusKm`: the circle's radius in kilometres

**Returns**

- the box

</details>

### CampsiteQrScreen.kt

QR code screen for one of the owner's campsites (US 02.02.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/CampsiteQrScreen.kt))

<details>
<summary>Show details (7 documented declarations)</summary>

#### fun CampsiteQrScreen

```kotlin
fun CampsiteQrScreen(campsite: CampsiteModel, onBackClick: () -> Unit = {})
```

QR code screen for one of the owner's campsites (US 02.02.01).

The app makes the QR code itself, so there is nothing to save: the code
holds the link "campermax://campsite/<campsite id>". Firestore gives every
campsite a different id, so every campsite gets a different code, and the
same campsite always gets the same code. The owner can print it on posters
or share the link with the Share button.

The QR picture is drawn with the ZXing core library (Apache 2.0,
https://github.com/zxing/zxing).

Entrants read the code in the app with ScanQrScreen (camera or an image).

Outstanding issues: None known.

**AI assistance (Samarth Sathya Karthik):** this code was implemented using
Claude AI; Samarth tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


**Parameters**

- `campsite`: the campsite to show the QR code for
- `onBackClick`: called when the back arrow is pressed

#### object CampsiteQr

```kotlin
object CampsiteQr
```

Makes the text and picture of a campsite's QR code (US 02.02.01).
linkFor, campsiteIdFrom and matrixFor have no Android code, so they are unit
tested in CampsiteQrTest.

##### val PREFIX

```kotlin
const val PREFIX
```

Every campsite link starts with this.

##### fun linkFor

```kotlin
fun linkFor(campsiteId: String): String
```

The text stored in a campsite's QR code.


**Parameters**

- `campsiteId`: the campsite's Firestore id

**Returns**

- e.g. "campermax://campsite/abc123"

##### fun campsiteIdFrom

```kotlin
fun campsiteIdFrom(text: String?): String?
```

Reads the campsite id back out of a scanned QR code.


**Parameters**

- `text`: what the scanner read, or null if it read nothing

**Returns**

- the campsite id, or null if it isn't one of our campsite codes

##### fun matrixFor

```kotlin
fun matrixFor(text: String, size: Int): BitMatrix
```

Turns text into a QR code grid with ZXing: true squares are black.


**Parameters**

- `text`: what the QR code should hold
- `size`: width and height in squares (pixels when drawn)

**Returns**

- the QR code grid

##### fun toBitmap

```kotlin
fun toBitmap(matrix: BitMatrix): Bitmap
```

Draws a QR code grid as a black and white picture.


**Parameters**

- `matrix`: the grid from matrixFor

**Returns**

- the picture to show on screen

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

Outstanding issues: None known.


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

Outstanding issues: None known.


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

Outstanding issues: None known.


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
The owner can also pick campsites that belong to other owners (US 02.04.08);
their own campsites are listed first.

Outstanding issues: None known.


**Parameters**

- `campsiteId`: id of the campsite the lottery is for; saving is refused if blank
- `campsiteName`: name shown in the title so the owner knows which campsite it is for
- `ownerId`: id of the signed-in owner; their own campsites are listed first and other owners' campsites are labelled
- `initialCampsites`: campsites to show right away (tests use this instead of Firestore)
- `initialSettings`: what the form starts with; empty by default
- `save`: stores the lottery and reports whether it worked; LotteryRepository.save by default, and replaced in tests so they don't need Firestore

</details>

### EditLotteryScreen.kt

Edit Lottery screen for one of the owner's campsites (US 02.04.06). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EditLotteryScreen.kt))

<details>
<summary>Show details (8 documented declarations)</summary>

#### fun EditLotteryScreen

```kotlin
fun EditLotteryScreen(
    campsiteId: String,
    ownerId: String = "",
    initialLotteries: List<Lottery> = emptyList(),
    initialCampsites: List<CampsiteModel> = emptyList(),
    save: (String, Map<String, Any?>, (Boolean) -> Unit) -> Unit = { id,
    fields,
    onDone -> updateLottery(id, fields, onDone) }
)
```

Edit Lottery screen for one of the owner's campsites (US 02.04.06).

First it lists the lotteries this campsite is in. The owner taps one, and
the same LotterySettingsForm used by Create Lottery opens, filled in with
that lottery's name, registration period, booking period, number of winners and
waiting list limit, plus checkboxes for which campsites are in it.
Save checks the changes and writes only those fields to Firestore, so the
waiting list and any winners stay as they are. Entrants see the new values
the next time they open the campsite.

Once the winners have been drawn the lottery can't be changed: the screen
says so and Save is turned off.

Outstanding issues: None known.

**AI assistance (Samarth Sathya Karthik):** this code was implemented using
Claude AI; Samarth tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


**Parameters**

- `campsiteId`: id of the campsite whose lotteries to list
- `ownerId`: id of the signed-in owner, used to list their campsites for the checkboxes
- `initialLotteries`: lotteries to show right away (tests use this instead of Firestore)
- `initialCampsites`: campsites to show right away (tests use this instead of Firestore)
- `save`: writes the changed fields; updateLottery by default, and replaced in tests

#### val SAVE_FAILED_MESSAGE

```kotlin
const val SAVE_FAILED_MESSAGE
```

Shown when saving fails, which includes the winners being drawn while the form was open.

#### val DRAWN_MESSAGE

```kotlin
const val DRAWN_MESSAGE
```

Shown when the owner opens a lottery whose winners were already drawn.

#### fun lotterySettingsFrom

```kotlin
fun lotterySettingsFrom(lottery: Lottery, zone: ZoneId = ZoneId.systemDefault()): LotterySettings
```

Fills LotterySettings in from a saved lottery, so the form shows its values.

The date picker works with midnight UTC of the picked day, but the lottery
stores registration as times in the owner's zone. So the registration times
are turned back into "which day" and then into midnight UTC. Booking dates
are already stored as picker values, and 0 means not set.


**Parameters**

- `lottery`: the saved lottery
- `zone`: the owner's time zone

**Returns**

- the settings to show in LotterySettingsForm

#### fun editLotteryError

```kotlin
fun editLotteryError(
    lottery: Lottery,
    settings: LotterySettings,
    campsiteIds: List<String>,
    now: Long = System.currentTimeMillis(),
    zone: ZoneId = ZoneId.systemDefault()
): String?
```

Checks an edit before saving, top to bottom (US 02.04.06).


**Parameters**

- `lottery`: the lottery as it is saved now
- `settings`: what the owner changed it to
- `campsiteIds`: the campsites ticked in the form
- `now`: the current time in milliseconds
- `zone`: the owner's time zone

**Returns**

- a message to show the owner, or null if it can be saved

#### fun lotteryChanges

```kotlin
fun lotteryChanges(
    settings: LotterySettings,
    campsiteIds: List<String>,
    zone: ZoneId = ZoneId.systemDefault()
): Map<String, Any?>
```

Turns the edited settings into the Firestore fields to change.
The waiting list, winners and drawn flag are not in it, so they stay as they are.
A value of null means "remove this field" (the booking period or limit was cleared).


**Parameters**

- `settings`: the edited settings
- `campsiteIds`: the campsites ticked in the form; the first is the main one
- `zone`: the owner's time zone

**Returns**

- field name -> new value

#### fun canWriteLotteryEdit

```kotlin
fun canWriteLotteryEdit(latest: Lottery?, fields: Map<String, Any?>): Boolean
```

Says whether an edit may still be written, checked against the lottery as it
is in Firestore at that moment. The form may have been open for a while, so
the winners may have been drawn or more entrants may have joined since.


**Parameters**

- `latest`: the lottery as it is saved right now, or null if it is gone
- `fields`: field name -> new value, from lotteryChanges

**Returns**

- true if it isn't drawn and the limit isn't below the waiting list

#### fun updateLottery

```kotlin
fun updateLottery(lotteryId: String, fields: Map<String, Any?>, onDone: (Boolean) -> Unit)
```

Writes the changed fields to one lottery in Firestore, as the owner.
Fields whose value is null are deleted from the document. It runs in a
transaction with canWriteLotteryEdit, so a draw that happens meanwhile wins.


**Parameters**

- `lotteryId`: the lottery's Firestore id
- `fields`: field name -> new value, from lotteryChanges
- `onDone`: gets true once it is saved, false if it failed

</details>

### EntrantCardForListUI.kt

One entrant on the admin's list, with a delete button that asks first. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantCardForListUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun EntrantCardui

```kotlin
fun EntrantCardui (currentrant: EntrantProfile, onDelete: () -> Unit)
```

One entrant on the admin's list, with a delete button that asks first.

Outstanding issues: None known.


**Parameters**

- `currentrant`: the entrant to show
- `onDelete`: called once the admin confirms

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

Despite its name, this is the campsite owner sign-up flow; AuthGate shows the entrant home.

Outstanding issues: None known.

</details>

### EntrantHomeScreenUI.kt

Displays the entrant home screen. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantHomeScreenUI.kt))

<details>
<summary>Show details (4 documented declarations)</summary>

#### fun EntrantHomeScreenUI

```kotlin
fun EntrantHomeScreenUI(
    onExit: () -> Unit,
    onBrowseClick: () -> Unit = {},
    adminActing: Boolean = false
)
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

Outstanding issues: None known.


**Parameters**

- `onExit`: called when SIGNOUT is pressed
- `onBrowseClick`: called when the Browse Campsites card is pressed
- `adminActing`: true when an admin uses this screen with their admin account (US 03.11.01): Delete Profile is hidden, because it would delete the admin account, and Signout becomes Back to Admin

#### fun profileImageEntrant

```kotlin
fun profileImageEntrant(uid:String)
```

The entrant's profile picture, with buttons to add, change or remove it
(US 01.08.02). Pictures are kept in Storage and the link is saved in "Users".

Outstanding issues: None known.


**Parameters**

- `uid`: the signed in entrant's id

#### fun ProfileImage

```kotlin
fun ProfileImage(URL:String)
```

A profile picture loaded from its link.


**Parameters**

- `URL`: the picture's download link

#### fun defaultIcon

```kotlin
fun defaultIcon()
```

The icon shown when an entrant has no profile picture.

</details>

### EntrantProfileActivity.kt

Opens the entrant's My Profile page (EntrantProfileScreen). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantProfileActivity.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### class EntrantProfileActivity

```kotlin
class EntrantProfileActivity : ComponentActivity()
```

Opens the entrant's My Profile page (EntrantProfileScreen).

It is started by the profile icon on the entrant home screen. The back arrow
closes it and goes back to the home screen.

Used for US 01.07.03.

Outstanding issues: None known.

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

Outstanding issues: None known.

**AI assistance (Parneet Kaur):** part of this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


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

### ImagesListUI.kt

The admin's list of every uploaded campsite and profile image, where one can be deleted. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ImagesListUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun ImagesListUI

```kotlin
fun ImagesListUI (
    toback: ()->Unit,
    load: ((List<ImageAdmin>) -> Unit, (String) -> Unit) -> Unit = AdminRepository::gettingAllImages,
    delete: (ImageAdmin, () -> Unit, (String) -> Unit) -> Unit = AdminRepository::ImageDelete
)
```

The admin's list of every uploaded campsite and profile image, where one can
be deleted.

Outstanding issues: None known.


**Parameters**

- `toback`: called to return to the admin home
- `load`: loads every image, or gives an error; Firestore by default, replaced in tests
- `delete`: deletes one image; Storage and Firestore by default, replaced in tests

</details>

### LoginScreenUI.kt

The campsite owner login screen: the CamperMax logo, then a white panel with email and password, SIGN IN and Create Account, on the app's green (the same look as Browse Campsites). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LoginScreenUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun LoginScreenUI

```kotlin
fun LoginScreenUI (
    onLoginSuccess: () -> Unit = {},
    onBackClick: () -> Unit = {},
    signIn: (String, String, (String?) -> Unit) -> Unit = OwnerAccess::signIn
)
```

The campsite owner login screen: the CamperMax logo, then a white panel with
email and password, SIGN IN and Create Account, on the app's green (the same
look as Browse Campsites). Signs in through OwnerAccess.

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

Outstanding issues: None known.


**Parameters**

- `onLoginSuccess`: called after the owner signs in successfully
- `onBackClick`: called when the back arrow (or the phone's back button)
- `signIn`: signs in and gives null or a message; OwnerAccess.signIn by default, replaced in tests is pressed, to return to the welcome screen

</details>

### LotteryCampsitesScreen.kt

Loads the newest lottery for a campsite and the names of its campsites, and lets the owner remove one before registration opens (US 02.04.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryCampsitesScreen.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun LotteryCampsitesScreen

```kotlin
fun LotteryCampsitesScreen(campsiteId: String, ownerId: String)
```

Loads the newest lottery for a campsite and the names of its campsites, and
lets the owner remove one before registration opens (US 02.04.02).

The rule (not after registration opens, never the last campsite) is in
Lottery.removeCampsite. The change is saved with LotteryRepository.updateCampsites.

Campsites that belong to another owner are shown with "(other owner)" and
can't be removed from here (US 02.04.08).


**Parameters**

- `campsiteId`: id of the owner's campsite whose lottery is shown
- `ownerId`: id of the signed-in owner; campsites of other owners can't be removed by them (US 02.04.08)

#### fun LotteryCampsitesList

```kotlin
fun LotteryCampsitesList(
    campsites: List<Pair<String, String>>,
    registrationStarted: Boolean,
    message: String,
    onRemove: (String) -> Unit,
    otherOwnerIds: Set<String> = emptySet()
)
```

Shows the campsites of a lottery, each with a Remove button.
Does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `campsites`: every campsite in the lottery as (id, name)
- `registrationStarted`: true once registration has opened; Remove is turned off then
- `message`: what to show under the list ("Saving...", errors)
- `onRemove`: called with the campsite's id when the owner presses Remove
- `otherOwnerIds`: ids of campsites that belong to another owner (US 02.04.08); they can't be removed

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

Outstanding issues: None known.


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
    isDrawn: Boolean,
    winnerStatuses: List<String> = emptyList()
)
```

Shows the WAITLIST and WINNERS tabs from the mockup.
Does not talk to Firestore, so it can be tested on its own.


**Parameters**

- `lottery`: the lottery being shown
- `waitlistNames`: names of everyone who joined the waitlist
- `winnerNames`: names of the entrants the draw picked
- `isDrawn`: true once the draw has happened
- `winnerStatuses`: each winner's offer status, in the same order as winnerNames (US 01.04.03)

</details>

### LotteryUI.kt

The lottery part of the entrant's campsite details screen. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryUI.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### fun LotterySection

```kotlin
fun LotterySection(campsiteId: String)
```

The lottery part of the entrant's campsite details screen.

What it does:
- Loads the campsite's open lottery, or says there isn't one.
- Shows the days left and how many people are on the waiting list.
- Lets the signed-in entrant join or leave the waiting list.
- Shows a message after each join or leave.

Browse puts it in CampsiteDetailedCard's action area. It talks to Firestore;
LotteryButton below only draws the info and buttons, so it can be tested on its own.

Used for US 01.01.06 (join from the details screen), US 01.02.01 (join the
waiting list) and US 01.02.02 (leave the waiting list).

Outstanding issues: None known.

**AI assistance (Parneet Kaur):** part of this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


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
    onLeave: () -> Unit,
    lotteryName: String = ""
)
```

Shows the lottery info and the Join or Leave button (US 01.02.01, 01.02.02).

Shows "Join Waiting List" if the entrant hasn't joined, and "Leave Waiting List"
if they have. It has no Firestore code, so it is tested on its own (LotteryButtonTest).


**Parameters**

- `isOnWaitingList`: true if the entrant already joined
- `waitingListSize`: how many people are on the waiting list
- `daysLeft`: full days until registration closes
- `message`: text shown under the button, or "" for none
- `onJoin`: called when Join is pressed
- `onLeave`: called when Leave is pressed
- `lotteryName`: the owner's name for the lottery, or "" to show none (US 02.04.06)

#### fun LotteryButtonPreview

```kotlin
fun LotteryButtonPreview()
```

Android Studio preview of an open lottery the entrant hasn't joined.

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

Outstanding issues: None known.

Android Studio preview of CampsiteDescriptionCard with a sample campsite.

Android Studio preview of CampsiteDetailedCard with a sample campsite.

</details>

### MessagingScreen.kt

The messages about one reservation, oldest first, with a box to write another (US 01.14.01, 02.12.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/MessagingScreen.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun MessagingScreen

```kotlin
fun MessagingScreen(
    reservationId: String,
    isOwner: Boolean,
    onBackClick: () -> Unit = {},
    lotteryId: String = "",
    entrantId: String = "",
    campsiteId: String = "",
    load: (String, (List<Message>?) -> Unit) -> Unit = { id,
    onResult -> val db = if (isOwner) FirebaseSecurity.ownerDb else FirebaseSecurity.db MessageRepository.getMessageThread(id, lotteryId, entrantId, db, onResult) },
    send: (Message, (Boolean) -> Unit) -> Unit = { message,
    onDone -> if (isOwner) MessageRepository.saveFromOwner(message, entrantId, campsiteId, onDone = onDone) else MessageRepository.save(message, onDone = onDone) }
)
```

The messages about one reservation, oldest first, with a box to write another
(US 01.14.01, 02.12.01).

It covers the whole screen, so it looks the same wherever it is opened from: the
Lottery tab, or a reservation card inside a scrolling list.

An owner's message also notifies the entrant (US 02.12.01).

Outstanding issues: None known.


**Parameters**

- `reservationId`: the reservation the messages are about
- `isOwner`: true when the campsite owner is looking
- `onBackClick`: called when the back arrow or the phone's back button is pressed
- `lotteryId`: the lottery that was won, to also find the entrant's older messages, or ""
- `entrantId`: the entrant who made the reservation, or ""
- `campsiteId`: the reserved campsite, for the notification to the entrant, or ""
- `load`: loads the messages; Firestore with the right login by default, replaced in tests
- `send`: saves a message and says whether it worked; Firestore by default, replaced in tests

#### fun MessageCard

```kotlin
fun MessageCard(message: Message, isOwner: Boolean)
```

One message, with who wrote it and when.


**Parameters**

- `message`: the message
- `isOwner`: true when the campsite owner is looking

</details>

### MyEntriesActivity.kt

Opens the "My Reservations & Entries" screen (MyEntriesScreen). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/MyEntriesActivity.kt))

<details>
<summary>Show details (5 documented declarations)</summary>

#### class MyEntriesActivity

```kotlin
class MyEntriesActivity : ComponentActivity()
```

Opens the "My Reservations & Entries" screen (MyEntriesScreen). Started by
the "My Reservations & Entries" card on the entrant home screen. The back
arrow closes it. A win's notification opens it on the Lottery tab (US 01.03.01).

Used for US 01.02.01, US 01.02.02 and US 01.03.01.

Outstanding issues: None known.


**AI assistance (Parneet Kaur):** part of this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

##### companion object Companion

```kotlin
companion object
```

Which tab to open, and how to open a win's offer.

##### val WAITLISTED_TAB

```kotlin
const val WAITLISTED_TAB
```

The position of the Waitlisted tab, which opens first.

##### val LOTTERY_TAB

```kotlin
const val LOTTERY_TAB
```

The position of the Lottery tab, where offers are.

##### fun offerIntent

```kotlin
fun offerIntent(context: Context, lotteryId: String): Intent
```

Makes the intent that opens a win's offer on the Lottery tab (US 01.03.01).


**Parameters**

- `context`: the app context
- `lotteryId`: the lottery that was won, or "" if not known

**Returns**

- the intent

</details>

### MyEntriesScreen.kt

The "My Reservations & Entries" screen from our mockups (entrant screen 9). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/MyEntriesScreen.kt))

<details>
<summary>Show details (9 documented declarations)</summary>

#### fun MyEntriesScreen

```kotlin
fun MyEntriesScreen(
    onBackClick: () -> Unit,
    startTab: Int = MyEntriesActivity.WAITLISTED_TAB,
    offerLotteryId: String = "",
    lotteryTab: @Composable (String) -> Unit = { LotteryResultsTab(it) }
)
```

The "My Reservations & Entries" screen from our mockups (entrant screen 9).
It has three tabs: Reservations, Waitlisted and Lottery.

The Waitlisted tab is done: it lists every lottery waiting list the entrant
is on, how many days are left, and a Leave Waitlist button.
Used for US 01.02.01 (see the waiting lists I joined) and
US 01.02.02 (leave a waiting list).

The Lottery tab (LotteryResultsTab) shows the entrant's draw results, and
lets a winner reserve dates inside the booking period (US 02.05.01,
US 02.04.04).

The Reservations tab (ActiveReservationsTab) shows the active and past reservations.

Outstanding issues: None known.

**AI assistance (Parneet Kaur):** part of this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


**Parameters**

- `onBackClick`: called when the back arrow is pressed
- `startTab`: the tab that is open first
- `offerLotteryId`: the lottery whose offer is shown first on the Lottery tab, or ""
- `lotteryTab`: shows the Lottery tab for that lottery; replaced in tests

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

Text for a winner's reservation, e.g. "Reserved: 2026-11-10 to 2026-11-12",
or that it was cancelled or rejected.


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

### NotificationLogsUI.kt

The admin's log screens, opened from the admin home screen. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/NotificationLogsUI.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun NotificationLogsUI

```kotlin
fun NotificationLogsUI(ownerMessagesOnly: Boolean, toback: () -> Unit)
```

The admin's log screens, opened from the admin home screen.

If ownerMessagesOnly is false, it shows every notification the app sent
(US 03.08.01). If it is true, it shows only the messages campsite owners
sent to entrants (US 03.12.01): to a waitlist (US 02.10.01) and about a
reservation (US 02.12.01). Each row shows the title, the text, who
got it, the campsite and the time. Names are shown instead of ids when we
can find them.

Used for US 03.08.01 and US 03.12.01.

**AI assistance (Parneet Kaur):** this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

Outstanding issues: None known.


**Parameters**

- `ownerMessagesOnly`: true to show only owner messages, false to show all notifications
- `toback`: called when the back arrow or "Go Back" is pressed

#### fun NotificationLogList

```kotlin
fun NotificationLogList(
    title: String,
    logs: List<EntrantNotification>,
    names: Map<String, String>,
    loading: Boolean,
    message: String,
    toback: () -> Unit
)
```

The list part of the log screen. It is separate so we can test it without Firestore.


**Parameters**

- `title`: the screen's title
- `logs`: the notifications to show, newest first
- `names`: a map of id to name for users and campsites
- `loading`: true while the logs are loading
- `message`: an error message, or ""
- `toback`: called when the back arrow or "Go Back" is pressed

</details>

### NotificationsActivity.kt

Opens the Notifications screen (NotificationsScreen). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/NotificationsActivity.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### class NotificationsActivity

```kotlin
class NotificationsActivity : ComponentActivity()
```

Opens the Notifications screen (NotificationsScreen). It is started by the
"Notifications" card on the entrant home screen, or when a pop-up is
tapped. The back arrow closes it.

Used for US 01.03.01, US 01.03.02 and US 01.10.01.

**AI assistance (Parneet Kaur):** this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

Outstanding issues: None known.

##### fun onCreate

```kotlin
override fun onCreate(savedInstanceState: Bundle?)
```

Shows the Notifications screen.


**Parameters**

- `savedInstanceState`: saved state from Android (not used)

</details>

### NotificationsScreen.kt

The entrant's Notifications screen. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/NotificationsScreen.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### fun NotificationsScreen

```kotlin
fun NotificationsScreen(onBackClick: () -> Unit)
```

The entrant's Notifications screen. It opens from the "Notifications" card
on the home screen, or when a pop-up is tapped. Tapping a win opens its offer.

It shows all the entrant's notifications: lottery wins and losses,
reservations, cancellations and owner messages. At the top there is a
switch to turn notifications off, and a button to download the entrant's
reservations as a CSV file.

Used for US 01.03.01, US 01.03.02, US 01.05.02, US 01.07.02 and US 01.10.01.

**AI assistance (Parneet Kaur):** this code was written with Claude; Parneet tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

Outstanding issues: turning notifications off only stops the pop-ups; they are still listed
here.


**Parameters**

- `onBackClick`: called when the back arrow is pressed

#### fun OptOutRow

```kotlin
fun OptOutRow(optedOut: Boolean, onChange: (Boolean) -> Unit)
```

The switch to turn notifications on or off (US 01.10.01).


**Parameters**

- `optedOut`: true if notifications are off right now
- `onChange`: called with true when the entrant turns them off, and false when they turn them on

#### fun NotificationCard

```kotlin
fun NotificationCard(
    title: String,
    campsiteName: String,
    text: String,
    time: String,
    onClick: (() -> Unit)? = null
)
```

One notification in the list.


**Parameters**

- `title`: the title, like "You won the lottery!"
- `campsiteName`: the campsite name, or "" if we don't know it
- `text`: the notification text
- `time`: when it was sent
- `onClick`: called when the card is tapped, or null if there is nothing to open

</details>

### OwnerCardUIforList.kt

One owner on the admin's list, with a delete button that asks first. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/OwnerCardUIforList.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun OwnerCardUIlIST

```kotlin
fun OwnerCardUIlIST (currowner: Owner, onDelete: () -> Unit)
```

One owner on the admin's list, with a delete button that asks first.

Outstanding issues: None known.


**Parameters**

- `currowner`: the owner to show
- `onDelete`: called once the admin confirms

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
    onMyCampsitesClick: () -> Unit = {},
    onReservationsClick: () -> Unit = {},
    onNotificationsClick: () -> Unit = {},
    adminActing: Boolean = false
)
```

The campsite owner's home screen: a welcome line and cards for the owner's
screens, in the app's green look (the same as Browse Campsites and the
entrant home). OwnerScreens decides what each card opens.

Used for US 02.01.01 (Register a Campsite), US 02.03.01 (My Campsites) and
US 02.07.01, 02.07.02, 02.07.03 (Reservations).

Outstanding issues: None known.


**Parameters**

- `onSignOut`: called when Sign Out is pressed
- `onRegisterClick`: called when Register a Campsite is pressed
- `onMyCampsitesClick`: called when My Campsites is pressed
- `onReservationsClick`: called when Reservations is pressed
- `adminActing`: true when an admin uses the owner screens (US 03.11.01), so the button says it goes back to the admin home **AI assistance (Samarth Sathya Karthik):** the Reservations card was implemented using Claude AI; Samarth tested it and checked that it works. Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

</details>

### OwnerNotificationLogScreen.kt

The list of notifications an owner has sent, opened from the owner home screen (US 02.10.02). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/OwnerNotificationLogScreen.kt))

<details>
<summary>Show details (3 documented declarations)</summary>

#### fun OwnerNotificationLogScreen

```kotlin
fun OwnerNotificationLogScreen(
    onBack: () -> Unit,
    ownerId: String,
    loadLogs: (String, (List<EntrantNotification>) -> Unit, (String) -> Unit) -> Unit = { id,
    onResult,
    onError -> NotificationRepository.getSentNotificationsForOwner(onResult = onResult, onError = onError, ownerId = id) },
    loadNames: ((Map<String, String>) -> Unit) -> Unit = NotificationRepository::loadNamesForOwner,
    loadLotteries: (List<String>, (Map<String, Lottery?>) -> Unit) -> Unit = LotteryRepository::getByIdsForOwner
)
```

The list of notifications an owner has sent, opened from the owner home screen
(US 02.10.02).

Adapted from NotificationLogsUI in NotificationLogsUI.kt


**Parameters**

- `onBack`: called when the back arrow or "Go Back" is pressed
- `ownerId`: owner's Firestore ID
- `loadLogs`: loads the owner's sent notifications, with a callback for the list and one for an error; replaced in tests
- `loadNames`: loads a map of id to name; replaced in tests
- `loadLotteries`: loads the lotteries the notifications went to; replaced in tests

#### fun OwnerNotificationLogList

```kotlin
fun OwnerNotificationLogList(
    title: String,
    logs: List<EntrantNotification>,
    names: Map<String, String>,
    lotteries: Map<String, Lottery?>,
    loading: Boolean,
    message: String,
    onBack: () -> Unit
)
```

The list part of the log screen. Adapted from NotificationLogList in NotificationLogsUI.kt


**Parameters**

- `title`: the screen's title
- `logs`: the notifications to show, newest first
- `names`: a map of id to name for users and campsites
- `lotteries`: lottery id to lottery, or null for a deleted one; see lotterySentTo
- `loading`: true while the logs are loading
- `message`: an error message, or ""
- `onBack`: called when the back arrow or "Go Back" is pressed

#### fun lotterySentTo

```kotlin
fun lotterySentTo(
    lotteryId: String,
    lotteries: Map<String, Lottery?>,
    names: Map<String, String>,
    zone: ZoneId = ZoneId.systemDefault()
): String
```

Says which lottery a notification was sent to, in words an owner can recognise
instead of its Firestore id (US 02.10.02): the campsites, the lottery's name if it
has one, and its registration period. For example
"Lake Site, Summer draw (registration Nov 1 to Nov 21, 2026)".


**Parameters**

- `lotteryId`: the lottery's id
- `lotteries`: lottery id to lottery; null for a deleted lottery, and missing while it is loading or if it failed to load
- `names`: campsite id to campsite name; campsites that aren't in it are left out
- `zone`: the time zone to show the dates in; the phone's by default

**Returns**

- the text to show after "To: "

</details>

### OwnerNotifyEntrantsScreen.kt

Screen where the owner writes a notification to everyone on a lottery's waitlist (US 02.10.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/OwnerNotifyEntrantsScreen.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun OwnerNotifyEntrantsScreen

```kotlin
fun OwnerNotifyEntrantsScreen(
    onBackClick: () -> (Unit),
    lottery: Lottery,
    send: (Lottery, String, String, (Int?) -> Unit) -> Unit = ::notifyWaitlist
)
```

Screen where the owner writes a notification to everyone on a lottery's
waitlist (US 02.10.01). notifyWaitlist sends it.

Outstanding issues: None known.


**Parameters**

- `onBackClick`: called when the back arrow is pressed
- `lottery`: the lottery whose waitlist gets the message
- `send`: sends it and gives how many entrants got it, or null if it failed; replaced in tests

</details>

### OwnerProfileListUI.kt

The admin's list of campsite owners, where one can be deleted. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/OwnerProfileListUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun OwnerProfileListUI

```kotlin
fun OwnerProfileListUI(
    toback:()->Unit,
    listen: ((List<Owner>) -> Unit) -> (() -> Unit) = { onList -> val listener = AdminRepository.retrieveAllOwners(onList); { listener.remove() } },
    delete: (String, (Boolean) -> Unit) -> Unit = AdminRepository::deleteOwner
)
```

The admin's list of campsite owners, where one can be deleted.

Outstanding issues: None known.


**Parameters**

- `toback`: called to return to the admin home
- `listen`: follows the list and gives back what stops it; Firestore by default, replaced in tests
- `delete`: deletes a profile by id and says whether it worked; Firestore by default, replaced in tests

</details>

### OwnerReservationsScreen.kt

Reservations screen for the campsite owner, with three tabs ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/OwnerReservationsScreen.kt))

<details>
<summary>Show details (8 documented declarations)</summary>

#### fun OwnerReservationsScreen

```kotlin
fun OwnerReservationsScreen(
    ownerId: String,
    onBackClick: () -> Unit = {},
    loadReservations: (String, (List<OwnerReservationRow>) -> Unit) -> Unit = { id,
    onResult -> loadOwnerReservations(id, onResult) },
    reject: (String, String, String, (Boolean) -> Unit) -> Unit = { reservationId,
    entrantId,
    campsiteId,
    onDone -> ReservationRepository.rejectReservation(reservationId, entrantId, campsiteId, onDone) }
)
```

Reservations screen for the campsite owner, with three tabs:
- Active: stays that are coming up or happening now (US 02.07.01)
- Past: stays that are over (US 02.07.02)
- Cancelled: stays the entrant cancelled or the owner rejected (US 02.07.03)

It loads the owner's campsites, then every reservation for them, then the
entrants' names (see loadOwnerReservations). Each tab is a filter on the
same list, using Reservation.isActive, isPast and isCancelled. The list is
loaded again every time the screen opens, so it shows new reservations and
cancellations.

Reject (US 02.08.01) marks the reservation as rejected and loads the list
again, so it moves to the Cancelled tab.

Outstanding issues: None known.

**AI assistance (Samarth Sathya Karthik):** this code was implemented using
Claude AI; Samarth tested it and checked that it works.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


**Parameters**

- `ownerId`: user id of the signed in campsite owner
- `onBackClick`: called when the back arrow is pressed
- `loadReservations`: loads the rows to show; loadOwnerReservations by default, and replaced in tests so they don't need Firestore
- `reject`: rejects a reservation (its id, entrant id and campsite id) and says whether it worked; ReservationRepository.rejectReservation by default

#### data class OwnerReservationRow

```kotlin
data class OwnerReservationRow(
    val reservation: Reservation,
    val entrantName: String,
    val campsiteName: String
)
```

One reservation as the owner sees it: the reservation plus the names to
show for the entrant and the campsite.


**Properties**

- `reservation`: the reservation from Firestore
- `entrantName`: the entrant's name from their profile
- `campsiteName`: the name of the reserved campsite

#### enum class ReservationTab

```kotlin
enum class ReservationTab(val label: String)
```

The three tabs on the Reservations screen.

#### fun reservationsForTab

```kotlin
fun reservationsForTab(
    rows: List<OwnerReservationRow>,
    tab: ReservationTab,
    today: String
): List<OwnerReservationRow>
```

Picks the rows that belong on one tab, in the order to show them.
- Active: soonest first
- Past: most recent first
- Cancelled: most recently cancelled first

It has no Android code, so it is unit tested in OwnerReservationsTest.


**Parameters**

- `rows`: every reservation for the owner's campsites
- `tab`: which tab is open
- `today`: today's date as YYYY-MM-DD

**Returns**

- the rows to show on that tab

#### fun cancelledByText

```kotlin
fun cancelledByText(reservation: Reservation): String
```

Says who called off a cancelled reservation (US 02.07.03).


**Parameters**

- `reservation`: a cancelled or rejected reservation

**Returns**

- "Rejected by owner" or "Cancelled by entrant"

#### fun OwnerReservationsList

```kotlin
fun OwnerReservationsList(
    rows: List<OwnerReservationRow>,
    loading: Boolean = false,
    onBackClick: () -> Unit = {},
    today: String = LocalDate.now().toString(),
    onReject: (String, String,String) -> Unit = {_,
    _,
    _ ->},
    message: String = ""
)
```

Draws the Reservations screen: the green header, the three tab buttons and
the cards for the open tab. It does not talk to Firestore, so it can be
tested on its own (OwnerReservationsScreenTest).


**Parameters**

- `rows`: every reservation for the owner's campsites
- `loading`: true until Firestore has answered
- `onBackClick`: called when the back arrow is pressed
- `today`: today's date as YYYY-MM-DD; tests pass a fixed date
- `onReject`: called with the reservation, entrant and campsite ids once the owner confirms
- `message`: an error to show under the tabs, or "" for none

#### fun loadOwnerReservations

```kotlin
fun loadOwnerReservations(ownerId: String, onResult: (List<OwnerReservationRow>) -> Unit)
```

Loads everything the Reservations screen shows, in three steps:
1. the owner's campsites (for their ids and names)
2. every reservation for those campsites
3. the names of the entrants who made them


**Parameters**

- `ownerId`: user id of the signed in campsite owner
- `onResult`: gets one row per reservation; empty if there are none

#### fun addNames

```kotlin
fun addNames(
    reservations: List<Reservation>,
    campsiteNames: Map<String, String>,
    onResult: (List<OwnerReservationRow>) -> Unit
)
```

Looks up the entrants' names and pairs each reservation with its names.
Shared by the Reservations screen and the booked dates screen.


**Parameters**

- `reservations`: the reservations to name
- `campsiteNames`: campsite id -> campsite name
- `onResult`: gets one row per reservation

</details>

### OwnerScreens.kt

Shows whichever campsite owner screen is open and moves between them: the owner home, Register Campsite (US 02.01.01, US 02.01.02), My Campsites (US 02.03.01), one campsite's details and editing them (US 02.01.04), changing its map location with LocationPickerDialog (US 02.01.03), its lottery's waitlist and winners (US 02.05.01, US 02.09.01) and Create Lottery (US 02.04.01, US 02.04.03, US 02.04.04, US 02.04.05, US 02.04.07). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/OwnerScreens.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun OwnerScreens

```kotlin
fun OwnerScreens(
    ownerId: String,
    onSignOut: () -> Unit,
    adminActing: Boolean = false,
    drawDueLotteries: (String) -> Unit = {}
)
```

Shows whichever campsite owner screen is open and moves between them: the
owner home, Register Campsite (US 02.01.01, US 02.01.02), My Campsites
(US 02.03.01), one campsite's details and editing them (US 02.01.04), changing its map
location with LocationPickerDialog (US 02.01.03), its lottery's
waitlist and winners (US 02.05.01, US 02.09.01) and Create Lottery
(US 02.04.01, US 02.04.03, US 02.04.04, US 02.04.05, US 02.04.07).

Part 4 screens: Reservations with Active, Past and Cancelled tabs
(US 02.07.01, 02.07.02, 02.07.03), a campsite's booked dates (US 02.06.01),
Edit Lottery (US 02.04.06) and the campsite's QR code (US 02.02.01). Only the
campsite's own owner sees the Edit details button (US 02.01.03).

It works like AuthGate: one variable holds the name of the open screen, and
each screen gets callbacks that change it. The back arrows and the phone's
back button go one step back, as ownerBackTarget says.

Outstanding issues: None known.

**AI assistance (Samarth Sathya Karthik):** the Part 4 routes and buttons
were implemented using Claude AI; Samarth tested them and checked that they work.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai


**Parameters**

- `ownerId`: user id of the signed in owner; saved on new campsites and used to load My Campsites
- `onSignOut`: called when the owner presses Sign Out on the owner home
- `adminActing`: true when an admin uses these screens with their admin account (US 03.11.01); the owner home's button then goes back to the admin home
- `drawDueLotteries`: draws the owner's lotteries that are due, once, when these screens open after signing in (US 02.05.01). AuthGate passes LotteryRepository.drawDueForOwner; it does nothing by default, so tests don't need Firestore

#### fun ownerBackTarget

```kotlin
fun ownerBackTarget(screen: String): String
```

Says which owner screen the back arrow or the phone's back button leads to.
Details goes back to My Campsites; the waitlist, Create Lottery, the
lottery's campsites, Edit, booked dates, Edit Lottery and the QR code go
back to details; and everything else (including Reservations) goes back to
the owner home.


**Parameters**

- `screen`: the name of the screen that is open now

**Returns**

- the name of the screen to go back to

</details>

### profilesListUI.kt

The admin's list of entrants, where one can be deleted. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/profilesListUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun ProfilesListUI

```kotlin
fun ProfilesListUI(
    toback:()->Unit,
    listen: ((List<EntrantProfile>) -> Unit) -> (() -> Unit) = { onList -> val listener = AdminRepository.retrieveAllEntrants(onList); { listener.remove() } },
    delete: (String, (Boolean) -> Unit) -> Unit = AdminRepository::deleteUser
)
```

The admin's list of entrants, where one can be deleted.

Outstanding issues: None known.


**Parameters**

- `toback`: called to return to the admin home
- `listen`: follows the list and gives back what stops it; Firestore by default, replaced in tests
- `delete`: deletes a profile by id and says whether it worked; Firestore by default, replaced in tests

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
    onSaved: (CampsiteModel) -> Unit = {},
    save: (CampsiteModel, (Boolean) -> Unit) -> Unit = CampsiteRepository::save
)
```

Register Campsite screen for the campsite owner (US 02.01.01, US 02.01.02).
The owner fills in the campsite's details and presses Save. CampsiteForm
checks what was typed and builds a CampsiteModel, then CampsiteRepository
stores it in Firestore so entrants can find it.

The campsite's map location is chosen by dropping a pin on a Google Map in
LocationPickerDialog. It is optional: a campsite saved without a pin shows
"No location yet" on its details.

The optional image (US 02.01.02): Upload image opens the phone's photo
picker, the picture is uploaded to Firebase Storage as the owner, and its
link is saved on the campsite. Remove takes the image off the campsite.

Only the owner who registered a campsite can save changes to it
(US 02.01.03, checked with CampsiteForm.canEdit).

Outstanding issues: None known.

**AI assistance (Samarth Sathya Karthik):** the image section and the owner
check were implemented using Claude AI; Samarth tested them and checked that they work.

Anthropic. (2026). *Claude* (Claude Opus 5.5) [Large language model]. https://claude.ai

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
- `save`: saves a campsite and says whether it worked; Firestore by default, replaced in tests

</details>

### RegisteredCampsitesScreen.kt

Registered Campsites screen for the campsite owner (US 02.03.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/RegisteredCampsitesScreen.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### fun RegisteredCampsitesScreen

```kotlin
fun RegisteredCampsitesScreen(
    ownerId: String = "",
    onCampsiteClick: (CampsiteModel) -> Unit = {},
    loadCampsites: (String, () -> Unit, (List<CampsiteModel>) -> Unit) -> Unit = { id,
    onFailure,
    onResult -> CampsiteRepository.getByOwner(id, onFailure, onResult) }
)
```

Registered Campsites screen for the campsite owner (US 02.03.01).
Loads the owner's campsites from Firestore with CampsiteRepository and
shows them with RegisteredCampsitesList.

Outstanding issues: None known.


**Parameters**

- `ownerId`: user id of the signed in campsite owner
- `onCampsiteClick`: called with the campsite the owner taps; the screen that shows this list decides what opens (OwnerScreens opens its details)
- `loadCampsites`: loads the owner's campsites, or says it failed; Firestore by default, replaced in tests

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

### ScanQrActivity.kt

Shows ScanQrScreen in its own screen, opened from the entrant home, and opens CampsiteDetailsActivity for the scanned campsite (US 02.02.01, US 01.12.01). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ScanQrActivity.kt))

<details>
<summary>Show details (2 documented declarations)</summary>

#### class ScanQrActivity

```kotlin
class ScanQrActivity : ComponentActivity()
```

Shows ScanQrScreen in its own screen, opened from the entrant home, and
opens CampsiteDetailsActivity for the scanned campsite (US 02.02.01, US 01.12.01).

Outstanding issues: None known.

##### fun onCreate

```kotlin
override fun onCreate(savedInstanceState: Bundle?)
```

Shows the scan screen. The back arrow closes it.


**Parameters**

- `savedInstanceState`: saved state from Android (not used)

</details>

### ScanQrScreen.kt

Lets an entrant open a campsite from its QR code (US 02.02.01, US 01.12.01), either with the camera or by importing a picture of the code. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ScanQrScreen.kt))

<details>
<summary>Show details (13 documented declarations)</summary>

#### fun ScanQrScreen

```kotlin
fun ScanQrScreen(
    onBackClick: () -> Unit,
    onCampsiteFound: (String) -> Unit,
    findCampsite: (String, (Boolean?) -> Unit) -> Unit = ::campsiteExists,
    cameraAllowed: (Context) -> Boolean = ::hasCameraPermission,
    askForCamera: (((Boolean) -> Unit) -> Unit)? = null,
    startScan: (Context, (ScanResult) -> Unit) -> Unit = ::scanWithCamera,
    importImage: (((ScanResult) -> Unit) -> Unit)? = null
)
```

Lets an entrant open a campsite from its QR code (US 02.02.01, US 01.12.01),
either with the camera or by importing a picture of the code.

Scan with camera asks Android for the camera permission first, then opens
the Google code scanner (com.google.android.gms:play-services-code-scanner,
https://developers.google.com/ml-kit/vision/barcode-scanning/code-scanner).
Import image opens Android's photo picker, which needs no permission, and
reads the picture with QrImageReader.

Outstanding issues: None known.


**Parameters**

- `onBackClick`: called when the back arrow is pressed
- `onCampsiteFound`: called with the campsite's id once it is known to exist
- `findCampsite`: says whether a campsite id exists; Firestore by default. It gives true, false, or null if it couldn't be checked
- `cameraAllowed`: says whether the app already has the camera permission
- `askForCamera`: asks for the permission; Android's dialog when null
- `startScan`: opens the camera scanner; the Google code scanner by default
- `importImage`: picks a picture and gives its QR text; the photo picker when null

#### interface ScanResult

```kotlin
sealed interface ScanResult
```

What came back from the camera or the imported picture.

##### data class Read

```kotlin
data class Read(val text: String?) : ScanResult
```

A QR code was read. @property text what it says

##### object Cancelled

```kotlin
data object Cancelled : ScanResult
```

The entrant closed the scanner or the photo picker.

##### data class Failed

```kotlin
data class Failed(val message: String) : ScanResult
```

Nothing was read. @property message what to tell the entrant

#### val NOT_A_CAMPSITE_CODE

```kotlin
const val NOT_A_CAMPSITE_CODE
```

Shown for a QR code that isn't one of the app's.

#### val CAMPSITE_NOT_FOUND

```kotlin
const val CAMPSITE_NOT_FOUND
```

Shown when the code's campsite isn't in the app any more.

#### val COULD_NOT_CHECK

```kotlin
const val COULD_NOT_CHECK
```

Shown when the campsite can't be looked up, for example with no internet.

#### val NO_CODE_IN_IMAGE

```kotlin
const val NO_CODE_IN_IMAGE
```

Shown when the imported picture has no readable QR code.

#### val CAMERA_REFUSED

```kotlin
const val CAMERA_REFUSED
```

Shown when the entrant doesn't allow the camera.

#### fun hasCameraPermission

```kotlin
fun hasCameraPermission(context: Context): Boolean
```

Says whether the app may use the camera.


**Parameters**

- `context`: the screen that wants to scan

**Returns**

- true if the entrant has allowed it

#### fun scanWithCamera

```kotlin
fun scanWithCamera(context: Context, onResult: (ScanResult) -> Unit)
```

Opens the Google code scanner and gives back what it read.


**Parameters**

- `context`: the screen that starts the scan
- `onResult`: gets the code's text, a cancel, or an error message

#### fun campsiteExists

```kotlin
fun campsiteExists(id: String, onResult: (Boolean?) -> Unit)
```

Checks in Firestore that a campsite exists, signed in as the entrant.


**Parameters**

- `id`: the campsite id from the QR code
- `onResult`: gets true or false, or null if it couldn't be checked

</details>

### SignUpScreenUI.kt

The campsite owner sign-up screen: the CamperMax logo, then a white panel with first name, last name, email and password, on the app's green (the same look as Browse Campsites). ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/SignUpScreenUI.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun SignUpScreen

```kotlin
fun SignUpScreen (
    onSignUpSuccess: () -> Unit = {},
    onBackClick: (() -> Unit)? = null,
    signUp: (String, String, String, String, (String?) -> Unit) -> Unit = OwnerAccess::signUp
)
```

The campsite owner sign-up screen: the CamperMax logo, then a white panel
with first name, last name, email and password, on the app's green (the
same look as Browse Campsites). Creates the owner's account through OwnerAccess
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

Outstanding issues: None known.


**Parameters**

- `onSignUpSuccess`: called once the account and profile are saved
- `onBackClick`: called when the back arrow is pressed; null shows no arrow
- `signUp`: makes the account and gives null or a message; OwnerAccess.signUp by default, replaced in tests

</details>

### WelcomeScreen.kt

The first screen of the app: the CamperMax logo, then a choice to continue as an Entrant, a Campsite Owner or an Admin. ([source](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/WelcomeScreen.kt))

<details>
<summary>Show details (1 documented declaration)</summary>

#### fun WelcomeScreen

```kotlin
fun WelcomeScreen(onEntrantClick: () -> Unit, onOwnerClick: () -> Unit, onAdminClick:() -> Unit)
```

The first screen of the app: the CamperMax logo, then a choice to continue
as an Entrant, a Campsite Owner or an Admin. AuthGate decides what each button does.

**AI assistance (Varun Talwar):** OpenAI ChatGPT was used for the button click
handling on 2026-10-24. Prompt: "how can improve my code to have click"

Outstanding issues: None known.


**Parameters**

- `onEntrantClick`: called when Entrant is pressed (signs in with the device)
- `onOwnerClick`: called when Campsite Owner is pressed (opens the owner login)
- `onAdminClick`: called when Admin is pressed (opens the admin login)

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

Outstanding issues: None known.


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

Outstanding issues: None known.

</details>

[Back to contents](#contents)
