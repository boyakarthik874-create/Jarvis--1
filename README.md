# J.A.R.V.I.S. Android App

Complete Android project wrapping the **J.A.R.V.I.S.** HUD with real Android permissions:
- `CALL_PHONE` — place real direct phone calls
- `READ_CONTACTS` — load your real phone contacts
- `ANSWER_PHONE_CALLS` — answer and end incoming calls
- `RECORD_AUDIO` — voice commands
- `override` commands remain permanently locked inside `jarvis.html`

## Option 1: Build APK with NO computer (GitHub Actions)
1. Unzip this folder and upload all files (including `.github/workflows/build-apk.yml`) to a new **GitHub** repository.
2. Open the repository's **Actions** tab and click **Build J.A.R.V.I.S. APK → Run workflow**.
3. Wait ~3 minutes for the green checkmark, then download **`jarvis-debug-apk`** (`app-debug.apk`).
4. Tap the downloaded APK on your Android phone to install it (allow "Install unknown apps" if prompted).
5. Open **J.A.R.V.I.S.** and tap **Allow** on the Phone, Contacts, and Microphone permission popups.

## Option 2: Build APK in Android Studio (PC / Mac)
1. Open Android Studio and choose **Open** → select this unzipped folder.
2. Wait for Gradle sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)** (or plug in your phone and press **Run ▶**).
4. Install `app-debug.apk` on your Android phone and approve the permission popups.
