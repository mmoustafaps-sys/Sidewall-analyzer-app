# Tire Analyzer — Android app

Android app version of the Tire Sidewall Analyzer (Nile Projects).
The whole tool is inside the app (`app/src/main/assets/index.html` + `libs/`), so it works offline;
only the Gemini scan needs internet.

## Get the APK — option A: GitHub (no software needed)
1. Create a **private** repository on github.com (e.g. `tire-analyzer-app`).
2. Upload everything in this folder (Add file → Upload files → drag the folder contents, including `.github`).
   Tip: if the browser upload skips the `.github` folder, create the file
   `.github/workflows/build-apk.yml` by hand (Add file → Create new file) and paste its content.
3. Open the **Actions** tab → "Build APK" runs automatically (or press *Run workflow*). Takes ~5 minutes.
4. Open the finished run → **Artifacts** → download `TireAnalyzer-APK` (zip) → inside is `TireAnalyzer.apk`.

## Get the APK — option B: Android Studio
1. Open this folder in Android Studio and let Gradle sync.
2. **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
3. APK: `app/build/outputs/apk/debug/app-debug.apk` (or `release/` with `assembleRelease`).

## Install on the phone
Send the APK by WhatsApp/Drive → tap it → allow "Install unknown apps" for that app → Install.

## Updating the app later
1. Replace `app/src/main/assets/index.html` with the new version of the tool
   (use the *APK edition* — it loads libraries from `libs/` instead of the internet).
2. Increase `versionCode` (and `versionName`) in `app/build.gradle`.
3. Build again. The new APK installs **over** the old one and keeps all scans and settings,
   because it is signed with the same key (`keystore/tire-analyzer.jks`). Do not lose or change that key.

## Where things go
- Excel exports: `Downloads/Tire Analyzer/` on the phone (Share button opens WhatsApp/email etc.)
- Saved data (queue, history, counts, item master imports): inside the app; uninstalling deletes it.
