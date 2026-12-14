# Run Hub PWA

A lightweight, installable running tracker. No account, paid API, cloud database or subscription is required. Entries are stored in this browser/device using localStorage.

## Publish for free with GitHub Pages
1. Create a free GitHub account and a new public repository named `run-hub`.
2. Upload all files in this folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Open the published HTTPS URL on your phone.

## Install on iPhone
1. Open the published URL in Safari (not an in-app browser).
2. Tap Share → Add to Home Screen.
3. Enable **Open as Web App** if shown, then tap Add.

## Install on Android
Open the published URL in Chrome, use the browser menu and choose **Install app** or **Add to Home screen**.

## Data and backups
- Workout entries and race goals are stored only in the browser on the device where entered.
- Use the arrow icon in the header to download a JSON backup.
- Keep backups somewhere safe. Clearing browser website data can erase your entries.
- This first version does not sync between devices.

## Customize
Edit `styles.css` for colours and appearance, `index.html` for layout and `app.js` for functionality. Upload the changed files to GitHub to publish updates.

## Notes
- The weekly plan generator creates a simple editable template, not a personalized training prescription.
- For reliable PWA installation and offline caching, serve the app over HTTPS (GitHub Pages does this).
- External Google Fonts may not load offline; the app falls back to system fonts.
