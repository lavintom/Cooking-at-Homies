# Chef at Homies (iPhone PWA v6)

## What's New in v6
- **Automatic Photo Analysis:** Uploading a photo in Stage 01 automatically runs Gemini Vision to extract **Marbling**, **Fat Cap / Trim**, **Geometry / Taper**, and **Estimated Thickness**, auto-filling the visual notes and selecting the optimal doneness level without manual typing.
- **Structured Visual Readout:** Displays extracted visual metrics (Marbling, Fat Cap, Geometry) directly beneath the photos. The text box remains available only as an optional override for details invisible to a camera (e.g., blade-tenderized steaks or sourcing).

## Update Steps
1. Upload all 7 files (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`) to your GitHub repository root, replacing previous files.
2. Wait ~60 seconds for GitHub Pages to redeploy.
3. Open your GitHub Pages URL in Safari and pull down to refresh once so the `v6` Service Worker activates.
