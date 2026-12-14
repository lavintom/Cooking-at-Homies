# Chef at Homies (iPhone PWA v15)

## What's New in v15
- **Physics-Calibrated Initial Roast & Indirect Timers:**
  - Replaced linear thickness math with a quadratic thermal-diffusion model (`thickness^1.55`) factored by ambient temperature (`250°F` reverse sear vs `425°F` roast vs `300°F` indirect grill), target internal rise from fridge temp (`40°F`), bone-in thermal mass (`+15%`), and roast weight (`>2 lb`).
  - Anchors both Offline Plans and Gemini AI Chef Plans to realistic indirect/roast durations (e.g., 2.5" bone-in Tomahawk at 250°F ~55–65m; 4 lb Leg of Lamb at 250°F ~95–115m).
- **Minimalist Custom Time Adjuster (Tab 3):**
  - Replaced the 4-button `-5m / -1m / +1m / +5m` clutter on every step with a single compact `±m` button that opens a clean inline custom-minute adjuster (`+` / `-` any number of minutes) for any step timer.

## Update Steps
1. Upload all 7 files (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`) to your GitHub repository root, replacing previous files.
2. Wait ~60 seconds for GitHub Pages to redeploy.
3. Open your GitHub Pages URL in Safari and pull down to refresh once so the `v15` Service Worker activates.
