# Theme.kt

> Generated automatically from the KDoc comments in [`Theme.kt`](https://github.com/CMPUT301F26VECTOR/vector-grid/blob/main/Project_halfway/app/src/main/java/com/example/project_halfway/ui/theme/Theme.kt) every time `main` changes. To change this page, edit the comments in the code. Full Dokka site: https://cmput301f26vector.github.io/vector-grid/

## fun Project_halfwayTheme

```kotlin
fun Project_halfwayTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
)
```

The app's Material 3 theme, wrapped around every screen in MainActivity.
Made by Android Studio: on Android 12 and newer it takes its colours from
the phone's wallpaper, otherwise it uses the purple colours in Color.kt.

Outstanding issues: not set up for the mockup yet, so screens use the
mockup green (0xff566C11) directly.


**Parameters**

- `darkTheme`: true to use dark colours (follows the phone's setting by default)
- `dynamicColor`: true to use the wallpaper colours on Android 12 and newer
- `content`: the screen to show inside the theme
