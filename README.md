# Neon Coil

An endless neon arcade take on Snake, built for phones. Swipe anywhere to steer, edges wrap around, and quick bites chain a multiplier up to ×8. It installs as a PWA and plays offline.

## Gameplay

- **Swipe** anywhere to turn (keep your finger down and swipe again for quick zig-zags). Keyboard: arrows / WASD, Space to pause, M to mute.
- **Wraparound field**: leave one edge, come back on the opposite side. Only your own tail can kill you.
- **Speed chain**: eat again within 2.6 s to raise the multiplier (max ×8). The bar under the multiplier shows the time left.
- **Food expires** after 7 s; the ring around it counts down.
- **Gold bonus** appears now and then for 5 s and is worth 50 × your multiplier.
- Sound effects (mute button), vibration on supported phones, and a best score saved on the device.

## Project layout

```
index.html              the whole game (HTML, CSS, JS) + PWA hooks
manifest.webmanifest    install metadata (name, icons, fullscreen, portrait)
sw.js                   service worker for offline play
icons/                  app icons (SVG source + PNG sizes, maskable, Apple touch)
vercel.json             headers for the service worker and manifest
```

No build step and no dependencies.

## Run locally

Service workers need `http://localhost` or HTTPS, so serve the folder rather than opening the file:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deploy to Vercel

1. Import this repository at [vercel.com/new](https://vercel.com/new).
2. Framework preset: **Other**. Leave build command and output directory empty.
3. Deploy. Every push to `main` redeploys automatically.

Or from the CLI: `npx vercel --prod`.

## Install on a phone

- **Android / Chrome**: open the site and tap **Install app** on the start screen (or the browser's install prompt).
- **iPhone / iPad (Safari)**: tap **Share → Add to Home Screen**.

## Shipping updates

When you change any file, bump `VERSION` in `sw.js` (e.g. `neon-coil-v2`) so installed copies drop their old cache.
