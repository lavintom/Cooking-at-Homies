# Mise & Temp (iPhone PWA v2)

## GitHub Pages Deployment
1. Upload all 7 files (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`) to your GitHub repository root, replacing older files.
2. Wait ~60 seconds for GitHub Pages to redeploy.
3. On iPhone, close and reopen the app (or refresh once in Safari) so the `v2` Service Worker loads.

## Google AI Studio Key Requirements
1. In Google Cloud Console > APIs & Services > Credentials, restrict your API key to **Generative Language API** (`generativelanguage.googleapis.com`). Unrestricted keys are blocked by the Gemini API.
2. Under Application restrictions > Websites, add `https://<your-username>.github.io/*`.
3. Open **Mise & Temp** > tap **API** > paste key > tap **Sync Models from Key** > tap **Save & Test Key**.
