# Chef at Homies (iPhone PWA v22)

## What's New in v22
- **Helium-First Model Routing (No Neon/Carbon Fallback):** Switched the default model to **Gemini Helium** (`gemini-4-helium` with automatic fallback to `gemini-helium` and `gemini-2.5-flash`). Removed `gemini-4-neon` from the automatic fallback chain to minimize token spend and avoid unnecessary frontier-tier reasoning overhead.
- **Auto-Migration:** Existing saved defaults pointing to `gemini-4-hydrogen` or `gemini-4-neon` automatically migrate to Helium on load (unless overridden via Custom Model ID).
- **Updated Helium Spend Rates:** Added Helium pricing to the in-app Monthly Spend Cap circuit breaker.

## Update Steps
1. Upload all 7 files (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`) to your GitHub repository root, replacing previous files.
2. Wait ~60 seconds for GitHub Pages to redeploy.
3. Open your GitHub Pages URL in Safari and pull down to refresh once so the `v22` Service Worker activates.
