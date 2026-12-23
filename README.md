# Chef at Homies (iPhone PWA v19)

## What's New in v19
- **Auto-Clear Thickness on Protein/Cut Change:** Switching proteins or cuts now clears **Thickness (in)** to blank (displaying the cut's typical thickness as a placeholder, e.g., `e.g. 1.5`) alongside **Weight**, rather than auto-filling a hardcoded value.
- **Safe Empty-Thickness Fallbacks:** Thermal physics, carryover, rest time, dry-brine duration, and checkpoint cadence fall back safely to the selected cut's baseline thickness whenever the Thickness input is left blank.

## Update Steps
1. Upload all 7 files (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`) to your GitHub repository root, replacing previous files.
2. Wait ~60 seconds for GitHub Pages to redeploy.
3. Open your GitHub Pages URL in Safari and pull down to refresh once so the `v19` Service Worker activates.
