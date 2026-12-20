# ClaroBox

**Arabic localization for PC games — one click install & remove.**

`ClaroBox.exe` reads the catalog below, downloads the encrypted localization
package, verifies its SHA-256, decrypts it and installs it into your game.
You can remove the localization at any time and return to the original files.

## Catalog

[`games.json`](games.json)

| Field | Meaning |
|---|---|
| `id` | Unique game id |
| `title` | Game title |
| `creator` | Game developer |
| `version` | Localization package version |
| `size` | Package size in bytes |
| `cover_url` | Cover image |
| `patch_url` | Encrypted package (GitHub Release) |
| `sha256` | SHA-256 of the encrypted package |
| `detect_exe` | Game executable used to detect the install path |
| `status` | `ready` \| `wip` \| `down` |

## Packages

Localization packages use the `.clarobox` extension and are **encrypted**.
They are installed with **ClaroBox.exe** — please do not redistribute them.

## Links

- Telegram (announcements): https://t.me/Claro8ox
- GitHub: https://github.com/ClaroBox
- Buy Me a Coffee: https://ko-fi.com/clarobox

---

© ClaroBox. All rights reserved.
