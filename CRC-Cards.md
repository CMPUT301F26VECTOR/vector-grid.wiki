This page holds the CRC (Class-Responsibility-Collaborator) cards for our **Campsite Reservation System** app. Each card describes one class, what it is responsible for, and which other classes it works with. For the half-way checkpoint, the cards were updated to match the code on `main`, so they use the same class names as the code and the UML class diagrams.

The classes are split into three groups:

- **Model classes** hold the app's data and rules, such as profiles, campsites, lotteries and reservations.
- **Form classes** hold what an owner types into a form and check it before it is saved.
- **Service / controller classes** handle actions and outside systems, such as search, Firebase storage, sign-in, notifications and images.

Each card follows the same layout:

- **Class name**, followed by a one-line description in italics.
- **Status**: **In the code** (with its source file), or **Planned** for a class that isn't built yet.
- **Responsibilities**: what the class knows or does. A row marked *(planned)* belongs to the class, but isn't built yet.
- **Collaborators**: the classes it works with to carry out each responsibility.
- **US**: the user stories the card covers. The IDs match the [Product Backlog](Product-Backlog).

## Changes since Part 2

| Part 2 card | Card now | Why |
|---|---|---|
| User, Entrant | **EntrantProfile** | Entrants, owners and admins are separate classes in the code, not roles of one User |
| CampsiteOwner | **Owner** | Same reason |
| Administrator | **Admin**, with **AllEntrants**, **AllOwners** and **AllCampsites** | These are in the code, but nothing uses them yet |
| Campsite | **CampsiteModel** | Class name in the code |
| WaitingList, LotteryDrawer | **Lottery** | The waiting list and the draw are part of Lottery |
| FirebaseRepository | **CampsiteRepository**, **LotteryRepository**, **FirebaseSecurity** | Each Firestore collection has its own repository |
| DeviceAuth | **EntrantAuthManager** | Class name in the code |
| *(new)* | **CampsiteForm**, **LotterySettings**, **ProfileValidator**, **WaitlistHelper** | Classes added while building the half-way stories |

Reservation, Availability, Rating, Notification, Message, PolicyAgreement, NotificationService, QRCodeService, ImageService, LocationService and CSVExporter are still planned. Their cards now use the code's class names as collaborators.

## Model classes

### EntrantProfile
*An entrant's profile, identified by their device. Saved in the Firestore `Users` collection under their user id, with role "entrant".*

**Status:** In the code (`EntrantProfile.kt`)

| Responsibilities | Collaborators |
|---|---|
| Hold the entrant's name, email address, phone number, profile picture and user id | EntrantAuthManager |
| Be created for a new device on first launch, with no username or password | EntrantAuthManager, FirebaseSecurity |
| Let the entrant update their name, email and phone number | ProfileValidator, FirebaseSecurity |
| Let the entrant delete their profile | FirebaseSecurity |
| Be listed on the waiting lists of the lotteries the entrant joins | Lottery, LotteryRepository |
| Keep the entrant's notification preference (opt in or out) *(planned)* | NotificationService |
| Update the profile image *(planned)* | ImageService |
| Give a rating for a campsite *(planned)* | Rating, CampsiteModel |
| View active and past reservations, and cancel or decline them *(planned)* | Reservation |
| Scan a QR code to view a campsite *(planned)* | QRCodeService, CampsiteModel |

**US:** 01.02.01, 01.02.02, 01.06.01, 01.06.02, 01.07.01, 01.07.03, 01.08.01, 01.09.01, 01.10.01, 01.12.01, 01.13.01

### Owner
*A campsite owner's profile. Saved in the Firestore `Users` collection under their user id, with role "owner".*

**Status:** In the code (`Owner.kt`)

| Responsibilities | Collaborators |
|---|---|
| Hold the owner's name, email address, profile picture URL and user id | FirebaseSecurity |
| Keep a list of the owner's campsites | CampsiteModel, CampsiteRepository |
| Register campsites and view their list and details | CampsiteModel, CampsiteForm, CampsiteRepository |
| Create lotteries for their campsites | Lottery, LotterySettings, LotteryRepository |
| View the entrants on a lottery's waiting list, and its winners | Lottery, LotteryRepository |
| Update campsite and lottery details *(planned)* | CampsiteModel, Lottery |
| View active, past and cancelled reservations, and reject one *(planned)* | Reservation, NotificationService |
| Send notifications to waitlisted entrants and view the sent history *(planned)* | Notification, NotificationService |
| Message entrants reserving their campsite *(planned)* | Message |

**US:** 02.01.01, 02.01.03, 02.01.04, 02.03.01, 02.04.01, 02.04.06, 02.07.01, 02.07.02, 02.07.03, 02.08.01, 02.09.01, 02.10.01, 02.10.02, 02.12.01

### Admin
*Moderates campsite listings, profiles and app activity.*

**Status:** In the code (`Admin.kt`), but nothing creates it yet

| Responsibilities | Collaborators |
|---|---|
| Hold the admin's name, password, email address and profile picture | |
| Reach every entrant, owner and campsite in the app | AllEntrants, AllOwners, AllCampsites |
| Browse and remove campsites, profiles and uploaded images *(planned)* | CampsiteModel, EntrantProfile, Owner, ImageService, CampsiteRepository |
| Remove owners who break the app policy, with their campsites *(planned)* | Owner, CampsiteModel, CampsiteRepository |
| Review logs of all notifications and owner messages *(planned)* | Notification, Message |
| Use the app as an owner or entrant with the admin profile *(planned)* | Owner, EntrantProfile |

**US:** 03.01.01, 03.02.01, 03.03.01, 03.04.01, 03.05.01, 03.06.01, 03.07.01, 03.08.01, 03.11.01, 03.12.01

### AllEntrants, AllOwners, AllCampsites
*Lists of every entrant profile, owner and campsite, for the admin.*

**Status:** In the code (`AllEntrants.kt`, `AllOwners.kt`, `AllCampsites.kt`), but nothing creates them yet

| Responsibilities | Collaborators |
|---|---|
| Hold a list of every entrant profile and add new ones (AllEntrants) | EntrantProfile, Admin |
| Hold a list of every owner and add new ones (AllOwners) | Owner, Admin |
| Hold a list of every campsite and add new ones (AllCampsites) | CampsiteModel, Admin |

**US:** 03.04.01, 03.05.01

### CampsiteModel
*A campsite listing: name, campground, location, map coordinates, maximum occupancy, rating, description, image, type, services, price, available dates, tags and owner.*

**Status:** In the code (`CampsiteModel.kt`)

| Responsibilities | Collaborators |
|---|---|
| Hold the campsite's details, with a getter for each one | CampsiteForm, CampsiteRepository |
| Provide summary information (name, location, maximum occupancy, rating) | |
| Hold the available date ranges and show them as text | |
| Belong to one owner, through its owner id | Owner |
| Be searched and filtered by entrants | CampSearch |
| Be the campsite of its lotteries | Lottery |
| Show the campsite's image *(planned)* | ImageService |
| Show the campsite's location on a map *(planned)* | LocationService |
| Compute the average of entrant ratings *(planned)* | Rating |
| Link to a unique promotional QR code *(planned)* | QRCodeService |
| Keep booked and available dates up to date *(planned)* | Availability, Reservation |

**US:** 01.01.04, 01.01.05, 02.01.01, 02.01.02, 02.01.03, 02.01.04, 02.02.01, 02.03.01

### Lottery
*A time-limited lottery for one campsite, with a registration period, a booking period, a number of winners, an optional waiting-list cap and the waiting list itself.*

**Status:** In the code (`Lottery.kt`)

| Responsibilities | Collaborators |
|---|---|
| Hold its campsite, registration period, booking period, number of winners and optional waiting-list capacity | CampsiteModel, LotterySettings |
| Tell whether registration is open, and how many days are left | |
| Let entrants join or leave the waiting list while registration is open | EntrantProfile, LotteryRepository |
| Refuse entries when the waiting list is full or the entrant is already on it | |
| Check the owner's settings and return the first problem it finds | LotterySettings |
| Tell when the draw is due, then randomly pick the winners and record the non-winners | LotteryRepository |
| Hold several campsites in one lottery *(planned)* | CampsiteModel |
| Let the owner update the lottery listing *(planned)* | Owner |
| Notify winners and non-winners after the draw *(planned)* | NotificationService |
| Let winners reserve dates within the booking period *(planned)* | Reservation, Availability |

**US:** 01.01.06, 01.02.01, 01.02.02, 02.04.01, 02.04.02, 02.04.03, 02.04.04, 02.04.05, 02.04.06, 02.04.07, 02.05.01, 02.09.01

### Availability
*Manages the dates a campsite is available for booking. Until it is built, the available dates are kept in CampsiteModel.*

**Status:** Planned

| Responsibilities | Collaborators |
|---|---|
| Maintain available date ranges | CampsiteModel, Owner |
| Mark dates as booked when a reservation is confirmed | Reservation |
| Release dates when reservations are cancelled or rejected | Reservation |
| Check if requested dates are available | CampSearch, Reservation |
| Provide available dates to the lottery winners | Lottery, Reservation |
| Report booked dates to the owner | Owner, Reservation |

**US:** 01.01.02, 01.04.01, 02.06.01

### Reservation
*A campsite booking created when a lottery winner selects and confirms available dates.*

**Status:** Planned

| Responsibilities | Collaborators |
|---|---|
| Store entrant, campsite, selected dates and reservation status | EntrantProfile, CampsiteModel |
| Allow lottery winners to select a campsite and available dates | Lottery, CampsiteModel, Availability |
| Record when a winner declines a reservation offer | EntrantProfile, Lottery |
| Confirm reservations and update booked dates | EntrantProfile, Availability |
| Cancel reservations or record owner rejection | EntrantProfile, Owner, Availability |
| Require acknowledgement of campsite policies before confirmation | PolicyAgreement |
| Generate reservation confirmations and cancellation records | CSVExporter, NotificationService |
| Provide reservation lists by status to entrants and campsite owners | EntrantProfile, Owner |

**US:** 01.04.01, 01.04.02, 01.04.03, 01.05.01, 01.05.02, 01.06.01, 01.06.02, 01.07.01, 01.07.02, 02.07.01, 02.07.02, 02.07.03, 02.08.01, 02.11.01

### Rating
*An entrant's rating of a campsite they have used.*

**Status:** Planned

| Responsibilities | Collaborators |
|---|---|
| Store rating score, entrant, campsite | EntrantProfile, CampsiteModel |
| Verify that the entrant has used the campsite before rating | Reservation |
| Provide rating scores for calculating a campsite's average rating | CampsiteModel |

**US:** 01.13.01, 01.01.04

### Notification
*A notification sent to a user, with a record stored for later review.*

**Status:** Planned

| Responsibilities | Collaborators |
|---|---|
| Store sender, recipient, notification type, message and timestamp | EntrantProfile, Owner |
| Record notification delivery status | NotificationService |
| Store notification records for future retrieval | NotificationService |
| Provide notification records for owner and administrator history | Owner, Admin |

**US:** 01.03.01, 01.03.02, 01.05.01, 01.05.02, 01.07.02, 01.10.01, 02.08.01, 02.10.01, 02.10.02, 03.08.01

### Message
*A direct message from a campsite owner to an entrant who has reserved their campsite.*

**Status:** Planned

| Responsibilities | Collaborators |
|---|---|
| Store sender, recipient, reservation, message text and timestamp | Owner, EntrantProfile, Reservation |
| Verify that the recipient has a reservation at the owner's campsite | Reservation, CampsiteModel |
| Store messages for later retrieval | FirebaseSecurity |
| Provide message records for administrator review | Admin |

**US:** 02.12.01, 03.12.01

### PolicyAgreement
*Records an entrant's agreement to a campsite's rules and cancellation policy. The app policy and guidelines screen (US 01.11.01) is already built and shows fixed text.*

**Status:** Planned

| Responsibilities | Collaborators |
|---|---|
| Provide campsite rules and cancellation policies | CampsiteModel |
| Record an entrant's agreement to campsite rules before booking | EntrantProfile, Reservation |
| Verify policy acknowledgement before reservation confirmation | Reservation |

**US:** 01.11.01, 02.11.01

---

## Form classes

### CampsiteForm
*What the owner types into the Register Campsite form.*

**Status:** In the code (`CampsiteForm.kt`)

| Responsibilities | Collaborators |
|---|---|
| Hold the text of each form field and the chosen available dates | |
| Check the required fields and number formats, and return the first error | |
| Turn the form into a campsite for the signed-in owner | CampsiteModel, Owner |
| Split comma-separated services and tags, and format date ranges | |

**US:** 02.01.01, 02.01.02

### LotterySettings
*What the owner picks on the Create Lottery screen.*

**Status:** In the code (`LotterySettingsForm.kt`)

| Responsibilities | Collaborators |
|---|---|
| Hold the registration dates, booking dates, number of winners and waiting-list capacity | |
| Check the settings and return the first error (dates in order, at least one winner, whole numbers) | Lottery |
| Turn the settings into a lottery for a campsite | Lottery, CampsiteModel |
| Convert picked calendar days to the start or end of that day, and describe a date range | |

**US:** 02.04.01, 02.04.03, 02.04.04, 02.04.05, 02.04.07

---

## Service / controller classes

### CampSearch
*Search and filtering of campsites.*

**Status:** In the code (`CampSearch.kt`)

| Responsibilities | Collaborators |
|---|---|
| Search campsites by name, campground or location | CampsiteModel |
| Filter campsites by location and number of guests | CampsiteModel |
| Filter campsites by a date range, using their available dates | CampsiteModel |
| Filter by distance from the entrant *(planned)* | LocationService |

**US:** 01.01.01, 01.01.02, 01.01.03

### CampsiteRepository
*Saves and loads campsites in the Firestore `campsites` collection.*

**Status:** In the code (`CampsiteRepository.kt`)

| Responsibilities | Collaborators |
|---|---|
| Save a new or updated campsite | CampsiteModel, FirebaseSecurity |
| Load all campsites, one owner's campsites, or one campsite by id | CampsiteModel, Owner |
| Convert a campsite to and from a Firestore document | CampsiteModel |

**US:** 01.01.03, 01.01.05, 02.01.01, 02.01.04, 02.03.01

### LotteryRepository
*Saves and loads lotteries in the Firestore `lotteries` collection.*

**Status:** In the code (`LotteryRepository.kt`)

| Responsibilities | Collaborators |
|---|---|
| Save a lottery | Lottery, FirebaseSecurity |
| Load a campsite's active lottery, or all its lotteries | Lottery, CampsiteModel |
| Add or remove an entrant on a waiting list, respecting its capacity | Lottery, EntrantProfile |
| Run the draw when it is due, and save the result | Lottery |
| Look up entrant names for the owner's waitlist screen | EntrantProfile |
| Convert a lottery to and from a Firestore document | Lottery |

**US:** 01.01.06, 01.02.01, 01.02.02, 02.04.01, 02.05.01, 02.09.01

### FirebaseSecurity
*Gives the rest of the app its Firebase sign-in and Firestore connections.*

**Status:** In the code (`FirebaseSecurity.kt`)

| Responsibilities | Collaborators |
|---|---|
| Provide the entrant's Firebase Auth and Firestore connections | EntrantAuthManager, CampsiteRepository, LotteryRepository |
| Provide a separate Firebase app for the owner, so an owner and an entrant can be signed in on one device | Owner, LotteryRepository |

**US:** 01.09.01, 02.01.01

### EntrantAuthManager
*Identifies entrants by their device, without a username or password.*

**Status:** In the code (`EntrantAuthManager.kt`)

| Responsibilities | Collaborators |
|---|---|
| Sign the device in with an anonymous Firebase account | FirebaseSecurity |
| Find the entrant's existing profile, or create one on first launch | EntrantProfile, FirebaseSecurity |

**US:** 01.09.01

### ProfileValidator
*Checks profile details before they are saved.*

**Status:** In the code (`ProfileValidator.kt`)

| Responsibilities | Collaborators |
|---|---|
| Check that a name is given, and that the email address and phone number are valid when they are filled in (phone: 10 digits) | EntrantProfile |
| Return a message describing the first problem found | |

**US:** 01.07.03

### WaitlistHelper
*Prepares the entrant's Waitlisted tab.*

**Status:** In the code (`MyEntriesScreen.kt`)

| Responsibilities | Collaborators |
|---|---|
| Pick out the lotteries an entrant is waitlisted on | Lottery, EntrantProfile |
| Describe how many days are left to register | Lottery |

**US:** 01.02.01, 01.02.02

### NotificationService
*Handles sending notifications to users based on app events and their notification preferences.*

**Status:** Planned

| Responsibilities | Collaborators |
|---|---|
| Send lottery win/loss notifications | Lottery, LotteryRepository, Notification |
| Send reservation confirmation, cancellation and rejection notifications | Reservation, Notification |
| Send owner announcements to waiting-list entrants | Owner, Lottery, Notification |
| Check user notification preferences before sending | EntrantProfile |
| Store sent notifications and their delivery status | Notification, FirebaseSecurity |
| Retrieve notification history for owners and administrators | Owner, Admin |

**US:** 01.03.01, 01.03.02, 01.05.01, 01.05.02, 01.07.02, 01.10.01, 02.08.01, 02.10.01, 02.10.02, 03.08.01

### QRCodeService
*Generates and scans QR codes for campsite listings.*

**Status:** Planned

| Responsibilities | Collaborators |
|---|---|
| Generate a unique QR code linked to a campsite | CampsiteModel |
| Scan a QR code and identify its campsite | CampsiteModel, CampsiteRepository |
| Retrieve the campsite details after scanning | CampsiteModel, CampsiteRepository |

**US:** 02.02.01, 01.12.01

### ImageService
*Handles uploading, retrieving, and removing images.*

**Status:** Planned

| Responsibilities | Collaborators |
|---|---|
| Upload and store campsite and profile images | CampsiteModel, EntrantProfile, Owner |
| Retrieve images for display | CampsiteModel, EntrantProfile, Owner |
| Delete images when requested by an administrator | Admin |
| Retrieve uploaded images for administrator browsing | Admin |

**US:** 02.01.02, 03.03.01, 03.06.01, 01.07.03

### LocationService
*Handles campsite locations and map information. Map coordinates are already typed in as latitude and longitude and stored in CampsiteModel.*

**Status:** Planned

| Responsibilities | Collaborators |
|---|---|
| Display campsite locations on a map | CampsiteModel |
| Support location-based campsite filtering | CampSearch, CampsiteModel |

**US:** 02.01.02, 01.01.02, 01.01.04

### CSVExporter
*Creates downloadable CSV records for reservations.*

**Status:** Planned

| Responsibilities | Collaborators |
|---|---|
| Generate CSV reservation confirmations | Reservation |
| Generate CSV cancellation confirmations | Reservation |
| Provide CSV files for download or sharing | EntrantProfile |

**US:** 01.05.02, 01.07.02

## Screen classes

### LotterySection
*The lottery part of the campsite details screen.*

**Status:** In the code (`LotteryUI.kt`)

| Responsibilities | Collaborators |
|---|---|
| Load the campsite's open lottery | LotteryRepository, CampsiteModel |
| Show days left and how many people are on the waiting list | Lottery |
| Let the entrant join the waiting list | Lottery, LotteryRepository, FirebaseSecurity |
| Let the entrant leave the waiting list | Lottery, LotteryRepository |
| Show a message after joining or leaving | LotteryButton |
| Be shown at the bottom of the campsite details screen | CampsiteDetailedCard |

**US:** 01.01.06, 01.02.01, 01.02.02

### LotteryButton
*Shows the lottery info and the Join or Leave button.*

**Status:** In the code (`LotteryUI.kt`)

| Responsibilities | Collaborators |
|---|---|
| Show the lottery info | |
| Show a Join or Leave button | |
| Tell LotterySection when a button is pressed | LotterySection |

**US:** 01.02.01, 01.02.02

### MyEntriesScreen
*The entrant's My Reservations & Entries screen.*

**Status:** In the code (`MyEntriesScreen.kt`)

| Responsibilities | Collaborators |
|---|---|
| Show the title and back arrow | MyEntriesActivity |
| Show the Reservations, Waitlisted and Lottery tabs | WaitlistedTab, LotteryResultsTab |
| Open on the Waitlisted tab | WaitlistedTab |
| Show the entrant's reservations *(planned)* | Reservation |

**US:** 01.02.01, 01.02.02

### WaitlistedTab
*Lists the waitlists the entrant has joined.*

**Status:** In the code (`MyEntriesScreen.kt`)

| Responsibilities | Collaborators |
|---|---|
| Load the lotteries the entrant joined | FirebaseSecurity, LotteryRepository |
| Get each campsite's name | CampsiteRepository |
| Show one card for each waitlist | WaitlistCard, WaitlistHelper |
| Remove the entrant when Leave is pressed | LotteryRepository |
| Say so when there are no waitlists | |

**US:** 01.02.01, 01.02.02

### WaitlistCard
*One waitlist on the Waitlisted tab.*

**Status:** In the code (`MyEntriesScreen.kt`)

| Responsibilities | Collaborators |
|---|---|
| Show the campsite name, days left and people on the list | WaitlistedTab |
| Have a Leave Waitlist button | WaitlistedTab |

**US:** 01.02.02

### EntrantProfileScreen
*The entrant's My Profile page.*

**Status:** In the code (`EntrantProfileScreen.kt`)

| Responsibilities | Collaborators |
|---|---|
| Load the name, email and phone from Firestore | EntrantProfile, FirebaseSecurity |
| Show the profile details | EntrantProfile |
| Open the edit form | ProfileEditForm |
| Save the new details | EntrantProfile, FirebaseSecurity |
| Show "Profile updated!" | |
| Change the profile picture *(planned)* | ImageService |

**US:** 01.07.03

### ProfileEditForm
*The text boxes for editing the profile.*

**Status:** In the code (`EntrantProfileScreen.kt`)

| Responsibilities | Collaborators |
|---|---|
| Show text boxes filled with the current details | EntrantProfileScreen |
| Check the input before saving | ProfileValidator |
| Show an error message if something is wrong | ProfileValidator |
| Send the new details back to the screen | EntrantProfileScreen |

**US:** 01.07.03

### EntrantProfileActivity
*Opens the My Profile screen.*

**Status:** In the code (`EntrantProfileActivity.kt`)

| Responsibilities | Collaborators |
|---|---|
| Open My Profile when the profile icon is tapped | EntrantHomeScreenUI, EntrantProfileScreen |
| Close when back is pressed | |

**US:** 01.07.03

### MyEntriesActivity
*Opens the My Reservations & Entries screen.*

**Status:** In the code (`MyEntriesActivity.kt`)

| Responsibilities | Collaborators |
|---|---|
| Open My Reservations & Entries when its home card is tapped | EntrantHomeScreenUI, MyEntriesScreen |
| Close when back is pressed | |

**US:** 01.02.01, 01.02.02

### CampsiteDetailsActivity
*Opens one campsite's details screen after the entrant scans its QR code.*

**Status:** In the code (`CampsiteDetailsActivity.kt`)

| Responsibilities | Collaborators |
|---|---|
| Get the campsite id from the Intent and load the campsite | CampsiteRepository, CampsiteModel |
| Show the campsite's details with the Join button | CampsiteDetailedCard, LotterySection |
| Close when back is pressed | |

**US:** 01.12.01, 01.01.06

### EntrantNotification
*One notification saved in the Firestore `notifications` collection, like a lottery win, a reservation confirmation or a cancellation.*

**Status:** In the code (`EntrantNotification.kt`)

| Responsibilities | Collaborators |
|---|---|
| Hold who the notification is for, the campsite, the type, the message, the time and who sent it | EntrantProfile, CampsiteModel |
| Give a title and a text for each type (won, not selected, reserved, cancelled, rejected, owner message) | LotteryResultNotification |
| Make a "reserved" notification for a new reservation | Reservation |
| Make a "cancelled" notification for a cancelled reservation | Reservation |
| Change to and from a Firestore map so it can be saved and loaded | NotificationRepository |
| Show its send time as text | |

**US:** 01.03.01, 01.03.02, 01.05.02, 01.07.02, 03.08.01, 03.12.01

### NotificationHelper
*Small helper functions for lists of notifications.*

**Status:** In the code (`EntrantNotification.kt`)

| Responsibilities | Collaborators |
|---|---|
| Pick the new notifications that should pop up, and none if the entrant opted out | EntrantNotification, PhoneNotifier |
| Sort notifications so the newest is first | EntrantNotification |
| Keep only the owner messages for the admin | EntrantNotification, NotificationLogsUI |
| Show a name instead of an id in the admin logs | NotificationLogsUI |

**US:** 01.03.01, 01.03.02, 01.10.01, 03.08.01, 03.12.01

### NotificationRepository
*Saves and loads notifications in Firestore, and the entrant's notification setting.*

**Status:** In the code (`NotificationRepository.kt`)

| Responsibilities | Collaborators |
|---|---|
| Save a new notification for an entrant | EntrantNotification, FirebaseSecurity |
| Listen for an entrant's notifications and update when a new one comes in | EntrantNotification, FirebaseSecurity |
| Save and load if the entrant turned notifications off (`NotificationsOff` in `Users`) | EntrantProfile, FirebaseSecurity |
| Load every notification for the admin log | EntrantNotification, FirebaseSecurity |
| Load the owner messages from `notification_logs` for the admin | EntrantNotification, FirebaseSecurity |
| Load user and campsite names for the admin logs | EntrantProfile, CampsiteModel |

**US:** 01.03.01, 01.03.02, 01.05.02, 01.07.02, 01.10.01, 03.08.01, 03.12.01

### PhoneNotifier
*Shows notifications as pop-ups on the phone while the app is open.*

**Status:** In the code (`PhoneNotifier.kt`)

| Responsibilities | Collaborators |
|---|---|
| Make the app's notification channel | |
| Ask for permission to show notifications on Android 13 and up | |
| Show a pop-up for each new notification, unless the entrant opted out | EntrantNotification, NotificationHelper, NotificationRepository |
| Open the Notifications screen when a pop-up is tapped | NotificationsActivity |
| Remember the last notification shown so it doesn't pop up twice | |

**US:** 01.03.01, 01.03.02, 01.10.01

### ReservationCsv
*Makes the text of a CSV file with the entrant's reservations.*

**Status:** In the code (`ReservationCsv.kt`)

| Responsibilities | Collaborators |
|---|---|
| Make one line per reservation with the campsite, dates, guests, status, reserved date and cancelled date | Reservation, CampsiteModel |
| Show cancelled reservations with status "cancelled" and their cancel date | Reservation |
| Make values with commas or quotes safe for CSV | |
| Give the file name to save it as | NotificationsScreen |

**US:** 01.05.02, 01.07.02

### CampsiteQr
*What goes inside a campsite's QR code, and how to read the campsite id back from it.*

**Status:** In the code (`CampsiteQr.kt`)

| Responsibilities | Collaborators |
|---|---|
| Give the text for a campsite's QR code (`campermax://campsite/<id>`) | CampsiteModel |
| Read the campsite id from a scanned code, and say no if it isn't a campsite code | QrScanner |

**US:** 01.12.01, 02.02.01

### QrScanner
*Opens the camera to scan a campsite's QR code and opens that campsite.*

**Status:** In the code (`QrScanner.kt`)

| Responsibilities | Collaborators |
|---|---|
| Open the Google code scanner to scan a QR code | |
| Get the campsite id from the scanned code | CampsiteQr |
| Open the campsite's details screen | CampsiteDetailsActivity |
| Show an error if the code isn't a campsite code | EntrantHomeScreenUI |

**US:** 01.12.01

### NotificationsScreen
*The entrant's Notifications screen.*

**Status:** In the code (`NotificationsScreen.kt`)

| Responsibilities | Collaborators |
|---|---|
| Show all the entrant's notifications, newest first, with the campsite name and time | EntrantNotification, NotificationRepository, CampsiteRepository |
| Show a switch to turn notifications on or off | NotificationRepository |
| Download the entrant's reservations as a CSV file | ReservationCsv, ReservationRepository |

**US:** 01.03.01, 01.03.02, 01.05.02, 01.07.02, 01.10.01

### NotificationsActivity
*Opens the Notifications screen.*

**Status:** In the code (`NotificationsActivity.kt`)

| Responsibilities | Collaborators |
|---|---|
| Open the Notifications screen from the home card or a pop-up | EntrantHomeScreenUI, PhoneNotifier, NotificationsScreen |
| Close when back is pressed | |

**US:** 01.03.01, 01.03.02, 01.10.01

### NotificationLogsUI
*The admin's log screens for all notifications and for owner messages.*

**Status:** In the code (`NotificationLogsUI.kt`)

| Responsibilities | Collaborators |
|---|---|
| Show every notification the app sent, newest first | NotificationRepository, EntrantNotification |
| Show only the messages campsite owners sent | NotificationRepository, NotificationHelper |
| Show who got each one, the campsite and the time, using names instead of ids | NotificationHelper, EntrantProfile, CampsiteModel |
| Go back to the admin home screen | AdminHomeScreen |

**US:** 03.08.01, 03.12.01


Parneet: Added Part-4 10 CRC cards (notifications, CSV, QR, admin logs)
