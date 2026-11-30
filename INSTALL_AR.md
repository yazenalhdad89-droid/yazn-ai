# YAZN AI CYBER OFFLINE — Installable project package

## Two installation routes

### A) Android APK
This package includes a GitHub Actions workflow at `.github/workflows/android-apk.yml`.
1. Upload the contents of this folder to a GitHub repository (branch `main`).
2. Open the repository's **Actions** tab.
3. Select **Build YAZN Android APK**, then **Run workflow** (or let the first push trigger it).
4. When the run completes, download the artifact named `YAZN-AI-CYBER-OFFLINE-debug-apk`.
5. Extract the artifact and install `app-debug.apk` on Android. Android may ask you to allow installation from that source.

The APK built this way is a debug build for testing, not a Play Store release. It has not been device-tested on Vivo Y22.

### B) Install as an offline-capable web app (PWA)
The `app/src/main/assets` folder contains `index.html`, a web manifest, service worker and icons.
To install as a PWA, publish the contents of that assets folder to an HTTPS website (for example GitHub Pages), open the site in Chrome on Android, then choose **Install app** or **Add to Home screen**. Open it once online so the service worker caches the files; then its bundled content can open offline.

## Important limitations
- This version contains educational content, local text search and simulated exercises.
- It does not include a local generative AI model.
- It does not execute Kali tools or perform real network scans.
- It is a source package, not a prebuilt APK.
- Some Kali tools require Linux, root, or specialist Wi-Fi hardware and may not work on an ordinary Android phone.
