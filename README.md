# Pipe Insulation Calculator — PWA

A tiny offline calculator for pipe blanket length and hard‑ins collar size.
Installs to your phone home screen and works without internet after the first load.

## What you'll do

1. Generate the three PNG icons (one‑time, takes 10 seconds in your browser).
2. Upload the folder to a free GitHub Pages site.
3. Open the URL on your phone and add it to your home screen.

Total time: about 5 minutes.

---

## Step 1 — Generate the icons (one time)

The Android home‑screen install needs real PNG icons. They're not in the folder yet, but a tiny generator page is.

1. Double‑click `generate-icons.html` to open it in your browser.
2. Click **Download all icons**.
3. Three files will land in your Downloads folder:
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
4. Move those three files into this folder (the same folder that contains `index.html`).
5. You can delete `generate-icons.html` afterward — or leave it, it won't hurt anything.

Your folder should now contain:

```
index.html
manifest.json
sw.js
icon.svg
icon-192.png
icon-512.png
apple-touch-icon.png
README.md
```

---

## Step 2 — Put it on GitHub Pages (free, takes ~2 min)

GitHub Pages gives you a free permanent URL like `https://yourname.github.io/pipe-insulation-calc/`. Unlike Netlify Drop, it doesn't expire.

### 2a. Make a GitHub account (skip if you have one)

Go to https://github.com and click **Sign up**. Use any email. Free plan is fine.

### 2b. Create a new repository

1. Click the **+** in the top right → **New repository**.
2. **Repository name:** `pipe-insulation-calc`
3. Make sure **Public** is selected (Pages needs this on the free plan).
4. Leave everything else alone. Don't tick "Add a README".
5. Click **Create repository**.

### 2c. Upload the files

On the empty repo page you'll see a link that says **"uploading an existing file"**. Click it.

1. Drag every file from this folder into the upload box. That should be 8 files: `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `README.md`.
2. Scroll down. In the commit message box leave "Add files via upload" or write whatever you want.
3. Click **Commit changes**.

### 2d. Turn on Pages

1. In the repo, click **Settings** (top right of the repo nav).
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment**:
   - **Source:** "Deploy from a branch"
   - **Branch:** `main` and folder `/ (root)`
4. Click **Save**.
5. Wait about 1 minute. Refresh the Pages settings page. At the top it will say **"Your site is live at https://yourname.github.io/pipe-insulation-calc/"** with a copy button.

That URL is permanent. It won't expire.

---

## Step 3 — Install it on your phone

### iPhone

1. Open the URL in **Safari** (not Chrome — iOS only installs PWAs from Safari).
2. Tap the **Share** icon at the bottom of the screen.
3. Scroll down and tap **Add to Home Screen**.
4. Tap **Add** in the top right.

### Android

1. Open the URL in **Chrome**.
2. Tap the three‑dot menu in the top right.
3. Tap **Install app** (or **Add to Home screen** on older Chrome).
4. Confirm.

The first time the page loads, the service worker caches every file. From that point on the app works with no internet — open it from the home screen any time, with cell service or without.

---

## Updating it later

Edit any file, drag the new version into the repo (GitHub will replace it), and commit. If you change anything important, bump `CACHE_VERSION` in `sw.js` (e.g. `pipe-calc-v1` → `pipe-calc-v2`) so phones grab the new version on next launch.

---

## The math

- **Pipe blanket length** (soft wrap, one wrap around the insulated pipe):
  `length = π × (diameter + 4)`
- **Hard‑ins collar** (rigid collar outer circumference):
  `length = 3 × diameter + 30`

Both round to the nearest 0.25". The raw decimal is shown underneath so you can sanity‑check or add tolerance yourself.

## Troubleshooting

- **"It says my site is live but the URL 404s."** Pages can take a minute or two after the first deploy. Hit refresh, wait, try again.
- **"Add to Home Screen" doesn't appear on Android.** Make sure the three PNG icons are uploaded. Without them Chrome may not recognize it as installable. Re‑run Step 1, re‑upload.
- **App opens in browser, not as an installed app.** On iPhone you have to launch from the home screen icon, not by typing the URL. On Android, after install, the launcher icon opens it in standalone mode.
- **Changes aren't showing up after I updated the files.** Bump `CACHE_VERSION` in `sw.js`. Old caches are sticky by design.
