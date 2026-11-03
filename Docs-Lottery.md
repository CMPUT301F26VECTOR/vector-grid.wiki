# Lottery.kt

> Generated automatically from the KDoc comments in [`Lottery.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/Lottery.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## class Lottery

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
    val waitlistCapacity: Int? = null
)
```

Model for a campsite lottery.

An owner opens a lottery for one campsite for a period of time (startDate to endDate).
While it is open, entrants can join or leave its waiting list.
After it ends, winners are drawn at random from the waiting list.

Used for US 01.01.06, US 01.02.01, US 01.02.02, US 02.04.03, US 02.04.04,
US 02.04.05, US 02.04.07 and US 02.05.01.

Outstanding issues: the owner screen for creating a lottery is not done yet
(US 02.04.01, 02.04.02), so for now test lotteries are added by hand in the
Firestore console. That screen can check the owner's choices with
firstSettingsError(). Winners and non-winners are recorded but not notified
yet (US 01.03.01, 01.03.02).


**Properties**

- `id`: the Firestore document id of this lottery
- `campsiteId`: id of the campsite this lottery is for
- `startDate`: when registration opens, in milliseconds (US 02.04.03)
- `endDate`: when registration closes, in milliseconds (US 02.04.03)
- `numberOfWinners`: how many entrants the draw picks (US 02.04.05)
- `bookingStartDate`: first day the winners can stay, in milliseconds, or 0 if the owner has not set a booking period (US 02.04.04)
- `bookingEndDate`: last day the winners can stay, in milliseconds, or 0 if not set (US 02.04.04)
- `waitlistCapacity`: most entrants allowed on the waiting list, or null for no limit (US 02.04.07)

### var isDrawn

```kotlin
var isDrawn: Boolean
```

True once the winners have been drawn. Only drawWinners can change it.

### val winners

```kotlin
val winners: List<String>
```

Entrant ids picked by the draw. Read only.

### val notSelected

```kotlin
val notSelected: List<String>
```

Entrant ids that joined but were not picked. Read only.

### val waitingList

```kotlin
val waitingList: List<String>
```

The entrant ids on the waiting list. Read only, use join/leave to change it.

### fun isActive

```kotlin
fun isActive(now: Long): Boolean
```

Checks if the lottery is open right now.


**Parameters**

- `now`: the current time in milliseconds

**Returns**

- true if now is between the start and end date

### fun isOnWaitingList

```kotlin
fun isOnWaitingList(entrantId: String): Boolean
```

Checks if an entrant is already on the waiting list.


**Parameters**

- `entrantId`: the entrant's id

**Returns**

- true if they are on the list

### fun joinWaitingList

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

### fun isWaitlistFull

```kotlin
fun isWaitlistFull(): Boolean
```

Checks if the waiting list has reached the owner's limit (US 02.04.07).


**Returns**

- true if there is a limit and the list is at it; always false with no limit

### fun firstSettingsError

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

### fun leaveWaitingList

```kotlin
fun leaveWaitingList(entrantId: String): Boolean
```

Removes an entrant from the waiting list.


**Parameters**

- `entrantId`: the entrant's id

**Returns**

- true if they got removed, false if they weren't on the list

### fun getWaitingListSize

```kotlin
fun getWaitingListSize(): Int
```

**Returns**

- how many entrants are on the waiting list

### fun getDaysLeft

```kotlin
fun getDaysLeft(now: Long): Int
```

Works out how many full days are left before the lottery closes.
Could be used for the "Days left in lottery" label on the summary card.


**Parameters**

- `now`: the current time in milliseconds

**Returns**

- days left, or 0 if it's already closed

### fun isDrawDue

```kotlin
fun isDrawDue(now: Long): Boolean
```

Checks if it is time to draw: registration has closed and nobody
has drawn this lottery yet.


**Parameters**

- `now`: the current time in milliseconds

**Returns**

- true if drawWinners would do a draw right now

### fun drawWinners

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
