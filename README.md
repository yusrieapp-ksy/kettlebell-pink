# KettlebellPink (guided kettlebell workout PWA)

Three levels, three lengths, your own kettlebells, an interactive routine catalog, and a history log that survives Safari cache clears.

## Files (upload all of them to the same folder)
`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon.png`

## Host on GitHub Pages
1. Create a new public repository named `kettlebell-pink` and upload every file above to the repository root.
2. Settings > Pages > Build and deployment > Deploy from a branch > `main` / `(root)` > Save.
3. After a minute your app is at `https://<your-username>.github.io/kettlebell-pink/`.

## Install
- **iPhone:** open the link in **Safari** > Share > **Add to Home Screen** > Add. Launch it from the pink kettlebell icon.
- **Android:** open in Chrome > menu > **Install app** (or use the in-app install button).

---

## Setup & Routine Catalog (tap the header pill, e.g. `Wed 0/7`, then tap **Catalog**)
Your choices are saved on the device (`kbp_workout_prefs_v1`) and can be changed before a session starts. Reset the session to change them mid-workout.

### Timing Presets (every preset hits its target to the second)

| Preset | Total | Warm-up | Strength circuit | Cool-down |
| :-- | :-- | :-- | :-- | :-- |
| **Quick 15** | `15:00` | `2:00` | 2 rounds × 5:45 (`25s` work / `12s` rest / `24s` water break) | `1:30` |
| **Normal 25** | `25:00` | `2:30` | 3 rounds × 6:50 (`30s` work / `14s` rest / `28s` water break) | `2:00` |
| **Extended 35** | `35:00` | `3:00` | 3 rounds × 9:50 (`45s` work / `18s` rest / `41s` water break) | `2:30` |

### Which Routine Should You Pick? (7 Active Combinations)

* **Quick 15 • Beginner** *(15:00 — 2 rounds • Gear: Chair + Mat)*
  * **You’re up for:** Learning the basics, easing back in, or getting blood flowing on a busy day.
  * **Your 9 Moves:** Two-Hand Kettlebell Deadlift, Goblet Box Squat *(chair)*, Static Split Squat, Two-Hand Bent-Over Row, Two-Hand Horn Press, Glute-Bridge Floor Press, Dead-Stop Hike & Swing, Goblet Side Squat + Overhead Reach, and Suitcase Carry March.

* **Quick 15 • Medium** *(15:00 — 2 rounds • Gear: Mat only)*
  * **You’re up for:** A fast, efficient full-body tune-up when you’re short on time.
  * **Your 9 Moves:** Goblet Squat, Kickstand Deadlift, Reverse Lunge *(Goblet Hold)*, Supported Single-Arm Row *(thigh)*, Single-Arm Strict Overhead Press, Two-Hand Floor Press, Two-Hand Russian Swing, Lateral Lunge + Rack Clean, and Kettlebell Rack March.

* **Quick 15 • Hard** *(15:00 — 2 rounds • Gear: Bench/Couch + Mat)*
  * **You’re up for:** Maximum intensity in 15 minutes flat.
  * **Your 9 Moves:** Goblet Squat, Staggered Deadlift, Bulgarian Split Lunge *(bench)*, 3-Point Single-Arm Row *(bench)*, Kettlebell Shoulder Press, Hollow Rock Chest Press, Kettlebell Swing, Lateral Lunge + Clean & Press, and Oblique Side Bend & Knee March.

* **Normal 25 • Beginner** *(25:00 — 3 rounds • Gear: Chair + Mat)*
  * **You’re up for:** Building real stamina and mastering proper form.
  * **Your 9 Moves:** Same 9 Beginner moves above, plus a **3rd round** that upgrades them to Pause Deadlifts, Chair-Hover Squats, Alternating Split Squats, 2s-Squeeze Rows, Overhead Lockout Presses, Pause Bridge Presses, Faster Dead-Stop Swings, Alternating Side Squats, and Two-Hand Goblet Marches.

* **Normal 25 • Medium** *(25:00 — 3 rounds • Gear: Mat only)*
  * **You’re up for:** Your go-to everyday strength and cardio workout.
  * **Your 9 Moves:** Same 9 Medium moves above, plus a **3rd round** that upgrades them to Slow-Pause Goblet Squats, Bilateral Deadlifts, Alternating Reverse Lunges, Freestanding Alternating Rows, Two-Hand Horn Presses *(mid bell)*, Pause Floor Presses, Final Power Swings, Alternating Lateral Lunge + Cleans *(mid bell)*, and Goblet Marches.

* **Normal 25 • Hard** *(25:00 — 3 rounds • Gear: Bench/Couch + Mat)*
  * **You’re up for:** A serious strength challenge without needing a full half-hour+.
  * **Your 9 Moves:** Same 9 Hard moves above, plus a **3rd round** that upgrades them to 1.5-Pulse Goblet Squats, Bilateral Deadlift + Cleans, Alternating Step-Back Lunge Pass-Arounds, Freestanding Alternating Rows, Two-Hand Horn Presses *(mid bell)*, Hollow Horn / Single-Arm Floor Presses, Final Explosive Swings, Alternating Lateral Lunge + Cleans *(mid bell)*, and Goblet High-Knee Marches.

* **Extended 35 • Hard** *(35:00 — 3 rounds • Gear: Bench/Couch + Mat)*
  * **You’re up for:** Going all-in for peak strength, endurance, and a full cool-down.
  * **Your 9 Moves:** All 9 Hard moves and 3rd-round upgrades above, stretched to long 45-second sets with 41-second water breaks, a 3:00 warm-up, and a 2:30 spinal decompression cool-down. *(Automatically locks Level to **Hard**.)*

### Kettlebell Weight Guide
Choose 1 to 3 weights from `5, 6, 8, 10, 12, 16, 20, 24 kg`. They are sorted automatically into light / mid / heavy tiers:
* **1 Weight** *(e.g., `8 kg`)*: Used for every move—zero bell swaps.
* **2 Weights** *(e.g., `6 kg` & `8 kg`)*: Lighter bell for overhead presses, lateral lunge combos, and cool-down curls; heavier bell for squats, deadlifts, rows, floor presses, swings, and marches.
* **3 Weights** *(e.g., `6 kg`, `8 kg`, `10 kg`)*: Light for overhead moves, mid for hinges/rows/floor presses, heavy for squats, lunges, and swings.

**Stance badges**: unilateral moves show a badge such as `RIGHT FOOT FORWARD`, `STEP LEFT` or `LEFT ARM • RIGHT FOOT FORWARD`. The coach says it before the move, and the animated athlete is mirrored to match.

---

## Progress, Finish Early and History
- Open the **Plan** drawer and tap **Finish Early** (available after `1:00`) to log a shortened session with its real elapsed time.
- **Progress & History** tab: total workouts, minutes trained, active-week streak and a log of every session (date, level, timing, bells, duration, star rating). History is stored in `kbp_history_v3`; an old `kbp_weekly_log_v2` week is migrated automatically on first launch.
- **Backup**: `Export JSON` saves or shares your history; `Import JSON` merges a backup without overwriting anything. Export now and then, because Safari can clear site data.

## Updating
Upload the new files over the old ones (renaming `index_4.html` → `index.html`, `README_4.md` → `README.md`, `sw_4.js` → `sw.js` if hosting on GitHub Pages) and bump the cache name in `sw.js` (`kettlebellpink-v6` -> `kettlebellpink-v7`, ...) on every release. Phones with the app open then show an "App updated — tap to refresh" toast, so no manual cache clearing is needed.