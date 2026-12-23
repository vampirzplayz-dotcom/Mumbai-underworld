# Mumbai Underworld — Android APK build

This repository packages the existing `www/index.html` browser game as an Android app using Capacitor and builds a debug APK with GitHub Actions.

## Build an APK on GitHub (free for public repositories)

1. Create a new repository on GitHub, for example `mumbai-underworld-android`.
2. Upload the contents of this folder to the repository (keep the `.github/workflows/android-apk.yml` path).
3. Open the repository's **Actions** tab.
4. Select **Build Android APK** and press **Run workflow**. A push to `main` also starts a build.
5. When the run finishes, open it and download the `Mumbai-Underworld-debug-APK` artifact.
6. Extract the downloaded artifact ZIP. It contains `app-debug.apk`, which can be installed on an Android phone.

## Notes

- This workflow creates a **debug APK** for testing and sideloading. A Play Store release needs a properly signed release build and an Android App Bundle (AAB).
- The game currently loads Three.js from the jsDelivr CDN in `www/index.html`, so the first game load needs an internet connection. The Android WebView needs internet access for that script.
- This packages the current game; it does not automatically add new 3D assets or change game graphics/physics.
- Keep the `.github` folder when uploading. GitHub Actions will not run if the workflow file is missing.
