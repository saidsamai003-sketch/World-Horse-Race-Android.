# World Horse Race Android project

This project wraps the supplied `World_Horse_Race.html` in a native Android WebView.
It is configured to build a debug APK through GitHub Actions.

## Build the APK using GitHub (phone-friendly)
1. Create a new GitHub repository.
2. Upload the contents of this ZIP (not the ZIP file itself) to the repository root.
3. Open the repository's **Actions** tab.
4. Select **Build Android APK** and press **Run workflow** (or wait for the automatic build after pushing to `main`).
5. Open the completed workflow run. Under **Artifacts**, download `World-Horse-Race-APK`.
6. Extract the downloaded artifact ZIP and install `app-debug.apk` on Android. If prompted, allow installing apps from that browser/file manager.

## Important
- This packages the supplied HTML as an offline Android app.
- The supplied game currently simulates gifts with on-screen buttons. It does not connect to real TikTok LIVE gifts.
- This first build preserves the uploaded HTML exactly. The country list and gift point settings remain as they are in that file.
- The APK produced by this workflow is a debug APK, suitable for testing and direct installation, not Play Store publishing.
