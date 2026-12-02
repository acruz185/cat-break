# cat-break: Specification

## 1. Purpose

People who work at a computer forget to take breaks. cat-break is a desktop
app that interrupts gently and with some charm. After a set amount of work
time, a pixel-art cat walks onto the screen and asks you to take a break. The
goal is for a break to feel like a small, pleasant moment rather than a nagging
pop-up.

## 2. Users

- Students and desk workers who spend long stretches at a computer.
- Main platform: Windows 11 (the development machine). Electron also runs on
  macOS and Linux, but those haven't been tested.

## 3. User flow

```
work ──(interval passes)──▶ screen fades to pastel tint
                             cat walks in from the left
                             "It's been N minutes! Time for a break?"
                                   │
                ┌──────────────────┴──────────────────┐
           "Yes, nap time"                        "Not now"
                │                                      │
     cat curls up and sleeps            one random mini task:
     nap countdown (default 5 min)      • breathing (4 slow breaths)
     user walks away                    • 20-20-20 eye rest (20 s)
                │                       • stretch (Done unlocks after 15 s)
     "Welcome back!" [Back to work]                    │
                └──────────────────┬───────────────────┘
                     cat walks off, tint fades out
                     timer restarts
```

**Emergency skip:** at any point in a break, holding **Esc** for 3 seconds
ends the break right away. A progress bar in the bottom-right corner fills
while you hold, and letting go early cancels it.

## 4. Features

### 4.1 Implemented

| ID  | Feature | Details |
|-----|---------|---------|
| F1  | Break timer | Runs in the main process. It restarts when a break ends and when the interval setting changes. |
| F2  | Full-screen overlay | Transparent, frameless, always-on-top window covering the primary display. Hidden between breaks. |
| F3  | Pastel tint | Fades in over 1.5 s. Presets are pink, blue, purple and green, plus any custom hex color, all drawn at 55% opacity. |
| F4  | Cat character | 32×32 pixel sprites drawn at 4× with crisp pixels. Animations: `walk`, `sit`, `sleep`. |
| F5  | Yes → nap | The cat plays its sleep animation with "z z Z" and a countdown, then welcomes you back. |
| F6  | No → mini task | Picks breathing, eye rest or stretch at random. |
| F7  | Emergency skip | Hold Esc for 3 s. It works at every step, and a crash during a break also exits cleanly. |
| F8  | Cat breeds | One drawing is recolored by palette swap into orange tabby, tuxedo, gray, black, white or calico. A "Surprise me" option picks a random breed each break. |
| F9  | Settings window | Break interval (1–240 min), nap length (1–30 min), tint and breed, with live breed previews. "Save & try a break" saves and starts a break right away. Opens when the app launches. |
| F10 | Tray icon | Menu: Take a break now, Settings…, Quit. Double-clicking opens Settings. |
| F11 | Settings stored on disk | `settings.json` in Electron's user-data folder (`%APPDATA%\cat-break` on Windows). Values are checked and clamped in the main process. |
| F12 | Dev mode | `npm run dev` makes breaks come every 15 s and naps last 15 s. |
| F13 | Placeholder art | A cat drawn in code is used until PNG sprites exist in `assets/`. |

### 4.2 Not started yet

- **Hand-drawn sprites** in Piskel to replace the placeholder (see
  `docs/ART_GUIDE.md`): `cat-sit.png`, `cat-sleep.png`, `cat-walk.png`.
- A real tray/app icon file, and a packaged installer.

### 4.3 Decided against (non-goals)

- **Detecting when the user is away.** The timer counts wall-clock time whether
  or not you're at the computer.
- **Pushback.** The cat never insists or gets stricter after repeated "Not now".
- **Multiple monitors.** The overlay covers only the primary display.
- No accounts, network access or analytics.

## 5. Breed recoloring

Sprites are drawn using a fixed 7-color **template palette** (the orange
tabby). When the sprites load, each pixel whose RGB exactly matches a template
color is replaced with the breed's color for that slot. Pixels in any other
color are left unchanged.

| Slot      | Template  | Used for |
|-----------|-----------|----------|
| outline   | `#4a3228` | outline, pupils, closed eyes |
| fur       | `#f0a35e` | main body |
| furShadow | `#d9873f` | shaded side, far legs, tail |
| patches   | `#c46a2b` | stripes/spots (set equal to `fur` to hide them) |
| chest     | `#fbe3c4` | belly, muzzle, paws |
| nose      | `#f7b2c4` | nose, inner ears |
| eye       | `#6b8f3a` | eyes |

Breeds are defined in `src/theme.js` (`BREEDS`). Adding an entry there makes it
appear in Settings without any other change.

## 6. Sprite format

- One PNG per animation in `assets/`: `cat-walk.png`, `cat-sit.png`, `cat-sleep.png`.
- All frames are 32×32 in a single row, with the cat facing right on a transparent background.
- The frame count comes from the image width (width ÷ 32).
- Playback speed: walk 8 fps, sit 2 fps, sleep 1 fps.
- Every animation uses the same baseline (about row 27–28) so the cat doesn't
  jump when it switches animations.

## 7. Architecture

```
main.js (Electron main process)
  ├─ timer, tray, settings.json read/write, input validation
  ├─ overlay BrowserWindow  ── src/overlay.html/.css/.js
  └─ settings BrowserWindow ── src/settings.html/.css/.js
preload.js       contextBridge → window.catBreak (the only API the pages can use)
src/theme.js     tint colors, breed palettes (shared by both pages)
src/sprites.js   CatSprite: loads sprites, recolors them, animates them on a <canvas>
scripts/launch.js  starts Electron with ELECTRON_RUN_AS_NODE removed
```

Messages between the main process and the pages:

| Channel | Direction | Purpose |
|---------|-----------|---------|
| `start-break` | main → overlay | `{ minutesWorked, napMinutes, color, breed }` |
| `break-finished` | overlay → main | Hide the overlay and restart the timer |
| `load-sprite` | page → main | Returns a `data:` URL for `assets/cat-<name>.png`, or `null`. Only `walk`, `sit` and `sleep` are allowed. |
| `get-settings` / `save-settings` | settings → main | Read and write settings. The main process validates them. |
| `preview-break` | settings → main | Start a break now |

Security: the pages have no direct access to Node, a content security policy
of `default-src 'self'` applies, and the sprite loader only reads its three
known filenames.

## 8. Acceptance criteria

1. `npm install && npm run dev` opens the settings window and shows a tray icon.
2. About 15 s later, the tint fades in and the cat walks to the center and asks
   the question.
3. **Yes** shows the sleeping cat with a countdown, then "Welcome back!". After
   **Back to work**, the cat leaves and the overlay disappears.
4. **Not now** shows one of the three mini tasks. When it finishes, the cat
   leaves.
5. Holding Esc for 3 s ends the break at any step. Releasing sooner does not.
6. Changing the tint, breed or interval in Settings and saving affects the next
   break. Settings are kept after restarting the app.
7. Exported PNGs dropped into `assets/` replace the placeholder after a
   restart, and breed recoloring applies to them.
