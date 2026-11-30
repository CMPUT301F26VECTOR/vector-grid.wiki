This page holds the UI mockups and storyboards for our **Campsite Reservation System** app, designed in Figma. The app has three kinds of users:

- **Entrants** browse campsites, enter lotteries or waitlists for reservations, and book a site when they're selected.
- **Campsite owners** register campsites, run lotteries, and manage winners, waitlists, and reservations.
- **Admins** manage the profiles, campsites, campsite owners, images, notifications, and messages in the system.

The mockups show every screen for each role, labelled with the screen ID used in Figma and on the storyboards (for example, **E4**). The storyboards show how those screens link together: each arrow is a user action, labelled with its user stories from the [Product Backlog](Product-Backlog). Click any image to open it at full resolution.

> **Source:** [CMPUT 301 Vector UI Mockup (Figma)](https://www.figma.com/design/lyzfpRiT4IlCxn89kdX9dt/CMPUT-301-Vector-UI-Mockup) (team access required, contact vtalwar@ualberta.ca)<br>
> **Figma page:** Vector UI – Final (Dec 2026)<br>
> **Vector PDF (Oct 2026):** [Previous design (Oct 2026) as a PDF](https://github.com/user-attachments/files/33733692/CMPUT301-Vector-UI-Mockups-and-Storyboards.pdf) (16 MB)<br>
> **Vector PDF (Nov 2026):** [Previous design (Nov 2026) as a PDF](https://github.com/user-attachments/files/34498525/CMPUT301-Vector-UI-Mockups-and-Storyboards-Nov-2026.pdf) (20 MB)<br>
> **Vector PDF (Dec 2026):** [Download the full-resolution design as a PDF](https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/CMPUT301-Vector-UI-Mockups-and-Storyboards-Dec-2026.pdf) (8 MB, one page per screen, then the three storyboards)

**Implementation status** (also shown in the top corner of each screen): 🟢 All screens are implemented

**Contents:** [Entrant UI](#entrant-ui) · [Owner UI](#owner-ui) · [Admin UI](#admin-ui) · [Storyboards](#storyboards)

---

## Entrant UI

Screens an entrant sees. Entrants don't log in: the app identifies them by their device.

<details open>
<summary>Show / hide Entrant screens</summary>

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/S1%20Welcome.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/S1%20Welcome.png" width="180" alt="S1 Welcome"></a><br><sub><b>S1</b> Welcome</sub><br><sub>🟢 Implemented</sub><br><sub>App opens here: choose <b>Entrant</b> or <b>Campsite Owner</b>. Entrants go straight in with no login; the device is their identity. (US 01.09.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/a14a6e0d-3b24-40fc-be33-9e67db6cf225"><img src="https://github.com/user-attachments/assets/a14a6e0d-3b24-40fc-be33-9e67db6cf225" width="180" alt="E3 Notifications"></a><br><sub><b>E3</b> Notifications</sub><br><sub>🟢 Implemented</sub><br><sub>List of the entrant's notifications, each with a title and details. (US 01.03.01, 01.03.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/8d26ad27-0ce9-4700-aa40-ad10b26cdd4d"><img src="https://github.com/user-attachments/assets/8d26ad27-0ce9-4700-aa40-ad10b26cdd4d" width="180" alt="E4 Browse Campsites"></a><br><sub><b>E4</b> Browse Campsites</sub><br><sub>🟢 Implemented</sub><br><sub>Search by area or campground; the filter icon opens filters, and "Map view: campsites near you" opens the map. Cards show rating, site, campground, location, guests, nightly rate, dates and lottery status. (US 01.01.01, 01.01.03, 01.01.04)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E5%20Add%20Search%20Filters.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E5%20Add%20Search%20Filters.png" width="180" alt="E5 Add Search Filters"></a><br><sub><b>E5</b> Add Search Filters</sub><br><sub>🟢 Implemented</sub><br><sub>Filter by location, maximum occupancy and check-in/check-out dates. (US 01.01.02)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E6%20Campsite%20Details.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E6%20Campsite%20Details.png" width="180" alt="E6 Campsite Details"></a><br><sub><b>E6</b> Campsite Details</sub><br><sub>🟢 Implemented</sub><br><sub>Location with Directions and Open in Google Maps, rating, description, guests, type, services, rate and available dates, plus the lottery status and waiting-list count with <b>Join / Leave Waiting List</b>. (US 01.01.05, 01.01.06, 01.02.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E7%20Entrant%20Home.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E7%20Entrant%20Home.png" width="180" alt="E7 Entrant Home"></a><br><sub><b>E7</b> Entrant Home</sub><br><sub>🟢 Implemented</sub><br><sub>Profile summary with <b>Edit details</b>, then Browse Campsites, My Reservations & Entries, App Policy and Guidelines and Notifications (unread count), with <b>Delete Profile</b> and <b>Signout</b>. The profile icon opens My Profile; the camera button opens the QR scanner. (US 01.12.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E8%20My%20Entries%20%E2%80%93%20Reservations.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E8%20My%20Entries%20%E2%80%93%20Reservations.png" width="180" alt="E8 My Entries – Reservations"></a><br><sub><b>E8</b> My Entries – Reservations</sub><br><sub>🟢 Implemented</sub><br><sub>Active reservations with View details and <b>Cancel Reservation</b>; past ones show the entrant's rating. (US 01.06.01, 01.06.02, 01.07.01, 01.13.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E9%20My%20Entries%20%E2%80%93%20Waitlisted.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E9%20My%20Entries%20%E2%80%93%20Waitlisted.png" width="180" alt="E9 My Entries – Waitlisted"></a><br><sub><b>E9</b> My Entries – Waitlisted</sub><br><sub>🟢 Implemented</sub><br><sub>Waitlists joined, days until the lottery closes, people on the waiting list, and <b>Leave Waitlist</b>. (US 01.02.01, 01.02.02)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/26e6afee-9383-47de-835c-f7e932997244"><img src="https://github.com/user-attachments/assets/26e6afee-9383-47de-835c-f7e932997244" width="180" alt="E10 My Entries – Lottery"></a><br><sub><b>E10</b> My Entries – Lottery</sub><br><sub>🟢 Implemented</sub><br><sub>Results: "You won!" with <b>Reserve dates</b> and <b>Decline offer</b>, or "Not selected". (US 01.03.01, 01.03.02, 01.04.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/7556f20b-b992-4d07-bba7-227116e12120"><img src="https://github.com/user-attachments/assets/7556f20b-b992-4d07-bba7-227116e12120" width="180" alt="E11 Notifications (examples)"></a><br><sub><b>E11</b> Notifications (examples)</sub><br><sub>🟢 Implemented</sub><br><sub>Notification settings and CSV download, with lottery won, reservation confirmed, lottery result, reservation cancelled and owner messages. (US 01.03.01, 01.03.02, 01.05.01, 01.07.02, 01.13.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E12%20Details%20%28upcoming%20lottery%29.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E12%20Details%20%28upcoming%20lottery%29.png" width="180" alt="E12 Details (upcoming lottery)"></a><br><sub><b>E12</b> Details (upcoming lottery)</sub><br><sub>🟢 Implemented</sub><br><sub>No active lottery yet: shows when the lottery opens, with <b>Join waitlist</b>. (US 01.02.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/b4805c96-e89d-43f5-8b9f-5a57a3042084"><img src="https://github.com/user-attachments/assets/b4805c96-e89d-43f5-8b9f-5a57a3042084" width="180" alt="E13 View Lottery Offer"></a><br><sub><b>E13</b> View Lottery Offer</sub><br><sub>🟢 Implemented</sub><br><sub>Date picker over the Lottery tab: the winner picks days within the booking period, then <b>Next</b>. (US 01.04.01, 01.04.03)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/6d9b70be-4e70-4b3a-b740-57b67fe3449a"><img src="https://github.com/user-attachments/assets/6d9b70be-4e70-4b3a-b740-57b67fe3449a" width="180" alt="E13b Dates Reserved"></a><br><sub><b>E13b</b> Dates Reserved</sub><br><sub>🟢 Implemented</sub><br><sub>The lottery card now shows the reserved dates, with <b>Message Campsite Owner</b>. (US 01.04.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/8ed78b3d-9851-480f-80bb-9bbd154da7bc"><img src="https://github.com/user-attachments/assets/8ed78b3d-9851-480f-80bb-9bbd154da7bc" width="180" alt="E13c Guests and Rules"></a><br><sub><b>E13c</b> Guests and Rules</sub><br><sub>🟢 Implemented</sub><br><sub>The winner enters the number of guests and agrees to the campsite rules, then <b>Continue to booking</b>.</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/abd753d5-f5ae-4994-a1eb-fa27a600d4bd"><img src="https://github.com/user-attachments/assets/abd753d5-f5ae-4994-a1eb-fa27a600d4bd" width="180" alt="E14 Check Out"></a><br><sub><b>E14</b> Check Out</sub><br><sub>🟢 Implemented</sub><br><sub>Book Campsite: guests, dates, nightly cost, GST and total, with <b>Book now</b> and <b>Back</b>. (US 01.05.01, 01.05.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/a3ec0342-b07b-427a-8403-8313237836fd"><img src="https://github.com/user-attachments/assets/a3ec0342-b07b-427a-8403-8313237836fd" width="180" alt="E15 View Lottery Offer (multiple sites)"></a><br><sub><b>E15</b> View Lottery Offer (multiple sites)</sub><br><sub>🟢 Implemented</sub><br><sub>Won several sites: choose one and open <b>View availability</b>. (US 01.04.02)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E16%20App%20Settings.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E16%20App%20Settings.png" width="180" alt="E16 App Settings"></a><br><sub><b>E16</b> App Settings</sub><br><sub>🟢 Implemented</sub><br><sub>Toggle to disable push notifications, and a link to App Policy and Guidelines. (US 01.10.01, 01.11.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E16b%20App%20Policy%20and%20Guidelines.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E16b%20App%20Policy%20and%20Guidelines.png" width="180" alt="E16b App Policy and Guidelines"></a><br><sub><b>E16b</b> App Policy and Guidelines</sub><br><sub>🟢 Implemented</sub><br><sub>Account, lottery and reservation policies, with <b>Go back</b>. (US 01.11.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E17%20My%20Profile.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E17%20My%20Profile.png" width="180" alt="E17 My Profile"></a><br><sub><b>E17</b> My Profile</sub><br><sub>🟢 Implemented</sub><br><sub>Name, optional email and phone with <b>Edit details</b> (Save / Back), and <b>Delete account</b>. Entrants are identified by their device. (US 01.07.03, 01.08.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E18%20Scan%20QR%20Code.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E18%20Scan%20QR%20Code.png" width="180" alt="E18 Scan QR Code"></a><br><sub><b>E18</b> Scan QR Code</sub><br><sub>🟢 Implemented</sub><br><sub>Camera viewfinder for a campsite's QR code, which opens its details. (US 01.12.01)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/c07e0ff9-3479-4e3f-b21a-f5640c7a7c50"><img src="https://github.com/user-attachments/assets/c07e0ff9-3479-4e3f-b21a-f5640c7a7c50" width="180" alt="E19 Campsites Near You (Map view)"></a><br><sub><b>E19</b> Campsites Near You (Map view)</sub><br><sub>🟢 Implemented</sub><br><sub>Choose a distance to see nearby campsites on a map, listed with how far away each one is.</sub></td>
</tr>
</table>

</details>

## Owner UI

Screens a campsite owner sees, starting with <b>E1</b> Owner Login and <b>E2</b> Owner Sign Up.

<details open>
<summary>Show / hide Owner screens</summary>

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E1%20Owner%20Login.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E1%20Owner%20Login.png" width="180" alt="E1 Owner Login"></a><br><sub><b>E1</b> Owner Login</sub><br><sub>🟢 Implemented</sub><br><sub>Email and password with <b>Sign in</b>; <b>Create Account</b> opens Owner Sign Up.</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E2%20Owner%20Sign%20Up.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/E2%20Owner%20Sign%20Up.png" width="180" alt="E2 Owner Sign Up"></a><br><sub><b>E2</b> Owner Sign Up</sub><br><sub>🟢 Implemented</sub><br><sub>First name, last name, email and password; <b>Create Account</b> creates the owner profile.</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O1%20Notifications.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O1%20Notifications.png" width="180" alt="O1 Notifications"></a><br><sub><b>O1</b> Notifications</sub><br><sub>🟢 Implemented</sub><br><sub>Notifications sent to entrants; the send icon by the title writes a new one, ✕ dismisses a card. (US 02.10.01, 02.10.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O2%20Reservations.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O2%20Reservations.png" width="180" alt="O2 Reservations"></a><br><sub><b>O2</b> Reservations</sub><br><sub>🟢 Implemented</sub><br><sub>Choose Active, Past or Cancelled reservations. (US 02.07.01–02.07.03)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O3%20Active%20Reservations.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O3%20Active%20Reservations.png" width="180" alt="O3 Active Reservations"></a><br><sub><b>O3</b> Active Reservations</sub><br><sub>🟢 Implemented</sub><br><sub>Current reservations (family, site, dates); the message icon opens Message Entrant and the red bin rejects a reservation. (US 02.07.01, 02.08.01, 02.12.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O4%20Past%20Reservations.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O4%20Past%20Reservations.png" width="180" alt="O4 Past Reservations"></a><br><sub><b>O4</b> Past Reservations</sub><br><sub>🟢 Implemented</sub><br><sub>Read-only list of completed reservations. (US 02.07.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O5%20Cancelled%20Reservations.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O5%20Cancelled%20Reservations.png" width="180" alt="O5 Cancelled Reservations"></a><br><sub><b>O5</b> Cancelled Reservations</sub><br><sub>🟢 Implemented</sub><br><sub>Read-only list of cancelled reservations. (US 02.07.03)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O6%20Winners.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O6%20Winners.png" width="180" alt="O6 Winners"></a><br><sub><b>O6</b> Winners</sub><br><sub>🟢 Implemented</sub><br><sub>WINNERS tab of Waitlist and Winners: the lottery's registration period and the drawn winners. (US 02.05.01, 02.09.01)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O7%20Waitlist.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O7%20Waitlist.png" width="180" alt="O7 Waitlist"></a><br><sub><b>O7</b> Waitlist</sub><br><sub>🟢 Implemented</sub><br><sub>WAITLIST tab: people on the waitlist; the send icon notifies them. (US 02.09.01, 02.10.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O8%20Lottery%20Summary.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O8%20Lottery%20Summary.png" width="180" alt="O8 Lottery Summary"></a><br><sub><b>O8</b> Lottery Summary</sub><br><sub>🟢 Implemented</sub><br><sub>The owner's lotteries; the circular-arrow icon opens Update Lottery. (US 02.04.06)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O9%20Update%20Lottery.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O9%20Update%20Lottery.png" width="180" alt="O9 Update Lottery"></a><br><sub><b>O9</b> Update Lottery</sub><br><sub>🟢 Implemented</sub><br><sub>Edit name, registration and booking periods, campsites, max winners and waitlist capacity. (US 02.04.03–02.04.07)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O10%20Owner%20Home.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O10%20Owner%20Home.png" width="180" alt="O10 Owner Home"></a><br><sub><b>O10</b> Owner Home</sub><br><sub>🟢 Implemented</sub><br><sub>Register a Campsite, My Campsites, Lottery Summary and <b>Sign out</b>.</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O11%20Registered%20Campsites.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O11%20Registered%20Campsites.png" width="180" alt="O11 Registered Campsites"></a><br><sub><b>O11</b> Registered Campsites</sub><br><sub>🟢 Implemented</sub><br><sub>The owner's campsites: <b>Add to lottery</b> on each card, the pencil edits, tap a card to open it, + registers a new one. (US 02.03.01, 02.04.01, 02.01.04)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O12%20Register%20Campsite.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O12%20Register%20Campsite.png" width="180" alt="O12 Register Campsite"></a><br><sub><b>O12</b> Register Campsite</sub><br><sub>🟢 Implemented</sub><br><sub>Name, location, description, occupancy, campground name, site type, services, tags, nightly price, optional map pin, available dates and photo; <b>Save</b> creates the listing. (US 02.01.01, 02.01.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O13%20Campsite%20Listing.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O13%20Campsite%20Listing.png" width="180" alt="O13 Campsite Listing"></a><br><sub><b>O13</b> Campsite Listing</sub><br><sub>🟢 Implemented</sub><br><sub>Owner's view of the campsite with Directions, Open in Google Maps, View waitlist and winners, Edit details, Create lottery, Change location, Booked dates, Reservations and Generate QR. (US 02.01.04)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O14%20More%20Details.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O14%20More%20Details.png" width="180" alt="O14 More Details"></a><br><sub><b>O14</b> More Details</sub><br><sub>🟢 Implemented</sub><br><sub>Campsite image (Upload / Delete) and map location. (US 02.01.02, 02.01.04)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O15%20QR%20Code.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O15%20QR%20Code.png" width="180" alt="O15 QR Code"></a><br><sub><b>O15</b> QR Code</sub><br><sub>🟢 Implemented</sub><br><sub>The campsite's QR code; entrants scan it to open the details. (US 02.02.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O16%20Select%20Location.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O16%20Select%20Location.png" width="180" alt="O16 Select Location"></a><br><sub><b>O16</b> Select Location</sub><br><sub>🟢 Implemented</sub><br><sub>Tap the map to drop the pin (hold to drag it); <b>Save location</b>. (US 02.01.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O17%20Upload%20Image.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O17%20Upload%20Image.png" width="180" alt="O17 Upload Image"></a><br><sub><b>O17</b> Upload Image</sub><br><sub>🟢 Implemented</sub><br><sub>Choose an image, then <b>Save</b>. (US 02.01.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O18%20Lottery%20Period.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O18%20Lottery%20Period.png" width="180" alt="O18 Lottery Period"></a><br><sub><b>O18</b> Lottery Period</sub><br><sub>🟢 Implemented</sub><br><sub>Date-range picker for the lottery's registration period. (US 02.04.03, 02.04.04)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O19%20Create%20Lottery.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O19%20Create%20Lottery.png" width="180" alt="O19 Create Lottery"></a><br><sub><b>O19</b> Create Lottery</sub><br><sub>🟢 Implemented</sub><br><sub>Name, campsites, registration and optional booking period, number of winners and optional waiting-list limit. (US 02.04.01, 02.04.05, 02.04.07)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O20%20Update%20Campsite.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O20%20Update%20Campsite.png" width="180" alt="O20 Update Campsite"></a><br><sub><b>O20</b> Update Campsite</sub><br><sub>🟢 Implemented</sub><br><sub>Edit name, location, description, occupancy, campground name, site type, services, tags, nightly price, map pin, available dates and photo. (US 02.01.03)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O21%20Select%20Location%20%28update%29.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O21%20Select%20Location%20%28update%29.png" width="180" alt="O21 Select Location (update)"></a><br><sub><b>O21</b> Select Location (update)</sub><br><sub>🟢 Implemented</sub><br><sub>Move the pin for an existing campsite; <b>Save location</b>. (US 02.01.03)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O22%20Upload%20Image%20%28update%29.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O22%20Upload%20Image%20%28update%29.png" width="180" alt="O22 Upload Image (update)"></a><br><sub><b>O22</b> Upload Image (update)</sub><br><sub>🟢 Implemented</sub><br><sub>Replace or delete the campsite image, then <b>Save</b>. (US 02.01.03)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O23%20Listing%20Created.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O23%20Listing%20Created.png" width="180" alt="O23 Listing Created"></a><br><sub><b>O23</b> Listing Created</sub><br><sub>🟢 Implemented</sub><br><sub>Confirms the new listing, with ADD TO LOTTERY, Show more and Generate QR. (US 02.01.01, 02.02.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O24%20Add%20To%20Lottery.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O24%20Add%20To%20Lottery.png" width="180" alt="O24 Add To Lottery"></a><br><sub><b>O24</b> Add To Lottery</sub><br><sub>🟢 Implemented</sub><br><sub>Pick the lottery; <b>Save lottery</b> confirms. (US 02.04.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O25%20Booked%20Dates.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O25%20Booked%20Dates.png" width="180" alt="O25 Booked Dates"></a><br><sub><b>O25</b> Booked Dates</sub><br><sub>🟢 Implemented</sub><br><sub>Calendar of booked and available dates, with this month's bookings. (US 02.06.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O26%20Message%20Entrant.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/O26%20Message%20Entrant.png" width="180" alt="O26 Message Entrant"></a><br><sub><b>O26</b> Message Entrant</sub><br><sub>🟢 Implemented</sub><br><sub>Chat with an entrant about their reservation. (US 02.12.01)</sub></td>
</tr>
</table>

</details>

## Admin UI

Screens an administrator sees.

<details open>
<summary>Show / hide Admin screens</summary>

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A1%20Admin%20Profile.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A1%20Admin%20Profile.png" width="180" alt="A1 Admin Profile"></a><br><sub><b>A1</b> Admin Profile</sub><br><sub>🟢 Implemented</sub><br><sub>Links to Registered Campsites, Profiles, Images, Campsite Owners, Notifications and Messages, plus <b>Use the app as an entrant / campsite owner</b>. (US 03.11.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A2%20Notifications.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A2%20Notifications.png" width="180" alt="A2 Notifications"></a><br><sub><b>A2</b> Notifications</sub><br><sub>🟢 Implemented</sub><br><sub>Log of all notifications sent in the app. (US 03.08.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A3%20Registered%20Campsites.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A3%20Registered%20Campsites.png" width="180" alt="A3 Registered Campsites"></a><br><sub><b>A3</b> Registered Campsites</sub><br><sub>🟢 Implemented</sub><br><sub>All campsites; the red bin removes one. (US 03.01.01, 03.04.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A4%20Profiles.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A4%20Profiles.png" width="180" alt="A4 Profiles"></a><br><sub><b>A4</b> Profiles</sub><br><sub>🟢 Implemented</sub><br><sub>All user profiles; the red bin removes one. (US 03.02.01, 03.05.01)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A5%20Campsite%20Owners.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A5%20Campsite%20Owners.png" width="180" alt="A5 Campsite Owners"></a><br><sub><b>A5</b> Campsite Owners</sub><br><sub>🟢 Implemented</sub><br><sub>All owners; the red bin removes an owner who breaks policy. (US 03.07.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A6%20Messages.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A6%20Messages.png" width="180" alt="A6 Messages"></a><br><sub><b>A6</b> Messages</sub><br><sub>🟢 Implemented</sub><br><sub>Log of owner-to-entrant messages; the red bin removes one. (US 03.12.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A7%20Uploaded%20Images.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/A7%20Uploaded%20Images.png" width="180" alt="A7 Uploaded Images"></a><br><sub><b>A7</b> Uploaded Images</sub><br><sub>🟢 Implemented</sub><br><sub>All uploaded images; the red bin on each removes it. (US 03.03.01, 03.06.01)</sub></td>
</tr>
</table>

</details>

---

## Storyboards

Each storyboard follows the user's taps from where the app opens: arrows are actions, and their labels give the user stories. The full diagrams are too wide to read when shrunk to page width, so each one is split into numbered flows shown at a readable size. Click any flow to open it at full resolution, or open the overview for the whole storyboard.

### Entrant User Story Sequence

Starts at **S1** Welcome: entrants go straight in, with no login.

<details open>
<summary>Show / hide the Entrant storyboard</summary>
<br>

<details>
<summary>Overview of the whole Entrant storyboard (click the image for full size)</summary>
<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%20storyboard%20overview.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%20storyboard%20overview.png" width="440" alt="Entrant storyboard overview"></a>
</details>

**1. Opening the app** · Start → S1 Welcome → E7 Entrant Home<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%201.%20Opening%20the%20app.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%201.%20Opening%20the%20app.png" width="818" alt="1. Opening the app"></a>

**2. My Profile and browsing campsites** · E7 → E17 My Profile; E7 → E4 Browse Campsites → E5 Add Search Filters, E6 Campsite Details, E12 Details (upcoming lottery)<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%202.%20My%20Profile%20and%20browsing%20campsites.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%202.%20My%20Profile%20and%20browsing%20campsites.png" width="817" alt="2. My Profile and browsing campsites"></a>

**3. My Reservations & Entries** · E7 → E8 Reservations tab → E9 Waitlisted tab, E10 Lottery tab<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%203.%20My%20Reservations%20%26%20Entries.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%203.%20My%20Reservations%20%26%20Entries.png" width="817" alt="3. My Reservations & Entries"></a>

**4. Winning a lottery** · E10 Lottery tab → E13 View Lottery Offer → E13b Dates Reserved<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%204.%20Winning%20a%20lottery.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%204.%20Winning%20a%20lottery.png" width="815" alt="4. Winning a lottery"></a>

**5. Booking** · E13b Dates Reserved → E14 Check Out<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%205.%20Booking.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%205.%20Booking.png" width="426" alt="5. Booking"></a>

**6. Policy, settings, notifications and QR** · E7 → E16b App Policy and Guidelines, E16 App Settings, E3 Notifications → E11 Notifications (examples), E18 Scan QR Code<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%206.%20Policy%2C%20settings%2C%20notifications%20and%20QR.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%206.%20Policy%2C%20settings%2C%20notifications%20and%20QR.png" width="817" alt="6. Policy, settings, notifications and QR"></a>

**7. Winning several sites** · E11 Notifications (examples) → E15 View Lottery Offer (multiple sites)<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%207.%20Winning%20several%20sites.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Entrant%207.%20Winning%20several%20sites.png" width="424" alt="7. Winning several sites"></a>

</details>

### Owner Sequence Diagram

Starts at **S1** Welcome → **E1** Owner Login → **O10** Owner Home.

<details open>
<summary>Show / hide the Owner storyboard</summary>
<br>

<details>
<summary>Overview of the whole Owner storyboard (click the image for full size)</summary>
<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%20storyboard%20overview.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%20storyboard%20overview.png" width="440" alt="Owner storyboard overview"></a>
</details>

**1. Opening the app** · Start → S1 Welcome → E1 Owner Login<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%201.%20Opening%20the%20app.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%201.%20Opening%20the%20app.png" width="818" alt="1. Opening the app"></a>

<table>
<tr>
<td valign="top"><b>2. Creating an account</b> · E1 → E2 Owner Sign Up<br><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%202.%20Creating%20an%20account.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%202.%20Creating%20an%20account.png" width="421" alt="2. Creating an account"></a></td>
<td valign="top"><b>3. Signing in</b> · E1 → O10 Owner Home<br><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%203.%20Signing%20in.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%203.%20Signing%20in.png" width="421" alt="3. Signing in"></a></td>
</tr>
</table>

**4. Registering a campsite** · O10 → O12 Register Campsite → O16 Select Location, O23 Listing Created<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%204.%20Registering%20a%20campsite.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%204.%20Registering%20a%20campsite.png" width="816" alt="4. Registering a campsite"></a>

**5. More details and the campsite image** · O23 Listing Created → O14 More Details → O17 Upload Image<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%205.%20More%20details%20and%20the%20campsite%20image.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%205.%20More%20details%20and%20the%20campsite%20image.png" width="818" alt="5. More details and the campsite image"></a>

**6. My Campsites** · O10 → O11 Registered Campsites<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%206.%20My%20Campsites.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%206.%20My%20Campsites.png" width="424" alt="6. My Campsites"></a>

<table>
<tr>
<td valign="top"><b>7. Adding a campsite to a lottery</b> · O11 → O24 Add To Lottery<br><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%207.%20Adding%20a%20campsite%20to%20a%20lottery.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%207.%20Adding%20a%20campsite%20to%20a%20lottery.png" width="424" alt="7. Adding a campsite to a lottery"></a></td>
<td valign="top"><b>8. Opening a campsite</b> · O11 → O13 Campsite Listing<br><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%208.%20Opening%20a%20campsite.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%208.%20Opening%20a%20campsite.png" width="424" alt="8. Opening a campsite"></a></td>
</tr>
</table>

**9. Waitlist and winners** · O13 → O7 Waitlist → O6 Winners, O1 Notifications<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%209.%20Waitlist%20and%20winners.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%209.%20Waitlist%20and%20winners.png" width="818" alt="9. Waitlist and winners"></a>

**10. Editing, lotteries, location and booked dates** · O13 → O20 Update Campsite → O22; O19 Create Lottery → O18 Lottery Period; O21 Select Location; O25 Booked Dates<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%2010.%20Editing%2C%20lotteries%2C%20location%20and%20booked%20dates.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%2010.%20Editing%2C%20lotteries%2C%20location%20and%20booked%20dates.png" width="818" alt="10. Editing, lotteries, location and booked dates"></a>

**11. Reservations** · O13 → O2 Reservations → O3 Active, O4 Past, O5 Cancelled<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%2011.%20Reservations.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%2011.%20Reservations.png" width="818" alt="11. Reservations"></a>

<table>
<tr>
<td valign="top"><b>12. Messaging an entrant</b> · O3 Active Reservations → O26 Message Entrant<br><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%2012.%20Messaging%20an%20entrant.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%2012.%20Messaging%20an%20entrant.png" width="425" alt="12. Messaging an entrant"></a></td>
<td valign="top"><b>13. Campsite QR code</b> · O13 → O15 QR Code<br><a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%2013.%20Campsite%20QR%20code.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%2013.%20Campsite%20QR%20code.png" width="422" alt="13. Campsite QR code"></a></td>
</tr>
</table>

**14. Lottery Summary** · O10 → O8 Lottery Summary → O9 Update Lottery<br>
<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%2014.%20Lottery%20Summary.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Owner%2014.%20Lottery%20Summary.png" width="816" alt="14. Lottery Summary"></a>

</details>

### Admin Sequence Diagram

Starts at **A1** Admin Profile. This storyboard is narrow enough to show whole.

<details open>
<summary>Show / hide the Admin storyboard</summary>
<br>

<a href="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Admin%20Sequence%20Diagram.png"><img src="https://raw.githubusercontent.com/wiki/CMPUT301F26VECTOR/vector-grid/images/dec-2026-final/Admin%20Sequence%20Diagram.png" width="880" alt="Admin Sequence Diagram"></a>
</details>

---

_Note: The screens and storyboards above show the final design (December 2026), following the [project problem description](https://ualberta-cmput301.github.io/projects/project_problem_descr.html)._

**AI acknowledgment:** All mockups and storyboards in the Figma file were designed and created by humans. Claude (Anthropic) assisted with transferring them to this wiki: exporting each Figma screen, splitting the large storyboards into readable sections, and drafting the page layout and captions from the Figma content. At the team's request, Claude also edited the exported images to show every screen as implemented: updating status labels, restoring greyed-out controls to full colour, removing one in-app status note, and removing "planned" from storyboard labels.
