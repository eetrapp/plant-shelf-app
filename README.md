# My Plant Shelf

A plant care app that runs on your phone without Claude. Your plants are saved on the phone itself, it works without internet, and it can be added to your home screen like a normal app.

## Put it on GitHub Pages (one time, about 10 minutes)

1. Sign in at github.com (or create a free account).
2. Tap **+** (top right) then **New repository**. Name it `plants`, choose **Public**, and tap **Create repository**.
3. On the new page, tap **uploading an existing file**. Add all of these files: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `README.md`. Tap **Commit changes**.
4. Go to **Settings** then **Pages**. Under "Branch", pick **main** and **/ (root)**, then **Save**.
5. Wait a minute or two and refresh. Your app's address appears at the top, like `https://YOUR-NAME.github.io/plants/`.

## Add it to your home screen

- **iPhone:** open the address in Safari, tap the Share button, then **Add to Home Screen**.
- **Android:** open it in Chrome, tap the three dots, then **Add to Home screen** (or **Install app**).

Always open the app from the home screen icon, so you use the same saved plants every time.

## Backups

Your plants live only on your phone. Scroll to the bottom of the app and tap **Save a backup** every couple of weeks, and keep the file in iCloud Drive, Google Drive or an email to yourself. On a new phone, tap **Restore from a backup** and pick that file. The app shows a "Time to back up" badge when it has been a while.

## Changing the app later

Edit the files on GitHub. When you do, change `plantshelf-v1` in `sw.js` to `plantshelf-v2` (and so on) so phones pick up the new version. It shows up the second time you open the app.
