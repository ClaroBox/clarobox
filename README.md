# ClaroBox

**Arabic localization for PC games — one click install & remove.**

`ClaroBox.exe` reads the signed catalog below, downloads the encrypted
localization package, verifies its SHA-256, decrypts it and installs it into
your game. You can remove the localization at any time and return to the
original files.

## Catalog

- [`games.json`](games.json) — the catalog (JSON)
- [`games.json.sig`](games.json.sig) — Ed25519 signature of the exact bytes of
  `games.json`. **The launcher rejects the catalog if this signature is
  missing or invalid.** The public key is embedded in `ClaroBox.exe`.

### Schema (version 2)

| Field | Meaning |
|---|---|
| `schema_version` | Catalog schema version (`2`) |
| `updated_at` | Last catalog update (ISO date) |
| `launcher_latest` | Latest official launcher version |
| `games[].id` | Unique game id |
| `games[].title` | Game title |
| `games[].creator` | Localization author |
| `games[].version` | Localization package version |
| `games[].status` | `done` \| `wip` |
| `games[].size_mb` | Package size in MB |
| `games[].patch_url` | Encrypted package (GitHub Release) |
| `games[].patch_sha256` | SHA-256 of the encrypted package |
| `games[].cover_url` | Cover image |
| `games[].banner_url` | Banner image |
| `games[].detect_exe` | Game executable used to detect the install path |
| `games[].default_paths` | Default install locations to try |
| `games[].patch_files` | Files the package installs into `Runtime\` |

[`version.json`](version.json) — latest launcher version, its official
download URL and SHA-256 (the launcher verifies its own update).

## Packages

Localization packages use the `.clarobox` extension and are **encrypted**.
They are installed with **ClaroBox.exe** — please do not redistribute them.

## Links

- Telegram (announcements): https://t.me/Claro8ox
- GitHub: https://github.com/ClaroBox
- Ko-fi: https://ko-fi.com/clarobox

---

© 2026 ClaroBox — Claro DZ. All rights reserved.
