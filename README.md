# GMC GLORY BD

## Updated build notes
- Newly self-registered accounts start with **0 credits**. Credits are added only through admin actions or valid coupons.
- Login sessions are stored in `sessions.json` and restored after an application restart.
- Keep the application's data directory on persistent storage. If the hosting provider resets the filesystem on every deploy/restart, the session file will also be lost and users will need to log in again.
- UI theme: high-contrast blue, black, and white with readable button labels and clear hover/focus states.

## Ad placement (added)
- Ad banner 320x50 (key c26e45f5a396e175e6ee524a7245af00) and the social bar script are added to the player-facing pages: `templates/login.html`, `templates/index.html` and `templates/dashboard.html`. The banner sits at the bottom of each page (`id="ad-banner-slot"`).
- `templates/admin.html` is intentionally left without ads.
