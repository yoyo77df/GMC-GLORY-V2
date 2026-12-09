# GMC GLORY BD

## Updated build notes
- Newly self-registered accounts start with **0 credits**. Credits are added only through admin actions or valid coupons.
- Login sessions are stored in `sessions.json` and restored after an application restart.
- Keep the application's data directory on persistent storage. If the hosting provider resets the filesystem on every deploy/restart, the session file will also be lost and users will need to log in again.
- UI theme: high-contrast blue, black, and white with readable button labels and clear hover/focus states.
