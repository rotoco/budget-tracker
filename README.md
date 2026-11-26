# Budget Tracker PWA

Static files only; no build step.

## Host on GitHub Pages
1. Create a repo and commit these files at the repo root (or in /docs).
2. Settings > Pages > deploy from branch (main, / or /docs).
3. Open https://<user>.github.io/<repo>/ in Chrome or Edge.
4. Click the install icon in the address bar (or menu > Install Monthly Budget Tracker).

## Local test
    uv run python -m http.server 8000
Then open http://localhost:8000 (localhost counts as a secure origin for service workers).

## Updating
Edit files, bump CACHE_VERSION in sw.js, redeploy. Installed apps update on next launch/reload.

## Data
Stored in localStorage, per browser profile and per origin. Clearing site data erases it.
