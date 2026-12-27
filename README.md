# FC Mobile H2H Tracker

Lifetime head-to-head stats: record, goals scored/conceded charts, top scorer, assists and POTM awards.

## Files
- `index.html`: the app
- `manifest.webmanifest`: install details
- `sw.js`: offline support
- `logo-192.png`, `logo-512.png`: app icons

## Put it on Android
1. Upload all files to the same folder on an HTTPS host (for example, GitHub Pages).
2. Open the address in Chrome.
3. Menu > Add to Home screen > Install.

Opening `index.html` straight from the phone's storage will not install it or work as a full app.

## Test on a computer
`python3 -m http.server 8000`, then open http://localhost:8000

## Data
Matches are stored in that browser on that device. Clearing site data deletes them. They do not sync, and matches logged in the Claude version are not copied over.
