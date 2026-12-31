# SaYeM xD Meta — Device Whitelist

Admin: @sevenx2007 · Channel: https://t.me/fast_account_updates

## Files
- `Cdani.txt` — device whitelist read by the app (raw URL hardcoded in APK)
- `Update.json` — update/notice config read by the app
- `admin.html` — browser admin panel (open locally, paste a GitHub PAT to edit `Cdani.txt`)

## Cdani.txt format
```
KEY_SYSTEM=ON
XXXX-XXXX-XXXX-XXXX # name=User | days=7 | exp=1799... | added=1799...
# BANNED XXXX-XXXX-XXXX-XXXX
```
- `exp=0` or `exp` <= now+... (0 = lifetime). No `exp` token = lifetime.
- `KEY_SYSTEM=OFF` disables all keys.

## Raw URLs (used by APK)
- https://raw.githubusercontent.com/darkvex143/SaYeM-xD-Meta/main/Cdani.txt
- https://raw.githubusercontent.com/darkvex143/SaYeM-xD-Meta/main/Update.json
