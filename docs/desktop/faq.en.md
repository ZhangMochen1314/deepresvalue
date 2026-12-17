# Desktop FAQ

## Installation

**Q: Windows shows "Windows protected your PC" when I run the installer. Is it broken?**
A: No. The installer is **not code-signed**, so SmartScreen blocks it by default. Click **More info → Run anyway**.
If you would rather verify first, compare the SHA256 as described in the [install guide](./install.en.md).

**Q: My antivirus quarantined the installer.**
A: First confirm the download source and verify the SHA256. An unsigned app may be blocked by antivirus or endpoint security policy; do not disable protection for it. Whether to allow it is a decision for you or your administrator under your local security policy. If the hash does not match, delete the file and download it again.

**Q: Do I need administrator rights?**
A: No. The default install is per-user. Only a few local tasks (installing system-level dependencies) trigger UAC.

**Q: How large is the installer?**
A: The current Windows x64 archive is about 388 MB (it contains a ~389 MB installer with the bundled runtime). The installed app takes about 1.3 GB; allow roughly 3 GB of free disk space.

**Q: Is macOS / Linux supported?**
A: The desktop client supports **Windows 10 / 11 x64** and **macOS 13+ on Apple Silicon (arm64)**. The GitHub Release provides the Windows x64 zip plus the macOS arm64 DMG (primary) and backup ZIP; macOS users should use the **r2 rebuild** — see the [macOS install guide](./install-macos.en.md). Intel Macs and Linux are not currently offered a desktop client; use the web or mini-program surface there.

---

## Launch and Sign-in

**Q: Blank window or endless spinner after launch.**
A: Check in order: (1) can you open `deepresvalue.com` in a browser; (2) disable proxy software and retry; (3) quit and relaunch the app; (4) reboot.
If it persists, send the log files from the app directory to support.

**Q: Sign-in fails.**
A: Desktop shares the same account as the web. Confirm you can sign in through a browser first; if the browser works and desktop does not, the cause is usually local network or proxy policy.

**Q: Can I open multiple windows or instances?**
A: Only one instance runs per user-data directory; launching again focuses the existing window. This prevents two instances from fighting over the same workspace.

---

## Usage

**Q: What is the difference between desktop and web?**
A: UI and features share one source. Only two differences: (1) native window experience (notifications, multitasking); (2) the optional **local execution** capability.
If you do not need local execution, the web is enough.

**Q: Does it run anything on my computer by default?**
A: No. Execution location is chosen per task, and the default is cloud. See [Local Execution & Privacy](./local-execution.en.md).

**Q: Will the Agent read my whole disk?**
A: No. The default tier confines reads and writes to the workspace you chose; paths outside it require the full-access tier that you select explicitly.

**Q: I picked the wrong workspace / want to change it.**
A: Change it in settings. It only changes where future work happens; existing files are not moved or deleted.

**Q: Are locally processed files uploaded?**
A: Not automatically. Only when you upload them, or when the Agent returns an artifact as a deliverable.

**Q: Does it work offline?**
A: No. Platform capability depends on cloud services; offline you can only view already-cached local content.

**Q: Can I leave long tasks running?**
A: Yes. Long tasks run as jobs with progress, output, and stop controls; closing the window does not automatically kill background jobs.

---

## Upgrade and Uninstall

**Q: How do I upgrade?**
A: **There is no auto-update and no in-app updater.** Download the new archive manually from [GitHub Releases](https://github.com/ZhangMochen1314/deepresvalue/releases) or the official download page, verify it, back up your workspace, completely uninstall the old version, then install the new one. **Do not install over the old build.** Sign in again to access cloud sessions and artifacts. See the [install guide](./install.en.md).

**Q: The upgrade failed.**
A: Fully quit the app and back up local data, and confirm the new archive's hash. If leftovers from an old build cause problems, clean up completely as described in the bundled `安装说明.txt` and reinstall; do not repeatedly over-install.

**Q: Will uninstalling delete my files?**
A: Cloud sessions, artifacts and account data are unaffected; sign in again to reach them. Uninstall removes program files and the bundled runtime and may clear local caches, the local file index or app data. **Back up local workspace files beforehand; do not assume uninstall preserves them.**

**Q: Any leftovers after uninstall?**
A: App configuration, caches or local workspace files may remain. Confirm the path and contents first, then decide whether to clean them as described in the bundled `安装说明.txt` and the [install guide](./install.en.md). Do not delete folders whose origin you cannot confirm.

---

## Data and Privacy

**Q: Can the platform see my local files?**
A: It cannot reach anything outside your workspace, and reads/writes inside it depend on the tier you grant. Commands and output of local runs are recorded in the conversation log.

**Q: Are share links safe?**
A: Sharing is **link-level**: anyone with the link can access it. Do not share links to sensitive material.

**Q: Where are sessions and artifacts stored?**
A: Cloud storage, synced with your account. Local files in your workspace are not persistence.

---

**Still stuck?** Search the [documentation hub](../README.md) first; if that does not help, contact us through the official website with: version, operating-system version, reproduction steps, and log files.
