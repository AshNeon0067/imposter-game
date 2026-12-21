# IMPOSTER — Multiplayer Word Game

A zero-backend, dark-mode social deduction word game built with HTML, CSS, and vanilla JavaScript. Supports **online multiplayer rooms** via PeerJS (WebRTC) and **offline Pass & Play** on a single phone.

## Features
- **Online Rooms & Pass & Play:** Create or join with a 4-letter room code, shareable `?room=CODE` invite link, or play offline on one device with a privacy handoff veil.
- **10 Built-in Word Packs + Custom Pack Manager:** Food, Places, Movies, Objects, Games, Animals, Tech, Music, Professions, Nature, plus multi-pack custom words with JSON import/export saved in `localStorage`.
- **Configurable Rounds & Discussion Timer:** 2–3 hint rounds (40–60s), a dedicated Discussion screen (Off / 60s / 90s / 2m / 3m) with host `+30s` and `Vote Now` controls, tie-breaker rounds, and a 15s Last-Chance Steal guess.
- **Hard Mode & Skip Vote:** Optional toggles to hide the category from the Imposter and allow skipping elimination.
- **Live Room Chat:** Collapsible chat drawer with unread badge, system updates, and quick-reaction pills (`Sus!`, `Wait...`, `Proof?`, etc.).
- **Reliability & PWA:** Persistent rejoin handshake, offline status indicators, exit confirmation modal, duplicate name deduplication, no-repeat word deck, and offline-ready `manifest.json` + `sw.js`.

## Deploy to GitHub Pages
1. Upload `index.html`, `manifest.json`, `sw.js`, `README.md`, and `LICENSE` to your GitHub repository root.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, pick `main` / `/ (root)`, and click **Save**.
4. Open `https://<your-username>.github.io/<repo-name>/`.

## License
MIT
 
 
