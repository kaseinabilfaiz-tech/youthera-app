QADAM PWA — deployment notes

1. Upload the CONTENTS of this folder to the ROOT of the existing GitHub repository (the same folder as index.html).
2. Keep the repository name and GitHub Pages URL unchanged for now.
3. Confirm these files are at the repository root:
   index.html
   manifest.json
   service-worker.js
   icons/icon-192.png
   icons/icon-512.png
   icons/icon-maskable-512.png
   icons/apple-touch-icon.png
4. Commit the changes to the main branch and wait for GitHub Pages to deploy.
5. Open https://kaseinabilfaiz-tech.github.io/youthera-app/ and test it.
6. Re-enter that URL in PWABuilder and run the validation again.

The original QADAM visual theme (#08172d and #35e1cd) has been preserved.
The service worker caches the app shell and images for basic offline startup. Dynamic external links still require internet.
