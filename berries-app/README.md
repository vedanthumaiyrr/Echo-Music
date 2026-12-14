# BERRIES — repository deployment scaffold

This folder currently contains the PWA metadata and service-worker scaffold only. The complete interactive prototype source is supplied separately in the BERRIES prototype ZIP from this chat; it has not yet been committed into this repository folder.

## Local prototype
1. Download and extract the BERRIES prototype ZIP.
2. Open its `index.html` in a modern browser for a local demo.
3. For PWA installation and service-worker caching, host the extracted folder over HTTPS.
4. For Fire TV, open the hosted page in Silk and test remote navigation on the actual device.

## Scaffold files
- `manifest.webmanifest` — PWA metadata.
- `sw.js` — basic offline shell cache. It expects `index.html`, which must be added alongside it before deployment.

## Prototype limitations
- Demo QR pairing only; no secure authentication or cross-device sync.
- No Spotify OAuth or licensed in-app Spotify playback.
- YouTube opens external search results; no authorized in-app playback.
- No bundled commercial music catalogue or streaming rights.
- Local audio plays in the browser only; it is not uploaded.
- No native Android/iOS/Fire TV packages.
- The artist directory is curated sample data, not a live chart.

Designed & built by Vedant Verma · https://instagram.com/vedantmttkr · https://github.com/vedanthumaiyrr
