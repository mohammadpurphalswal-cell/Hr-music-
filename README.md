# HR MUSIC 💪 — Android Studio starter

A black + neon-yellow, gym-inspired Haryanvi music player starter built with Kotlin, Jetpack Compose and AndroidX Media3.

## Current project features
- HR MUSIC 💪 gym-inspired home screen and search field
- Import and play an audio file from the phone using Android's document picker
- Media3 playback service for background playback and system media-session integration
- Mini-player with play/pause, previous and next controls
- Online track-list model and DownloadManager integration for licensed HTTPS audio URLs
- Home, Trending, Downloads and Favorites navigation shell

## Important: music catalogue is not bundled
The online catalogue is intentionally empty. To stream Haryanvi songs, connect a licensed music provider/API or add authorized HTTPS audio URLs to `onlineTracks` in `MainActivity.kt`. Do not scrape, copy or redistribute copyrighted recordings without permission. Offline download is only appropriate where the music licence allows it. The Downloads and Favorites screens are currently UI shells; persistent download indexing and favorites storage still need implementation.

## Build
Open this folder in Android Studio, allow Gradle sync, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**. This workspace does not include a compiled APK; it contains the editable Android Studio source project.

## Build an APK with GitHub Actions
This workspace cannot compile an APK locally because it does not contain the Android SDK or Gradle. A GitHub Actions workflow is included at `.github/workflows/build-apk.yml` to build the debug APK in GitHub's hosted Android-compatible build environment.

1. Create a new GitHub repository and upload the contents of this project folder (the files inside `HaryanviMusic`, not the parent folder).
2. Open the repository's **Actions** tab and run **Build HR MUSIC APK** (or push to `main`/`master`).
3. When the workflow succeeds, open its run and download the **HR-MUSIC-debug-apk** artifact. Extract it to get `app-debug.apk` and install it on your Android phone. You may need to allow installation from that source.

Note: this is a debug APK for testing, not a Play Store release. The online song catalogue is empty until a licensed provider/API or authorized stream URLs are configured. The local file picker and player are the available playback path in this starter.
