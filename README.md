# Bumblebee MR Companion — English Edition

A mixed-reality companion for PICO Spatial devices. Your robot companion appears beside you and responds to controller and hand-tracking interactions.

This standalone English edition is based on the original Chinese release. The character, animations, interface styling, interaction mechanics and SDK version are unchanged. The application ID has an English-edition suffix so both versions can be installed on the same device.

## Features

- **Follow:** Press A or select Follow to toggle following. The companion walks or runs depending on distance and stops when it gets near you.
- **Heart:** Press X or select Heart to play the heart gesture.
- **Wave:** Wave your hand to make the companion bow in response.
- **Touch:** Hand tracking detects contact in front of the companion's chest.
- **Personal space:** The companion keeps its distance to avoid overlapping with you.
- **Spatial panel:** Displays the companion's status and interaction controls.

## Technology

| Item | Configuration |
| --- | --- |
| Language | Kotlin 2.1.20 |
| Spatial framework | PICO Spatial SDK 6.1.9 |
| UI | PICO Spatial UI / Compose |
| Build | Gradle Wrapper 8.13, Android Gradle Plugin 8.13.2 |
| Android | compileSdk / targetSdk / minSdk 35, arm64-v8a |
| Application ID | `com.example.bumblebee.pa4453393.en` |
| Assets | Animated GLB, PNG images, USDZ |
| Tests | JUnit 4.13.2 and Android instrumentation |

## Build and test

Use JDK 17 or a compatible version, Android SDK Platform 35, and the Gradle wrapper. Set up the Android SDK path locally (e.g. through Android Studio or `local.properties`). The initial build may download dependencies using the repositories in `settings.gradle.kts`.

```sh
./gradlew testDebugUnitTest assembleDebug
./gradlew assembleRelease
```

The debug APK is produced at `app/build/outputs/apk/debug/app-debug.apk`. A release build requires an appropriate distribution signing configuration before submission; no private signing keys are included.

## Run

Install the APK on a compatible PICO Spatial device or emulator, then launch **Bumblebee MR Companion**. Hand interactions require a device with hand tracking enabled.

## Assets and licensing

The original animated character model, icon, artwork, and other assets were reused unchanged. The GLB metadata identifies Tripo as a generation tool. The project does not include evidence of authorization for the underlying character design or all assets and does not grant rights for redistribution or commercial use. Confirm the appropriate rights and platform requirements before public distribution. This is not represented as an official production of the character's rights holders.
