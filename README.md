# RecycLens

RecycLens is an Android waste-sorting learning app. It uses the camera or gallery images to classify waste items, shows whether they belong in the biodegradable or non-biodegradable bin, and includes interactive games that teach proper segregation.

## Features

- Camera and gallery-based trash scanning
- TensorFlow Lite waste classification models bundled with the app
- Biodegradable and non-biodegradable guidance using green and blue bin categories
- Preset sample images for quick testing without a camera capture
- Trash Sorting and Street Cleanup educational games
- English and Filipino language support
- Text-to-speech guidance and background music controls
- Local Room/SQLite data for waste material and category lookup

## Tech Stack

- Kotlin and Android
- Gradle Kotlin DSL
- AndroidX AppCompat, CameraX, Room, and Lifecycle
- TensorFlow Lite
- Jetpack Compose dependencies with XML/ViewBinding screens
- Minimum SDK 24
- Target SDK 36

## Project Structure

```text
.
+-- app/
|   +-- src/main/java/com/example/recyclens/   # Activities, UI helpers, app logic
|   +-- src/main/res/                          # Layouts, drawables, strings, fonts, audio
|   +-- src/main/assets/                       # Labels and bundled SQLite database
|   +-- src/main/ml/                           # TensorFlow Lite models
+-- gradle/                                    # Gradle wrapper and version catalog
+-- build.gradle.kts                           # Root Gradle config
+-- settings.gradle.kts                        # Project/module settings
```

## Requirements

- Android Studio
- JDK 17
- Android SDK with compile SDK 36
- Android device or emulator running Android 7.0 or newer

## Setup

1. Clone the repository.

   ```bash
   git clone https://github.com/nikkineilcarino-collab/Recyclens-App.git
   cd Recyclens-App
   ```

2. Open the project in Android Studio.

3. Let Android Studio sync Gradle dependencies.

4. Run the `app` configuration on a device or emulator.

## Build From Command Line

On Windows:

```powershell
.\gradlew.bat assembleDebug
```

On macOS or Linux:

```bash
./gradlew assembleDebug
```

The debug APK will be generated under:

```text
app/build/outputs/apk/debug/
```

## Run Tests

```bash
./gradlew test
```

For Android instrumented tests, connect a device or start an emulator and run:

```bash
./gradlew connectedAndroidTest
```

## Android Permissions

The app requests camera access for live scanning and image read access for gallery-based classification. Camera hardware is marked as optional so the app can still install on devices without a camera.

## App Package

```text
ph.recyclens.app
```

## Notes

- TensorFlow Lite models are stored in `app/src/main/ml/`.
- Classification labels are stored in `app/src/main/assets/`.
- Local waste data is bundled in `app/src/main/assets/databases/recyclensdb.db`.
