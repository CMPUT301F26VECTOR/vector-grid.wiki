# Code Documentation

Documentation for every Kotlin source file in the app, taken from the KDoc comments in the code. These pages are regenerated automatically on every push to `main` by `.github/workflows/wiki-code-docs.yml`, so they always match the current code. To change them, edit the comments in the code, not these pages.

The same documentation as a full Dokka website: **https://cmput301f26vector.github.io/vector-grid/**

To build the Dokka site locally: `cd Project_halfway && ./gradlew :app:dokkaGenerate`, then open `app/build/dokka/html/index.html`.

| File | What it is |
|---|---|
| [Admin.kt](Docs-Admin) | An administrator account, who can look after every entrant, owner and campsite in the app (planned from the CRC cards). |
| [AllCampsites.kt](Docs-AllCampsites) | A list of every campsite in the app, used by `Admin`. |
| [AllEntrants.kt](Docs-AllEntrants) | A list of every entrant profile in the app, used by `Admin`. |
| [AllOwners.kt](Docs-AllOwners) | A list of every campsite owner in the app, used by `Admin`. |
| [AuthGate.kt](Docs-AuthGate) | Decides which screen to show, starting with WelcomeScreen: - Entrant: signs in with the device (EntrantAuthManager), then shows the entrant home screen, which can open Browse Campsites - Campsite Owner: shows LoginScreenUI, then OwnerHomeScreenUI after login Used for US 01.09.01 and the owner login. |
| [BrowseCampsitesScreenUI.kt](Docs-BrowseCampsitesScreenUI) | Displays campsite listings with search and filtering. |
| [CampSearch.kt](Docs-CampSearch) | Provides search and filtering functionality for campsite listings. |
| [CampsiteDetailedView.kt](Docs-CampsiteDetailedView) | The full campsite details screen, styled like the mockup: a green "Details" header with a back arrow, then a card with the campsite's rating, name, location, description, services, price per night, a calendar and a Join lottery / Join waitlist button. |
| [CampsiteDetailsActivity.kt](Docs-CampsiteDetailsActivity) | Opens the campsite details screen for one campsite. |
| [CampsiteForm.kt](Docs-CampsiteForm) | Everything the owner has typed on the Register Campsite screen (US 02.01.01, US 02.01.02). |
| [CampsiteModel.kt](Docs-CampsiteModel) | Model for one campsite listing. |
| [CampsiteRepository.kt](Docs-CampsiteRepository) | Saves and loads campsites in the Firestore "campsites" collection. |
| [CampsiteSummaryView.kt](Docs-CampsiteSummaryView) | The small campsite summary card: rating, name, location, available dates and a "days left in lottery" badge. |
| [CampsiteView.kt](Docs-CampsiteView) | Shows a campsite's user rating as stars, on both the summary and detailed cards. |
| [Color.kt](Docs-theme-Color) | Main colour for dark mode (Android Studio default). |
| [EntrantAuthManager.kt](Docs-EntrantAuthManager) | Signs entrants in with their device, with no username or password (Firebase anonymous sign-in), and makes sure each entrant has a profile in the Firestore "Users" collection with role "entrant". |
| [EntrantHomeScreenClass.kt](Docs-EntrantHomeScreenClass) | Screen opened by "Create Account" on the owner login screen. |
| [EntrantHomeScreenUI.kt](Docs-EntrantHomeScreenUI) | Displays the entrant home screen. |
| [EntrantProfile.kt](Docs-EntrantProfile) | An entrant's profile, saved in the Firestore "Users" collection under their user id (see EntrantAuthManager). |
| [FirebaseConnectionTesting.kt](Docs-FirebaseConnectionTesting) | Checks that the app can reach Firestore by writing a small test document to "connectionTest/testDocument", then prints whether it worked. |
| [FirebaseSecurity.kt](Docs-FirebaseSecurity) | The app's Firebase connections, shared by every screen. |
| [LoginScreenUI.kt](Docs-LoginScreenUI) | The campsite owner login screen: email and password, SIGN IN and Create Account. |
| [Lottery.kt](Docs-Lottery) | Model for a campsite lottery. |
| [LotteryEntrantsScreen.kt](Docs-LotteryEntrantsScreen) | Loads the newest lottery for a campsite, draws its winners if registration has closed, looks up the entrants' names and shows them. |
| [LotteryRepository.kt](Docs-LotteryRepository) | Saves and loads lotteries in the Firestore "lotteries" collection. |
| [LotteryUI.kt](Docs-LotteryUI) | Loads the active lottery for a campsite and lets the signed in entrant join or leave its waiting list. |
| [MainActivity.kt](Docs-MainActivity) | The screen the app opens on. |
| [Owner.kt](Docs-Owner) | A campsite owner's account details, saved in the Firestore "Users" collection when they sign up (see SignUpScreen). |
| [OwnerHomeScreenUI.kt](Docs-OwnerHomeScreenUI) |  |
| [RegisterCampsiteScreen.kt](Docs-RegisterCampsiteScreen) | Register Campsite screen for the campsite owner (US 02.01.01, US 02.01.02). |
| [RegisteredCampsitesScreen.kt](Docs-RegisteredCampsitesScreen) | Registered Campsites screen for the campsite owner (US 02.03.01). |
| [SignUpScreenUI.kt](Docs-SignUpScreenUI) | The campsite owner sign-up screen: first name, last name, email and password. |
| [Theme.kt](Docs-theme-Theme) | The app's Material 3 theme, wrapped around every screen in MainActivity. |
| [Type.kt](Docs-theme-Type) | The app's text styles, used by Project_halfwayTheme. |
| [Welcome Screen.kt](Docs-Welcome-Screen) | The first screen of the app: choose to continue as an Entrant or as a Campsite Owner. |
