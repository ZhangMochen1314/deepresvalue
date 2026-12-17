# macOS 桌面端下载、校验与安装（Apple Silicon）

> 本页适用于 **macOS 13 及以上、Apple Silicon（arm64）· 0.1.82 未签名 r2 包**。当前不提供 Intel Mac 或 universal 包；Windows 用户见 [Windows 安装文档](./install.zh.md)。

## 1. 下载

| 渠道 | 用途 |
|------|------|
| [GitHub Releases v0.1.82](https://github.com/ZhangMochen1314/deepresvalue/releases/tag/v0.1.82) | 下载 macOS arm64 未签名 DMG / ZIP、Windows x64 ZIP 与统一校验文件 `SHA256SUMS.txt` |
| [版本与校验索引](../../RELEASES.md) | 当前公开版本、全部文件大小、SHA256 与发布说明 |
| [官网下载页](https://deepresvalue.com/download) | 官方获取入口；其他平台状态以页面实际显示为准 |

macOS 文件（**请使用 r2 修正包**）：

- **主下载**：`DeepResValue-0.1.82-macos-arm64-unsigned.dmg`（460,690,627 B）——打开后把 `DeepResValue.app` 拖入「应用程序」。
- **备用压缩包**：`DeepResValue-0.1.82-macos-arm64-unsigned.zip`（451,295,046 B）——内含 `DeepResValue.app/`、中文与 ASCII 安装说明及校验 DMG 的 `SHA256SUMS.txt`。

2026-12-17 的旧 macOS 构建（SHA256 以 `734e7982…` / `a8b747a0…` 开头）已被 r2 替代，请勿再使用。

## 2. 校验（安装前必做）

在终端中校验你下载的文件：

```bash
shasum -a 256 DeepResValue-0.1.82-macos-arm64-unsigned.dmg
shasum -a 256 DeepResValue-0.1.82-macos-arm64-unsigned.zip
```

把输出与下表**逐字一致**（十六进制不区分大小写）：

| 文件 | SHA256 |
|------|--------|
| `DeepResValue-0.1.82-macos-arm64-unsigned.dmg` | `D61E0D0B884F0F1BAD87A1EB5F8A2B5C88630BE90DE76D9CD34C5F0006652F2A` |
| `DeepResValue-0.1.82-macos-arm64-unsigned.zip` | `5E0A2E49493CE7B3CB98D2DE1D89650A04B5282E7C9851F0FEC56453756596A6` |

同一组值也列在 [RELEASES.md](../../RELEASES.md) 与 Release 的 `SHA256SUMS.txt` 中。**哈希不一致就不要打开或安装**，删除文件后从官方入口重新下载。

> ZIP 内的 `SHA256SUMS.txt` 校验的是配套 DMG；DMG 不在 ZIP 内。外层统一清单分别校验三个可下载包，不要混用两套对象。

## 3. 系统要求

| 项 | 要求 |
|----|------|
| 系统 | macOS 13 或更高 |
| 架构 | Apple Silicon（M1 及以后，arm64）；Intel Mac 与 universal 暂不提供 |
| 磁盘 | 建议至少 2.5 GB 可用空间 |
| 网络 | 登录、模型调用与云端产物需要联网 |
| 权限 | 首次打开未签名应用需要你在系统弹窗中自行放行一次 |

## 4. 安装前：备份并清理旧版本

- 先退出旧应用，备份本机工作区中需要保留的文件。
- 如装过 **0.1.69 及更早版本**，或旧的非 r2 0.1.82 构建：请先彻底卸载旧应用并清理其应用状态、缓存与旧运行时，不要直接覆盖安装；具体清理清单见压缩包内 `安装说明.txt`。
- 不要复用旧版登录态、缓存或运行时；重新登录即可访问云端会话与产物。

## 5. 安装

### 方式 A：DMG（推荐）

1. 校验 DMG 后双击打开。
2. 把 **DeepResValue** 拖进「应用程序」。
3. 第一次启动时在「应用程序」里 **右键 DeepResValue → 打开**，在弹窗中再确认「打开」；若系统仍拦截，可到「系统设置 → 隐私与安全性」底部选择「仍要打开」。
4. 启动后用网页端同一账号登录，选择本机工作目录。

### 方式 B：备用 ZIP

1. 校验 ZIP 后解压，将其中的 `DeepResValue.app` 复制到「应用程序」（当前用户目录 `~/Applications` 也可）。
2. 首次启动同样按上面的右键「打开」流程放行。

> 未取得 Apple Developer ID，安装包**未签名、未公证**，Gatekeeper 会显示「无法验证开发者」。这是未签名构建的正常提示，不是文件损坏。**不要执行 `xattr -dr com.apple.quarantine`、`spctl --master-disable` 或关闭 Gatekeeper** 来绕过系统安全确认。

## 6. 首次启动与隐私授权

1. 启动 DeepResValue，用网页端同一账号登录。
2. 选择本机**工作区目录**，可在设置中更换；更换不会移动已有文件。
3. 默认不会在你的电脑上执行任务；只有你在界面中显式选择「本机执行」并按提示授权后，才会在本机操作。
4. macOS 14+ 可能在你选择「文稿 / 桌面 / 下载」作为工作区时弹出系统文件访问授权；拒绝后可到「系统设置 → 隐私与安全性 → 文件与文件夹」重新开启。

## 7. 升级与卸载

- **没有自动更新，也没有应用内自动升级。** 新版本须回到 [GitHub Releases](https://github.com/ZhangMochen1314/deepresvalue/releases) 或官网下载，校验后备份工作区并先清理旧版本再安装；不要依赖覆盖安装。
- 卸载：退出应用，把「应用程序」中的 DeepResValue 移到废纸篓。如需彻底清理旧版，请同时删除旧应用状态与缓存，但**不要删除你的工作文件**；正式交付物保存在云端，不受本机卸载影响。

## 8. 常见问题

| 现象 | 处理 |
|------|------|
| 提示「无法验证开发者」 | 核对 SHA256 后，由你决定是否右键「打开」或在隐私与安全性中放行；不要关闭 Gatekeeper |
| 提示应用已损坏 / 无法打开 | 先确认下载完整、哈希一致且为 arm64 r2 包；不要用 `xattr` 去掉隔离标记，重新下载并核对 |
| 打不开或闪退 | 确认系统为 macOS 13+、芯片为 Apple Silicon；退出后重启应用，仍失败请收集版本、系统版本、复现步骤与日志反馈 |
| 哈希不一致 | 不要安装；删除并从官方入口重新下载 |
| 升级后界面或行为异常 | 可能保留了旧版应用状态；备份工作区后彻底清理旧版再安装 r2 |

---

相关文档：[Windows 安装文档](./install.zh.md) · [本地执行与隐私](./local-execution.zh.md) · [常见问题](./faq.zh.md) · [桌面端总览](./README.md) · [0.1.82 发布说明](./release-notes/v0.1.82.md)
