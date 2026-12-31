# SaYeM xD Meta — License / Login Repo

- `login.json` — **new login system** (app reads this). Managed by `admin.html` panel.
  - `enabled`: false = bypass (allow all)
  - `users[]`: `{ "id": "XXXX-XXXX-XXXX-XXXX", "name": "...", "exp": 0, "ban": false }` (`exp` = epoch ms, 0 = lifetime)
- `Update.json` — update screen config (updateEnabled / title / message / telegramChannelUrl)
- `Cdani.txt` — legacy (old) format, kept only for backup/migration
- `admin.html` — admin panel (GitHub Pages): https://darkvex143.github.io/SaYeM-xD-Meta/admin.html

App fetches `login.json` from raw.githubusercontent.com with jsDelivr + githack fallbacks.
Telegram: https://t.me/fast_account_updates · Admin: @sevenx2007
