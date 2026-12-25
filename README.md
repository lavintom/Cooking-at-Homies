# Chef at Homies (iPhone PWA v20)

## What's New in v20
- **Resilient AI Engine (Fixes "Busy" & `Load failed`):**
  - Automatically retries transient HTTP `503` (overloaded/busy), `429` (rate limit), `500`/`502`/`504`, and iOS Safari `Load failed` network drops with exponential backoff.
  - **Automatic Model Fallback Chain:** If your primary model is busy or fails on iOS Safari, the app automatically fails over through `gemini-2.5-flash` and `gemini-4-neon` (and `gemini-4-hydrogen`) before surfacing an error.
  - **Live Status Feedback:** Displays which model is being queried or retried on the button so the UI never appears frozen.
  - **Clean Error Diagnostics:** Translates raw Safari `Load failed` into actionable cause/fix messaging and preserves one-tap fallback to Offline Plan.

## Update Steps
1. Upload all 7 files (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`) to your GitHub repository root, replacing previous files.
2. Wait ~60 seconds for GitHub Pages to redeploy.
3. Open your GitHub Pages URL in Safari and pull down to refresh once so the `v20` Service Worker activates.
