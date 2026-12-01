# My SimCity Companion — iPhone web app

This is a Progressive Web App (PWA) starter designed for iPhone. It behaves like an app when added to the Home Screen.

## Included
- Level 32 city dashboard and manual stats
- Screenshot selection and local preview
- Materials inventory
- Production countdowns
- Upgrade/project checklist
- Saves data in the browser on this iPhone
- Offline caching after the first successful load

## Put it online
A PWA needs to be served from an HTTPS website before iPhone can install it to the Home Screen. This folder can be published free using GitHub Pages or another static HTTPS host.

### GitHub Pages (free)
1. Create or sign in to a GitHub account.
2. Create a new public repository, e.g. `simcity-companion`.
3. Upload all files in this folder to the repository root.
4. In repository Settings → Pages, choose deploy from branch `main` and folder `/ (root)`.
5. Wait for the published HTTPS address shown by GitHub Pages.

### Add to iPhone
1. Open the published HTTPS address in Safari (not an in-app browser).
2. Tap Share → Add to Home Screen.
3. Keep “Open as Web App” enabled if shown, then tap Add.

## Notes
- Your city data and selected screenshot are stored locally in Safari on that device. Clearing website data may erase them.
- This starter does not connect to SimCity BuildIt or control the game.
- Screenshot handling currently previews and stores the image. For visible text, use iPhone Photos Live Text to copy it and manually enter values.
- Production timers count down while the page is open; this starter does not send push notifications.
