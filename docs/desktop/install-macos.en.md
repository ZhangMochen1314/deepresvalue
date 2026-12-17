# macOS Desktop Download, Verify & Install (Apple Silicon)

> This page covers the **macOS 13+ · Apple Silicon (arm64) · 0.1.82 unsigned r2 packages**. Intel Mac and universal builds are not currently offered. Windows users: see the [Windows install guide](./install.en.md).

## 1. Download

| Channel | Purpose |
|---------|---------|
| [GitHub Releases v0.1.82](https://github.com/ZhangMochen1314/deepresvalue/releases/tag/v0.1.82) | macOS arm64 unsigned DMG / ZIP, Windows x64 ZIP and the shared `SHA256SUMS.txt` |
| [Release & checksum index](../../RELEASES.md) | Current version, sizes, SHA256 values and release notes |
| [Official download page](https://deepresvalue.com/download) | Official entry point; availability of other platforms follows what the page shows |

macOS files (**use the r2 rebuild**):

- **Primary**: `DeepResValue-0.1.82-macos-arm64-unsigned.dmg` (460,690,627 B) — open it and drag `DeepResValue.app` into Applications.
- **Backup archive**: `DeepResValue-0.1.82-macos-arm64-unsigned.zip` (451,295,046 B) — contains `DeepResValue.app/`, the Chinese and ASCII installation notes and a `SHA256SUMS.txt` for the DMG.

The earlier 2026-12-17 macOS build (SHA256 beginning `734e7982…` / `a8b747a0…`) has been replaced by r2; do not use it.

## 2. Verify (required before installing)

In Terminal, run:

```bash
shasum -a 256 DeepResValue-0.1.82-macos-arm64-unsigned.dmg
shasum -a 256 DeepResValue-0.1.82-macos-arm64-unsigned.zip
```

The output must match these values (hex comparison is case-insensitive):

| File | SHA256 |
|------|--------|
| `DeepResValue-0.1.82-macos-arm64-unsigned.dmg` | `D61E0D0B884F0F1BAD87A1EB5F8A2B5C88630BE90DE76D9CD34C5F0006652F2A` |
| `DeepResValue-0.1.82-macos-arm64-unsigned.zip` | `5E0A2E49493CE7B3CB98D2DE1D89650A04B5282E7C9851F0FEC56453756596A6` |

The same values appear in [RELEASES.md](../../RELEASES.md) and the Release's `SHA256SUMS.txt`. **If a hash does not match, do not open or install it** — delete the file and download again from the official channel.

> The `SHA256SUMS.txt` inside the ZIP verifies the matching DMG (the DMG is not inside the ZIP). The shared outer manifest verifies each downloadable package separately; do not mix the two manifests.

## 3. System Requirements

| Item | Requirement |
|------|-------------|
| OS | macOS 13 or later |
| Architecture | Apple Silicon (M1 or later, arm64); Intel Mac and universal builds are not currently offered |
| Disk | At least 2.5 GB free recommended |
| Network | Required for sign-in, model calls and cloud artifacts |
| Permissions | You must manually allow this unsigned app the first time it opens |

## 4. Before Installing: Back Up and Clean Old Versions

- Quit the old app and back up anything you need from your local workspace.
- If you installed **0.1.69 or earlier**, or a non-r2 0.1.82 build: completely uninstall the old app and clear its app state, caches and old runtime first. Do not install over it. The bundled `安装说明.txt` / `INSTALL.txt` lists the cleanup paths.
- Do not reuse the old sign-in state, caches or runtime; sign in again to reach cloud sessions and artifacts.

## 5. Install

### Option A: DMG (recommended)

1. Verify the DMG, then double-click to open it.
2. Drag **DeepResValue** into Applications.
3. For the first launch, in Applications **right-click DeepResValue → Open**, then confirm **Open**. If macOS still blocks it, use **System Settings → Privacy & Security → Open Anyway**.
4. Sign in with your web account and choose a local working directory.

### Option B: Backup ZIP

1. Verify the ZIP, extract it and copy the included `DeepResValue.app` into Applications (or `~/Applications`).
2. On first launch, use the same right-click → Open flow above.

> No Apple Developer ID is available yet, so the app is **unsigned and not notarized** and Gatekeeper shows "developer cannot be verified". This is expected for an unsigned build, not a corrupted file. **Never run `xattr -dr com.apple.quarantine`, `spctl --master-disable`, or disable Gatekeeper** to bypass the system security check.

## 6. First Launch & Privacy Permissions

1. Start DeepResValue and sign in with your web account.
2. Choose a local **workspace directory**; you can change it in settings later without moving existing files.
3. Nothing runs on your computer by default. Local execution occurs only after you explicitly select it and grant permission in the UI.
4. On macOS 14+, choosing Documents, Desktop or Downloads as your workspace may trigger a system file-access prompt. If declined, re-enable access in **System Settings → Privacy & Security → Files and Folders**.

## 7. Upgrade & Uninstall

- **There is no auto-update and no in-app updater.** For a new version, download it from [GitHub Releases](https://github.com/ZhangMochen1314/deepresvalue/releases) or the official site, verify it, back up your workspace, clean the old version, then install. Do not rely on an over-install.
- Uninstall: quit the app and move DeepResValue from Applications to the Trash. To fully clean an old version, also remove its old app state and caches, but **do not delete your work files**. Final deliverables live in the cloud and are not removed by uninstalling the local app.

## 8. Troubleshooting

| Symptom | What to do |
|---------|------------|
| "Developer cannot be verified" | Verify SHA256 first; you decide whether to right-click → Open or allow it in Privacy & Security. Do not disable Gatekeeper |
| "App is damaged" / cannot open | Confirm the download is complete, the hash matches, and it is the arm64 r2 package. Do not strip quarantine with `xattr`; download and verify again |
| App does not open or crashes | Confirm macOS 13+ and Apple Silicon; quit and relaunch. If it persists, report version, OS version, reproduction steps and logs |
| Hash mismatch | Do not install; delete and fetch again from the official channel |
| Odd behavior after upgrade | Old app state may remain; back up your workspace, clean the old version completely, and install r2 again |

---

Related: [Windows install guide](./install.en.md) · [Local Execution & Privacy](./local-execution.en.md) · [FAQ](./faq.en.md) · [Desktop Overview](./README.md) · [0.1.82 release notes](./release-notes/v0.1.82.md)
