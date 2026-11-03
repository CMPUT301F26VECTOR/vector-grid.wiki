# LotteryRepository.kt

> Generated automatically from the KDoc comments in [`LotteryRepository.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/LotteryRepository.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## object LotteryRepository

```kotlin
object LotteryRepository
```

Saves and loads lotteries in the Firestore "lotteries" collection.
Each lottery document looks like this:
```
  campsiteId : "abc123"
  startDate  : timestamp (or a number in milliseconds)
  endDate    : timestamp (or a number in milliseconds)
  waitingList: ["entrantUid1", "entrantUid2", ...]
  numberOfWinners: 2               (missing means 1)
  winners    : ["entrantUid2"]     (filled in by the draw)
  notSelected: ["entrantUid1"]     (filled in by the draw)
  drawn      : true                (missing means false)
  bookingStartDate: timestamp or ms (missing means not set, US 02.04.04)
  bookingEndDate  : timestamp or ms (missing means not set, US 02.04.04)
  waitlistCapacity: 50              (missing means no limit, US 02.04.07)
```

For joining and leaving we use arrayUnion / arrayRemove so two people at the
same time don't overwrite each other. Joining a lottery with a waiting list
limit uses a transaction instead, so the limit holds. The draw also uses a
transaction so two phones can't both draw the same lottery.

Entrant-side functions use FirebaseSecurity.db (the entrant's login).
The owner-side functions added for US 02.05.01 and 02.09.01
(getLotteriesForCampsite, drawIfDue, getEntrantNames) use ownerDb.

Outstanding issues: no delete yet, and creating a lottery is only here so the
owner side can use it later. The draw runs when the owner opens the lottery's
waitlist screen after registration closes, not on a server timer (see drawIfDue).

### fun save

```kotlin
fun save(lottery: Lottery, onDone: (Boolean) -> Unit = {})
```

Saves a lottery. If it has no id, Firestore makes a new one.


**Parameters**

- `lottery`: the lottery to save
- `onDone`: gets true once Firestore has saved it, or false if it failed. It is optional, so older calls like save(lottery) still work.

### fun getActiveLottery

```kotlin
fun getActiveLottery(campsiteId: String, onResult: (Lottery?) -> Unit)
```

Finds the lottery that is open right now for a campsite.
Gives back null if there is none (or if loading failed).

### fun joinWaitingList

```kotlin
fun joinWaitingList(lotteryId: String, entrantId: String, onDone: (Boolean) -> Unit)
```

Adds the entrant to the waiting list in Firestore.
onDone gets true if it worked, or false if it failed or the entrant
can't join (closed, already joined, or the waiting list is full).

Lotteries with no waiting list limit use a plain arrayUnion, which also
works offline (Firestore sends it when the phone reconnects).

Lotteries with a limit (US 02.04.07) use a transaction instead, so the
limit holds even if two people press Join at the same moment: Firestore
re-reads the list and starts over if someone else changed it first.
Transactions need a connection, so joining a limited lottery offline fails.

The phone's saved copy of the lottery (loaded when the screen opened) is
used to tell which kind it is. If there is no saved copy, the transaction
is used to be safe.

### fun leaveWaitingList

```kotlin
fun leaveWaitingList(lotteryId: String, entrantId: String, onDone: (Boolean) -> Unit)
```

Removes the entrant from the waiting list in Firestore.
onDone gets true if it worked.

### fun getLotteriesForCampsite

```kotlin
fun getLotteriesForCampsite(campsiteId: String, onResult: (List<Lottery>) -> Unit)
```

Loads every lottery for a campsite, open or closed (for the owner's screens).
Gives back an empty list if there are none (or if loading failed).

### fun drawIfDue

```kotlin
fun drawIfDue(lotteryId: String, onDone: (Lottery?) -> Unit)
```

Draws the winners if registration has closed and nobody has drawn yet
(US 02.05.01). Safe to call every time a lottery screen opens.

Runs inside a Firestore transaction: Firestore re-reads the lottery,
and if another phone changed it at the same moment, it starts over.
So the second phone sees drawn = true and does nothing.

onDone gets the lottery as it is after this (drawn or not),
or null if it could not be loaded.

### fun getEntrantNames

```kotlin
fun getEntrantNames(entrantIds: List<String>, onResult: (Map<String, String>) -> Unit)
```

Looks up the names of entrants from the "Users" collection (US 02.09.01).
Anyone without a name yet (device sign-in starts with a blank name)
is shown as "Entrant" plus the start of their id.

onResult gets a map of entrant id -> name to show, once every lookup is back.

### fun nameToShow

```kotlin
fun nameToShow(entrantId: String, name: String?): String
```

The name to show for an entrant on the owner's lists.


**Parameters**

- `entrantId`: the entrant's uid
- `name`: the name saved in their profile, or null if there was none

**Returns**

- the name, or "Entrant" plus the first 6 letters of their id if it is blank

### fun toMap

```kotlin
fun toMap(lottery: Lottery): Map<String, Any>
```

Lottery -> map so Firestore can store it. Dates are saved as milliseconds.
A booking date of 0 and a capacity of null mean "not set", so they are left out.


**Parameters**

- `lottery`: the lottery to store

**Returns**

- the lottery's fields as a map (the id is the document's name, not a field)

### fun fromMap

```kotlin
fun fromMap(id: String, m: Map<String, Any>): Lottery
```

map -> Lottery. The id is the document name. Fields that older lotteries
don't have get safe defaults.


**Parameters**

- `id`: the Firestore document's name, used as the lottery id
- `m`: the document's data

**Returns**

- the lottery
