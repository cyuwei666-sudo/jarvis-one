# JARVIS ONE — iPhone PWA Prototype

## Included
- `index.html`: responsive iPhone-first assistant prototype
- `manifest.webmanifest`: home-screen app metadata
- `sw.js`: basic offline cache

## Current working features
- Tab navigation: Home / Market / Intel / Tasks / Memory
- Local task list, research-topic list, and user memory via browser localStorage
- Bilingual interface toggle
- Speech playback via browser speechSynthesis when supported
- Speech input via Web Speech API when supported; fallback to iOS keyboard dictation
- Demo market panel clearly marked as non-live

## Important limitations
This is a front-end prototype. It does not yet connect to an AI API, Longbridge, email, calendar, cloud database, or push-notification service. It does not place trades or run background monitoring. Do not enter API keys or sensitive credentials into this prototype.

## Publish from iPhone (GitHub Pages)
1. In Safari, open https://github.com and sign in or create a repository named `jarvis-one`.
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root (use Add file / Upload files).
3. In repository Settings → Pages, choose deploy from branch `main`, folder `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site. Open the generated HTTPS address in Safari.
5. Tap Share → Add to Home Screen → Add.

## Alternative
You can deploy the same three files using a static hosting provider that supports HTTPS. PWA installation and service-worker caching require HTTPS (localhost is the exception).

## Next engineering milestone
Add a secured FastAPI backend with server-side secrets, authenticated user sessions, OpenAI API integration, persistent database, Longbridge data integration, and APNs push notifications. Never put provider API keys in client-side HTML/JavaScript.
