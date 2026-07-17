# GPF Manager — Progressive Web App (PWA)

This folder is a self-contained, installable web version of GPF Manager. It works
on **iPhone (Safari)** and **any Android phone (Chrome)** from the same link —
no App Store, no Play Store, no APK.

## Important: it needs to be hosted over HTTPS

Phones only allow "Add to Home Screen" install + offline support (the service
worker) for pages served over **https://** (or opened on `localhost` during
testing). You can't just email these files or open `index.html` by double-click
and get the install prompt on a phone — it has to be hosted.

The good news: this is a static site (just these files), so hosting is free
and takes about 2 minutes. Pick one:

### Option A — Netlify Drop (fastest, no account needed to try)
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. You'll get a live `https://something.netlify.app` link instantly — that's
   the link to share/open on the phone.

### Option B — GitHub Pages (free, permanent, good if you already use GitHub)
1. Create a new GitHub repo and upload all files in this folder to it.
2. Repo Settings → Pages → set source to the `main` branch, root folder.
3. GitHub gives you a `https://<username>.github.io/<repo>/` link.

### Option C — Vercel
1. https://vercel.com → New Project → drag/upload this folder (or connect the repo).
2. Deploy — you get a `https://your-project.vercel.app` link.

Any of these work. Use the link they give you for the next step.

## Installing on iPhone
1. Open the hosted link in **Safari** (must be Safari, not Chrome, for the
   install option to appear on iOS).
2. Tap the **Share** icon (square with an arrow) in the toolbar.
3. Tap **"Add to Home Screen"**.
4. It now appears on the home screen as its own app icon, opens full-screen
   (no browser address bar), and works offline after the first load.

## Installing on Android
1. Open the hosted link in **Chrome**.
2. Chrome shows an **"Install app"** banner automatically, or:
   tap the **⋮ menu** → **"Add to Home screen" / "Install app"**.
3. It installs like a normal app icon and opens full-screen.

## What's in this folder
- `index.html` — the app itself
- `manifest.json` — tells the phone the app name, icon, and colors
- `sw.js` — the service worker that caches the app so it works offline
- `icons/` — home screen icons for iOS and Android

## Data note
The app stores all data (users, tracker entries) in the browser's local
storage **on that specific hosted domain**. If you move to a different
hosting URL later, existing installs won't automatically carry old data over
— export important data first if you switch hosts.
