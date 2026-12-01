# FITFORM v119 — Studio

Static personal training app for GitHub Pages. No build step or external server backend is required. User records are stored in the browser on the device; export a backup before updating or changing website origin.

## Publish / update
1. Extract this ZIP. In the existing FITFORM GitHub repository, replace the published app files with the contents of the archive, keeping `index.html`, `app.js`, `app.css`, `service-worker.js`, `manifest.json`, `.nojekyll` and the `assets` directory at the published root. Preserve any repository-specific configuration you need.
2. In GitHub Pages settings, use the existing publishing source (for a new branch-based deployment, choose the branch and `/ (root)`). Commit and push. Do not change the existing Pages URL if you want to retain browser-local records.
3. Open the published HTTPS URL in Safari, reload, and confirm the app status reports 119.0. On iPhone, use Share > Add to Home Screen if you want the installed experience.
4. Complete RELEASE-CHECKLIST.md before treating the app as production-ready. The supplied GitHub Actions workflow runs the automated test suite, including a real HTTP/offline test in its own environment.

## What's included
All 290 exercise guides have an image reference. Exercise 225 uses the existing forearm-plank starting-position image; a dedicated knee-tap action photo is still outstanding. AI-generated photographs are not professional technique validation. Follow the written instructions and equipment safety cues.

See CHANGELOG.md for the cumulative version history, PHOTO-CATALOG.json for image provenance, and RELEASE-TEST-RESULTS.txt for this release's test output.

## First visit
New visitors see an introduction with links to create a training profile or browse exercises. Existing profiles open the training dashboard. Data is stored locally in the browser, not synchronized between devices. Back up your records before changing the Pages URL, clearing browser data, or switching devices.

For GitHub Free, create a public repository, upload the contents of this folder to its root, then select Settings > Pages > Deploy from a branch, select your branch and / (root), and save. Open the published HTTPS address after deployment. This app needs no server, secrets, or build step.

## UI check
The optional test in `tests/ui119.cjs` requires the Node.js Playwright package and a Chromium browser. Set `CHROMIUM` to the browser executable if it is not installed by Playwright, then run `node tests/ui119.cjs`. It uses simulated browser storage; it does not replace the live HTTPS and offline checks in the release checklist.
