# KettlebellPink (32:00 guided workout PWA)

A 1920-second (32:00) guided kettlebell session: 2:50 warm-up, 3 strength rounds (26:24), 2:40 cool-down.

## Files (upload all of them to the same folder)
index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png, favicon.png

## Host on GitHub Pages
1. Create a new public repository (e.g. `kettlebell-pink`) and upload every file above to the repository root.
2. Settings > Pages > Build and deployment > Deploy from a branch > `main` / `(root)` > Save.
3. After a minute your app is at `https://<your-username>.github.io/kettlebell-pink/`.

## Install
- iPhone: open the link in **Safari** > Share > **Add to Home Screen** > Add. Launch it from the pink kettlebell icon.
- Android: open in Chrome > menu > **Install app** (or use the in-app install button).

## Updating
Upload the new files over the old ones and bump the cache name in `sw.js` (`kettlebellpink-v5` → `kettlebellpink-v6`, …) on every release. Phones with the app open then show an "App updated — tap to refresh" toast, so no manual cache clearing is needed.
