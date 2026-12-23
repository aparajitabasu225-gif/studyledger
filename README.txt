# StudyLedger PWA

## Files
- `index.html` — the StudyLedger app
- `manifest.webmanifest` — installable app metadata and icons
- `sw.js` — offline app-shell caching
- `icons/` — app icons

## Run locally
A PWA service worker requires HTTPS or localhost. Opening `index.html` directly with `file://` will show the app, but installation/offline caching will not work.

## Publish free with GitHub Pages
1. Create or sign in to a GitHub account.
2. Create a new public repository named `studyledger`.
3. Upload **all files and folders** from this package. Keep `index.html`, `manifest.webmanifest`, and `sw.js` at the repository root; keep the `icons` folder.
4. In the repository, open **Settings → Pages**.
5. Under “Build and deployment”, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the HTTPS URL it gives you on your Android phone.
7. In Chrome, open the browser menu (⋮) and choose **Install app** or **Add to Home screen**. You can also use the Install StudyLedger option if it appears inside the app.

## Android APK later
Once the PWA is published at an HTTPS URL, it can be packaged as an Android app using PWABuilder or Bubblewrap. Keep the published site online and working first.

## Important data note
StudyLedger currently stores account credentials and study data in this browser's local storage. This is not cloud sync, and the password is not securely protected. Do not reuse an important password. Use **Export JSON** regularly. Import your JSON backup after moving from the old local HTML version to this hosted PWA, because browser storage for `file://` and the hosted HTTPS site is separate.
