# Chef at Homies (iPhone PWA v18)

## What's New in v18
- **Auto-Clear Weight on Cut/Protein Change:** Switching proteins or cuts now clears the **Weight** field to blank (showing the cut's typical weight as a placeholder instead of auto-filling a hardcoded value like `96 oz`).
- **Safe Empty-Weight Guard:** Brine salt calculations and the top context strip display `--` until you enter the actual weight of your cut, preventing accidental salt miscalculation from default weights.

## Update Steps
1. Upload all 7 files (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`) to your GitHub repository root, replacing previous files.
2. Wait ~60 seconds for GitHub Pages to redeploy.
3. Open your GitHub Pages URL in Safari and pull down to refresh once so the `v18` Service Worker activates.
