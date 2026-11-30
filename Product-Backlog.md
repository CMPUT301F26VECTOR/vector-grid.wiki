# Product Backlog

User stories are taken from the CMPUT 301 Project Problem Description and keep their original IDs. Click [here](https://ualberta-cmput301.github.io/projects/project_problem_descr.html) to view.

Each user story is also a GitHub issue as directed by the TA. Click [here](https://github.com/CMPUT301F26VECTOR/vector-grid/issues) to view all issues.

## Summary

| Actor | Stories | Total points | Half-way stories | Half-way points |
|---|---|---|---|---|
| Entrant | 29 | 73 | 12 | 27 |
| Campsite owner | 25 | 78 | 10 | 24 |
| Admin | 12 | 29 | 0 | 0 |
| **Total** | **66** | **180** | **22** | **51** |

A story is marked **Done** when its GitHub issue is closed, which means every acceptance criterion in the issue is met in the code on `main`. At the half-way checkpoint, all 22 half-way stories are done. The evidence for each criterion is on the [Acceptance Evidence](Acceptance-Evidence) page.

## Entrant

| ID | User story | Done | Story points | Risk | Half-way |
|---|---|---|---|---|---|
| US 01.01.01 | As an entrant, I want to search for campsites. | Yes |3 |Low |Yes |
| US 01.01.02 | As an entrant, I want to filter campsites by location, date, and number of guests. | Yes |4 |Low |Yes |
| US 01.01.03 | As an entrant, I want to see a list of campsites based on my filters. | Yes |2 |Low |Yes |
| US 01.01.04 | As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating. | Yes |1 |Low |Yes |
| US 01.01.05 | As an entrant, I want to see details of a campsite. | Yes | 2 |Low |Yes |
| US 01.01.06 | As an entrant, I want to join an active lottery from the campsite details screen. | Yes |1 |Low |Yes |
| US 01.02.01 | As an entrant, I want to join the waiting list for a campsite lottery. | Yes |3 |Medium |Yes |
| US 01.02.02 | As an entrant, I want to leave the waiting list for a campsite lottery. | Yes |2 |Low |Yes |
| US 01.03.01 | As an entrant, I want to receive a notification when I win the campsite lottery. | Yes |5 |High |No |
| US 01.03.02 | As an entrant, I want to receive a notification when I lose the campsite lottery. | Yes |2 |High |No |
| US 01.04.01 | As an entrant, if I win the lottery, I want to see available dates that I can reserve the campsite for. | Yes |3 |Medium |No |
| US 01.04.02 | As an entrant, if I win a multiple campsite lottery, I want to choose which campsite to reserve and which dates I want. | Yes |5 |Medium |No |
| US 01.04.03 | As an entrant, if I win the lottery, I want to decline a reservation if I changed my mind or if none of the remaining dates work for me. | Yes |2 |Medium |No |
| US 01.05.01 | As an entrant, I want to receive confirmation of my campsite reservation. | Yes |2 |Medium |No |
| US 01.05.02 | As an entrant, I want to receive reservation by notification or downloadable CSV. | Yes |3 |High |No |
| US 01.06.01 | As an entrant, I want to view a list of my active reservations. | Yes |2 |Low |No |
| US 01.06.02 | As an entrant, I want to view a list of my past reservations. | Yes |1 |Low |No |
| US 01.07.01 | As an entrant, I want to cancel my campsite reservation. | Yes |3 |Medium |No |
| US 01.07.02 | As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV. | Yes |2 |High |No |
| US 01.07.03 | As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile. | Yes |3 |Low |Yes |
| US 01.08.01 | As an entrant, I want to delete my profile. | Yes |2 |Medium |Yes |
| US 01.08.02 | As an entrant, I want to add, update, or remove my profile image. | Yes |3 |Medium |No |
| US 01.09.01 | As an entrant, I want to be identified by my device, so that I do not have to use a username and password. | Yes |3 |High |Yes |
| US 01.10.01 | As an entrant, I want to opt out of receiving notifications. | Yes |1 |Low |No |
| US 01.11.01 | As an entrant, I want to see the app policy and guidelines. | Yes |1 |Low |Yes |
| US 01.12.01 | As an entrant, I want to view campsite details by scanning the promotional QR code. | Yes |3 |High |No |
| US 01.13.01 | As an entrant, I want to give a rating for a campsite. | Yes |2 |Medium |No |
| US 01.13.02 | As an entrant, I want to post a review for a campsite. | Yes |2 |Medium |No |
| US 01.14.01 | As an entrant, I want to message the campsite owner for a reservation that I have. | Yes |5 |High |No |

## Campsite Owner

| ID | User story | Done | Story points | Risk | Half-way |
|---|---|---|---|---|---|
| US 02.01.01 | As a campsite owner, I want to register my campsite with the app. | Yes |3 | Medium | Yes |
| US 02.01.02 | As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags. | Yes | 5 | Medium | No |
| US 02.01.03 | As a campsite owner, I want to update details about my campsite. | Yes | 2 | low | No |
| US 02.01.04 | As a campsite owner, I want to view details of my campsite. | Yes | 2 | low | Yes |
| US 02.02.01 | As a campsite owner, I want the system to generate a unique QR code that links to the campsite details. | Yes | 3 | Medium | No |
| US 02.03.01 | As a campsite owner, I want to view a list of my campsites. | Yes | 2 | low | Yes |
| US 02.04.01 | As a campsite owner, I want to list my campsite in a lottery for a certain period. | Yes | 3 | Medium | Yes |
| US 02.04.02 | As a campsite owner, I want be able to list multiple campsites in a lottery for a certain period. | Yes | 5 | Medium |Yes|
| US 02.04.03 | As a campsite owner, I want to set a registration period. | Yes | 2 | low | Yes |
| US 02.04.04 | As a campsite owner, I want to set a booking period. | Yes | 2 | low | yes |
| US 02.04.05 | As a campsite owner, I want to set the number of lottery winners. | Yes | 1 | low | yes |
| US 02.04.06 | As a campsite owner, I want to update my campsite lottery listing. | Yes | 3 | medium | no |
| US 02.04.07 | As a campsite owner, I want to optionally set a capacity for my lottery waitlist. | Yes | 2 | low | yes |
| US 02.04.08 | As a campsite owner, I want be able to list multiple campsites with other campsite owners in a lottery for a certain period. | Yes | 5 | High | No |
| US 02.05.01 | As a campsite owner, I want the system to automatically draw winners after the registration period ends. | Yes | 8 | low | no |
| US 02.06.01 | As a campsite owner, I want to view the currently booked dates for my campsite. | Yes | 3 | Medium | no |
| US 02.07.01 | As a campsite owner, I want to view a list of active reservations. | Yes | 3 | low | no |
| US 02.07.02 | As a campsite owner, I want to view a list of past reservations. | Yes | 2 | low | no |
| US 02.07.03 | As a campsite owner, I want to view a list of cancelled reservations. | Yes | 2 | low | no |
| US 02.08.01 | As a campsite owner, I want to reject a reservation. | Yes | 3 | medium | no |
| US 02.09.01 | As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery. | Yes | 2 | low | yes |
| US 02.10.01 | As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery. | Yes | 5 | high | no |
| US 02.10.02 | As a campsite owner, I want to view a list of all notifications I have sent. | Yes | 3 | medium | no |
| US 02.11.01 | As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation. | Yes | 2 | low | no |
| US 02.12.01 | As a campsite owner, I want to message a user who is reserving my campsite. | Yes | 5 | high | no |

## Admin

| ID | User story | Done | Story points | Risk | Half-way |
|---|---|---|---|---|---|
| US 03.01.01 | As an admin, I want to remove registered campsites. | Yes | 2 | Low | No |
| US 03.02.01 | As an admin, I want to remove profiles. | Yes | 2 | Low | No |
| US 03.03.01 | As an admin, I want to remove images. | Yes | 2 | Medium | No |
| US 03.04.01 | As an admin, I want to browse campsites. | Yes | 2 | Low | No |
| US 03.05.01 | As an admin, I want to browse profiles. | Yes | 2 | Low | No |
| US 03.06.01 | As an admin, I want to browse uploaded images so I can remove them if necessary. | Yes | 3 | Medium | No |
| US 03.07.01 | As an admin, I want to remove campsite owners that violate app policy. | Yes | 3 | Medium | No |
| US 03.08.01 | As an admin, I want to review logs of all notifications. | Yes | 3 | Medium | No |
| US 03.09.01 | As an admin, I want to remove campsite ratings that violate app policy. | Yes | 2 | Medium | No |
| US 03.10.01 | As an admin, I want to remove campsite reviews that violate app policy. | Yes | 2 | Medium | No |
| US 03.11.01 | As an admin, I should be able to be a campsite owner and/or entrant with my admin profile. | Yes | 3 | Medium | No |
| US 03.12.01 | As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite. | Yes | 3 | Medium | No |

## WOW Factor

These are our team's WOW factors (Project Part 4, optional). Both are on the list of sample ideas in the project problem description. They are not counted in the Summary above, which covers the stories in the project problem description. WOW 02 builds on US 01.14.01, 02.12.01 and 03.12.01.

| ID | User story | Done | Story points | Risk | Half-way |
|---|---|---|---|---|---|
| WOW 01 | As an entrant, I want to see the campsites within a radius of my location on a map, so I can find ones near me. ([issue #131](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/131)) | Yes | 5 | Medium | No |
| WOW 02 | As an entrant or campsite owner, I want to exchange messages about a reservation, so we can sort out details. ([issue #132](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/132)) | Yes | 5 | High | No |

---

_Note: The story points, risk levels and half-way choices above are only estimates. They were somewhat arbitrary, even to us, and future versions of the project will refine them as we go; only progress will show how precise they are._

**IMPORTANT:** Any changes made to any estimates on this page will automatically also be updated individually in each matching [GitHub issue](https://github.com/CMPUT301F26VECTOR/vector-grid/issues) AND the [Summary Table](#summary). But NOT vice-versa. 
