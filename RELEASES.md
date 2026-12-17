# 版本发布 / Releases

桌面端的公开版本记录。安装包二进制托管在 [GitHub Releases](https://github.com/ZhangMochen1314/deepresvalue/releases)，**本仓库的 git 历史只保存文档与图片，不保存安装包**。

## 当前公开版本：0.1.82

- **发布日期**：2026-12-17；其中 macOS arm64 为 **2026-12-18 重打的 r2 修正包**
- **签名状态**：未签名（unsigned）；无自动更新
- **当前支持**：Windows 10 / 11 x64；macOS 13 及以上、Apple Silicon（arm64）。Intel Mac 与 Linux 暂不提供桌面端
- **发布说明**：[v0.1.82](docs/desktop/release-notes/v0.1.82.md)
- **GitHub Release**：[v0.1.82](https://github.com/ZhangMochen1314/deepresvalue/releases/tag/v0.1.82)

| 平台 | 文件 | 大小 | SHA256 |
|------|------|------|--------|
| Windows x64 | [`DeepResValue-0.1.82-win64-unsigned.zip`](https://github.com/ZhangMochen1314/deepresvalue/releases/download/v0.1.82/DeepResValue-0.1.82-win64-unsigned.zip) | 388,060,142 B | `F42B7A92AD09E2298E64117A7E04CD9578B0889247328475B78070A729C59B66` |
| macOS arm64（主下载） | [`DeepResValue-0.1.82-macos-arm64-unsigned.dmg`](https://github.com/ZhangMochen1314/deepresvalue/releases/download/v0.1.82/DeepResValue-0.1.82-macos-arm64-unsigned.dmg) | 460,690,627 B | `D61E0D0B884F0F1BAD87A1EB5F8A2B5C88630BE90DE76D9CD34C5F0006652F2A` |
| macOS arm64（备用压缩包） | [`DeepResValue-0.1.82-macos-arm64-unsigned.zip`](https://github.com/ZhangMochen1314/deepresvalue/releases/download/v0.1.82/DeepResValue-0.1.82-macos-arm64-unsigned.zip) | 451,295,046 B | `5E0A2E49493CE7B3CB98D2DE1D89650A04B5282E7C9851F0FEC56453756596A6` |

同一 Release 还提供更新后的 [`SHA256SUMS.txt`](https://github.com/ZhangMochen1314/deepresvalue/releases/download/v0.1.82/SHA256SUMS.txt)，一份清单对应当前全部三个可下载包。

> **macOS 请使用 r2 包**：2026-12-17 的旧 macOS 构建已被重打包替代（旧 SHA256 为 `734e7982…` / `a8b747a0…`，请勿再使用）。r2 的 SHA256 以上表与 GitHub Release 的 `SHA256SUMS.txt` 为准。

### 包里有什么

- **Windows zip**：`DeepResValue-0.1.82-setup.exe`（388,630,146 B，SHA256 `F79A0F55195E08EE9FA3B0009BD8F7D7CF3960F48FAC4259314658D5D424258C`）、`安装说明.txt`、`SHA256SUMS.txt`（校验包内安装器与说明文件）。
- **macOS DMG**：主下载，打开后把 `DeepResValue.app` 拖入「应用程序」。
- **macOS ZIP**：备用包，内含 `DeepResValue.app/`、中文 `安装说明.txt`、ASCII 同名说明 `INSTALL.txt` 与 `SHA256SUMS.txt`（校验的是上面的 DMG）。

### 校验（下载后、安装前）

```powershell
# Windows：校验 zip，再校验解压后的安装器（与包内 SHA256SUMS.txt 对照）
Get-FileHash .\DeepResValue-0.1.82-win64-unsigned.zip -Algorithm SHA256
Get-FileHash .\DeepResValue-0.1.82-setup.exe -Algorithm SHA256
```

```bash
# macOS：对下载到的 DMG 或备用 ZIP 校验，与上表 / Release 的 SHA256SUMS.txt 逐字比对
shasum -a 256 DeepResValue-0.1.82-macos-arm64-unsigned.dmg
shasum -a 256 DeepResValue-0.1.82-macos-arm64-unsigned.zip
```

**哈希不一致就不要解压运行或安装**，删除文件后从官方渠道重新下载。

## 安装前必读

- **不要直接覆盖安装旧版本**。Windows 请先备份本机工作区再彻底卸载旧版；macOS 若装过 0.1.69 及更早版本，请按压缩包内说明先彻底卸载并清理旧应用状态，再装新版。详见 [Windows 安装文档](docs/desktop/install.zh.md)、[macOS 安装文档](docs/desktop/install-macos.zh.md) 与各包内 `安装说明.txt`。
- **未取得代码签名证书**。Windows 首次运行会出现「Windows 已保护你的电脑 / 未知发布者」，确认 SHA256 后由你决定是否点 **更多信息 → 仍要运行**。macOS 首次打开会提示「无法验证开发者」，请右键应用 →「打开」一次，或在「系统设置 → 隐私与安全性」中放行；不要用 `xattr` / `spctl` 关闭系统防护。平台不使用自签名证书冒充正式签名。
- **没有自动更新**。客户端不包含应用内自动更新，新版本需要回到官方渠道手动下载、校验并安装。
- **其他平台**：当前桌面端为 Windows x64 与 macOS arm64；Intel Mac、Linux 暂不提供。官网下载页状态以页面实际显示为准。

## 下载入口

- GitHub Releases（本仓库的安装包）：<https://github.com/ZhangMochen1314/deepresvalue/releases>
- 官方网站：<https://deepresvalue.com/download>

只从官方入口下载。第三方转发的安装包无法保证未被篡改。本仓库的文档与代码采用 [CC BY 4.0](LICENSE)；该许可不适用于安装包，安装包可免费使用，但未经许可不得再分发或逆向工程。

---

返回：[首页](./README.md) · [桌面端](./docs/desktop/README.md) · [文档中心](./docs/README.md)
