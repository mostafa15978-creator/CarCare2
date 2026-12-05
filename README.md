# Car Maintenance Tracker

## Option A – Install in 1 minute (PWA, no build)
Host the `www` folder on any HTTPS site (GitHub Pages / Netlify Drop), open it in Chrome on the phone,
menu ⋮ → **Add to Home screen / Install app**. Chrome installs it as a real app (WebAPK) that works offline.

## Option B – Real APK (no Android Studio needed)
1. Create a new GitHub repo and upload everything in this folder (keep `.github/`).
2. Open the **Actions** tab → *Build APK* → wait ~5 min.
3. Download artifact **car-maintenance-apk** → unzip → send `app-debug.apk` to the phone.
4. Tap it; allow "Install unknown apps" for your browser/Files app when asked.

## Option C – Local build
Needs Node 20, JDK 17, Android SDK: `npm install && npx cap add android && npx cap sync android`
then add the two permissions from `.github/workflows/apk.yml` to AndroidManifest.xml and run
`cd android && ./gradlew assembleDebug`.
