# Luke's Calc (PWA)

An installable, fully offline version of Luke's Calc. Once installed it opens in its own window with its own icon and works with no internet.

## What's in the folder

| File | Job |
|---|---|
| `index.html` | The calculator (your original file plus the PWA hooks) |
| `manifest.webmanifest` | App name, icons, colours, standalone window |
| `sw.js` | Service worker: caches everything so it runs offline |
| `icons/` | App icons (normal, Android maskable, Apple, favicon) |

Keep the folder structure as is. The app can live in a subfolder (for example `/lukes-calc/`) because every path is relative.

## Rule number one: it has to be served over HTTPS

Browsers only install PWAs and run service workers on `https://` or `http://localhost`. If you double-click `index.html` it still works as a normal page, but you get no install and no offline caching.

### Option A: GitHub Pages (recommended)
1. Create a new **public** repo (e.g. `lukes-calc`). Pages on a private repo needs a paid plan.
2. Upload the contents of this folder to the repo root.
3. Go to Settings › Pages › Source: *Deploy from a branch*, then `main` / `root`.
4. After about a minute it's live at `https://<username>.github.io/lukes-calc/`.

### Option B: Netlify Drop (fastest, no Git)
Drag the folder onto https://app.netlify.com/drop. You get an HTTPS URL straight away. Sign up (free) if you want the site to stay up.

### Option C: Localhost only (no hosting)
From inside this folder run `python -m http.server 8000`, open `http://localhost:8000` and install.
After installing, it runs offline without the server. The catch: the app is tied to that exact port, and pushing updates means running the server again.

## Installing

- **Chrome / Edge (Windows, Mac, Linux, Android):** click **Install app** in the calculator's footer, or use the install icon in the address bar.
- **Safari on Mac:** File › Add to Dock.
- **iPhone / iPad:** Safari › Share › Add to Home Screen.

On first launch as a desktop app, the window resizes itself to a tall calculator shape. After that, size it however you like.

## Updating it later

1. Edit `index.html` (or any other file).
2. In `sw.js`, bump `VERSION` (for example `lukescalc-v1` to `lukescalc-v2`). **Skip this and installed copies never pick up the change.**
3. Re-upload. The next time the app is opened it downloads the update in the background and shows "Update downloaded. Reopen to use the new version."

## Things to know

- Memory, variables, matrices, STAT data, settings and the tape are saved per web address. Values stored in the old double-click version do **not** carry over to the hosted one, so you start fresh once.
- Uninstalling the app or clearing site data for that address wipes that saved state.
