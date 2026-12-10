# IDM-Theme — CLAUDE.md
_Updated 2026-12-10_

Unofficial dark look for Internet Download Manager. Repo: github.com/Plus98ir/IDM-Theme (public). Page: https://corenetbase.com/IDM-Theme/ (GitHub Pages from `/docs`).

## Key facts
- Two parts: `idm-ui/` = IDM Modern, a separate Electron app (reads `HKCU\Software\DownloadManager`, hands downloads to `IDMan.exe /d`, `/s`); `UIUXMonster-Dark/` = toolbar theme (`.tbi` v=3 + 6 BMP strips, 12 icons) for IDM's own window.
- IDM has no skin engine: inside IDM only the toolbar + its built-in dark mode can change. Don't patch `IDMan.exe` (signed, updates overwrite it).
- IDM registry flags: `ToolbarStyle` = selected toolbar name, `bDkMdAllowed` = dark mode, `bTbChOnDkMd` = toolbar change on dark mode.
- Branding: app is "IDM Modern" with an "Unofficial" badge + Tonec disclaimer. Never call it "Internet Download Manager 10.36" (no such version — came from a UIUXMonster concept mockup).
- Window buttons are Windows-style (minimize · maximize/restore · close, right side, 46px, close hover #C42B1C) — Sadeq asked for this instead of macOS dots.
- `build.ps1` → `release/IDM-Modern-win-x64.zip` (electron dist renamed to `IDM Modern.exe`, app in `resources/app`, ~150 MB) + `UIUXMonster-Dark-Toolbar.zip`. Upload both to a GitHub release. Publishing the release redeploys the page (`.github/workflows/pages.yml`, Pages build_type=workflow since 2026-11-15), which copies the latest release into `dl/`; page links `dl/<name>`, README links `https://corenetbase.com/IDM-Theme/dl/<name>`. Never link github.com/…/releases/download: release-assets.githubusercontent.com is blocked in Iran without VPN.
- `set-default.ps1` (shipped inside the app zip): installs to `%LOCALAPPDATA%\Programs\IDM Modern`, retargets "Internet Download Manager*.lnk" (Desktop/Start/taskbar, user + common) from IDMan.exe to IDM Modern, adds "IDM Classic"; `-Undo` reverts. It also adds `HKCU\...\Run\IDM Modern` = `"IDM Modern.exe" --hidden` (start with Windows, tray only — docs/decisions/2026-12-10-start-with-windows-tray.md; replaces the old 'not on startup' rule). App is single-instance and runs `IDMan.exe /onboot` (tray) if IDM isn't running. IDM's own tray icon always opens the classic window, so IDM Modern has its own tray icon (IDM's icon via `app.getFileIcon`), ✕ hides to tray, Exit quits; set-default sets Win11 `HKCU\Control Panel\NotifyIconSettings\*\IsPromoted` = 0 for IDMan.exe, 1 for IDM Modern.exe.
- The VS Code terminal sets `ELECTRON_RUN_AS_NODE`; clear it before launching electron.exe.
- Screenshots/cover use demo data (scratch preload), never the real registry list (private download history).

## Working rules (all projects)
- Every page full width — no narrow centered container; cap only media that would blur or overflow.
- All script/CLI output in English; end-user pages bilingual FA + EN with a language switch, dark, modern, mobile-ready.
- Tools must be universal — never hard-code Sadeq's own servers into shipped code.
- Be smart: build, don't ask how. Ask only before destructive actions.
- Never bump a version number without asking.
- Don't send a README unless asked.
- Short on time/tokens — get it right the first time; test before handing over.
