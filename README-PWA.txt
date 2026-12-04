FocusFlow PWA edition

Files:
- index.html: existing FocusFlow website with PWA registration
- manifest.json: install/app metadata
- service-worker.js: offline app shell caching
- icons/: install icons

IMPORTANT:
1. Keep all files/folders together. Do not upload only index.html.
2. A service worker does NOT work when opening index.html directly via file://.
3. Upload the contents of this folder to an HTTPS host (for example GitHub Pages).
4. Open the HTTPS link in Chrome, load it once while online, then install it.
5. Test offline after the first successful online load.
6. Existing FocusFlow data is stored locally in each browser. It does not automatically sync between PC and phone. Export/import JSON backup to transfer data.
7. For future code updates, upload the changed files. If changing cached files, increment CACHE_NAME in service-worker.js (for example focusflow-pwa-v2) so devices receive the new version.
