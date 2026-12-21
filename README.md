# All Out Bites

Personal restaurant scorecard. Rate places and dishes 1–10, see rankings by food type and city, keep a want-to-try list, and find restaurants near you.

## Use it
Open the GitHub Pages URL in Safari on your iPhone, then Share → Add to Home Screen. It runs full screen and works offline.

## Features
- **Log a meal:** visit score (1–10, one decimal), dishes with get-again / skip, photo, bill, date, notes.
- **Spots:** sort by Near me (GPS), top score, recent or A–Z; filter by city, cuisine, food type, 7+ only.
- **Search:** searches your own log (names, dishes, notes), then "Find near me" searches real restaurants nearby.
  - Default: OpenStreetMap (free, no key).
  - Optional: add a Google Places API key on the More tab for better results. The key is stored only on your device.
- **Rankings:** top places per food type, filterable by city, plus "been a while" reminders for 8+ places.
- **Want to try:** save tips, then "Log it" when you go.
- **Backup:** export everything (photos included) to a JSON file; restore from the same file.

## Data
Everything is stored on the device in IndexedDB. Nothing is sent anywhere except the nearby-search query and your location (to OpenStreetMap's Overpass API or Google Places). Export a backup now and then: iOS can clear website data.

## Files
- `index.html`: the whole app (HTML, CSS, JS).
- `sw.js`: service worker for offline use.
- `manifest.webmanifest`, `icons/`: Home Screen install.
