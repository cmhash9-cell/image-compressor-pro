IMAGE COMPRESSOR PRO — PWA PROJECT

WHAT YOU GET
- Responsive image compressor website
- Installable Progressive Web App (PWA)
- Offline app shell after the first successful visit
- JPG, PNG and WebP output
- Quality slider, resize controls and aspect-ratio option
- Before/after previews and file-size savings
- Save/download compressed images locally in your browser

IMPORTANT
A PWA must be served from HTTPS or localhost to install and use its service worker.
Opening index.html directly as a file will show the page, but installation/offline mode will not work.

EASIEST LOCAL TEST (COMPUTER)
Option A — Python:
1. Extract this ZIP.
2. Open Terminal/Command Prompt in the extracted project folder.
3. Run: python -m http.server 8000
4. On the same computer, open http://localhost:8000 in Chrome.

Option B — VS Code:
1. Open the project folder in VS Code.
2. Install the "Live Server" extension.
3. Right-click index.html and choose "Open with Live Server".

INSTALL ON ANDROID
For installation on your phone, publish the folder to an HTTPS host:
- GitHub Pages (free for public repositories)
- Netlify (free tier)
- Cloudflare Pages (free tier)

Then:
1. Open your HTTPS website URL in Chrome on Android.
2. Wait for the page to load.
3. Tap Chrome's three-dot menu.
4. Choose "Install app" or "Add to Home screen".
5. Confirm. The app icon will appear on your phone.

GITHUB PAGES QUICK GUIDE
1. Sign in/create a GitHub account.
2. Create a new public repository, e.g. image-compressor-pro.
3. Upload all project files and folders from this ZIP (index.html, manifest.webmanifest, sw.js, icons).
4. Open repository Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select main branch and /(root), then Save.
7. Wait for GitHub Pages to publish; open the HTTPS URL on your Android phone.

NOTES
- Compression happens on the device; selected photos are not sent to a server.
- The service worker caches the app shell. Images selected by the user are not cached.
- PNG is lossless, so the quality slider does not meaningfully reduce PNG file size.
- JPG does not support transparency; transparent areas are filled white.
- Very large images may need substantial memory.
- To update the installed PWA after changing files, update CACHE_NAME in sw.js (for example v2) and redeploy.
