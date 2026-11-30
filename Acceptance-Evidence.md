# Acceptance Evidence

Updated November 30, 2026.

From `main` at `d918f5a`. Pass (test): a passing test whose name matches the criterion. Met (code): found by reading the code; no test covers all of it. Met (note): met in the way the note in the Notes section explains. Checked in the app: confirmed by the team. Test files marked * use live Firebase and were left out of the test runs.

Last full run, on `d918f5a`: all 370 unit tests and all 265 UI tests passed. AdminAccessScreenTest.anAccountThatIsNotAnAdminIsRefused passed, but failed at times in earlier runs.

## Summary

| Result | Criteria |
|---|---|
| Pass (test) | 151 |
| Met (code) | 41 |
| Met (note) | 2 |
| Checked in the app | 1 |
| Not met | 0 |
| **Total** | **195** |

The total is 184 criteria from the project's user stories, 5 from [WOW 01](#wow-01) and 6 from [WOW 02](#wow-02).

US 01.08.02, 01.13.02, 01.14.01, 02.04.08, 03.09.01 and 03.10.01 have no checklist in their issues, so they have no rows.

## Notes

**Note 1: how winners are drawn (US 02.05.01).** The app has no server, so nothing runs while every phone has it closed. Instead, the draw happens in one of two ways:

- **Automatically, once registration has ended:** `LotteryRepository.drawDueForOwner` draws every lottery that is due when its owner signs in, and `drawIfDue` does when the owner opens the waitlist. The owner does not press anything.
- **Forced by an admin:** Lotteries > Draw now (`LotteryRepository.forceDraw`). As the Sprint 5 record says, this was added after the clarification in the Canvas discussion. It can draw as soon as registration has started and someone has joined.

Both use the same random pick (`Lottery.pickWinners`) inside a Firestore transaction, so a lottery is drawn only once. The draw saves the winners and everyone else, and notifies both.

**Note 2: opting out (US 01.10.01).** The Notifications screen has a switch, "Receive notifications". It is saved in the entrant's profile. When it is off:

- no pop-ups are shown;
- owners' messages to a waitlist or about a reservation send the entrant no notification.

Lottery results, confirmations and cancellations are still listed on the Notifications screen as a record, so an entrant who opted out can still find a win.

## US 01.01.01
As an entrant, I want to search for campsites.

Issue [#1](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/1) (closed). Automated tests: `BrowseSearchAndFilterTest` (UI), `CampSearchTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can type a campsite name or area into a search bar. | ticked | Pass (test) | BrowseSearchAndFilterTest.searchingByName_keepsOnlyTheMatch, searchingByLocation_keepsEveryMatch |
| 2 | Matching campsites appear in a results list. | ticked | Pass (test) | CampSearchTest.searchCampsites_matchesName |
| 3 | A message is shown when no campsites match the search. | ticked | Pass (test) | BrowseSearchAndFilterTest.aSearchWithNoMatch_saysSo |

## US 01.01.02
As an entrant, I want to filter campsites by location, date, and number of guests.

Issue [#2](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/2) (closed). Automated tests: `BrowseSearchAndFilterTest` (UI), `CampSearchTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can filter campsites by location, date range and number of guests. | ticked | Pass (test) | BrowseSearchAndFilterTest.filteringByLocation_keepsOnlyThatLocation, filteringByGuests_includesACampsiteThatFitsExactly; CampSearchTest.filterByDates_available |
| 2 | Only campsites that match every selected filter are shown. | ticked | Pass (test) | CampSearchTest.combinedFilters_returnsOnlyMatchingCampsite |
| 3 | Entrant can clear the filters to see all campsites again. | ticked | Pass (test) | BrowseSearchAndFilterTest.clearingFilters_bringsEveryCampsiteBack |

## US 01.01.03
As an entrant, I want to see a list of campsites based on my filters.

Issue [#3](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/3) (closed). Automated tests: `BrowseSearchAndFilterTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | After filters are applied, a scrollable list of matching campsites is shown. | ticked | Met (code) | BrowseCampsitesScreenUI.kt shows the results in a scrolling LazyColumn |
| 2 | The list updates when the entrant changes the filters. | ticked | Pass (test) | BrowseSearchAndFilterTest.searchAndFiltersWorkTogether |
| 3 | Selecting a campsite in the list opens its details. | ticked | Pass (test) | CampsiteTapTest.summaryCard_tap_callsOnClick |

## US 01.01.04
As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating.

Issue [#4](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/4) (closed). Automated tests: `CampsiteCardTextTest` (unit), `CampsiteTapTest` (UI), `HalfwayFixesTest` (unit), `HalfwayFixesUITest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Each campsite in the list shows its name, location, maximum occupancy and rating. | ticked | Pass (test) | CampsiteTapTest.summaryCard_showsGuestsAndPrice; CampsiteCardTextTest.placeText_joinsCampgroundAndLocation |
| 2 | The rating is the average of entrant ratings, or shows that there are no ratings yet. | ticked | Pass (test) | HalfwayFixesTest.averageRating_isTheMeanOfTheRatings; CampsiteTapTest.summaryCard_noRatingYet_saysNoRatingsYet |
| 3 | The summary matches the information on the campsite's details page. | ticked | Pass (test) | HalfwayFixesUITest.summaryCard_showsTheSameAverage |

## US 01.01.05
As an entrant, I want to see details of a campsite.

Issue [#5](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/5) (closed). Automated tests: `CampsiteMapSectionTest` (UI), `CampsiteModelTest` (unit), `CampsiteTapTest` (UI), `GoogleMapsLinksTest` (unit), `HalfwayFixesUITest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can open a campsite's details from the list or search results. | ticked | Pass (test) | CampsiteTapTest.summaryCard_tap_callsOnClick |
| 2 | The details show the name, location, description, amenities, maximum occupancy, rating, image (if any) and available dates. | ticked | Met (code) | CampsiteDetailedView.kt shows image, guests, services and dates; HalfwayFixesUITest.details_showDescription |
| 3 | Entrant can go back to the list from the details screen. | ticked | Met (code) | BrowseCampsitesScreenUI.kt goes back with the arrow and the phone button |

## US 01.01.06
As an entrant, I want to join an active lottery from the campsite details screen.

Issue [#6](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/6) (closed). Automated tests: `LotteryButtonTest` (UI), `LotteryRepositoryTest` (unit), `LotteryTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | The details screen shows a Join lottery button while the campsite's lottery registration is open. | ticked | Pass (test) | LotteryButtonTest.notOnList_showsJoinButton_andClickJoins |
| 2 | Tapping Join lottery adds the entrant to that lottery's waiting list. | ticked | Pass (test) | LotteryTest.join_addsEntrant |
| 3 | The button is hidden or disabled when registration is closed or the entrant has already joined. | ticked | Pass (test) | LotteryButtonTest.onList_showsLeaveButton_andClickLeaves; LotteryTest.join_closedLottery_notAllowed |

## US 01.02.01
As an entrant, I want to join the waiting list for a campsite lottery.

Issue [#7](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/7) (closed). Automated tests: `LotteryButtonTest` (UI), `LotteryRepositoryTest` (unit), `LotteryTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can join a lottery's waiting list while registration is open. | ticked | Pass (test) | LotteryTest.join_addsEntrant |
| 2 | Entrant cannot join if the waiting list is full or they are already on it. | ticked | Pass (test) | LotterySettingsTest.join_refusedWhenFull; LotteryTest.join_twice_onlyAddsOnce |
| 3 | The joined lottery appears in the entrant's waitlisted entries. | ticked | Pass (test) | WaitlistHelperTest.waitlistsFor_onlyListsLotteriesTheEntrantJoined |

## US 01.02.02
As an entrant, I want to leave the waiting list for a campsite lottery.

Issue [#8](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/8) (closed). Automated tests: `LotteryButtonTest` (UI), `LotteryRepositoryTest` (unit), `LotteryTest` (unit), `WaitlistCardTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can leave a waiting list they joined, up until the draw happens. | ticked | Pass (test) | LotteryTest.leave_removesEntrant; WaitlistCardTest.showsWaitlistInfo_andLeaveButtonWorks |
| 2 | The entrant is removed from the waiting list and is not included in the draw. | ticked | Pass (test) | LotteryTest.leave_removesEntrant |
| 3 | The lottery no longer appears in the entrant's waitlisted entries. | ticked | Pass (test) | WaitlistHelperTest.waitlistsFor_onlyListsLotteriesTheEntrantJoined |

## US 01.03.01
As an entrant, I want to receive a notification when I win the campsite lottery.

Issue [#9](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/9) (closed). Automated tests: `EntrantNotificationTest` (unit), `LotteryOfferScreenTest` (UI), `LotteryOfferTest` (unit), `NotificationsUITest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant receives a notification when they are drawn as a winner. | ticked | Pass (test) | HalfwayFixesTest.forDraw_notifiesEveryWinnerAndNonWinner |
| 2 | The notification names the campsite. | ticked | Pass (test) | NotificationsUITest.winNotification_showsTitleCampsiteAndText (the Notifications screen; the phone pop-up does not name it) |
| 3 | Tapping the notification opens the lottery offer. | ticked | Pass (test) | LotteryOfferScreenTest.aWinsPopUpOpensItsOffer, aWinsCardOpensItsOffer, theLotteryTabOpensFirst; LotteryOfferTest.theTappedOfferIsFirst |

## US 01.03.02
As an entrant, I want to receive a notification when I lose the campsite lottery.

Issue [#10](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/10) (closed). Automated tests: `EntrantNotificationTest` (unit), `NotificationsUITest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant receives a notification when they are not drawn in a lottery. | ticked | Pass (test) | HalfwayFixesTest.forDraw_notifiesEveryWinnerAndNonWinner |
| 2 | The notification names the campsite. | ticked | Pass (test) | NotificationsUITest.lossNotification_showsNotSelectedText; the campsite name is on the card (NotificationsScreen.kt), not the phone pop-up |
| 3 | The lottery shows as not selected in the entrant's entries. | ticked | Met (code) | LotteryResultsTab.kt shows "Not selected"; HalfwayFixesUITest.nonWinner_isToldAndCantReserve |

## US 01.04.01
As an entrant, if I win the lottery, I want to see available dates that I can reserve the campsite for.

Issue [#11](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/11) (closed). Automated tests: `AvailableDatesTest` (unit), `BookingFormTest` (UI), `BookingRulesTest` (unit), `BookingStepsTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | A winning entrant can view the dates still available for the campsite. | ticked | Pass (test) | BookingFormTest.daysCanBeTapped_onTheMonthTheCampsiteOpens |
| 2 | Dates that are already booked cannot be selected. | ticked | Pass (test) | AvailableDatesTest.bookedDateCannotBeSelected; BookingStepsTest.onlyFreeDaysCanBePicked |
| 3 | Available dates update when other winners book. | ticked | Pass (test) | AvailableDatesTest.availabilityChangesAfterNewReservation |

## US 01.04.02
As an entrant, if I win a multiple campsite lottery, I want to choose which campsite to reserve and which dates I want.

Issue [#12](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/12) (closed). Automated tests: `BookingDialogsTest` (UI), `BookingFormTest` (UI), `BookingRulesTest` (unit), `MultipleCampsiteBookingTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | A winner of a multiple-campsite lottery can see every campsite in that lottery. | ticked | Pass (test) | MultipleCampsiteBookingTest.multipleCampsiteLotteryContainsAllSites |
| 2 | The winner can choose one campsite and then pick available dates for it. | ticked | Pass (test) | MultipleCampsiteBookingTest.reservationStoresSelectedCampsite |
| 3 | The chosen campsite and dates are carried into the booking step. | ticked | Pass (test) | BookingFormTest.theWholeBookingSavesWhatWasChosen |

## US 01.04.03
As an entrant, if I win the lottery, I want to decline a reservation if I changed my mind or if none of the remaining dates work for me.

Issue [#13](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/13) (closed). Automated tests: `BookingDialogsTest` (UI), `HalfwayFixesUITest` (UI), `LotteryEntrantsListTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | A winning entrant can decline the reservation offer. | ticked | Pass (test) | HalfwayFixesUITest.winner_canClickDeclineOffer |
| 2 | The entrant is asked to confirm before declining. | ticked | Pass (test) | HalfwayFixesUITest.declineOffer_requiresConfirmation |
| 3 | After declining, the offer is closed and the owner can see that the entrant declined. | ticked | Pass (test) | HalfwayFixesUITest.declinedOffer_hidesActionButtons; LotteryEntrantsListTest.winnersTab_declinedOffer_showsDeclinedStatus |

## US 01.05.01
As an entrant, I want to receive confirmation of my campsite reservation.

Issue [#14](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/14) (closed). Automated tests: `BookingDialogsTest` (UI), `BookingFormTest` (UI), `BookingStepsTest` (unit), `ReservationConfirmationTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant receives a confirmation after completing a reservation. | ticked | Pass (test) | BookingDialogsTest.theConfirmationShowsTheReservation |
| 2 | The confirmation shows the campsite, dates, number of guests and total cost. | ticked | Met (code) | ReservationConfirmationDialog.kt shows campsite, dates, guests and cost; BookingDialogsTest.theConfirmationShowsTheReservation |
| 3 | The reservation appears in the entrant's active reservations. | ticked | Pass (test) | ReservationConfirmationTest.activeReservationIsIncluded |

## US 01.05.02
As an entrant, I want to receive reservation by notification or downloadable CSV.

Issue [#15](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/15) (closed). Automated tests: `EntrantNotificationTest` (unit), `NotificationsUITest` (UI), `ReservationCsvTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can receive the reservation as a notification, a downloadable CSV, or both. | ticked | Pass (test) | EntrantNotificationTest.forReservation_hasTheDatesAndEntrant; ReservationCsvTest.build_startsWithTheHeader |
| 2 | The CSV includes the campsite, dates, number of guests and total cost. | ticked | Pass (test) | ReservationCsvTest.rowsMatchTheHeader, row_hasTheReservationDetails, costText_isANumberASpreadsheetCanRead |
| 3 | The downloaded CSV opens correctly in a spreadsheet app. | ticked | Checked in the app | confirmed by the team, November 30, 2026; ReservationCsvTest.rowsMatchTheHeader |

## US 01.06.01
As an entrant, I want to view a list of my active reservations.

Issue [#16](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/16) (closed). Automated tests: `ActiveReservationsTabTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can view a list of their active reservations. | ticked | Pass (test) | ActiveReservationsTabTest.severalReservations_areAllListed |
| 2 | Each reservation shows the campsite, location, dates and number of guests. | ticked | Pass (test) | ActiveReservationsTabTest.aReservation_showsCampsiteDatesGuestsAndCost |
| 3 | Entrant can open a reservation to see more details. | ticked | Pass (test) | ActiveReservationsTabTest.aReservationOpensItsDetails |

## US 01.06.02
As an entrant, I want to view a list of my past reservations.

Issue [#17](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/17) (closed). Automated tests: `ActiveReservationsTabTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can view a list of reservations whose dates have passed. | ticked | Pass (test) | ActiveReservationsTabTest.pastStaysAreListedApart_andCalledOffOnesAreLeftOut |
| 2 | Each past reservation shows the campsite, location and dates. | ticked | Pass (test) | HalfwayFixesUITest.pastReservationCard_showsCampsiteLocationAndDates |
| 3 | Past reservations are shown separately from active ones. | ticked | Pass (test) | ActiveReservationsTabTest.pastStaysAreListedApart_andCalledOffOnesAreLeftOut |

## US 01.07.01
As an entrant, I want to cancel my campsite reservation.

Issue [#18](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/18) (closed). Automated tests: `ActiveReservationsTabTest` (UI), `BookingRulesTest` (unit), `ReservationCancellationTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can cancel an active reservation. | ticked | Pass (test) | ActiveReservationsTabTest.cancelling_asksFirst_thenRemovesTheReservation |
| 2 | The entrant is asked to confirm before the reservation is cancelled. | ticked | Pass (test) | ActiveReservationsTabTest.cancelling_asksFirst_thenRemovesTheReservation |
| 3 | The cancelled dates become available again, and the reservation leaves the active list. | ticked | Pass (test) | ReservationCancellationTest.bookedDatesBecomeAvailableAfterCancellation, cancelledReservationRemovedFromActiveList |

## US 01.07.02
As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV.

Issue [#19](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/19) (closed). Automated tests: `EntrantNotificationTest` (unit), `NotificationsUITest` (UI), `ReservationCsvTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant receives a confirmation after cancelling a reservation. | ticked | Pass (test) | EntrantNotificationTest.forCancellation_confirmsTheCancel |
| 2 | Entrant can receive it as a notification, a downloadable CSV, or both. | ticked | Pass (test) | EntrantNotificationTest.forCancellation_confirmsTheCancel; ReservationCsvTest.build_showsCancelledStatus_andQuotesNamesWithCommas |
| 3 | The confirmation shows the campsite, the reserved dates and the cancellation date. | ticked | Met (code) | ReservationCsv.kt has campsite, dates and Cancelled on |

## US 01.07.03
As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile.

Issue [#20](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/20) (closed). Automated tests: `ProfileEditFormTest` (UI), `ProfileValidatorTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can edit their name, email and phone number on their profile. | ticked | Pass (test) | ProfileEditFormTest.startsFilledIn_andSaveSendsNewPhone |
| 2 | An invalid email address or phone number is rejected with a message. | ticked | Pass (test) | ProfileEditFormTest.badEmail_showsError_andDoesNotSave; ProfileValidatorTest.checkInfo_badPhone |
| 3 | Saved changes are shown the next time the profile is opened. | ticked | Met (code) | EntrantProfileScreen.kt saves to the Users document and loads it when opened |

## US 01.08.01
As an entrant, I want to delete my profile.

Issue [#21](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/21) (closed). Automated tests: none names it

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can delete their profile from profile settings. | ticked | Met (code) | EntrantHomeScreenUI.kt has Delete Profile |
| 2 | The entrant is asked to confirm before the profile is deleted. | ticked | Met (code) | EntrantHomeScreenUI.kt asks "Are you sure" before deleting |
| 3 | After deletion, the entrant's personal information is removed and they are taken off any waiting lists. | ticked | Met (code) | EntrantHomeScreenUI.kt takes them off waiting lists, then deletes the Users document and the login |

## US 01.08.02
As an entrant, I want to add, update, or remove my profile image.

Issue [#102](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/102) (closed). Automated tests: none names it

No acceptance criteria in the issue.

## US 01.09.01
As an entrant, I want to be identified by my device, so that I do not have to use a username and password.

Issue [#22](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/22) (closed). Automated tests: `EntrantAuthenticationProfileTest`* (UI), `WelcomeAndPolicyTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | The app identifies the entrant by their device the first time it opens, without a username or password. | ticked | Met (code) | EntrantAuthManager.kt signs in anonymously |
| 2 | A returning device loads the same profile automatically. | ticked | Met (code) | EntrantAuthManager.kt reuses currentUser |
| 3 | A device with no profile gets a new profile created for it. | ticked | Met (code) | EntrantAuthManager.kt creates a profile when none exists |

## US 01.10.01
As an entrant, I want to opt out of receiving notifications.

Issue [#23](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/23) (closed). Automated tests: `EntrantNotificationTest` (unit), `NotificationsUITest` (UI), `OwnerNotificationsTest` (unit), `OwnerReservationMessageTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can turn notifications off, and back on, in settings. | ticked | Pass (test) | NotificationsUITest.optOutSwitch_turnsNotificationsOffAndOn |
| 2 | While opted out, the entrant receives no notifications from the app. | ticked | Met (note) | EntrantNotificationTest.toPopUp_givesNothingWhenOptedOut; OwnerNotificationsTest.entrantsWhoOptedOutAreSkipped; OwnerReservationMessageTest.anEntrantWhoOptedOutIsNotNotified; see Note 2 |
| 3 | The setting is kept after the app is closed and reopened. | ticked | Met (code) | saved to the Users document (NotificationRepository.setOptedOut) |

## US 01.11.01
As an entrant, I want to see the app policy and guidelines.

Issue [#24](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/24) (closed). Automated tests: `EntrantAuthenticationProfileTest`* (UI), `WelcomeAndPolicyTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can open the app policy and guidelines. | ticked | Met (code) | EntrantHomeScreenUI.kt opens it from the entrant home |
| 2 | The policy and guidelines are readable on screen. | ticked | Pass (test) | WelcomeAndPolicyTest.thePolicyIsShown_andBothBackButtonsLeaveIt |
| 3 | Entrant can return to the previous screen afterwards. | ticked | Pass (test) | WelcomeAndPolicyTest.thePolicyIsShown_andBothBackButtonsLeaveIt |

## US 01.12.01
As an entrant, I want to view campsite details by scanning the promotional QR code.

Issue [#25](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/25) (closed). Automated tests: `ScanQrScreenTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can open a QR code scanner from the app. | ticked | Pass (test) | ScanQrScreenTest.bothWaysToScanAreShown |
| 2 | Scanning a campsite's promotional QR code opens that campsite's details. | ticked | Pass (test) | ScanQrScreenTest.scanningAsksForTheCameraFirst_thenOpensTheCampsite |
| 3 | Scanning an invalid or unknown QR code shows an error message. | ticked | Pass (test) | ScanQrScreenTest.anotherKindOfCode_showsAnErrorWithoutLookingItUp |

## US 01.13.01
As an entrant, I want to give a rating for a campsite.

Issue [#26](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/26) (closed). Automated tests: `HalfwayFixesUITest` (UI), `RatingRepositoryTest` (unit), `RatingSectionTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can rate a campsite from 1 to 5 stars after their stay. | ticked | Pass (test) | RatingSectionTest.aPastGuestCanGiveStars |
| 2 | Only entrants with a past reservation at the campsite can rate it. | ticked | Pass (test) | RatingRepositoryTest.onlyAPastStayAtThisCampsiteCanBeRated |
| 3 | The campsite's average rating updates after a new rating is submitted. | ticked | Pass (test) | HalfwayFixesTest.averageRating_updatesWhenNewRatingIsSubmitted |

## US 01.13.02
As an entrant, I want to post a review for a campsite.

Issue [#100](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/100) (closed). Automated tests: `ReviewRepositoryTest` (unit), `ReviewSectionTest` (UI), `ReviewTest` (unit)

No acceptance criteria in the issue.

## US 01.14.01
As an entrant, I want to message the campsite owner for a reservation that I have.

Issue [#101](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/101) (closed). Automated tests: `LotteryResultCardMessageTest` (UI), `MessageOwnerSectionTest` (UI), `MessagingScreenTest` (UI), `OwnerMessageRepositoryTest` (unit), `OwnerMessageTest` (unit)

No acceptance criteria in the issue.

## US 02.01.01
As a campsite owner, I want to register my campsite with the app.

Issue [#27](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/27) (closed). Automated tests: `CampsiteFormTest` (unit), `CampsiteOwnerAuthentication`* (UI), `CampsiteRepositoryTest` (unit), `OwnerAccessTest` (unit), `OwnerCampsitesTest` (UI), `OwnerLoginAndSignUpTest` (UI), `OwnerNavigationTest` (UI), `RegisterCampsiteScreenTest` (UI), `WelcomeAndPolicyTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can create a new campsite listing. | ticked | Pass (test) | OwnerCampsitesTest.aNewCampsiteIsSavedOnce |
| 2 | Required fields must be filled in before the campsite can be saved. | ticked | Pass (test) | RegisterCampsiteScreenTest.emptyName_showsNameError, emptyLocation_showsLocationError, emptyOccupancy_showsOccupancyError |
| 3 | The saved campsite appears in the owner's list of campsites. | ticked | Met (code) | RegisteredCampsitesScreen.kt loads the owner's campsites from Firestore each time it opens |

## US 02.01.02
As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags.

Issue [#28](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/28) (closed). Automated tests: `CampsiteFormTest` (unit), `CampsiteImageAndOwnerTest` (unit), `CampsiteQrAndImageTest` (UI), `CampsiteRepositoryTest` (unit), `LocationPickerDialogTest` (UI), `RegisterCampsiteDetailsTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can enter the campsite's name, location, description (amenities), maximum occupancy and tags. | ticked | Pass (test) | CampsiteFormTest.toCampsite_copiesEveryField |
| 2 | Owner can set the campsite's location on a map. | ticked | Pass (test) | RegisterCampsiteDetailsTest.pickingAPin_showsItsCoordinatesOnTheForm |
| 3 | Owner can optionally upload an image of the campsite. | ticked | Met (code) | RegisterCampsiteScreen.kt uploads to Firebase Storage; CampsiteQrAndImageTest.aNewCampsiteHasNoImageAndAnUploadButton |

## US 02.01.03
As a campsite owner, I want to update details about my campsite.

Issue [#29](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/29) (closed). Automated tests: `CampsiteImageAndOwnerTest` (unit), `CampsiteQrAndImageTest` (UI), `CampsiteRepositoryTest` (unit), `LocationPickerDialogTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can edit any detail of a campsite they registered. | ticked | Pass (test) | HalfwayFixesUITest.editCampsite_startsFilledIn; HalfwayFixesTest.toCampsite_whenEditing_keepsIdPhotoAndRatings |
| 2 | Saved changes are shown to entrants the next time they view the campsite. | ticked | Met (code) | Browse loads the campsites from Firestore each time it opens (CampsiteRepository.getAll) |
| 3 | Owner cannot edit campsites that belong to other owners. | ticked | Pass (test) | CampsiteImageAndOwnerTest.onlyTheCampsitesOwnerCanEditIt; CampsiteQrAndImageTest.anotherOwnerCantSaveChanges |

## US 02.01.04
As a campsite owner, I want to view details of my campsite.

Issue [#30](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/30) (closed). Automated tests: `CampsiteMapSectionTest` (UI), `CampsiteTapTest` (UI), `HalfwayFixesTest` (unit), `HalfwayFixesUITest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can open the details of any campsite they registered. | ticked | Pass (test) | CampsiteTapTest.ownerList_tap_givesTheTappedCampsite |
| 2 | The details show all information entered for the campsite, including its image and map location. | ticked | Pass (test) | CampsiteMapSectionTest.campsiteWithPin_showsMapAndButtons; HalfwayFixesUITest.details_showDescription |
| 3 | Owner can go from the details to editing the campsite. | ticked | Met (code) | OwnerScreens.kt checks CampsiteForm.canEdit before editing |

## US 02.02.01
As a campsite owner, I want the system to generate a unique QR code that links to the campsite details.

Issue [#31](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/31) (closed). Automated tests: `CampsiteQrAndImageTest` (UI), `CampsiteQrTest` (unit), `QrImageImportTest` (UI), `QrImageReaderTest` (unit), `ScanQrScreenTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | The system generates a QR code for each registered campsite. | ticked | Pass (test) | CampsiteQrTest.theLinkHoldsTheCampsiteId |
| 2 | Each QR code is unique and links to that campsite's details. | ticked | Pass (test) | CampsiteQrTest.differentCampsitesGetDifferentCodes, theCampsiteIdCanBeReadBack |
| 3 | Owner can view the QR code from the campsite listing. | ticked | Pass (test) | CampsiteQrAndImageTest.qrScreenShowsTheCodeAndItsLink |

## US 02.03.01
As a campsite owner, I want to view a list of my campsites.

Issue [#32](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/32) (closed). Automated tests: `OwnerCampsitesTest` (UI), `OwnerNavigationTest` (UI), `RegisteredCampsitesListTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can view a list of all campsites they registered. | ticked | Pass (test) | RegisteredCampsitesListTest.campsites_areShownWithTheirNames |
| 2 | Each item shows the campsite's name and location. | ticked | Met (code) | each item is a CampsiteDescriptionCard, which shows the name and place; RegisteredCampsitesListTest.campsites_areShownWithTheirNames |
| 3 | Selecting a campsite opens its details. | ticked | Pass (test) | CampsiteTapTest.ownerList_tap_givesTheTappedCampsite |

## US 02.04.01
As a campsite owner, I want to list my campsite in a lottery for a certain period.

Issue [#33](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/33) (closed). Automated tests: `CreateLotteryScreenTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can create a lottery for one of their campsites. | ticked | Pass (test) | CreateLotteryScreenTest.saveGoodSettings_savesLotteryForTheCampsite |
| 2 | The lottery is active for a set period. | ticked | Pass (test) | LotteryTest.isActive_trueWhileOpen, isActive_falseAfterItEnds |
| 3 | Entrants can see the lottery on the campsite's details. | ticked | Met (code) | BrowseCampsitesScreenUI shows LotterySection with the details |

## US 02.04.02
As a campsite owner, I want be able to list multiple campsites in a lottery for a certain period.

Issue [#34](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/34) (closed). Automated tests: `LotteryCampsitesListTest` (UI), `LotteryRepositoryTest` (unit), `LotteryTest` (unit), `OwnerNotificationLogTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can add more than one of their campsites to the same lottery. | ticked | Pass (test) | CreateLotteryScreenTest.tickingASecondCampsite_savesLotteryWithBoth |
| 2 | Winners can see every campsite included in the lottery. | ticked | Met (code) | CampsiteSelectionDialog.kt lists every campsite of the lottery |
| 3 | Owner can remove a campsite from the lottery before registration opens. | ticked | Pass (test) | LotteryTest.removeCampsite_beforeRegistrationOpens_removesIt; LotteryCampsitesListTest.afterRegistrationOpens_removeIsTurnedOff |

## US 02.04.03
As a campsite owner, I want to set a registration period.

Issue [#35](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/35) (closed). Automated tests: `CreateLotteryScreenTest` (UI), `LotterySettingsFormTest` (unit), `LotterySettingsFormUITest` (UI), `LotterySettingsTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can set a start and end date for registration. | ticked | Pass (test) | LotterySettingsFormUITest.chooseDates_opensTheCalendar; LotterySettingsFormTest.registrationRunsFromStartOfFirstDayToEndOfLastDay |
| 2 | The end date must be after the start date. | ticked | Pass (test) | LotterySettingsTest.registrationEndsBeforeItStarts_error |
| 3 | Entrants can only join the waiting list during the registration period. | ticked | Pass (test) | LotteryTest.join_closedLottery_notAllowed, isActive_falseBeforeItStarts |

## US 02.04.04
As a campsite owner, I want to set a booking period.

Issue [#36](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/36) (closed). Automated tests: `CreateLotteryScreenTest` (UI), `HalfwayFixesTest` (unit), `HalfwayFixesUITest` (UI), `LotteryRepositoryTest` (unit), `LotterySettingsFormTest` (unit), `LotterySettingsFormUITest` (UI), `LotterySettingsTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can set a start and end date for the booking period. | ticked | Pass (test) | LotterySettingsFormUITest.pickedDates_areShownAndBookingCanBeCleared |
| 2 | The booking period must start after registration ends. | ticked | Pass (test) | LotterySettingsTest.bookingStartsDuringRegistration_error, bookingStartsOnTheDayRegistrationCloses_error |
| 3 | Winners can only reserve dates within the booking period. | ticked | Pass (test) | HalfwayFixesTest.stayOutsideBookingPeriod_isRefused |

## US 02.04.05
As a campsite owner, I want to set the number of lottery winners.

Issue [#37](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/37) (closed). Automated tests: `CreateLotteryScreenTest` (UI), `LotterySettingsFormTest` (unit), `LotterySettingsFormUITest` (UI), `LotterySettingsTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can set how many winners are drawn for a lottery. | ticked | Pass (test) | LotterySettingsFormUITest.typingNumbers_updatesTheSettings |
| 2 | The number must be a whole number of at least 1. | ticked | Pass (test) | LotterySettingsFormTest.winnersMustBeAWholeNumber, emptyOrZeroWinnersIsAnError |
| 3 | The draw selects no more than this number of winners. | ticked | Pass (test) | LotteryDrawTest.draw_picksTheRightNumberOfWinners |

## US 02.04.06
As a campsite owner, I want to update my campsite lottery listing.

Issue [#38](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/38) (closed). Automated tests: `EditLotteryScreenTest` (UI), `EditLotteryTest` (unit), `OwnerNotificationLogTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can edit a lottery's name, campsites, periods, number of winners and waitlist capacity. | ticked | Pass (test) | EditLotteryScreenTest.savingAnEditWritesTheNewValues, theNameCanBeEdited |
| 2 | Saved changes are shown to entrants. | ticked | Met (code) | LotteryUI.kt loads the lottery from Firestore when opened and shows its name and days left; joining checks the saved dates and limit |
| 3 | A lottery can no longer be edited once its winners have been drawn. | ticked | Pass (test) | EditLotteryScreenTest.aDrawnLotteryIsLocked; EditLotteryTest.aDrawnLotteryCantBeEdited |

## US 02.04.07
As a campsite owner, I want to optionally set a capacity for my lottery waitlist.

Issue [#39](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/39) (closed). Automated tests: `CreateLotteryScreenTest` (UI), `LotteryRepositoryTest` (unit), `LotterySettingsFormTest` (unit), `LotterySettingsFormUITest` (UI), `LotterySettingsTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can optionally set a maximum number of entrants for a waiting list. | ticked | Pass (test) | LotterySettingsFormUITest.typingNumbers_updatesTheSettings |
| 2 | If no capacity is set, the waiting list has no limit. | ticked | Pass (test) | LotterySettingsTest.noLimit_neverFull |
| 3 | Entrants cannot join once the waiting list is full. | ticked | Pass (test) | LotterySettingsTest.join_refusedWhenFull |

## US 02.04.08
As a campsite owner, I want be able to list multiple campsites with other campsite owners in a lottery for a certain period.

Issue [#97](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/97) (closed). Automated tests: `LotteryCampsitesListTest` (UI)

No acceptance criteria in the issue.

## US 02.05.01
As a campsite owner, I want the system to automatically draw winners after the registration period ends.

Issue [#40](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/40) (closed). Automated tests: `AdminAccessScreenTest` (UI), `AdminLotteriesScreenTest` (UI), `HalfwayFixesTest` (unit), `HalfwayFixesUITest` (UI), `LotteryDrawTest` (unit), `LotteryEntrantsListTest` (UI), `LotteryRepositoryTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | When registration ends, the system randomly selects the set number of winners from the waiting list. | ticked | Met (note) | LotteryDrawTest.draw_picksTheRightNumberOfWinners, signingIn_drawsEachDueLotteryOnce; AdminLotteriesScreenTest.drawing_asksFirst_thenShowsTheResult; see Note 1 |
| 2 | If fewer entrants joined than the number of winners, every entrant is selected. | ticked | Pass (test) | LotteryDrawTest.draw_fewerEntrantsThanSpots_everyoneWins |
| 3 | Winners and non-winners are recorded and notified. | ticked | Pass (test) | LotteryDrawTest.draw_everyoneEndsUpInExactlyOneList; HalfwayFixesTest.forDraw_notifiesEveryWinnerAndNonWinner |

## US 02.06.01
As a campsite owner, I want to view the currently booked dates for my campsite.

Issue [#41](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/41) (closed). Automated tests: `BookedDatesScreenTest` (UI), `BookedDatesTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can view the booked dates for each of their campsites. | ticked | Pass (test) | BookedDatesScreenTest.bookedNightsAreMarkedOnTheCalendar |
| 2 | Booked dates are clearly marked, for example on a calendar. | ticked | Pass (test) | BookedDatesScreenTest.bookedNightsAreMarkedOnTheCalendar |
| 3 | Booked dates update when reservations are made or cancelled. | ticked | Met (code) | BookedDatesScreen.kt loads them each time it opens; BookedDatesTest.cancelledReservationsFreeTheirDays |

## US 02.07.01
As a campsite owner, I want to view a list of active reservations.

Issue [#42](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/42) (closed). Automated tests: `OwnerReservationsScreenTest` (UI), `OwnerReservationsTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can view a list of active reservations for their campsites. | ticked | Pass (test) | OwnerReservationsScreenTest.activeTabShowsUpcomingStaysWithDatesAndGuests |
| 2 | Each reservation shows the entrant's name, campsite, dates and number of guests. | ticked | Pass (test) | OwnerReservationsScreenTest.activeTabShowsUpcomingStaysWithDatesAndGuests |
| 3 | The list updates when reservations are made or cancelled. | ticked | Met (code) | OwnerReservationsScreen.kt loads them when it opens and after a rejection; OwnerReservationsScreenTest.rejectingMovesTheReservationToTheCancelledTab |

## US 02.07.02
As a campsite owner, I want to view a list of past reservations.

Issue [#43](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/43) (closed). Automated tests: `OwnerReservationsScreenTest` (UI), `OwnerReservationsTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can view a list of reservations whose dates have passed. | ticked | Pass (test) | OwnerReservationsScreenTest.pastTabShowsOnlyFinishedStays |
| 2 | Each past reservation shows the entrant's name, campsite and dates. | ticked | Met (code) | OwnerReservationsScreen.kt shows entrant, campsite and dates on each card |
| 3 | Past reservations are kept separate from active ones. | ticked | Pass (test) | OwnerReservationsTest.eachTabShowsOnlyItsOwnReservationsInOrder |

## US 02.07.03
As a campsite owner, I want to view a list of cancelled reservations.

Issue [#44](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/44) (closed). Automated tests: `OwnerReservationsScreenTest` (UI), `OwnerReservationsTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can view a list of cancelled reservations. | ticked | Pass (test) | OwnerReservationsScreenTest.cancelledTabSaysWhoCancelled |
| 2 | Each cancelled reservation shows the entrant's name, campsite, dates and when it was cancelled. | ticked | Met (code) | OwnerReservationsScreen.kt shows entrant, campsite, dates and cancelled date |
| 3 | The list shows whether the entrant cancelled or the owner rejected the reservation. | ticked | Pass (test) | OwnerReservationsTest.cancelledCardsSayWhoCancelled |

## US 02.08.01
As a campsite owner, I want to reject a reservation.

Issue [#45](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/45) (closed). Automated tests: `BookingRulesTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can reject an active reservation at their campsite. | ticked | Pass (test) | OwnerReservationsScreenTest.rejectingMovesTheReservationToTheCancelledTab |
| 2 | The owner is asked to confirm before rejecting. | ticked | Pass (test) | OwnerReservationsScreenTest.keepingAReservationRejectsNothing |
| 3 | The entrant is notified, and the dates become available again. | ticked | Met (code) | ReservationRepository.rejectReservation saves the notification; AvailableDatesTest.rejectedReservationDoesNotBlockDates |

## US 02.09.01
As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery.

Issue [#46](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/46) (closed). Automated tests: `HalfwayFixesTest` (unit), `HalfwayFixesUITest` (UI), `LotteryEntrantsListTest` (UI), `LotteryRepositoryTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can view the entrants on each of their lottery waiting lists. | ticked | Pass (test) | LotteryEntrantsListTest.waitlist_showsEveryNameAndTheCount |
| 2 | The list shows each entrant's name. | ticked | Pass (test) | LotteryEntrantsListTest.waitlist_showsEveryNameAndTheCount |
| 3 | The total number of entrants on the waiting list is shown. | ticked | Pass (test) | LotteryEntrantsListTest.waitlist_showsEveryNameAndTheCount |

## US 02.10.01
As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery.

Issue [#47](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/47) (closed). Automated tests: `OwnerNotificationsTest` (unit), `OwnerNotifyEntrantsTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can write and send a notification to all entrants on a lottery's waiting list. | ticked | Pass (test) | OwnerNotificationsTest.everyoneOnTheWaitlistGetsOne |
| 2 | Entrants who opted out of notifications do not receive it. | ticked | Pass (test) | OwnerNotificationsTest.entrantsWhoOptedOutAreSkipped |
| 3 | The sent notification is saved with the date and time it was sent. | ticked | Met (code) | NotificationSendingServices.kt saves it in notification_logs with a server timestamp |

## US 02.10.02
As a campsite owner, I want to view a list of all notifications I have sent.

Issue [#48](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/48) (closed). Automated tests: `OwnerNotificationLogScreenTest` (UI), `OwnerNotificationLogTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can view a list of all notifications they have sent. | ticked | Pass (test) | OwnerNotificationLogScreenTest.rowNamesTheLottery |
| 2 | Each item shows the message, the lottery it was sent to and when it was sent. | ticked | Pass (test) | OwnerNotificationLogScreenTest.rowNamesTheLottery |
| 3 | The newest notifications appear first. | ticked | Met (code) | NotificationRepository.getSentNotificationsForOwner sorts with newestFirst |

## US 02.11.01
As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation.

Issue [#49](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/49) (closed). Automated tests: `BookingFormTest` (UI), `BookingRulesTest` (unit), `BookingStepsTest` (unit), `HalfwayFixesUITest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Before confirming a reservation, the entrant is shown the campsite's rules and policies. | ticked | Pass (test) | HalfwayFixesUITest.claimSpotDialog_showsCampsiteRulesAndPolicies |
| 2 | The entrant must confirm they have read the rules before the reservation can be confirmed. | ticked | Pass (test) | BookingFormTest.theRulesBoxIsInSight_andMustBeTicked |
| 3 | The agreement is saved with the reservation. | ticked | Pass (test) | BookingRulesTest.agreeingToTheRulesSurvivesASaveAndLoad |

## US 02.12.01
As a campsite owner, I want to message a user who is reserving my campsite.

Issue [#50](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/50) (closed). Automated tests: `NotificationsUITest` (UI), `OwnerReservationMessageTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Owner can send a message to an entrant who has a reservation at their campsite. | ticked | Pass (test) | MessagingScreenTest.anOwnersReservationCardOpensItsMessages |
| 2 | Owner cannot message entrants who do not have a reservation at their campsite. | ticked | Met (code) | OwnerReservationsScreen.kt shows the button only on active reservations |
| 3 | The entrant receives the message, and it is saved so admins can review it. | ticked | Pass (test) | OwnerReservationMessageTest.sendingNotifiesTheEntrantOnce, theAdminLogHasTheDetails |

## US 03.01.01
As an admin, I want to remove registered campsites.

Issue [#51](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/51) (closed). Automated tests: `AdminRemovalPlanTest` (unit), `AdminRemovalTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Admin can select a campsite and choose to remove it. | ticked | Pass (test) | AdminRemovalTest.removingACampsite_asksFirst_thenRemovesOnlyThatOne |
| 2 | Admin is asked to confirm before the campsite is removed. | ticked | Pass (test) | AdminRemovalTest.removingACampsite_asksFirst_thenRemovesOnlyThatOne |
| 3 | The removed campsite no longer appears in search results, lists, or QR code scans. | ticked | Met (code) | AdminRepository.removeCampsites deletes it; ScanQrScreenTest.aRemovedCampsite_showsAnError |
| 4 | Any active lotteries for the campsite are closed, and entrants are no longer on their waitlists. | ticked | Pass (test) | AdminRemovalPlanTest.aLotteryWithNoCampsitesLeftIsClosedAndEmptied |

## US 03.02.01
As an admin, I want to remove profiles.

Issue [#52](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/52) (closed). Automated tests: `AdminRemovalTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Admin can select an entrant or campsite owner profile and choose to remove it. | ticked | Pass (test) | AdminRemovalTest.removingAnEntrant_asksFirst_thenTheListUpdates, removingAnOwner_asksFirst_thenTheListUpdates |
| 2 | Admin is asked to confirm (w/wo admin key) before the profile is removed. | ticked | Pass (test) | AdminAccessScreenTest.deletingAnEntrantAsksFirst |
| 3 | The removed profile no longer appears when browsing profiles. | ticked | Pass (test) | AdminRemovalTest.removingAnEntrant_asksFirst_thenTheListUpdates |
| 4 | The removed user is no longer on any lottery waitlist. | ticked | Met (code) | AdminRepository.deleteUser takes them off waiting lists |

## US 03.03.01
As an admin, I want to remove images.

Issue [#53](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/53) (closed). Automated tests: `AdminRemovalTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Admin can remove a campsite promo image or a profile image. | ticked | Pass (test) | AdminRemovalTest.removingAnImage_asksFirst_thenRemovesOnlyThatOne |
| 2 | Admin is asked to confirm before the image is removed. | ticked | Pass (test) | AdminRemovalTest.removingAnImage_asksFirst_thenRemovesOnlyThatOne |
| 3 | The image is deleted from storage, not just hidden. | ticked | Met (code) | AdminRepository.ImageDelete deletes the stored file |
| 4 | The campsite or profile still displays correctly without the image. | ticked | Met (code) | CampsiteImage shows nothing for a blank link; profiles show "Add Pic" (EntrantHomeScreenUI.kt) |

## US 03.04.01
As an admin, I want to browse campsites.

Issue [#54](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/54) (closed). Automated tests: `AdminBrowseTest` (UI), `AdminRemovalTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Admin can open a list of all registered campsites. | ticked | Pass (test) | AdminRemovalTest.everyCampsiteIsListed |
| 2 | Each entry shows at least the campsite's name, location, and owner. | ticked | Pass (test) | AdminBrowseTest.aCampsiteShowsItsOwner_andOpensItsDetails |
| 3 | Selecting a campsite opens its details. | ticked | Pass (test) | AdminBrowseTest.aCampsiteShowsItsOwner_andOpensItsDetails |

## US 03.05.01
As an admin, I want to browse profiles.

Issue [#55](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/55) (closed). Automated tests: `AdminBrowseTest` (UI), `AdminRemovalPlanTest` (unit), `AdminRemovalTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Admin can open a list of all profiles. | ticked | Pass (test) | AdminBrowseTest.everyProfileShowsItsRole_andOpensItsDetails |
| 2 | Each entry shows at least the user's name and role (entrant, campsite owner, or admin). | ticked | Pass (test) | AdminBrowseTest.everyProfileShowsItsRole_andOpensItsDetails |
| 3 | Selecting a profile opens its details. | ticked | Pass (test) | AdminBrowseTest.everyProfileShowsItsRole_andOpensItsDetails |

## US 03.06.01
As an admin, I want to browse uploaded images so I can remove them if necessary.

Issue [#56](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/56) (closed). Automated tests: `AdminRemovalPlanTest` (unit), `AdminRemovalTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Admin can view all uploaded images in one place. | ticked | Pass (test) | AdminRemovalTest.everyImageIsListed |
| 2 | Each image shows what it belongs to (which campsite or profile). | ticked | Pass (test) | AdminRemovalPlanTest.imagesSayWhatTheyBelongTo |
| 3 | Admin can remove an image directly from this view. | ticked | Pass (test) | AdminRemovalTest.removingAnImage_asksFirst_thenRemovesOnlyThatOne |

## US 03.07.01
As an admin, I want to remove campsite owners that violate app policy.

Issue [#57](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/57) (closed). Automated tests: `AdminRemovalPlanTest` (unit), `AdminRemovalTest` (UI), `OwnerAccessTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Admin can select a campsite owner and choose to remove them. | ticked | Pass (test) | AdminRemovalTest.removingAnOwner_asksFirst_thenTheListUpdates |
| 2 | Admin is asked to confirm before the owner is removed. | ticked | Pass (test) | AdminAccessScreenTest.deletingAnOwnerAsksFirst |
| 3 | The owner's campsites and lottery listings are removed with them. | ticked | Met (code) | AdminRepository.removeCampsites removes them together |
| 4 | Entrants are no longer on waitlists for the removed owner's lotteries. | ticked | Pass (test) | AdminRemovalPlanTest.aLotteryWithNoCampsitesLeftIsClosedAndEmptied |

## US 03.08.01
As an admin, I want to review logs of all notifications.

Issue [#58](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/58) (closed). Automated tests: `EntrantNotificationTest` (unit), `NotificationsUITest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Admin can view a list of every notification sent in the app. | ticked | Pass (test) | NotificationsUITest.adminLog_listsEveryNotificationWithNames |
| 2 | Each entry shows the recipient(s), message, and date, and the sender of owner messages. | ticked | Pass (test) | NotificationsUITest.adminLog_listsEveryNotificationWithNames; the recipient, message and date are in NotificationLogsUI.kt |
| 3 | The list is ordered by date, most recent first. | ticked | Met (code) | NotificationRepository.getAllForAdmin sorts with newestFirst |

## US 03.09.01
As an admin, I want to remove campsite ratings that violate app policy.

Issue [#98](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/98) (closed). Automated tests: `AdminRatingRepositoryTest` (unit), `AdminRatingsListTest` (UI)

No acceptance criteria in the issue.

## US 03.10.01
As an admin, I want to remove campsite reviews that violate app policy.

Issue [#99](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/99) (closed). Automated tests: `AdminReviewsListTest` (UI)

No acceptance criteria in the issue.

## US 03.11.01
As an admin, I should be able to be a campsite owner and/or entrant with my admin profile.

Issue [#59](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/59) (closed). Automated tests: `AdminAccessScreenTest` (UI), `AdminAccessTest` (unit), `OwnerAccessTest` (unit), `WelcomeAndPolicyTest` (UI)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | An admin profile can use entrant features, such as joining waitlists and reserving campsites. | ticked | Met (code) | AuthGate.kt opens the entrant screens as the admin; AdminAccessScreenTest.theAdminHomeOpensTheEntrantAndOwnerScreens |
| 2 | An admin profile can use campsite owner features, such as registering campsites and running lotteries. | ticked | Met (code) | AuthGate.kt opens the owner screens as the admin; AdminAccessScreenTest.theAdminHomeOpensTheEntrantAndOwnerScreens |
| 3 | Admin-only features are hidden from users who are not admins. | ticked | Pass (test) | AdminAccessTest.onlyTheAdminRoleIsAllowed; AdminAccessScreenTest.anOwnerDoesNotSeeTheAdminButton |

## US 03.12.01
As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite.

Issue [#60](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/60) (closed). Automated tests: `EntrantNotificationTest` (unit), `NotificationsUITest` (UI), `OwnerReservationMessageTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Admin can view a list of all messages from campsite owners to entrants. | ticked | Pass (test) | NotificationsUITest.ownerMessageLog_showsWhoAReservationMessageWentTo |
| 2 | Each entry shows the owner, entrant, campsite, message, and date. | ticked | Pass (test) | OwnerReservationMessageTest.theAdminLogHasTheDetails; NotificationsUITest.ownerMessageLog_showsWhoAReservationMessageWentTo |
| 3 | Admin can open the full message. | ticked | Met (code) | NotificationLogsUI.kt shows the whole text in each row |

## WOW 01
As an entrant, I want to see the campsites within a radius of my location on a map, so I can find ones near me.

Issue [#131](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/131) (closed). Our WOW factor, Map view. Automated tests: `CampsiteMapScreenTest` (UI), `NearbyCampsitesTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | Entrant can open Map view from Browse Campsites. | ticked | Pass (test) | CampsiteMapScreenTest.browseHasAMapViewButton |
| 2 | The app asks for the location permission, and explains what to do if it is refused, location is off, or the position is not found. | ticked | Pass (test) | CampsiteMapScreenTest.thePermissionIsAskedForOnce_andAllowingItShowsTheMap, refusingExplainsWhy_andCanBeTriedAgain, locationTurnedOff_canBeRetried, aPositionThatIsNotFound_canBeRetried |
| 3 | Entrant can choose a radius, and only campsites inside it are shown, on the map and in a list with the nearest first. | ticked | Pass (test) | CampsiteMapScreenTest.aLargerRadiusFindsMore_andASmallerOneNone, nearbyCampsitesAreOnTheMapAndInTheList; NearbyCampsitesTest.onlyCampsitesInsideTheRadiusAreKept_nearestFirst |
| 4 | The list shows each campsite's distance, and tapping a campsite opens its details. | ticked | Pass (test) | NearbyCampsitesTest.distancesAndCountsReadWell; CampsiteMapScreenTest.pressingACampsiteOpensIt |
| 5 | The entrant's location is not saved. | ticked | Met (code) | CampsiteMapScreen.kt keeps the position in memory only while the screen is open |

## WOW 02
As an entrant or campsite owner, I want to exchange messages about a reservation, so we can sort out details.

Issue [#132](https://github.com/CMPUT301F26VECTOR/vector-grid/issues/132) (closed). Our second WOW factor, the messaging system. It builds on US 01.14.01, 02.12.01 and 03.12.01. Automated tests: `MessagingScreenTest` (UI), `NotificationsUITest` (UI), `OwnerMessageRepositoryTest` (unit), `OwnerMessageTest` (unit), `OwnerReservationMessageTest` (unit)

| # | Criterion | Box | Checked | Evidence |
|---|---|---|---|---|
| 1 | An entrant can message the owner about a reservation. | ticked | Pass (test) | MessagingScreenTest.anActiveReservationCardOpensItsMessages, theFirstMessageCanBeWritten_andThenShows |
| 2 | The owner can answer in the same conversation, which says who wrote each message. | ticked | Pass (test) | MessagingScreenTest.anOwnersReservationCardOpensItsMessages, itSaysWhoWroteEachMessage |
| 3 | Earlier messages are kept, and it opens on the newest. | ticked | Pass (test) | OwnerMessageRepositoryTest.aThreadIsOldestFirst_withTheEntrantsOlderMessages; MessagingScreenTest.aLongThreadOpensOnTheNewestMessage |
| 4 | The entrant is notified of the owner's message, unless they opted out. | ticked | Pass (test) | OwnerReservationMessageTest.sendingNotifiesTheEntrantOnce, anEntrantWhoOptedOutIsNotNotified |
| 5 | Blank messages and ones over 500 characters are refused. | ticked | Pass (test) | OwnerMessageTest.blankMessage_isRejected, messageOver500Characters_isRejected |
| 6 | Admins can see owners' messages in the logs. | ticked | Pass (test) | OwnerReservationMessageTest.theAdminLogHasTheDetails; NotificationsUITest.ownerMessageLog_showsWhoAReservationMessageWentTo |
