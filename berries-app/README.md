# BERRIES

BERRIES is a guest-first music discovery web app. The current alpha is a browser-based app in `index.html`, designed to work responsively on phones and desktop browsers and to be usable in Fire TV Silk with a compatible remote/browser.

## Run locally
Open `index.html` in a modern browser. Internet access is required for catalogue search and streaming. For PWA installation and service-worker caching, serve this folder over HTTPS.

## Current alpha features
- Guest mode; no BERRIES account or Spotify login required.
- Search the Internet Archive audio catalogue.
- Filters results to catalogue records whose metadata declares Creative Commons BY, BY-SA, CC0, or public-domain licensing.
- Loads an available MP3 file from the selected Internet Archive item for playback.
- Play/pause, previous/next, seek and elapsed/duration display.
- Save favourites in browser local storage.
- Responsive phone/desktop layout and a compact persistent player.
- PWA manifest and a small offline app-shell cache.

## Important limitations
- This is an early web alpha, not a native iOS, Android, or Fire TV package.
- Catalogue availability, metadata accuracy, stream availability and browser playback vary by item. The app filters licence metadata but users should verify the item’s actual licence and attribution requirements before reuse; BERRIES does not own the recordings.
- It does not provide unrestricted access to commercial releases or promise songs by specific mainstream artists.
- Favourites are saved only in the current browser/device. There is no account, cloud sync, shared playlist database, or cross-device QR pairing.
- No Spotify integration, YouTube playback integration, advertising, paid features, or monetization is implemented.
- No production analytics, moderation, privacy policy, or rights-holder takedown workflow is implemented.

## Catalogue source
Internet Archive Advanced Search and item metadata APIs: https://archive.org/developers/

## Next milestones
1. Validate catalogue query/licence filtering and audio playback across target devices.
2. Add playlist creation and persistent local playlists.
3. Improve TV-specific focus/remote navigation.
4. Add error reporting, accessibility checks and privacy/terms pages.
5. Review licensing and legal requirements before public or commercial launch.

Designed and built by Vedant Verma · https://instagram.com/vedantmttkr · https://github.com/vedanthumaiyrr
