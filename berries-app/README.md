# BERRIES — interactive web prototype

Responsive browser/PWA prototype for desktop, phones and a Fire TV Silk browser test.

## Run
1. Extract this folder.
2. Open `index.html` in a modern browser for a local demo.
3. For install/PWA caching, host the folder over HTTPS (GitHub Pages or another static host).
4. On Fire TV, open the hosted page in Silk. Remote navigation still needs testing on the actual device.

## Included
- Dark BERRIES interface, responsive layout and fixed player controls.
- Five starter playlist entry points, genre discovery and a curated directory of 100 artists.
- Static artist similarity suggestions.
- Local audio file import/playback in the current browser session.
- Name/region profile saved in this browser.
- QR pairing hand-off preview (demo only).
- Create-playlist interaction (session-only).

## Not production-ready yet
- No real account system, secure QR pairing, database or cross-device sync.
- No Spotify OAuth or licensed in-app Spotify playback.
- YouTube is opened as an external search; no embedded/authorized playback integration.
- No bundled commercial music catalogue or streaming rights. Local audio is not uploaded.
- Playlist creation and local file selections do not persist after the session/page is closed.
- Artist directory is curated sample content, not a live global top-100 ranking.
- Native Android/iOS/Fire TV packages are not included. Fire TV Silk compatibility needs device testing.
- Creator email link is blank until an email address is supplied.

## Files
- `index.html` — app layout
- `styles.css` — styling
- `app.js` — interactions and sample artist data
- `manifest.webmanifest` + `sw.js` — basic PWA metadata/cache

Designed & built by Vedant Verma · https://instagram.com/vedantmttkr · https://github.com/vedanthumaiyrr