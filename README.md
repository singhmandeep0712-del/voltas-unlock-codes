# VOLTAS UNLOCK CODES — Android offline app

## What is included
- `app/src/main/assets/index.html`: complete offline lookup app and the code table from the supplied HTML.
- `manifest.webmanifest` and `service-worker.js`: installable offline PWA support (when hosted on HTTPS).
- `icon-192.png`, `icon-512.png`: premium app icon.
- Android Studio project: a native Android WebView wrapper that loads the bundled HTML locally. It does not require internet or request permissions.

## Build an APK / Play Store AAB
1. Install Android Studio (current stable) and open this project folder.
2. Let Android Studio sync the Gradle project (requires internet once to download Android Gradle Plugin / SDK components).
3. Use **Build > Build Bundle(s) / APK(s) > Build APK(s)** for a sideloadable APK.
4. For Google Play, use **Build > Generate Signed Bundle / APK > Android App Bundle**, create and securely retain your upload key, and generate a signed `.aab`.
5. In Android Studio, use **Image Asset** to set `voltas-app-icon-512.png` as the launcher icon before release; set the app label to `Voltas Unlock Codes`.

## PWA install option
Host the contents of `app/src/main/assets/` on an HTTPS website. Open that URL in Chrome on Android, load once, then choose **Install app** / **Add to Home screen**. The service worker caches the app for offline use.

## Important data note
The unlock-code values are copied from the HTML supplied for this task. They have not been independently verified by Voltas. Verify codes against authorized service documentation before operational use. The app is an independent technician utility and is not an official Voltas product.

## Build APK using only an Android phone (GitHub Actions)
This project includes `.github/workflows/build-apk.yml` so GitHub's cloud runner can build the APK; Android Studio is not needed on your phone.

1. In Chrome, open github.com and sign in or create a GitHub account.
2. Create a new repository named `voltas-unlock-codes`.
3. Extract this ZIP on your phone. In GitHub, use **Add file > Upload files** and upload the extracted project contents, including the hidden `.github` folder. If upload controls are hidden, enable **Desktop site** in Chrome. If the phone's file picker cannot select folders, upload from a computer or use GitHub's web editor to add the workflow file separately.
4. Commit the files to the `main` branch.
5. Open the repository's **Actions** tab. Select **Build Voltas Unlock Codes APK** and tap **Run workflow** (or wait for the automatic run after push).
6. When the run finishes successfully, open the run, scroll to **Artifacts**, and download `Voltas-Unlock-Codes-debug-APK`. Extract the artifact ZIP; it contains `app-debug.apk`.
7. Tap `app-debug.apk` to install. Android may ask permission to install unknown apps for the browser or file manager; allow it only if you trust the build.

This creates a debug APK for testing/sideloading, not a signed Play Store release. For Google Play publishing, generate a signed release AAB and complete Play Console requirements.
