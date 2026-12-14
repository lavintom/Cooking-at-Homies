# Chef at Homies (iPhone PWA v13)

## What's New in v13
- **Automatic Prior-Cook Reset:** Switching to a different protein or cut in Stage 01 automatically clears the prior cook's temperature log, thermal physics chart, AI dynamics, checkpoint schedule, and active method timers.
- **Individual Checkpoint Deletion:** Every logged temperature entry in Stage 04 (**Thermal Physics**) now includes a one-tap `×` button to remove mistyped readings and immediately recalculate thermal velocity, Pull ETA, and the synced Tab 3 countdown.
- **Quick Clear Log Button:** Added a **Clear Log** pill directly in the **Thermal Physics** header alongside the **Reset** button.

## Update Steps
1. Upload all 7 files (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`) to your GitHub repository root, replacing previous files.
2. Wait ~60 seconds for GitHub Pages to redeploy.
3. Open your GitHub Pages URL in Safari and pull down to refresh once so the `v13` Service Worker activates.
