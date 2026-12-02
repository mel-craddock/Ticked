# Ticked. — every bill, ticked off

A small iPhone web app for tracking which monthly expenses are paid and how much is left in your account.

## Put it on GitHub Pages

1. On github.com, create a new repository (for example `ticked`).
2. Click **Add file → Upload files** and drag in everything from this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the `icons` folder. Commit.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two your app is live at `https://YOUR-USERNAME.github.io/ticked/`.

## Add it to your iPhone home screen

1. Open the link above in **Safari** (it must be Safari).
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Open Ticked from the home screen icon and sign in.

## How it works

- **Income**: tap the Income tile to enter what came into your account for the month.
- **Expenses**: tap **+** to add one. Tap the square on the left to tick it as paid, or tap the row to edit or delete it.
- **Left in account** = income minus everything ticked as paid. **After all bills** shows what will be left once everything is paid.
- **Months**: use the arrows, swipe the green card, or tap the month name. A new month copies the previous month's list and income (all unticked), so you only set things up once.
- **Back up**: Menu → Back up data saves a file to Files/iCloud. Use Restore to load it on a new phone.

## Good to know

- Your data is saved on your phone only (not on GitHub or any server). The home screen app keeps its own storage, separate from Safari, so do occasional backups.
- The login keeps casual eyes out, but the username and password sit in `index.html`, which anyone can read if your repository is public. Don't reuse that password anywhere important. To change it, edit `USERNAME` / `PASSWORD` near the top of the script in `index.html`.
- After changing the app's files, bump `CACHE = 'ticked-v1'` in `sw.js` (to `v2` etc.) so phones pick up the new version.
