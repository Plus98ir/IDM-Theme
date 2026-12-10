# IDM facts
- On Sadeq's PC IDM has no Run entry; it is started by the browser extension via COM (`IDMan.exe -Embedding`, parent svchost DcomLaunch). IDM's own option "Launch on startup" would add `HKCU\Run\IDMan` = `IDMan.exe /onboot`.
- IDM's tray icon always opens the classic window; IDM Modern needs to be running for its own tray icon.
- Registry: `ToolbarStyle`, `bDkMdAllowed`, `bTbChOnDkMd` under `HKCU\Software\DownloadManager`.
- Updating the installed app quickly: copy `idm-ui/*.js` into `%LOCALAPPDATA%\Programs\IDM Modern\resources\app\` (no asar).
- Re-uploading release assets (`gh release upload --clobber`) does NOT redeploy Pages; run `gh workflow run pages.yml` so `dl/` gets the new files.
