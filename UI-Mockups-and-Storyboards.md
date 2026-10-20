This page holds the UI mockups and storyboards for our **Campsite Reservation System** app, designed in Figma. The app has three kinds of users:

- **Entrants** browse campsites, enter lotteries or waitlists for reservations, and book a site when they're selected.
- **Campsite owners** register campsites, run lotteries, and manage winners, waitlists and reservations.
- **Admins** manage the profiles, campsites, campsite owners, images, notifications and messages in the system.

The mockups show every screen for each role. The storyboards show how those screens link together, where each arrow is a navigation step. The user story IDs on the Entrant storyboard match the [Product Backlog](Product-Backlog). Click any image to open it at full resolution.

> **Source:** [CMPUT 301 Vector UI Mockup (Figma)](https://www.figma.com/design/lyzfpRiT4IlCxn89kdX9dt/CMPUT-301-Vector-UI-Mockup) (team access required, contact vtalwar@ualberta.ca)<br>
> **Figma version:** Oct 18, 10:13 PM<br>
> **Vector PDF:** [Download the full design as a PDF](https://github.com/user-attachments/files/33733692/CMPUT301-Vector-UI-Mockups-and-Storyboards.pdf) (16 MB)

**Contents:** [Entrant UI](#entrant-ui) · [Owner UI](#owner-ui) · [Admin UI](#admin-ui) · [Storyboards](#storyboards)

---

## Entrant UI

Screens an entrant sees.

<details open>
<summary>Show / hide Entrant screens</summary>

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/57d6d505-b3fd-4966-9179-c7d5d1c9abaf"><img src="https://github.com/user-attachments/assets/57d6d505-b3fd-4966-9179-c7d5d1c9abaf" width="180" alt="Login"></a><br><sub><b>1.</b> Login</sub><br><sub>Email and password fields with <b>Sign in</b>; <b>Create Account</b> opens Sign Up.</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/36ae153d-7758-4565-9e18-debc13beda88"><img src="https://github.com/user-attachments/assets/36ae153d-7758-4565-9e18-debc13beda88" width="180" alt="Sign Up"></a><br><sub><b>2.</b> Sign Up</sub><br><sub>Collects first name, last name, email and password; <b>Create Account</b> creates the profile.</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/28bc9122-fe89-4da9-acee-038ac7c7c58b"><img src="https://github.com/user-attachments/assets/28bc9122-fe89-4da9-acee-038ac7c7c58b" width="180" alt="Notifications"></a><br><sub><b>3.</b> Notifications</sub><br><sub>List of the entrant's notifications, each with a title and details. Gear icon opens settings. (US 01.03.01, 01.03.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/dcf56641-506c-47f2-8140-0eb826778577"><img src="https://github.com/user-attachments/assets/dcf56641-506c-47f2-8140-0eb826778577" width="180" alt="Browse Campsites (Search)"></a><br><sub><b>4.</b> Browse Campsites (Search)</sub><br><sub>Search bar and filter button. Each card shows rating, name, location, guests, dates and lottery status. (US 01.01.01, 01.01.03, 01.01.04)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/c63f81b0-c30d-4a85-a621-2a14299edc17"><img src="https://github.com/user-attachments/assets/c63f81b0-c30d-4a85-a621-2a14299edc17" width="180" alt="Add Search Filters"></a><br><sub><b>5.</b> Add Search Filters</sub><br><sub>Filter by location, maximum occupancy and a date range. (US 01.01.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/3f7ff0a4-3e5e-4738-b61b-97de03d6b95b"><img src="https://github.com/user-attachments/assets/3f7ff0a4-3e5e-4738-b61b-97de03d6b95b" width="180" alt="Campsite Details"></a><br><sub><b>6.</b> Campsite Details</sub><br><sub>Guests, site type, services, nightly rate and available dates; <b>Join lottery</b> enters the active lottery. (US 01.01.05, 01.01.06)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/ff4fbd42-cd2a-4713-965a-fced87974906"><img src="https://github.com/user-attachments/assets/ff4fbd42-cd2a-4713-965a-fced87974906" width="180" alt="Entrant Home Screen"></a><br><sub><b>7.</b> Entrant Home Screen</sub><br><sub>Unread notification count, Browse Campsites and My Reservations & Entries; the camera button opens the QR scanner. (US 01.12.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/8e19a530-fb94-40a3-a669-1b8feacee5a9"><img src="https://github.com/user-attachments/assets/8e19a530-fb94-40a3-a669-1b8feacee5a9" width="180" alt="My Reservations & Entries – Reservations tab"></a><br><sub><b>8.</b> My Reservations &amp; Entries – Reservations tab</sub><br><sub>Active reservations with <b>Cancel Reservation</b>; past reservations show the entrant's rating. (US 01.06.01, 01.06.02, 01.07.01, 01.13.01)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/494e9efe-f27e-4c4f-ace3-c2ed9a1a20a2"><img src="https://github.com/user-attachments/assets/494e9efe-f27e-4c4f-ace3-c2ed9a1a20a2" width="180" alt="My Reservations & Entries – Waitlisted tab"></a><br><sub><b>9.</b> My Reservations &amp; Entries – Waitlisted tab</sub><br><sub>Waitlists joined, days until the lottery opens, and <b>Leave Waitlist</b>. (US 01.02.01, 01.02.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/72e08a56-ffaa-4f6c-897f-02ab927a004f"><img src="https://github.com/user-attachments/assets/72e08a56-ffaa-4f6c-897f-02ab927a004f" width="180" alt="My Reservations & Entries – Lottery tab"></a><br><sub><b>10.</b> My Reservations &amp; Entries – Lottery tab</sub><br><sub>Results: green "Selected for reservation" with <b>View availability</b>, red "Not selected". (US 01.03.01, 01.03.02, 01.04.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/fc248734-4d82-4689-9976-23864e84059d"><img src="https://github.com/user-attachments/assets/fc248734-4d82-4689-9976-23864e84059d" width="180" alt="Notifications (examples)"></a><br><sub><b>11.</b> Notifications (examples)</sub><br><sub>Selected, booking confirmed, rate your stay, not selected and cancelled messages. (US 01.03.01, 01.03.02, 01.05.01, 01.07.02, 01.13.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/c9f7f5dc-dbd4-4940-b333-66c05c35071b"><img src="https://github.com/user-attachments/assets/c9f7f5dc-dbd4-4940-b333-66c05c35071b" width="180" alt="Campsite Details (upcoming lottery)"></a><br><sub><b>12.</b> Campsite Details (upcoming lottery)</sub><br><sub>Lottery not open yet, so <b>Join waitlist</b> replaces Join lottery. (US 01.02.01)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/ac741b28-20db-46c7-af6c-078df5ba5900"><img src="https://github.com/user-attachments/assets/ac741b28-20db-46c7-af6c-078df5ba5900" width="180" alt="View Lottery Offer"></a><br><sub><b>13.</b> View Lottery Offer</sub><br><sub>Winner picks arrival/departure days from available dates, then <b>Continue to booking</b> or <b>Decline offer</b>. (US 01.04.01, 01.04.03)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/c7dc196f-8aee-4a38-8f2f-d6d6b7853e92"><img src="https://github.com/user-attachments/assets/c7dc196f-8aee-4a38-8f2f-d6d6b7853e92" width="180" alt="Check Out"></a><br><sub><b>14.</b> Check Out</sub><br><sub>Dates, nightly cost, GST and total; <b>Book now</b> confirms the reservation. (US 01.05.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/fa71687c-e763-4d43-923c-3826bb417d86"><img src="https://github.com/user-attachments/assets/fa71687c-e763-4d43-923c-3826bb417d86" width="180" alt="View Lottery Offer (multiple sites)"></a><br><sub><b>15.</b> View Lottery Offer (multiple sites)</sub><br><sub>In a multi-campsite lottery, the winner picks a site and opens its availability. (US 01.04.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/59af45e3-1801-493c-a65e-c4d2ddd70ca7"><img src="https://github.com/user-attachments/assets/59af45e3-1801-493c-a65e-c4d2ddd70ca7" width="180" alt="App Settings"></a><br><sub><b>16.</b> App Settings</sub><br><sub>Toggle to disable push notifications; <b>App policy</b> and <b>App guidelines</b> buttons. (US 01.10.01, 01.11.01)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/027b81ca-b083-49f9-b1dd-1325dd56d69d"><img src="https://github.com/user-attachments/assets/027b81ca-b083-49f9-b1dd-1325dd56d69d" width="180" alt="Profile Settings"></a><br><sub><b>17.</b> Profile Settings</sub><br><sub>Edit name and email with <b>Update profile</b>; <b>Delete account</b> removes the profile. (US 01.07.03, 01.08.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/02dc3f3b-0b1d-4393-875e-aa738ab72f81"><img src="https://github.com/user-attachments/assets/02dc3f3b-0b1d-4393-875e-aa738ab72f81" width="180" alt="Scan QR Code"></a><br><sub><b>18.</b> Scan QR Code</sub><br><sub>Camera viewfinder for a campsite's promotional QR code, which opens its details. (US 01.12.01)</sub></td>
</tr>
</table>

</details>

## Owner UI

Screens a campsite owner sees.

<details open>
<summary>Show / hide Owner screens</summary>

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/aa5c5130-83d4-4754-97e2-ffb2a800a57d"><img src="https://github.com/user-attachments/assets/aa5c5130-83d4-4754-97e2-ffb2a800a57d" width="180" alt="Notifications"></a><br><sub><b>1.</b> Notifications</sub><br><sub>Notifications sent to entrants; the send icon by the title writes a new one, ✕ dismisses a card. (US 02.10.01, 02.10.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/329e4503-c95b-4982-bf05-e1e39f52813f"><img src="https://github.com/user-attachments/assets/329e4503-c95b-4982-bf05-e1e39f52813f" width="180" alt="Reservations"></a><br><sub><b>2.</b> Reservations</sub><br><sub>Choose Active, Past or Cancelled reservations. (US 02.07.01–02.07.03)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/a7d24f5e-bb7b-4188-a1d4-d9e901aefd02"><img src="https://github.com/user-attachments/assets/a7d24f5e-bb7b-4188-a1d4-d9e901aefd02" width="180" alt="Active Reservations"></a><br><sub><b>3.</b> Active Reservations</sub><br><sub>Current reservations; the red bin rejects a reservation. (US 02.07.01, 02.08.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/8cebf436-c805-40bf-95b9-fdc64394c73e"><img src="https://github.com/user-attachments/assets/8cebf436-c805-40bf-95b9-fdc64394c73e" width="180" alt="Past Reservations"></a><br><sub><b>4.</b> Past Reservations</sub><br><sub>Read-only list of completed reservations. (US 02.07.02)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/b83a92f1-5fd5-47d1-8adc-2eae562db570"><img src="https://github.com/user-attachments/assets/b83a92f1-5fd5-47d1-8adc-2eae562db570" width="180" alt="Cancelled Reservations"></a><br><sub><b>5.</b> Cancelled Reservations</sub><br><sub>Read-only list of cancelled reservations. (US 02.07.03)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/ee8d864b-71f0-4a96-8547-6a56c7f74a49"><img src="https://github.com/user-attachments/assets/ee8d864b-71f0-4a96-8547-6a56c7f74a49" width="180" alt="Winners"></a><br><sub><b>6.</b> Winners</sub><br><sub><b>WINNERS</b> and <b>WAITLIST</b> switch between drawn winners and the waiting list. (US 02.05.01, 02.09.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/f9dc1e65-4ad0-440e-8c40-9d7265e182e7"><img src="https://github.com/user-attachments/assets/f9dc1e65-4ad0-440e-8c40-9d7265e182e7" width="180" alt="Waitlist"></a><br><sub><b>7.</b> Waitlist</sub><br><sub>Waitlists for the owner's lotteries; the send icon notifies that waitlist's entrants. (US 02.09.01, 02.10.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/4a179f8a-acf0-4ddd-8e87-95f26a6fc53a"><img src="https://github.com/user-attachments/assets/4a179f8a-acf0-4ddd-8e87-95f26a6fc53a" width="180" alt="Lottery Summary"></a><br><sub><b>8.</b> Lottery Summary</sub><br><sub>The owner's lotteries; the circular-arrow icon updates a lottery. (US 02.04.06)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/8777cce1-f236-4452-92a9-4e2bdf7bfacd"><img src="https://github.com/user-attachments/assets/8777cce1-f236-4452-92a9-4e2bdf7bfacd" width="180" alt="Update Lottery"></a><br><sub><b>9.</b> Update Lottery</sub><br><sub>Edit name, registration and booking periods, campsites, max winners and waitlist capacity. (US 02.04.03–02.04.07)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/728bf5b9-bbc0-49ae-823f-6fcf83a7b3e4"><img src="https://github.com/user-attachments/assets/728bf5b9-bbc0-49ae-823f-6fcf83a7b3e4" width="180" alt="Owner Profile"></a><br><sub><b>10.</b> Owner Profile</sub><br><sub>Links to My Registered Campsites, Lottery Summary and Create Lottery.</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/dfc588aa-382f-402f-aceb-306f33474aa5"><img src="https://github.com/user-attachments/assets/dfc588aa-382f-402f-aceb-306f33474aa5" width="180" alt="Registered Campsites"></a><br><sub><b>11.</b> Registered Campsites</sub><br><sub><b>ADD</b> puts a campsite in a lottery, the circular arrow edits it, the arrow opens its listing, <b>+</b> registers a new one. (US 02.01.03, 02.03.01, 02.04.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/2e5bd45b-a51f-42d7-991e-0f121d7e3736"><img src="https://github.com/user-attachments/assets/2e5bd45b-a51f-42d7-991e-0f121d7e3736" width="180" alt="Register Campsite"></a><br><sub><b>12.</b> Register Campsite</sub><br><sub>Name, location, description and occupancy; <b>UPLOAD</b> adds an image, <b>LOCATION</b> sets the map pin. (US 02.01.01, 02.01.02)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/e3809df3-e9d6-4925-942a-65a7bd444935"><img src="https://github.com/user-attachments/assets/e3809df3-e9d6-4925-942a-65a7bd444935" width="180" alt="Campsite Listing"></a><br><sub><b>13.</b> Campsite Listing</sub><br><sub>Owner's view of name, location, image and description, with <b>Reservations</b> and <b>Generate QR</b>. (US 02.01.04, 02.02.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/907c54bf-d956-4e29-94c1-21a78b8f2714"><img src="https://github.com/user-attachments/assets/907c54bf-d956-4e29-94c1-21a78b8f2714" width="180" alt="More Details"></a><br><sub><b>14.</b> More Details</sub><br><sub>Campsite image (upload/delete) and map location. (US 02.01.02, 02.01.04)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/a9f3422e-7e34-4df8-a289-640af4c974c6"><img src="https://github.com/user-attachments/assets/a9f3422e-7e34-4df8-a289-640af4c974c6" width="180" alt="QR Code"></a><br><sub><b>15.</b> QR Code</sub><br><sub>The campsite's generated QR code (placeholder text in the mockup). (US 02.02.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/7b7212ad-37c4-4f3a-8748-6bebbb38a527"><img src="https://github.com/user-attachments/assets/7b7212ad-37c4-4f3a-8748-6bebbb38a527" width="180" alt="Select Location"></a><br><sub><b>16.</b> Select Location</sub><br><sub>Map for choosing the campsite location; <b>Save</b> stores it. (US 02.01.02)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/ecde5127-bae7-4c6b-b625-7324d56ac761"><img src="https://github.com/user-attachments/assets/ecde5127-bae7-4c6b-b625-7324d56ac761" width="180" alt="Upload Image"></a><br><sub><b>17.</b> Upload Image</sub><br><sub>Preview of the optional campsite image with <b>Save</b>. (US 02.01.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/e0924566-d4a0-4198-b9b8-a0388875a048"><img src="https://github.com/user-attachments/assets/e0924566-d4a0-4198-b9b8-a0388875a048" width="180" alt="Lottery Period"></a><br><sub><b>18.</b> Lottery Period</sub><br><sub>Calendar for choosing the lottery's date range. (US 02.04.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/49b5599c-3801-49ea-b3f1-b0d687598fde"><img src="https://github.com/user-attachments/assets/49b5599c-3801-49ea-b3f1-b0d687598fde" width="180" alt="Create Lottery"></a><br><sub><b>19.</b> Create Lottery</sub><br><sub>Name, registration and booking periods, campsites, max winners and optional waitlist capacity. (US 02.04.01–02.04.05, 02.04.07)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/fbeee16c-a085-475a-a588-029aff22ea62"><img src="https://github.com/user-attachments/assets/fbeee16c-a085-475a-a588-029aff22ea62" width="180" alt="Update Campsite"></a><br><sub><b>20.</b> Update Campsite</sub><br><sub>Edit name, location, description and occupancy, with <b>UPLOAD</b> and <b>LOCATION</b>. (US 02.01.03)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/fc73a3ec-151b-4dd1-8d29-7bfb2f88fb2d"><img src="https://github.com/user-attachments/assets/fc73a3ec-151b-4dd1-8d29-7bfb2f88fb2d" width="180" alt="Select Location"></a><br><sub><b>21.</b> Select Location</sub><br><sub>Map picker used while updating a campsite. (US 02.01.03)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/7f09b077-6229-44b7-b37c-7a7ed55172d7"><img src="https://github.com/user-attachments/assets/7f09b077-6229-44b7-b37c-7a7ed55172d7" width="180" alt="Upload Image"></a><br><sub><b>22.</b> Upload Image</sub><br><sub>Replace or delete (red bin) the campsite image while updating. (US 02.01.03)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/ba38d158-8650-479c-9a3d-5de48ab2a076"><img src="https://github.com/user-attachments/assets/ba38d158-8650-479c-9a3d-5de48ab2a076" width="180" alt="Listing Created"></a><br><sub><b>23.</b> Listing Created</sub><br><sub>Confirms the new listing, with <b>ADD TO LOTTERY</b>, <b>Show More</b> and <b>Generate QR</b>. (US 02.01.01, 02.02.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/21624ce2-341a-4e58-be9f-21d43fcf100c"><img src="https://github.com/user-attachments/assets/21624ce2-341a-4e58-be9f-21d43fcf100c" width="180" alt="Add To Lottery"></a><br><sub><b>24.</b> Add To Lottery</sub><br><sub>Drop-down to pick the lottery; <b>SAVE LOTTERY</b> confirms. (US 02.04.02)</sub></td>
</tr>
</table>

</details>

## Admin UI

Screens an administrator sees.

<details open>
<summary>Show / hide Admin screens</summary>

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/cd88a124-2b04-400f-907c-55ad204d8931"><img src="https://github.com/user-attachments/assets/cd88a124-2b04-400f-907c-55ad204d8931" width="180" alt="Admin Profile"></a><br><sub><b>1.</b> Admin Profile</sub><br><sub>Links to Registered Campsites, Profiles, Images, Campsite Owners, Notifications and Messages.</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/432c88b1-4693-4d8f-b7f3-1976c33b3de1"><img src="https://github.com/user-attachments/assets/432c88b1-4693-4d8f-b7f3-1976c33b3de1" width="180" alt="Notifications"></a><br><sub><b>2.</b> Notifications</sub><br><sub>Log of all notifications sent in the app. (US 03.08.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/4078edd5-fbe1-4a93-9440-aaa54f998661"><img src="https://github.com/user-attachments/assets/4078edd5-fbe1-4a93-9440-aaa54f998661" width="180" alt="Registered Campsites"></a><br><sub><b>3.</b> Registered Campsites</sub><br><sub>All campsites; the red bin removes one. (US 03.01.01, 03.04.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/a8fb65a1-f3a3-40cd-b945-d40355352509"><img src="https://github.com/user-attachments/assets/a8fb65a1-f3a3-40cd-b945-d40355352509" width="180" alt="Profiles"></a><br><sub><b>4.</b> Profiles</sub><br><sub>All user profiles; the red bin removes one. (US 03.02.01, 03.05.01)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/b4f924b2-abe7-4105-a94b-0a7bb70f6a41"><img src="https://github.com/user-attachments/assets/b4f924b2-abe7-4105-a94b-0a7bb70f6a41" width="180" alt="Campsite Owners"></a><br><sub><b>5.</b> Campsite Owners</sub><br><sub>All owners; the red bin removes an owner who breaks policy. (US 03.07.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/a9256619-624e-4de2-98ae-42e2283deebf"><img src="https://github.com/user-attachments/assets/a9256619-624e-4de2-98ae-42e2283deebf" width="180" alt="Messages"></a><br><sub><b>6.</b> Messages</sub><br><sub>Log of owner-to-entrant messages. (US 03.12.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/511381b2-9974-409f-9072-5450fbd2a8b3"><img src="https://github.com/user-attachments/assets/511381b2-9974-409f-9072-5450fbd2a8b3" width="180" alt="Uploaded Images"></a><br><sub><b>7.</b> Uploaded Images</sub><br><sub>All uploaded images; the red bin on each removes it. (US 03.03.01, 03.06.01)</sub></td>
</tr>
</table>

</details>

---

## Storyboards

Each storyboard shows how screens connect: the arrows show navigation between screens. The diagrams are large, so **click a diagram to open it full size** and zoom in, or use the [PDF](https://github.com/user-attachments/files/33733692/CMPUT301-Vector-UI-Mockups-and-Storyboards.pdf).

### Entrant User Story Sequence

<a href="https://github.com/user-attachments/assets/ef6110b2-fc88-47fb-9b56-f75bf14f951f"><img src="https://github.com/user-attachments/assets/ef6110b2-fc88-47fb-9b56-f75bf14f951f" width="100%" alt="Entrant User Story Sequence"></a>

### Owner Sequence Diagram

<a href="https://github.com/user-attachments/assets/13ce7c0c-44b6-41cc-a4c0-a427ea2d5cc0"><img src="https://github.com/user-attachments/assets/13ce7c0c-44b6-41cc-a4c0-a427ea2d5cc0" width="100%" alt="Owner Sequence Diagram"></a>

### Admin Sequence Diagram

<a href="https://github.com/user-attachments/assets/c7546ec1-d365-4c6c-bfdc-7e3abc42a9f1"><img src="https://github.com/user-attachments/assets/c7546ec1-d365-4c6c-bfdc-7e3abc42a9f1" width="100%" alt="Admin Sequence Diagram"></a>

---

_Note: The screens and storyboards above are only a mockup. Future versions of the project will align more closely with the [project problem description](https://ualberta-cmput301.github.io/projects/project_problem_descr.html)._
