# Android APK

This is a lightweight Android WebView shell around the browser game. The game files are copied into `app/src/main/assets` so the core game works offline.

## Build locally

Requires JDK 17, Android SDK platform 35, and Gradle 8.9:

```sh
cd android
gradle assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

GitHub Actions builds this APK on each push to `main` and on manual runs. Download it from the run's **Artifacts** section. Creating and pushing a version tag such as `v1.0.0` also attaches the APK to a GitHub Release.
