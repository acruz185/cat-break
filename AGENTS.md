# AGENTS.md

Instructions for AI coding agents (and humans) working in this repo.
SPEC.md describes what the app should do, and README.md covers how to run it.

## Project

cat-break is an Electron desktop app in plain JavaScript, HTML and CSS. There
is no framework, bundler or build step. A pixel cat walks onto a transparent
full-screen overlay to remind the user to take breaks.

## Commands

```sh
npm install
npm run dev     # breaks every 15 s, naps 15 s — use this for manual testing
npm start       # normal timing from saved settings
```

- Always start the app through the npm scripts, never with `electron .`
  directly. VS Code terminals set `ELECTRON_RUN_AS_NODE=1`, which makes Electron
  run as plain Node, so `ipcMain` and `app` come back undefined.
  `scripts/launch.js` removes that variable before starting Electron.
- There's no test suite yet. Check that the JS parses with
  `node --check <file>`, then test by hand with `npm run dev`, using the
  acceptance criteria in SPEC.md §8.
- The overlay covers the whole screen and stays on top. Before launching the
  app on someone's machine, tell them that, and that holding Esc for 3 s
  dismisses a break.

## Layout

| Path | Role |
|------|------|
| `main.js` | Main process: timer, tray, windows, settings storage, IPC handlers |
| `preload.js` | The only bridge to the pages (`window.catBreak`). Add new IPC here. |
| `src/overlay.*` | Break screen and how a break runs from start to end |
| `src/settings.*` | Settings window |
| `src/theme.js` | `TINTS`, `BREEDS`, `TEMPLATE` palette (shared by both pages) |
| `src/sprites.js` | `CatSprite`: loads sprites, recolors them, animates them, plus the placeholder art |
| `assets/` | Exported sprite PNGs (`cat-walk.png`, `cat-sit.png`, `cat-sleep.png`) |
| `art/` | Editable `.piskel` files and `cat-template.gpl` |
| `docs/ART_GUIDE.md` | How to draw sprites |

## Rules

- **Security.** Keep `contextIsolation` on (the Electron default) and never
  enable `nodeIntegration`. Pages talk to the main process only through
  `preload.js`. Any file reading happens in the main process from a fixed list
  of allowed names (see `load-sprite`). Check every value coming from a page in
  `sanitize()` in `main.js`.
- **CSP.** The pages use `default-src 'self'`, so there are no inline scripts
  or `style="..."` attributes. Set styles from JS (`el.style.x = ...`) or in CSS
  files. Load images as `data:` URLs from the main process.
- **Skipping a break.** Every wait, animation or click a break waits on must be
  skippable: use `wait()`, `walkTo()`, `say()` or `abortable()` in
  `overlay.js`, not a plain `setTimeout` or a bare promise. Otherwise holding
  Esc cannot end the break at that step.
- **Hold duration.** `SKIP_HOLD_MS` in `overlay.js` must match the `3s`
  transition on `#skip-hint.holding #skip-bar` in `overlay.css`.
- **Palette.** Breed recoloring matches template colors exactly. Don't change
  the `TEMPLATE` (orange tabby) hex values in `theme.js` without also updating
  `art/cat-template.gpl`, `docs/ART_GUIDE.md` and SPEC.md §5, because existing
  sprites would stop recoloring. To add a breed, add an entry to `BREEDS`.
- **Sprites.** Frames are 32×32 in one row, facing right. The frame count
  comes from the image width, so don't hard-code frame counts for real art.
  Keep the canvas `image-rendering: pixelated` and `imageSmoothingEnabled = false`.
- **Settings.** Add a new setting in four places: `DEFAULTS` and `sanitize()`
  in `main.js`, the form in `settings.html`/`settings.js`, and the
  `start-break` payload if the overlay needs it.
- **Out of scope** (see SPEC.md §4.3). Don't add detection of when the user is
  away, a cat that pushes back on "Not now", networking or analytics unless the
  owner asks.

## Style

- Plain modern JavaScript (CommonJS in the main process, globals loaded with
  `<script>` tags in pages), 2-space indentation, single quotes, semicolons.
- Short comments explaining *why*, not *what*.
- Keep it simple enough for a student project: no new dependencies unless
  there is a clear reason.

## Git

- Work on a branch and open a PR into `main`.
- Commit messages: a short imperative subject ("Add …", "Fix …") and a body
  explaining why.
