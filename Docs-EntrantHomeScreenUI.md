# EntrantHomeScreenUI.kt

> Generated automatically from the KDoc comments in [`EntrantHomeScreenUI.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/EntrantHomeScreenUI.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun EntrantHomeScreenUI

```kotlin
fun EntrantHomeScreenUI(onExit: () -> Unit, onBrowseClick: () -> Unit = {})
```

Displays the entrant home screen.

Shows a welcome message, profile icon and Browse Campsites card.
Calls onBrowseClick when the user selects the card.
The entrant can also edit their name, email and phone number, or delete
their profile (US 01.07.03).

Outstanding issues: the profile icon does not open the profile screen yet.


**Parameters**

- `onExit`: called when SIGNOUT is pressed
- `onBrowseClick`: called when the Browse Campsites card is pressed
