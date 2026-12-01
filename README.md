# Bolt's Sky Run — Android project

This wraps the original HTML5 game in an Android WebView. Game code and browser-local saves are kept in the app's private WebView storage.

## Build an installable APK

1. Create a GitHub repository and upload the contents of this folder.
2. Open the repository's **Actions** tab.
3. Choose **Build Android APK** and press **Run workflow** (or push to `main`).
4. When the workflow finishes, open its run and download the `Bolts-Sky-Run-debug-apk` artifact.
5. Extract `app-debug.apk` and install it on your Android phone. If Android asks, allow installing apps from that source.

For a local build, open this folder in Android Studio and build the `app` debug variant. Requires Android SDK Platform 35.
