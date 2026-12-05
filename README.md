# Car Maintenance Tracker

## Features
- English and Arabic interface with automatic RTL layout.
- Record current or previous maintenance with date, odometer, cost, workshop, and notes.
- Maintenance schedule, reminders, service history, and local JSON backup/restore.
- PWA service-worker updates for users who install the website as an app.
- GitHub Release checker for Android APK users.

## Important: configure GitHub updates once
1. Open `index.html`.
2. Find `UPDATE_REPO='YOUR_GITHUB_USERNAME/YOUR_REPOSITORY'` near the top of the script.
3. Replace it with your GitHub owner and repository, for example `mustafa/car-maintenance-tracker` (do not include `https://github.com/`).
4. Set `APP_VERSION` to the version currently being built, for example `1.1.0`.
5. Commit and push the project to the repository's `main` branch (or `master`).

## Publish a new Android APK
1. Make your code changes.
2. Increase `APP_VERSION` in `index.html` and the `version` field in `package.json` and `version.json`.
3. Commit and push the changes.
4. Create and push a matching version tag, for example:
   ```bash
   git tag v1.2.0
   git push origin v1.2.0
   ```
5. GitHub Actions copies the web app into Capacitor’s `www` folder, increments Android `versionCode`, builds the APK, and attaches it to a GitHub Release for that tag.
6. Existing Android APK users open Settings > App updates > Check for updates. They can download the APK and approve installation in Android.

The workflow also builds an APK artifact on pushes to `main`/`master` and manual workflow runs. A tag is required to publish a release that the in-app Android update checker can discover.

## PWA updates
Host the project on HTTPS (GitHub Pages, Netlify, or another static host). Users who installed the PWA receive the latest web app through the service worker when they next open it online. The service worker updates its cache version when `sw.js` changes. Their app data is stored separately in browser local storage and is not deleted by an app update.

## Android update limitation
An ordinary sideloaded APK cannot silently install a replacement APK. Android requires the user to approve the installation. For seamless store-managed updates, publish the app through Google Play and use its supported update flow.

## Build locally
Requires Node 20, JDK 17, and Android SDK:
```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```

The app currently stores vehicle and maintenance data locally on each device. This update mechanism distributes new app code; it does not synchronize user data between different phones. Cross-device data sync requires a backend and user accounts.

## One-time Android signing setup (required for APK upgrades)
Android only accepts an update when the new APK is signed with the same private signing key as the installed APK. Before publishing the first tagged release, create and securely back up a keystore. Do not lose it and do not commit it to GitHub.

On a computer with Java installed, run:
```bash
keytool -genkeypair -v -keystore upload-keystore.jks -alias car-maintenance -keyalg RSA -keysize 2048 -validity 10000
```
Encode the keystore as one line (Linux/macOS):
```bash
base64 -w 0 upload-keystore.jks
```
Add these GitHub repository Actions secrets under **Settings → Secrets and variables → Actions**:
- `ANDROID_KEYSTORE_BASE64`: the one-line base64 output
- `ANDROID_KEYSTORE_PASSWORD`: the keystore password
- `ANDROID_KEY_ALIAS`: `car-maintenance` (or the alias you chose)
- `ANDROID_KEY_PASSWORD`: the key password

Keep a secure offline backup of `upload-keystore.jks` and its passwords. If the app has already been distributed with a different signing key, this new key cannot update those installations; those users would need to uninstall/reinstall (which can erase local app data). Configure the stable signing key before distributing the first public APK.

## One-time Android signing setup (required for APK upgrades)
Android only accepts an update when the new APK is signed with the same private signing key as the installed APK. Before publishing the first tagged release, create and securely back up a keystore. Do not lose it and do not commit it to GitHub.

On a computer with Java installed, run:
```bash
keytool -genkeypair -v -keystore upload-keystore.jks -alias car-maintenance -keyalg RSA -keysize 2048 -validity 10000
```
Encode the keystore as one line (Linux/macOS):
```bash
base64 -w 0 upload-keystore.jks
```
Add these GitHub repository Actions secrets under **Settings → Secrets and variables → Actions**:
- `ANDROID_KEYSTORE_BASE64`: the one-line base64 output
- `ANDROID_KEYSTORE_PASSWORD`: the keystore password
- `ANDROID_KEY_ALIAS`: `car-maintenance` (or the alias you chose)
- `ANDROID_KEY_PASSWORD`: the key password

Keep a secure offline backup of `upload-keystore.jks` and its passwords. If the app has already been distributed with a different signing key, this new key cannot update those installations; those users would need to uninstall/reinstall (which can erase local app data). Configure the stable signing key before distributing the first public APK.
