# CRC Cards

## Model classes

### User
*A person using the app, identified by device. Can hve multiple roles (Entrant, Campsite Owner, Admin).*

| Responsibilities | Collaborators |
|---|---|
| Maintain user profile information and roles | FirebaseRepository |
| Update personal information and profile image | ImageService, FirebaseRepository |
| Maintain notification preference (opt in/out) | NotificationService |
| Request deletion of own profile | FirebaseRepository |

**US:** 01.07.03, 01.08.01, 01.09.01, 01.10.01, 03.11.01

### Entrant (role view of User)
*An app user who searches for campsites, join lotteries, and make reservations.*

| Responsibilities | Collaborators |
|---|---|
| Join and leave a lottery waiting list | WaitingList, Lottery |
| View active and past reservations and cancel active reservations | Reservation |
| Search and filter campsites by location, date and number of guests | Campsite, FirebaseRepository|
| Give a rating for a campsite | Rating, Campsite |
| Scan a QR code to view a campsite | QRCodeService, Campsite |
| Confirm agreement to campsite rules and policies before reserving | PolicyAgreement, Reservation |
| View lottery results and receive win/loss notifications | Lottery, NotificationService|
| Select available dates and confirm/decline a reservation after winning | Lottery, Availability, Reservation |
| Receive reservation and cancellation notifications | Reservation, NotificationService|

**US:** 01.01.06, 01.02.01, 01.02.02, 01.06.01, 01.06.02, 01.07.01, 01.12.01, 01.13.01

### CampsiteOwner (role view of User)
*A person or organization that creates and manages campsite listings.*

| Responsibilities | Collaborators |
|---|---|
| Register and update campsite listings | Campsite, FirebaseRepository |
| View own list of campsites | Campsite, FirebaseRepository |
| Create and manage lotteries including the dates, winner count and waiting list capacity | Lottery |
| View entrants on campsite waiting lists | WaitingList |
| View active, past and cancelled reservations | Reservation |
| Reject a reservation and notify the entrant | Reservation, NotificationService |
| Send notifications to waitlisted entrants and view sent history | Notification |
| Message entrants reserving the campsite | Message |
| Manage campsite availability and booking dates | Campsite, Availability |

**US:** 02.01.01, 02.03.01, 02.04.06, 02.07.01, 02.07.02, 02.07.03, 02.08.01, 02.09.01, 02.10.01, 02.10.02, 02.12.01

### Administrator (role view of User)
*Moderates the campsite listings, user accounts and application activity.*

| Responsibilities | Collaborators |
|---|---|
| Browse all campsites, profiles and uploaded images | Campsite, User, ImageService, FirebaseRepository |
| Remove campsites, user profiles and uploaded images | Campsite, User, ImageService, FirebaseRepository |
| Remove owners who violate policy (and their assocaited campsites) | CampsiteOwner, Campsite, FirebaseRepository |
| Review log of all notifications | Notification, FirebaseRepository |
| Review log of all owner-to-entrant messages | Message, FirebaseRepository |

**US:** 03.01.01, 03.02.01, 03.03.01, 03.04.01, 03.05.01, 03.06.01, 03.07.01, 03.08.01, 03.12.01

### Campsite
*A listing: name, location, max occupancy, price, rating, optional image, rules and cancellation policy, availability, owner.*

| Responsibilities | Collaborators |
|---|---|
| Maintain campsite details including name, location, description, amenities, capacity, price, tags, rules and cancellation policy | CampsiteOwner, FirebaseRepository |
| Provide summary info (name, location, max occupancy, rating) | ImageService, LocationService |
| Maintain campsite images | ImageService |
| Compute average campsite rating | Rating |
| Maintain campsite availabilty| Availability |
| Associate a unique promotional QR code with the campsite | QRCodeService |
| Track associated lotteries| Lottery |
| Track associated reservations| Reservations|

**US:** 01.01.04, 01.01.05, 02.01.02, 02.01.03, 02.01.04, 02.02.01, 02.03.01

### Availability
*Manages the dates a campsite is available for booking.*

| Responsibilities | Collaborators |
|---|---|
| Maintain available date ranges | Campsite, CampsiteOwner |
| Mark dates as booked when a reservation is confirmed | Reservation |
| Release dates when reservations are cancelled or rejected | Reservation |
| Check if requested dates are avialable| CampSearch, Reservation |
| Provide available dates to the lottery winners| Lottery, Reservation |
| Report booked dates to the owner | CampsiteOwner, Reservation |

**US:** 01.01.02, 01.04.01, 02.06.01

### Lottery
*A time-limited lottery for campsite reservations, with registration dates, booking periods, and a specified number of winners.*

| Responsibilities | Collaborators |
|---|---|
| Maintain associated campsites, registration period, booking period, and number of winners | Campsite, CampsiteOwner |
| Maintain optional waiting-list capacity | WaitingList |
| Determine whether lottery registration is open or closed | WaitingList |
| Allow entrants to join or leave during the registration period | Entrant, WaitingList |
| Prevent entries when the waiting list is full | WaitingList |
| Manage lottery settings updated by the owner | CampsiteOwner |
| Record selected winners and their booking deadlines | LotteryDrawer, Reservation |
| Track lottery results and notify winners and non-winners | LotteryDrawer, NotificationService |

**US:** 01.01.06, 02.04.01, 02.04.02, 02.04.03, 02.04.04, 02.04.05, 02.04.06, 02.04.07
### WaitingList
*Entrants who joined a specific lottery.*

| Responsibilities | Collaborators |
|---|---|
| Add an entrant (check capacity and duplicates) | Lottery |
| Remove an entrant (leave) | Entrant |
| Provide entrant list to owner and to the drawer | LotteryDrawer |
| Track each entrant's status: waiting / won / lost / declined | CampsiteOwner |

**US:** 01.02.01, 01.02.02, 02.09.01

### Reservation
*A booking created when a lottery winner confirms dates.*

| Responsibilities | Collaborators |
|---|---|
| Store entrant, campsite, chosen dates, status (offered / active / declined / past / cancelled / rejected) | Entrant |
| Let a winner choose campsite (multi-campsite lottery) and dates | Campsite |
| Let a winner decline | Availability |
| Cancel or be rejected by owner | Lottery |
| Require policy acknowledgement before confirming | PolicyAgreement |
| Trigger confirmation / cancellation / rejection notices and CSV | Notification, CSVExporter |
| Provide lists by status to entrant and owner | |

**US:** 01.04.01, 01.04.02, 01.04.03, 01.05.01, 01.05.02, 01.06.01, 01.06.02, 01.07.01, 01.07.02, 02.07.01, 02.07.02, 02.07.03, 02.08.01, 02.11.01

### Rating
*An entrant's rating of a campsite.*

| Responsibilities | Collaborators |
|---|---|
| Store score, author, campsite | Entrant |
| Allow rating only for campsites the entrant has used | Campsite |
| Feed campsite's average rating | Reservation |

**US:** 01.13.01, 01.01.04

### Notification
*Message pushed to a user, with a log entry kept for admin review.*

| Responsibilities | Collaborators |
|---|---|
| Store recipient, sender, type (win, lose, confirmation, cancellation, rejection, owner broadcast), text, timestamp | User |
| Deliver only if recipient has not opted out | Lottery, LotteryDrawer |
| Be listed by owner (sent) and admin (all) | Reservation |
| | FirebaseRepository |

**US:** 01.03.01, 01.03.02, 01.05.01, 01.05.02, 01.07.02, 01.10.01, 02.08.01, 02.10.01, 02.10.02, 03.08.01

### Message
*Direct message from an owner to an entrant who reserved their campsite.*

| Responsibilities | Collaborators |
|---|---|
| Store sender, recipient, reservation, text, timestamp | CampsiteOwner |
| Only allow sending to users with a reservation at that owner's campsite | Reservation |
| Be listed in the admin message log | Administrator |

**US:** 02.12.01, 03.12.01

### PolicyAgreement
*App policy and guidelines, plus owner's campsite rules.*

| Responsibilities | Collaborators |
|---|---|
| Provide app policy and guidelines text | Entrant |
| Show campsite rules and cancellation policy | Campsite |
| Record entrant's acknowledgement before a reservation is confirmed | Reservation |

**US:** 01.11.01, 02.11.01

---

## Service / controller classes

### CampSearch
*Search and filtering of campsites.*

| Responsibilities | Collaborators |
|---|---|
| Search campsites by text | Campsite |
| Filter by location, date range, number of guests | Availability |
| Return list of matching campsites with summary info | LocationService |
| | FirebaseRepository |

**US:** 01.01.01, 01.01.02, 01.01.03, 01.01.04

### LotteryDrawer
*Draws winners automatically when registration ends.*

| Responsibilities | Collaborators |
|---|---|
| Detect that a registration period has ended | Lottery |
| Randomly pick the configured number of winners from the waitlist | WaitingList |
| Mark winners and losers | Reservation |
| Send win / lose notifications | Notification |
| Start the booking period for winners | |

**US:** 02.05.01, 01.03.01, 01.03.02

### QRCodeService
*Generates and scans QR codes.*

| Responsibilities | Collaborators |
|---|---|
| Generate a unique QR code encoding the campsite ID | Campsite |
| Scan a QR code (camera) and resolve it to a campsite | Entrant |
| Open the campsite details screen from a scan | FirebaseRepository |

**US:** 02.02.01, 01.12.01

### ImageService
*Image upload, display and removal.*

| Responsibilities | Collaborators |
|---|---|
| Upload and store campsite promo images and profile images | Campsite, User |
| Provide image URLs for display | FirebaseRepository |
| Delete images (admin) | Administrator |
| List all images for admin browsing | |

**US:** 02.01.02, 03.03.01, 03.06.01, 01.07.03

### LocationService
*Geolocation for campsites.*

| Responsibilities | Collaborators |
|---|---|
| Store the owner-provided coordinates | Campsite |
| Show a campsite on a map | CampSearch |
| Match campsites to a location filter | |

**US:** 02.01.02, 01.01.02, 01.01.04

### CSVExporter
*Creates downloadable CSV records.*

| Responsibilities | Collaborators |
|---|---|
| Build a CSV for a reservation confirmation | Reservation |
| Build a CSV for a cancellation confirmation | Notification |
| Offer the file for download/share | Entrant |

**US:** 01.05.02, 01.07.02

### DeviceAuth
*Identifies a user by device, without credentials.*

| Responsibilities | Collaborators |
|---|---|
| Read a stable device ID | User |
| Look up the profile for that ID, or create one on first launch | FirebaseRepository |

**US:** 01.09.01

### FirebaseRepository
*Single gateway to Firebase.*

| Responsibilities | Collaborators |
|---|---|
| Read/write users, campsites, lotteries, waitlists, reservations, ratings, notifications, messages | All model classes |
| Provide real-time listeners for status updates | LotteryDrawer, Notification |
| Delete records (profile deletion, admin removal) | ImageService |

**US:** supports all (Firebase integration feature)

---

## User story coverage

| US | Classes |
|---|---|
| 01.01.01 | CampSearch, Campsite |
| 01.01.02 | CampSearch, Availability, LocationService |
| 01.01.03 | CampSearch, Campsite |
| 01.01.04 | CampSearch, Campsite, Rating, LocationService |
| 01.01.05 | Campsite, Entrant |
| 01.01.06 | Entrant, Lottery, WaitingList |
| 01.02.01 | Entrant, WaitingList, Lottery |
| 01.02.02 | Entrant, WaitingList |
| 01.03.01 | LotteryDrawer, Notification |
| 01.03.02 | LotteryDrawer, Notification |
| 01.04.01 | Reservation, Availability |
| 01.04.02 | Reservation, Lottery, Campsite |
| 01.04.03 | Reservation, WaitingList |
| 01.05.01 | Reservation, Notification |
| 01.05.02 | Reservation, Notification, CSVExporter |
| 01.06.01 | Entrant, Reservation |
| 01.06.02 | Entrant, Reservation |
| 01.07.01 | Entrant, Reservation, Availability |
| 01.07.02 | Reservation, Notification, CSVExporter |
| 01.07.03 | User, ImageService |
| 01.08.01 | User, FirebaseRepository |
| 01.09.01 | DeviceAuth, User |
| 01.10.01 | User, Notification |
| 01.11.01 | PolicyAgreement |
| 01.12.01 | QRCodeService, Entrant |
| 01.13.01 | Entrant, Rating, Campsite |
| 02.01.01 | CampsiteOwner, Campsite |
| 02.01.02 | Campsite, ImageService, LocationService |
| 02.01.03 | CampsiteOwner, Campsite |
| 02.01.04 | CampsiteOwner, Campsite |
| 02.02.01 | QRCodeService, Campsite |
| 02.03.01 | CampsiteOwner, Campsite |
| 02.04.01 | CampsiteOwner, Lottery |
| 02.04.02 | Lottery, Campsite |
| 02.04.03 | Lottery |
| 02.04.04 | Lottery |
| 02.04.05 | Lottery |
| 02.04.06 | CampsiteOwner, Lottery |
| 02.04.07 | Lottery, WaitingList |
| 02.05.01 | LotteryDrawer, WaitingList, Lottery |
| 02.06.01 | Availability, Campsite |
| 02.07.01 | CampsiteOwner, Reservation |
| 02.07.02 | CampsiteOwner, Reservation |
| 02.07.03 | CampsiteOwner, Reservation |
| 02.08.01 | CampsiteOwner, Reservation, Notification |
| 02.09.01 | CampsiteOwner, WaitingList |
| 02.10.01 | CampsiteOwner, Notification, WaitingList |
| 02.10.02 | CampsiteOwner, Notification |
| 02.11.01 | PolicyAgreement, Reservation |
| 02.12.01 | CampsiteOwner, Message, Reservation |
| 03.01.01 | Administrator, Campsite |
| 03.02.01 | Administrator, User |
| 03.03.01 | Administrator, ImageService |
| 03.04.01 | Administrator, Campsite |
| 03.05.01 | Administrator, User |
| 03.06.01 | Administrator, ImageService |
| 03.07.01 | Administrator, CampsiteOwner, Campsite |
| 03.08.01 | Administrator, Notification |
| 03.11.01 | User (role flags) |
| 03.12.01 | Administrator, Message |
