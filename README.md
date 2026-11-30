# Verona Yatırım Android downloads

This public repository distributes signed APK builds only. The Android source repository remains private.

The app checks [latest.json](https://raw.githubusercontent.com/raunchz/verona-android-updates/main/latest.json) on launch, at most once per 24 hours, and shows an update prompt when a newer build is available. Users can also check at any time with the **Güncellemeleri denetle** button on the portal screen. Before opening Android's installer, the app verifies the APK package, version, SHA-256, and signing certificate. Android asks the user to confirm installation.

Current release: **2.0.3** ([download APK](https://raw.githubusercontent.com/raunchz/verona-android-updates/main/releases/VeronaYatirim-2.0.3.apk)). Users can install [VeronaYatirim-1.0.18.apk](https://raw.githubusercontent.com/raunchz/verona-android-updates/main/releases/VeronaYatirim-1.0.18.apk) as the minimum supported baseline for update checks.

## Publishing a future APK

1. Upload the signed APK under `releases/VeronaYatirim-<version>.apk`.
2. Update `latest.json` with the new `versionCode`, `versionName`, raw APK URL, lowercase SHA-256, exact byte size, and release notes.
3. Commit both changes to `main`. Phones will find the update on app launch or when the user taps **Güncellemeleri denetle**.

Keep the APK package name `com.veronayatirim.portal` and signing certificate unchanged. Android requires the user to confirm installation.
