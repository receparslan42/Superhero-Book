# Superhero Book (Kotlin · Jetpack Compose)

Browse DC and Marvel superheroes with a clean, modern Jetpack Compose UI. Pick a universe, see a scrollable list of heroes, and open rich detail pages with images, real names, and bios.

## Features
- Jetpack Compose UI with Material 3
- Single-Activity navigation using Navigation Compose
- Publisher selection (Marvel / DC) on the Home screen
- List screen with circular hero avatars and themed styling
- Detail screen with full image, real name, and biography
- Simple data layer using a `Superhero` model and in-app resources

## Tech Stack
- Kotlin, Jetpack Compose, Material 3
- Navigation Compose
- Gson for lightweight object serialization (for nav route arguments)
- Android SDK: minSdk 24, targetSdk 36, compileSdk 36
- Kotlin/JDK toolchain: 21

## App ID
`com.receparslan.superherobook`

## Project Structure
- `app/src/main/java/com/receparslan/superherobook/`
  - `MainActivity.kt`: Sets up the Compose `NavHost` and routes
  - `model/Superhero.kt`: Static dataset for DC and Marvel heroes
  - `ui/screens/`: `HomeScreen`, `ListScreen`, `DetailScreen`
  - `ui/theme/`: Theme files (colors, typography, theme)
- `app/src/main/res/`: Drawable assets, strings, themes, and XML

## Screenshots
| Home Page                                                       | Marvel List                                                                   | DC List                                                               | Marvel Detail                                                                     | DC Detail                                                                 |
|-----------------------------------------------------------------|-------------------------------------------------------------------------------|-----------------------------------------------------------------------|-----------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| <img src="screenshots/home_screen.jpg" alt="Home" width="150"/> | <img src="screenshots/marvel_list_screen.jpg" alt="Marvel List" width="150"/> | <img src="screenshots/dc_list_screen.jpg" alt="DC List" width="150"/> | <img src="screenshots/marvel_detail_screen.jpg" alt="Marvel Detail" width="150"/> | <img src="screenshots/dc_detail_screen.jpg" alt="DC Detail" width="150"/> |

## Getting Started

### Run with Android Studio
1. Open the project in Android Studio (JDK 21).
2. Let Gradle sync complete.
3. Select a device/emulator and click Run.

### Build via Gradle (Windows PowerShell)
```pwsh
# From the project root
.\gradlew.bat clean assembleDebug
# or simply
.\gradlew assembleDebug
```
The debug APK will be located under `app/build/outputs/apk/debug/`.

## Notes
- All superhero characters, logos, and related imagery are trademarks and copyrights of their respective owners (DC Comics, Marvel). This project is for educational/demonstration purposes.

## License
This project is licensed under the MIT License — see [`LICENSE`](./LICENSE) for details.
