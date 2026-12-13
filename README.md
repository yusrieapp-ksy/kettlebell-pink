# KettlebellPink (guided kettlebell workout PWA)

Three levels, three lengths, your own kettlebells, and a history log that survives Safari cache clears.

## Files (upload all of them to the same folder)
index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png, favicon.png

## Host on GitHub Pages
1. Create a new public repository named `kettlebell-pink` and upload every file above to the repository root.
2. Settings > Pages > Build and deployment > Deploy from a branch > `main` / `(root)` > Save.
3. After a minute your app is at `https://<your-username>.github.io/kettlebell-pink/`.

## Install
- iPhone: open the link in **Safari** > Share > **Add to Home Screen** > Add. Launch it from the pink kettlebell icon.
- Android: open in Chrome > menu > **Install app** (or use the in-app install button).

## Setup (tap the header pill, e.g. `Sun 7/7`)
Your choices are saved on the device (`kbp_workout_prefs_v1`) and can be changed before a session starts. Reset the session to change them mid-workout.

**Timing** (every preset hits its target to the second)

| Preset | Total | Warm-up | Strength circuit | Cool-down |
| :-- | :-- | :-- | :-- | :-- |
| Quick 15 | 15:00 | 2:00 | 2 rounds x 5:45 (25s work / 12s rest / 24s water break) | 1:30 |
| Normal 25 | 25:00 | 2:30 | 3 rounds x 6:50 (30s work / 14s rest / 28s water break) | 2:00 |
| Extended 35 | 35:00 | 3:00 | 3 rounds x 9:50 (45s work / 18s rest / 41s water break) | 2:30 |

**Level** (Quick 15 and Normal 25): Beginner, Medium or Hard. Extended 35 always runs the full Hard routine.

**Kettlebells**: choose 1 to 3 weights from 5, 6, 8, 10, 12, 16, 20, 24 kg. They are sorted into light / mid / heavy: one bell is used for everything (no swap banners), two bells use light for presses, cleans and cool-down curls and the heavier one for the rest, and three bells give each tier its own weight. Bell-swap alerts only appear when the weight really changes.

**Stance badges**: unilateral moves show a badge such as `RIGHT FOOT FORWARD`, `STEP LEFT` or `LEFT ARM • RIGHT FOOT FORWARD`. The coach says it before the move, and the animated athlete is mirrored to match.

## Progress, Finish Early and History
- Open the **Plan** drawer and tap **Finish Early** (available after 1:00) to log a shortened session with its real elapsed time.
- **Progress & History** tab: total workouts, minutes trained, active-week streak and a log of every session (date, level, timing, bells, duration, star rating). History is stored in `kbp_history_v3`; an old `kbp_weekly_log_v2` week is migrated automatically on first launch.
- **Backup**: `Export JSON` saves or shares your history; `Import JSON` merges a backup without overwriting anything. Export now and then, because Safari can clear site data.

## Updating
Upload the new files over the old ones and bump the cache name in `sw.js` (`kettlebellpink-v6` -> `kettlebellpink-v7`, ...) on every release. Phones with the app open then show an "App updated — tap to refresh" toast, so no manual cache clearing is needed.
