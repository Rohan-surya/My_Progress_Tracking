MY PROGRESS TRACKER — ANDROID INSTALL PACKAGE

WHAT'S INCLUDED
- index.html: your original tracker with PWA support added
- manifest.webmanifest: install/app display settings
- service-worker.js: offline app-shell caching
- icons/: app icons

IMPORTANT: A local HTML file cannot be installed as a proper PWA from Chrome.
The files in this folder must be hosted on an HTTPS website first.

EASY FREE HOSTING (GitHub Pages)
1. On a computer, sign in to https://github.com/ and create a new PUBLIC repository.
2. Upload every file and folder from this package (upload the contents, not the ZIP itself).
3. In the repository, open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
5. Wait for GitHub Pages to publish. Open the published https://...github.io/... link on your Android phone in Chrome.
6. In Chrome, tap ⋮ → Install app (or Add to Home screen) → Install.

MOVE YOUR EXISTING TRACKER DATA
Your existing local-file tracker and the hosted app use separate browser storage locations.
Before switching, open the old local tracker → Routine → Routines & backup → Backup file (.json).
Keep that JSON backup safe. In the hosted app, open Routine → Routines & backup → Restore from backup file and select the JSON file.
Check that your tasks, history and dues appear before relying on the hosted copy.

NOTES
- Tracker data remains in this browser's local storage; it is not synced to a server.
- Keep periodic JSON backups, especially before clearing browser data or changing phones.
- Excel export still depends on its external XLSX library being available; the tracker itself can work offline after the app shell has been cached, but external features may need internet.
