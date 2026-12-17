# Desktop Download, Verify & Install (Windows x64)

> This page covers the **Windows x64 · 0.1.82 unsigned archive**. The GitHub Releases in this repository currently host only the Windows x64 archive. For macOS, follow the [official download page](https://deepresvalue.com/download).

## 1. Download

| Channel | Purpose |
|---------|---------|
| [GitHub Releases](https://github.com/ZhangMochen1314/deepresvalue/releases/tag/v0.1.82) | Download `DeepResValue-0.1.82-win64-unsigned.zip` and `SHA256SUMS.txt` |
| [Release & checksum index](../../RELEASES.md) | Current public version, size, SHA256 and release notes |
| [Official download page](https://deepresvalue.com/download) | Official entry point and availability of other published platforms; follow what the page shows |

File: `DeepResValue-0.1.82-win64-unsigned.zip` (388,060,142 B). The zip contains the installer, `安装说明.txt` (installation notes) and an inner `SHA256SUMS.txt` for the extracted files.

> Verify before extracting or running. Download only from official channels, not from third-party mirrors.

## 2. Verify (required before installing)

In the download folder, open PowerShell:

```powershell
Get-FileHash .\DeepResValue-0.1.82-win64-unsigned.zip -Algorithm SHA256
```

The output must match this value (case-insensitive):

`F42B7A92AD09E2298E64117A7E04CD9578B0889247328475B78070A729C59B66`

If it does not match, **do not extract or run it** — delete it and download again. The same archive checksum is listed in [RELEASES.md](../../RELEASES.md) and in the Release's `SHA256SUMS.txt`.

Optionally verify the extracted installer as well:

```powershell
Get-FileHash .\DeepResValue-0.1.82-setup.exe -Algorithm SHA256
```

It should be `F79A0F55195E08EE9FA3B0009BD8F7D7CF3960F48FAC4259314658D5D424258C`, matching the installer line inside the bundled `SHA256SUMS.txt`.

## 3. System Requirements

| Item | Requirement |
|------|-------------|
| OS | Windows 10 / Windows 11, 64-bit |
| Architecture | x64 (Intel / AMD); x64 emulation on Windows on ARM has not been verified |
| Memory | 8 GB recommended (4 GB minimum) |
| Disk | ~1.3 GB installed; allow about 3 GB of free space |
| Network | Required; `deepresvalue.com` must be reachable |
| Privileges | Standard user (per-user installation, no administrator needed) |

## 4. Before Installing: Back Up and Remove Old Versions Completely

**Do not install 0.1.82 over an older build.** An over-install may leave old runtime files, caches and UI assets behind, producing a mixed "new version number, old interface" state or old defects.

1. Quit the old app and back up your local workspace files and any local data you need.
2. Uninstall the old DeepResValue via Windows **Settings → Apps → Installed apps**, and wait for it to finish.
3. Confirm the old app has exited and its old installation folder is no longer in use. If you used a custom location or leftovers remain, follow sections 1–2 of the bundled `安装说明.txt` to clean them completely before continuing.

> Keep final deliverables in cloud sessions/artifacts. Uninstalling may affect local caches, indexes or application data; do not rely on uninstall to preserve local files.

## 5. Install

1. Extract the whole zip into an empty folder (do not run the exe directly from a zip preview).
2. Run `DeepResValue-0.1.82-setup.exe`.
3. **SmartScreen prompt**: the installer is **not code-signed**, so Windows shows "Windows protected your PC" and publisher "Unknown publisher". After you verify the SHA256, you decide whether to click **More info → Run anyway**. This is expected for an unsigned build, not a corrupted installer.
4. Follow the installer. The default is a per-user install under `%LOCALAPPDATA%\Programs\DeepResValue`; no administrator rights are required.
5. When setup completes, start DeepResValue from the Start menu or desktop shortcut and sign in with the same account you use on the web.

> The platform will never ask you to turn off Microsoft Defender/SmartScreen, strip the "downloaded from the Internet" marker, or bypass UAC, and it does not use a self-signed certificate to pose as a signed build. If your organization's security policy blocks the app, ask your administrator to decide whether to allow it.

## 6. First Launch

1. Start DeepResValue and sign in with your web account.
2. Choose a **workspace directory** — the default working directory for local execution and where local files live. You can change it in settings later; changing it does not move existing files.
3. Nothing runs on your computer by default. Local execution happens only after you explicitly select it and grant permission in the UI.

## 7. Upgrade

- **There is no auto-update and no in-app updater.** The client does not silently download or install new versions.
- When a new version is published, download the new archive manually from [GitHub Releases](https://github.com/ZhangMochen1314/deepresvalue/releases) or the official download page.
- Verify it, back up your workspace, completely uninstall the old version, then install the new one. **Do not install over the old build** and do not reuse the old runtime, cache or sign-in state. Sign in again to reach cloud sessions and artifacts.

## 8. Uninstall

- Uninstall DeepResValue from Windows **Settings → Apps → Installed apps**, or run the uninstaller in its installation folder.
- Uninstall removes program files and the bundled runtime and may clear local caches and the local file index. **Back up local workspace files beforehand; do not assume they survive uninstall.**
- Cloud sessions, final artifacts and account data are unaffected by uninstalling the desktop app; sign in again to continue.
- If local app configuration remains, clean it manually only after confirming the path. For a custom installation folder, first confirm it contains only DeepResValue.

## 9. Common Installation Issues

| Symptom | What to do |
|---------|------------|
| SmartScreen blocks the installer | Verify SHA256 first; once it matches, you decide whether to use "More info → Run anyway" |
| Antivirus flags/quarantines it | Unsigned builds may be blocked by endpoint policy; confirm the source and SHA256. Do not disable protection; contact your administrator if needed |
| Extraction or install fails midway | Check disk space and permissions, close programs using the folder and retry |
| Blank window / endless loading | Check that `deepresvalue.com` and your proxy settings work; restart the app; see the [FAQ](./faq.en.md) |
| Hash mismatch | Do not install; delete the download and fetch it again from the official channel |
| New version looks unchanged or behaves oddly | Old files from an over-install may remain; back up, remove completely, and reinstall as described here |

The bundled `安装说明.txt` contains the detailed manual/agent installation steps and checklist. If this page and the bundled notes differ, the notes shipped with that version take precedence.

---

Related: [Local Execution & Privacy](./local-execution.en.md) · [FAQ](./faq.en.md) · [Desktop Overview](./README.md) · [0.1.82 release notes](./release-notes/v0.1.82.md)
