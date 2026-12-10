# Start IDM Modern with Windows, tray only
**Status:** active

- **Decision:** `set-default.ps1` adds `HKCU\...\Run\IDM Modern` = `"IDM Modern.exe" --hidden`. With `--hidden` the app starts in the tray with no window, and starts IDM in the tray (`/onboot`). `-Undo` removes the entry.
- **Why:** Sadeq: "the theme doesn't load with Windows". IDM itself has no Run entry on his PC; it is started by the browser extension (`IDMan.exe -Embedding`), so after a restart only IDM's own tray icon existed and it opened the classic window.
- **Alternatives:** keep it shortcut-only (old decision) — leaves the classic window after every restart.
- **Who asked:** Sadeq, 2026-12-10. Replaces 2026-11-11-no-windows-startup.md.
