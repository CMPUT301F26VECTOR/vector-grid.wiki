This page holds the UI mockups and storyboards for our **Campsite Reservation System** app, designed in Figma. The app has three kinds of users:

- **Entrants** browse campsites, enter lotteries or waitlists for reservations, and book a site when they're selected.
- **Campsite owners** register campsites, run lotteries, and manage winners, waitlists, and reservations.
- **Admins** manage the profiles, campsites, campsite owners, images, notifications, and messages in the system.

The mockups show every screen for each role, labelled with the screen ID used in Figma and on the storyboards (for example, **E4**). The storyboards show how those screens link together: each arrow is a user action, labelled with its user stories from the [Product Backlog](Product-Backlog). Click any image to open it at full resolution.

> **Source:** [CMPUT 301 Vector UI Mockup (Figma)](https://www.figma.com/design/lyzfpRiT4IlCxn89kdX9dt/CMPUT-301-Vector-UI-Mockup) (team access required, contact vtalwar@ualberta.ca)<br>
> **Figma page:** Vector UI – Half-way (Nov 2026)<br>
> **Vector PDF (Oct 2026):** [Previous design (Oct 2026) as a PDF](https://github.com/user-attachments/files/33733692/CMPUT301-Vector-UI-Mockups-and-Storyboards.pdf) (16 MB)<br>
> **Vector PDF (Nov 2026):** [Download the full-resolution design as a PDF](https://github.com/user-attachments/files/34498525/CMPUT301-Vector-UI-Mockups-and-Storyboards-Nov-2026.pdf) (20 MB, one page per section)

**Implementation status** (also shown in the top corner of each screen): 🟢 Implemented · 🟠 Partly implemented · ⚪ Not implemented yet

**Contents:** [Entrant UI](#entrant-ui) · [Owner UI](#owner-ui) · [Admin UI](#admin-ui) · [Storyboards](#storyboards)

---

## Entrant UI

Screens an entrant sees. Entrants don't log in: the app identifies them by their device.

<details open>
<summary>Show / hide Entrant screens</summary>

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/18ba3867-0549-4bee-a1f4-1d9f88368fc7"><img src="https://github.com/user-attachments/assets/18ba3867-0549-4bee-a1f4-1d9f88368fc7" width="180" alt="S1 Welcome"></a><br><sub><b>S1</b> Welcome</sub><br><sub>🟢 Implemented</sub><br><sub>App opens here: choose <b>Entrant</b> or <b>Campsite Owner</b>. Entrants go straight in with no login; the device is their identity. (US 01.09.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/890f13dd-091b-49a5-a806-e097c4ae3efe"><img src="https://github.com/user-attachments/assets/890f13dd-091b-49a5-a806-e097c4ae3efe" width="180" alt="E3 Notifications"></a><br><sub><b>E3</b> Notifications</sub><br><sub>⚪ Not implemented yet</sub><br><sub>List of the entrant's notifications, each with a title and details. (US 01.03.01, 01.03.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/f69d8db6-f694-4e2a-ba36-0db2611b7bec"><img src="https://github.com/user-attachments/assets/f69d8db6-f694-4e2a-ba36-0db2611b7bec" width="180" alt="E4 Browse Campsites"></a><br><sub><b>E4</b> Browse Campsites</sub><br><sub>🟢 Implemented</sub><br><sub>Search by area or campground; the filter icon opens filters. Cards show rating, site, campground, location, guests, nightly rate, dates and lottery status. (US 01.01.01, 01.01.03, 01.01.04)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/874049da-89e2-4c2d-a763-5f0566d0f178"><img src="https://github.com/user-attachments/assets/874049da-89e2-4c2d-a763-5f0566d0f178" width="180" alt="E5 Add Search Filters"></a><br><sub><b>E5</b> Add Search Filters</sub><br><sub>🟢 Implemented</sub><br><sub>Filter by location, maximum occupancy and check-in/check-out dates. (US 01.01.02)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/c1d68bdc-0d99-4a0e-a42b-12e3632a7a5e"><img src="https://github.com/user-attachments/assets/c1d68bdc-0d99-4a0e-a42b-12e3632a7a5e" width="180" alt="E6 Campsite Details"></a><br><sub><b>E6</b> Campsite Details</sub><br><sub>🟢 Implemented</sub><br><sub>Location with Open in Google Maps, rating, description, guests, type, services, rate and available dates, plus the lottery status and waiting-list count with <b>Join / Leave Waiting List</b>. (US 01.01.05, 01.01.06, 01.02.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/f9083ff4-aa02-4494-8bcb-b868cd8f15d5"><img src="https://github.com/user-attachments/assets/f9083ff4-aa02-4494-8bcb-b868cd8f15d5" width="180" alt="E7 Entrant Home"></a><br><sub><b>E7</b> Entrant Home</sub><br><sub>🟠 Partly implemented</sub><br><sub>Profile summary with <b>Edit details</b>, then Browse Campsites, My Reservations & Entries, App Policy and Guidelines and Notifications (unread count). The profile icon opens My Profile; the camera button opens the QR scanner (planned). (US 01.12.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/662fe68e-d549-4461-81dd-b03013ef874b"><img src="https://github.com/user-attachments/assets/662fe68e-d549-4461-81dd-b03013ef874b" width="180" alt="E8 My Entries – Reservations"></a><br><sub><b>E8</b> My Entries – Reservations</sub><br><sub>🟠 Partly implemented</sub><br><sub>Active reservations with View details and <b>Cancel Reservation</b>; past ones show the entrant's rating. In the app today this tab only says "Your reservations will show here". (US 01.06.01, 01.06.02, 01.07.01, 01.13.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/7881178a-d592-43b4-8d8d-be3a3670f95e"><img src="https://github.com/user-attachments/assets/7881178a-d592-43b4-8d8d-be3a3670f95e" width="180" alt="E9 My Entries – Waitlisted"></a><br><sub><b>E9</b> My Entries – Waitlisted</sub><br><sub>🟢 Implemented</sub><br><sub>Waitlists joined, days until the lottery closes, people on the waiting list, and <b>Leave Waitlist</b>. (US 01.02.01, 01.02.02)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/fe20e0ed-7e86-4a39-a9e4-1f9417565e6b"><img src="https://github.com/user-attachments/assets/fe20e0ed-7e86-4a39-a9e4-1f9417565e6b" width="180" alt="E10 My Entries – Lottery"></a><br><sub><b>E10</b> My Entries – Lottery</sub><br><sub>🟢 Implemented</sub><br><sub>Results: "You won!" with <b>Reserve dates</b>, or "Not selected". (US 01.03.01, 01.03.02, 01.04.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/a26a4071-2ebe-4e7b-9be2-f27352636424"><img src="https://github.com/user-attachments/assets/a26a4071-2ebe-4e7b-9be2-f27352636424" width="180" alt="E11 Notifications (examples)"></a><br><sub><b>E11</b> Notifications (examples)</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Selected, booking confirmed, rate your stay, not selected and cancelled messages. (US 01.03.01, 01.03.02, 01.05.01, 01.07.02, 01.13.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/2fccc4e1-3754-4be5-9425-e634b1366630"><img src="https://github.com/user-attachments/assets/2fccc4e1-3754-4be5-9425-e634b1366630" width="180" alt="E12 Details (upcoming lottery)"></a><br><sub><b>E12</b> Details (upcoming lottery)</sub><br><sub>🟠 Partly implemented</sub><br><sub>No active lottery yet: shows when the lottery opens, with <b>Join waitlist</b>. (US 01.02.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/d2aa587a-4c00-4322-a3af-51d9c2ac15d7"><img src="https://github.com/user-attachments/assets/d2aa587a-4c00-4322-a3af-51d9c2ac15d7" width="180" alt="E13 View Lottery Offer"></a><br><sub><b>E13</b> View Lottery Offer</sub><br><sub>🟠 Partly implemented</sub><br><sub>Date picker on the Lottery tab: the winner picks days within the booking period, then <b>Reserve</b>. Decline offer is planned. (US 01.04.01, 01.04.03)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/bf226cff-0dc0-42b6-8b1a-77918fd97340"><img src="https://github.com/user-attachments/assets/bf226cff-0dc0-42b6-8b1a-77918fd97340" width="180" alt="E13b Dates Reserved"></a><br><sub><b>E13b</b> Dates Reserved</sub><br><sub>🟠 Partly implemented</sub><br><sub>The lottery card now shows the reserved dates. (US 01.04.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/ac11f0e3-31a5-40ad-b21a-dc0f8d92afbf"><img src="https://github.com/user-attachments/assets/ac11f0e3-31a5-40ad-b21a-dc0f8d92afbf" width="180" alt="E14 Check Out"></a><br><sub><b>E14</b> Check Out</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Book Campsite: dates, nightly cost, GST and total. <b>Book now</b> unlocks once the campsite rules are accepted; Download CSV receipt. (US 01.05.01, 01.05.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/cfff3940-4436-4a23-8c2b-cd9a7b75c416"><img src="https://github.com/user-attachments/assets/cfff3940-4436-4a23-8c2b-cd9a7b75c416" width="180" alt="E15 View Lottery Offer (multiple sites)"></a><br><sub><b>E15</b> View Lottery Offer (multiple sites)</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Won several sites: choose one and open <b>View availability</b>. (US 01.04.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/6df0279a-7683-490d-896d-5fe9b6319259"><img src="https://github.com/user-attachments/assets/6df0279a-7683-490d-896d-5fe9b6319259" width="180" alt="E16 App Settings"></a><br><sub><b>E16</b> App Settings</sub><br><sub>🟠 Partly implemented</sub><br><sub>Toggle to disable push notifications, and a link to App Policy and Guidelines. (US 01.10.01, 01.11.01)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/5e0db5b5-01dd-44fd-86ff-1aa63cafd282"><img src="https://github.com/user-attachments/assets/5e0db5b5-01dd-44fd-86ff-1aa63cafd282" width="180" alt="E16b App Policy and Guidelines"></a><br><sub><b>E16b</b> App Policy and Guidelines</sub><br><sub>🟢 Implemented</sub><br><sub>Account, lottery and reservation policies, with <b>Go back</b>. (US 01.11.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/ef3bd422-d530-40f9-bcef-9347c6e63e53"><img src="https://github.com/user-attachments/assets/ef3bd422-d530-40f9-bcef-9347c6e63e53" width="180" alt="E17 My Profile"></a><br><sub><b>E17</b> My Profile</sub><br><sub>🟠 Partly implemented</sub><br><sub>Name, optional email and phone with <b>Edit details</b> (Save / Back), and <b>Delete account</b>. Entrants are identified by their device. (US 01.07.03, 01.08.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/e7aa6b49-1b67-4b3d-bab5-1dbdf018cc55"><img src="https://github.com/user-attachments/assets/e7aa6b49-1b67-4b3d-bab5-1dbdf018cc55" width="180" alt="E18 Scan QR Code"></a><br><sub><b>E18</b> Scan QR Code</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Camera viewfinder for a campsite's QR code, which opens its details. (US 01.12.01)</sub></td>
</tr>
</table>

</details>

## Owner UI

Screens a campsite owner sees, starting with <b>E1</b> Owner Login and <b>E2</b> Owner Sign Up.

<details open>
<summary>Show / hide Owner screens</summary>

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/5fc008ba-372e-460d-82d6-c8e458029840"><img src="https://github.com/user-attachments/assets/5fc008ba-372e-460d-82d6-c8e458029840" width="180" alt="E1 Owner Login"></a><br><sub><b>E1</b> Owner Login</sub><br><sub>🟢 Implemented</sub><br><sub>Email and password with <b>Sign in</b>; <b>Create Account</b> opens Owner Sign Up.</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/8e7ec048-df2e-4e98-9050-7c7ec8e4d112"><img src="https://github.com/user-attachments/assets/8e7ec048-df2e-4e98-9050-7c7ec8e4d112" width="180" alt="E2 Owner Sign Up"></a><br><sub><b>E2</b> Owner Sign Up</sub><br><sub>🟢 Implemented</sub><br><sub>First name, last name, email and password; <b>Create Account</b> creates the owner profile.</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/c28bf511-c255-45e9-9c31-41aaaae98670"><img src="https://github.com/user-attachments/assets/c28bf511-c255-45e9-9c31-41aaaae98670" width="180" alt="O1 Notifications"></a><br><sub><b>O1</b> Notifications</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Notifications sent to entrants; the send icon by the title writes a new one, ✕ dismisses a card. (US 02.10.01, 02.10.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/ce0594ba-0ec6-4a70-97f0-8d94fdf9f1ca"><img src="https://github.com/user-attachments/assets/ce0594ba-0ec6-4a70-97f0-8d94fdf9f1ca" width="180" alt="O2 Reservations"></a><br><sub><b>O2</b> Reservations</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Choose Active, Past or Cancelled reservations. (US 02.07.01–02.07.03)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/b690e751-887c-4c8a-a643-9b7b83115a0d"><img src="https://github.com/user-attachments/assets/b690e751-887c-4c8a-a643-9b7b83115a0d" width="180" alt="O3 Active Reservations"></a><br><sub><b>O3</b> Active Reservations</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Current reservations (family, site, dates); the message icon opens Message Entrant and the red bin rejects a reservation. (US 02.07.01, 02.08.01, 02.12.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/8e2e3a4d-9f78-460d-ab91-5cb056a4c060"><img src="https://github.com/user-attachments/assets/8e2e3a4d-9f78-460d-ab91-5cb056a4c060" width="180" alt="O4 Past Reservations"></a><br><sub><b>O4</b> Past Reservations</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Read-only list of completed reservations. (US 02.07.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/d262dd9a-5135-48f4-86f7-8ac81b9280a4"><img src="https://github.com/user-attachments/assets/d262dd9a-5135-48f4-86f7-8ac81b9280a4" width="180" alt="O5 Cancelled Reservations"></a><br><sub><b>O5</b> Cancelled Reservations</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Read-only list of cancelled reservations. (US 02.07.03)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/5e37ebd3-80c5-4681-b08b-491665fa714a"><img src="https://github.com/user-attachments/assets/5e37ebd3-80c5-4681-b08b-491665fa714a" width="180" alt="O6 Winners"></a><br><sub><b>O6</b> Winners</sub><br><sub>🟢 Implemented</sub><br><sub>WINNERS tab of Waitlist and Winners: the lottery's registration period and the drawn winners. (US 02.05.01, 02.09.01)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/4d6f85ee-cc3f-4dcc-92ed-c5ba6cc5e1aa"><img src="https://github.com/user-attachments/assets/4d6f85ee-cc3f-4dcc-92ed-c5ba6cc5e1aa" width="180" alt="O7 Waitlist"></a><br><sub><b>O7</b> Waitlist</sub><br><sub>🟢 Implemented</sub><br><sub>WAITLIST tab: people on the waitlist; the send icon notifies them (planned). (US 02.09.01, 02.10.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/e41928fa-1b7a-4169-b61f-39cb59bdc695"><img src="https://github.com/user-attachments/assets/e41928fa-1b7a-4169-b61f-39cb59bdc695" width="180" alt="O8 Lottery Summary"></a><br><sub><b>O8</b> Lottery Summary</sub><br><sub>⚪ Not implemented yet</sub><br><sub>The owner's lotteries; the circular-arrow icon opens Update Lottery. (US 02.04.06)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/3fde3938-f6d6-4603-b297-2d4e970b5559"><img src="https://github.com/user-attachments/assets/3fde3938-f6d6-4603-b297-2d4e970b5559" width="180" alt="O9 Update Lottery"></a><br><sub><b>O9</b> Update Lottery</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Edit name, registration and booking periods, campsites, max winners and waitlist capacity. (US 02.04.03–02.04.07)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/c5cfca79-c0f9-4a6d-a0fb-93350168078e"><img src="https://github.com/user-attachments/assets/c5cfca79-c0f9-4a6d-a0fb-93350168078e" width="180" alt="O10 Owner Home"></a><br><sub><b>O10</b> Owner Home</sub><br><sub>🟠 Partly implemented</sub><br><sub>Register a Campsite, My Campsites, Lottery Summary and <b>Sign out</b>.</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/fa83de29-afd9-469e-bc07-3a1a26f29cea"><img src="https://github.com/user-attachments/assets/fa83de29-afd9-469e-bc07-3a1a26f29cea" width="180" alt="O11 Registered Campsites"></a><br><sub><b>O11</b> Registered Campsites</sub><br><sub>🟠 Partly implemented</sub><br><sub>The owner's campsites: <b>Add to lottery</b> on each card, the pencil edits, tap a card to open it, + registers a new one. (US 02.03.01, 02.04.01, 02.01.04)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/0266d534-afb7-4eec-b39d-5c3bb2bb9557"><img src="https://github.com/user-attachments/assets/0266d534-afb7-4eec-b39d-5c3bb2bb9557" width="180" alt="O12 Register Campsite"></a><br><sub><b>O12</b> Register Campsite</sub><br><sub>🟠 Partly implemented</sub><br><sub>Name, location, description, occupancy, optional map pin, available dates and photo; <b>Save</b> creates the listing. (US 02.01.01, 02.01.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/00f9d16d-e987-4d0a-8799-42287d123058"><img src="https://github.com/user-attachments/assets/00f9d16d-e987-4d0a-8799-42287d123058" width="180" alt="O13 Campsite Listing"></a><br><sub><b>O13</b> Campsite Listing</sub><br><sub>🟠 Partly implemented</sub><br><sub>Owner's view of the campsite with View waitlist and winners, Edit details, Create lottery, Change location, Booked dates, Reservations and Generate QR. (US 02.01.04)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/5ea8c1c6-a076-4429-a42b-588cec928263"><img src="https://github.com/user-attachments/assets/5ea8c1c6-a076-4429-a42b-588cec928263" width="180" alt="O14 More Details"></a><br><sub><b>O14</b> More Details</sub><br><sub>🟠 Partly implemented</sub><br><sub>Campsite image (Upload / Delete) and map location. (US 02.01.02, 02.01.04)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/6d7b46a4-6449-4551-abce-791c58bd1f8e"><img src="https://github.com/user-attachments/assets/6d7b46a4-6449-4551-abce-791c58bd1f8e" width="180" alt="O15 QR Code"></a><br><sub><b>O15</b> QR Code</sub><br><sub>⚪ Not implemented yet</sub><br><sub>The campsite's QR code; entrants scan it to open the details. (US 02.02.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/7a80ba4d-b9b1-4aab-88ec-84ccee5e264b"><img src="https://github.com/user-attachments/assets/7a80ba4d-b9b1-4aab-88ec-84ccee5e264b" width="180" alt="O16 Select Location"></a><br><sub><b>O16</b> Select Location</sub><br><sub>🟢 Implemented</sub><br><sub>Tap the map to drop the pin (hold to drag it); <b>Save location</b>. (US 02.01.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/68bafabb-b7ab-4c48-834e-c6611938ff73"><img src="https://github.com/user-attachments/assets/68bafabb-b7ab-4c48-834e-c6611938ff73" width="180" alt="O17 Upload Image"></a><br><sub><b>O17</b> Upload Image</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Choose an image, then <b>Save</b>. (US 02.01.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/0da65fe3-02ff-4579-a873-2e294de25704"><img src="https://github.com/user-attachments/assets/0da65fe3-02ff-4579-a873-2e294de25704" width="180" alt="O18 Lottery Period"></a><br><sub><b>O18</b> Lottery Period</sub><br><sub>🟢 Implemented</sub><br><sub>Date-range picker for the lottery's registration period. (US 02.04.03, 02.04.04)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/9f86729d-3b7f-45bb-af68-d48712cdd13d"><img src="https://github.com/user-attachments/assets/9f86729d-3b7f-45bb-af68-d48712cdd13d" width="180" alt="O19 Create Lottery"></a><br><sub><b>O19</b> Create Lottery</sub><br><sub>🟠 Partly implemented</sub><br><sub>Name, campsites, registration and optional booking period, number of winners and optional waiting-list limit. (US 02.04.01, 02.04.05, 02.04.07)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/176230db-27e2-4488-95e6-fd9dfb5d94a7"><img src="https://github.com/user-attachments/assets/176230db-27e2-4488-95e6-fd9dfb5d94a7" width="180" alt="O20 Update Campsite"></a><br><sub><b>O20</b> Update Campsite</sub><br><sub>🟠 Partly implemented</sub><br><sub>Edit name, location, description, occupancy, map pin, available dates and photo. (US 02.01.03)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/bf12c945-bd92-4787-a002-22a62e529464"><img src="https://github.com/user-attachments/assets/bf12c945-bd92-4787-a002-22a62e529464" width="180" alt="O21 Select Location (update)"></a><br><sub><b>O21</b> Select Location (update)</sub><br><sub>🟢 Implemented</sub><br><sub>Move the pin for an existing campsite; <b>Save location</b>. (US 02.01.03)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/485bd44f-be13-40f5-a3de-3248f66ce732"><img src="https://github.com/user-attachments/assets/485bd44f-be13-40f5-a3de-3248f66ce732" width="180" alt="O22 Upload Image (update)"></a><br><sub><b>O22</b> Upload Image (update)</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Replace or delete the campsite image, then <b>Save</b>. (US 02.01.03)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/39284e9d-c786-4cb8-907a-e53fecbcb20b"><img src="https://github.com/user-attachments/assets/39284e9d-c786-4cb8-907a-e53fecbcb20b" width="180" alt="O23 Listing Created"></a><br><sub><b>O23</b> Listing Created</sub><br><sub>🟠 Partly implemented</sub><br><sub>Confirms the new listing, with ADD TO LOTTERY, Show more and Generate QR. (US 02.01.01, 02.02.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/9f409140-15c2-4bb2-8098-97f19ee8ae6e"><img src="https://github.com/user-attachments/assets/9f409140-15c2-4bb2-8098-97f19ee8ae6e" width="180" alt="O24 Add To Lottery"></a><br><sub><b>O24</b> Add To Lottery</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Pick the lottery; <b>Save lottery</b> confirms. (US 02.04.02)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/0f2ec079-0b23-46f9-ad48-ddfbc2dc6974"><img src="https://github.com/user-attachments/assets/0f2ec079-0b23-46f9-ad48-ddfbc2dc6974" width="180" alt="O25 Booked Dates"></a><br><sub><b>O25</b> Booked Dates</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Calendar of booked and available dates, with this month's bookings. (US 02.06.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/194d58f0-741b-4454-9ce5-d203fcea27cb"><img src="https://github.com/user-attachments/assets/194d58f0-741b-4454-9ce5-d203fcea27cb" width="180" alt="O26 Message Entrant"></a><br><sub><b>O26</b> Message Entrant</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Chat with an entrant about their reservation. (US 02.12.01)</sub></td>
</tr>
</table>

</details>

## Admin UI

Screens an administrator sees. None are implemented yet.

<details open>
<summary>Show / hide Admin screens</summary>

<table>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/f0b39907-365b-486b-8059-5bb65f0fb370"><img src="https://github.com/user-attachments/assets/f0b39907-365b-486b-8059-5bb65f0fb370" width="180" alt="A1 Admin Profile"></a><br><sub><b>A1</b> Admin Profile</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Links to Registered Campsites, Profiles, Images, Campsite Owners, Notifications and Messages, plus <b>Use the app as an entrant / campsite owner</b>. (US 03.11.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/287f8491-a530-475e-9404-2137be4d2204"><img src="https://github.com/user-attachments/assets/287f8491-a530-475e-9404-2137be4d2204" width="180" alt="A2 Notifications"></a><br><sub><b>A2</b> Notifications</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Log of all notifications sent in the app. (US 03.08.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/87bf7ba5-55f0-450f-857a-03e63876993c"><img src="https://github.com/user-attachments/assets/87bf7ba5-55f0-450f-857a-03e63876993c" width="180" alt="A3 Registered Campsites"></a><br><sub><b>A3</b> Registered Campsites</sub><br><sub>⚪ Not implemented yet</sub><br><sub>All campsites; the red bin removes one. (US 03.01.01, 03.04.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/d4827920-a108-4287-bd89-089b3d4b467f"><img src="https://github.com/user-attachments/assets/d4827920-a108-4287-bd89-089b3d4b467f" width="180" alt="A4 Profiles"></a><br><sub><b>A4</b> Profiles</sub><br><sub>⚪ Not implemented yet</sub><br><sub>All user profiles; the red bin removes one. (US 03.02.01, 03.05.01)</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/81daa1c0-455a-4298-8b58-925a9f9d1acf"><img src="https://github.com/user-attachments/assets/81daa1c0-455a-4298-8b58-925a9f9d1acf" width="180" alt="A5 Campsite Owners"></a><br><sub><b>A5</b> Campsite Owners</sub><br><sub>⚪ Not implemented yet</sub><br><sub>All owners; the red bin removes an owner who breaks policy. (US 03.07.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/4d83a831-254e-48bb-b98d-db2337ead720"><img src="https://github.com/user-attachments/assets/4d83a831-254e-48bb-b98d-db2337ead720" width="180" alt="A6 Messages"></a><br><sub><b>A6</b> Messages</sub><br><sub>⚪ Not implemented yet</sub><br><sub>Log of owner-to-entrant messages; the red bin removes one. (US 03.12.01)</sub></td>
<td align="center" valign="top" width="25%"><a href="https://github.com/user-attachments/assets/9da781a6-9b13-4831-8ca7-3b9be9931267"><img src="https://github.com/user-attachments/assets/9da781a6-9b13-4831-8ca7-3b9be9931267" width="180" alt="A7 Uploaded Images"></a><br><sub><b>A7</b> Uploaded Images</sub><br><sub>⚪ Not implemented yet</sub><br><sub>All uploaded images; the red bin on each removes it. (US 03.03.01, 03.06.01)</sub></td>
</tr>
</table>

</details>

---

## Storyboards

Each storyboard follows the user's taps from where the app opens: arrows are actions, and their labels give the user stories (labels marked *planned* aren't built yet). The full diagrams are too wide to read when shrunk to page width, so each one is split into numbered flows shown at a readable size. Click any flow to open it at full resolution, or open the overview for the whole storyboard.

### Entrant User Story Sequence

Starts at **S1** Welcome: entrants go straight in, with no login.

<details open>
<summary>Show / hide the Entrant storyboard</summary>
<br>

<details>
<summary>Overview of the whole Entrant storyboard (click the image for full size)</summary>
<br>
<a href="https://github.com/user-attachments/assets/8a8a9320-369f-4393-a19e-f4427bd83db2"><img src="https://github.com/user-attachments/assets/8a8a9320-369f-4393-a19e-f4427bd83db2" width="440" alt="Entrant storyboard overview"></a>
</details>

**1. Opening the app** · Start → S1 Welcome → E7 Entrant Home<br>
<a href="https://github.com/user-attachments/assets/9cbc2667-cec8-477d-9e72-65c639805014"><img src="https://github.com/user-attachments/assets/9cbc2667-cec8-477d-9e72-65c639805014" width="818" alt="1. Opening the app"></a>

**2. My Profile and browsing campsites** · E7 → E17 My Profile; E7 → E4 Browse Campsites → E5 Add Search Filters, E6 Campsite Details, E12 Details (upcoming lottery)<br>
<a href="https://github.com/user-attachments/assets/18663f6b-aeb6-4ce7-9c37-a8d30b515868"><img src="https://github.com/user-attachments/assets/18663f6b-aeb6-4ce7-9c37-a8d30b515868" width="817" alt="2. My Profile and browsing campsites"></a>

**3. My Reservations & Entries** · E7 → E8 Reservations tab → E9 Waitlisted tab, E10 Lottery tab<br>
<a href="https://github.com/user-attachments/assets/022f6cb2-ef53-41fa-a014-ae4996ae910c"><img src="https://github.com/user-attachments/assets/022f6cb2-ef53-41fa-a014-ae4996ae910c" width="817" alt="3. My Reservations & Entries"></a>

**4. Winning a lottery** · E10 Lottery tab → E13 View Lottery Offer → E13b Dates Reserved<br>
<a href="https://github.com/user-attachments/assets/32634152-6de7-4f74-85a1-e7b8a724af84"><img src="https://github.com/user-attachments/assets/32634152-6de7-4f74-85a1-e7b8a724af84" width="815" alt="4. Winning a lottery"></a>

**5. Booking (planned)** · E13b Dates Reserved → E14 Check Out<br>
<a href="https://github.com/user-attachments/assets/bc326334-7dbe-4025-a276-f8fcb85d41ab"><img src="https://github.com/user-attachments/assets/bc326334-7dbe-4025-a276-f8fcb85d41ab" width="426" alt="5. Booking (planned)"></a>

**6. Policy, settings, notifications and QR** · E7 → E16b App Policy and Guidelines, E16 App Settings, E3 Notifications → E11 Notifications (examples), E18 Scan QR Code<br>
<a href="https://github.com/user-attachments/assets/2e7a2ce3-14ca-4285-93ef-4e125bcb4d91"><img src="https://github.com/user-attachments/assets/2e7a2ce3-14ca-4285-93ef-4e125bcb4d91" width="817" alt="6. Policy, settings, notifications and QR"></a>

**7. Winning several sites** · E11 Notifications (examples) → E15 View Lottery Offer (multiple sites)<br>
<a href="https://github.com/user-attachments/assets/c0d7b40f-258e-4d53-a96c-e0bc60ab6e6c"><img src="https://github.com/user-attachments/assets/c0d7b40f-258e-4d53-a96c-e0bc60ab6e6c" width="424" alt="7. Winning several sites"></a>

</details>

### Owner Sequence Diagram

Starts at **S1** Welcome → **E1** Owner Login → **O10** Owner Home.

<details open>
<summary>Show / hide the Owner storyboard</summary>
<br>

<details>
<summary>Overview of the whole Owner storyboard (click the image for full size)</summary>
<br>
<a href="https://github.com/user-attachments/assets/b376e60e-eb34-4983-a2af-30fc5b20414e"><img src="https://github.com/user-attachments/assets/b376e60e-eb34-4983-a2af-30fc5b20414e" width="440" alt="Owner storyboard overview"></a>
</details>

**1. Opening the app** · Start → S1 Welcome → E1 Owner Login<br>
<a href="https://github.com/user-attachments/assets/f0269371-ac4e-4438-8483-6469ce3a3591"><img src="https://github.com/user-attachments/assets/f0269371-ac4e-4438-8483-6469ce3a3591" width="818" alt="1. Opening the app"></a>

<table>
<tr>
<td valign="top"><b>2. Creating an account</b> · E1 → E2 Owner Sign Up<br><a href="https://github.com/user-attachments/assets/1c995df5-1f3d-427c-a6bd-01db5b078cb3"><img src="https://github.com/user-attachments/assets/1c995df5-1f3d-427c-a6bd-01db5b078cb3" width="421" alt="2. Creating an account"></a></td>
<td valign="top"><b>3. Signing in</b> · E1 → O10 Owner Home<br><a href="https://github.com/user-attachments/assets/d496b3ce-ec24-4388-a96f-161ebf7ad746"><img src="https://github.com/user-attachments/assets/d496b3ce-ec24-4388-a96f-161ebf7ad746" width="421" alt="3. Signing in"></a></td>
</tr>
</table>

**4. Registering a campsite** · O10 → O12 Register Campsite → O16 Select Location, O23 Listing Created<br>
<a href="https://github.com/user-attachments/assets/5e6c84b0-a8da-4f2c-a825-ffe45ddcb4e9"><img src="https://github.com/user-attachments/assets/5e6c84b0-a8da-4f2c-a825-ffe45ddcb4e9" width="816" alt="4. Registering a campsite"></a>

**5. More details and the campsite image** · O23 Listing Created → O14 More Details → O17 Upload Image<br>
<a href="https://github.com/user-attachments/assets/ee750066-0e9b-4c2a-ad95-d18a4adc91d4"><img src="https://github.com/user-attachments/assets/ee750066-0e9b-4c2a-ad95-d18a4adc91d4" width="818" alt="5. More details and the campsite image"></a>

**6. My Campsites** · O10 → O11 Registered Campsites<br>
<a href="https://github.com/user-attachments/assets/479f7c13-2971-4077-b0a4-552a70d0e055"><img src="https://github.com/user-attachments/assets/479f7c13-2971-4077-b0a4-552a70d0e055" width="424" alt="6. My Campsites"></a>

<table>
<tr>
<td valign="top"><b>7. Adding a campsite to a lottery</b> · O11 → O24 Add To Lottery<br><a href="https://github.com/user-attachments/assets/88ebbd44-508d-4810-b5c6-eb42f300987d"><img src="https://github.com/user-attachments/assets/88ebbd44-508d-4810-b5c6-eb42f300987d" width="424" alt="7. Adding a campsite to a lottery"></a></td>
<td valign="top"><b>8. Opening a campsite</b> · O11 → O13 Campsite Listing<br><a href="https://github.com/user-attachments/assets/038fb1d1-e576-4449-b6b9-bc4844d44641"><img src="https://github.com/user-attachments/assets/038fb1d1-e576-4449-b6b9-bc4844d44641" width="424" alt="8. Opening a campsite"></a></td>
</tr>
</table>

**9. Waitlist and winners** · O13 → O7 Waitlist → O6 Winners, O1 Notifications<br>
<a href="https://github.com/user-attachments/assets/958e2a67-4434-4440-951d-76e2cadc449b"><img src="https://github.com/user-attachments/assets/958e2a67-4434-4440-951d-76e2cadc449b" width="818" alt="9. Waitlist and winners"></a>

**10. Editing, lotteries, location and booked dates** · O13 → O20 Update Campsite → O22; O19 Create Lottery → O18 Lottery Period; O21 Select Location; O25 Booked Dates<br>
<a href="https://github.com/user-attachments/assets/1301b2d9-e4ab-4b5a-9e88-0b055610e68b"><img src="https://github.com/user-attachments/assets/1301b2d9-e4ab-4b5a-9e88-0b055610e68b" width="818" alt="10. Editing, lotteries, location and booked dates"></a>

**11. Reservations** · O13 → O2 Reservations → O3 Active, O4 Past, O5 Cancelled<br>
<a href="https://github.com/user-attachments/assets/cbba5f67-a593-4925-8342-3046637c0404"><img src="https://github.com/user-attachments/assets/cbba5f67-a593-4925-8342-3046637c0404" width="818" alt="11. Reservations"></a>

<table>
<tr>
<td valign="top"><b>12. Messaging an entrant</b> · O3 Active Reservations → O26 Message Entrant<br><a href="https://github.com/user-attachments/assets/ff2fac13-35ad-4ce4-b813-044db9ca4ead"><img src="https://github.com/user-attachments/assets/ff2fac13-35ad-4ce4-b813-044db9ca4ead" width="425" alt="12. Messaging an entrant"></a></td>
<td valign="top"><b>13. Campsite QR code</b> · O13 → O15 QR Code<br><a href="https://github.com/user-attachments/assets/d75888b9-0fa2-4fbb-8c0c-0aab38a6824b"><img src="https://github.com/user-attachments/assets/d75888b9-0fa2-4fbb-8c0c-0aab38a6824b" width="422" alt="13. Campsite QR code"></a></td>
</tr>
</table>

**14. Lottery Summary** · O10 → O8 Lottery Summary → O9 Update Lottery<br>
<a href="https://github.com/user-attachments/assets/bcb6bff9-505e-489e-9815-a52fc14dccc4"><img src="https://github.com/user-attachments/assets/bcb6bff9-505e-489e-9815-a52fc14dccc4" width="816" alt="14. Lottery Summary"></a>

</details>

### Admin Sequence Diagram

Starts at **A1** Admin Profile. This storyboard is narrow enough to show whole.

<details open>
<summary>Show / hide the Admin storyboard</summary>
<br>

<a href="https://github.com/user-attachments/assets/5a63c0b9-d9f7-4b1d-8745-d8452869903b"><img src="https://github.com/user-attachments/assets/5a63c0b9-d9f7-4b1d-8745-d8452869903b" width="880" alt="Admin Sequence Diagram"></a>
</details>

---

_Note: The screens and storyboards above are a prototype of the app at the half-way point (November 2026). They will keep evolving as development continues, with more screens and refinements to come, and future versions will align more closely with the [project problem description](https://ualberta-cmput301.github.io/projects/project_problem_descr.html)._

**AI acknowledgment:** All mockups and storyboards in the Figma file were designed and created by humans. Claude (Anthropic) assisted only with transferring them to this wiki: exporting each Figma screen, splitting the large storyboards into readable sections, and drafting the page layout and captions from the Figma content.
