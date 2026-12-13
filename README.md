# Wolf MFD Releases

Public update channel for Wolf MFD (source updater, v0.1.47+).

- `manifest.json` — latest version, download URL, SHA-256 and size of the
  decoded zip, deletions, dependenciesChanged flag, release notes.
- `releases/wolf-mfd-v<version>.zip.b64` — complete source zip stored as
  base64 text (decoded by the updater, then SHA-256 verified before use).

The zip contains source code only: no `node_modules`, no `.proto`, no
tokens, no personal or game data. Settings and records stay in the local
Electron `userData` folder and are never overwritten by updates.

If `dependenciesChanged` is true, the updater asks for explicit
confirmation before running `npm install` (including install scripts);
without confirmation it does not download or overwrite anything.
