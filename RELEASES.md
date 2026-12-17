# 版本发布 / Releases

桌面端的公开版本记录。安装包二进制托管在 [GitHub Releases](https://github.com/ZhangMochen1314/deepresvalue/releases)，**本仓库的 git 历史只保存文档与图片，不保存安装包**。

## 当前公开版本：0.1.82

- **发布日期**：2026-12-17（构建）；GitHub Release 上架于 2026-12-18
- **签名状态**：未签名（unsigned）；无自动更新
- **本仓库托管**：Windows x64 压缩包（其余平台见官网下载页）
- **发布说明**：[v0.1.82](docs/desktop/release-notes/v0.1.82.md)

| 平台 | 文件 | 大小 | SHA256 |
|------|------|------|--------|
| Windows x64 | [`DeepResValue-0.1.82-win64-unsigned.zip`](https://github.com/ZhangMochen1314/deepresvalue/releases/download/v0.1.82/DeepResValue-0.1.82-win64-unsigned.zip) | 388,060,142 B | `F42B7A92AD09E2298E64117A7E04CD9578B0889247328475B78070A729C59B66` |

同一 Release 还提供 [`SHA256SUMS.txt`](https://github.com/ZhangMochen1314/deepresvalue/releases/download/v0.1.82/SHA256SUMS.txt)，用于校验下载到的压缩包本身。

### 压缩包里有什么

- `DeepResValue-0.1.82-setup.exe`：Windows 安装器（388,630,146 B，SHA256 `F79A0F55195E08EE9FA3B0009BD8F7D7CF3960F48FAC4259314658D5D424258C`）
- `安装说明.txt`：安装、卸载、校验与注意事项
- `SHA256SUMS.txt`：包内安装器与说明文件的校验值（校验的是包内文件，不是外层 zip）

### 校验（下载后、安装前）

```powershell
# 1. 校验压缩包：输出应与 RELEASES.md / Release 附带的 SHA256SUMS.txt 一致
Get-FileHash .\DeepResValue-0.1.82-win64-unsigned.zip -Algorithm SHA256

# 2. 解压后校验安装器：输出应与包内 SHA256SUMS.txt 中的安装器一行一致
Get-FileHash .\DeepResValue-0.1.82-setup.exe -Algorithm SHA256
```

**哈希不一致就不要解压运行或安装**，删除文件后从官方渠道重新下载。

## 安装前必读

- **不要直接覆盖安装旧版本**。0.1.82 要求先备份本机工作区，再彻底卸载旧版本；旧版本留下的运行时、缓存与旧界面文件可能导致版本混合。具体步骤见 [Windows 安装文档](docs/desktop/install.zh.md) 与压缩包内的 `安装说明.txt`。
- **未取得代码签名证书**。Windows 首次运行会显示「Windows 已保护你的电脑 / 未知发布者」，确认 SHA256 一致后由你决定是否点 **更多信息 → 仍要运行**。本平台不会要求你关闭 Defender/SmartScreen 或用脚本绕过系统安全提示，也不提供自签名证书冒充正式签名。
- **没有自动更新**。客户端不包含应用内自动更新，新版本需要回到官方渠道手动下载、校验并安装。
- **其他平台**：产品官网下载页同时提供其他已公开平台版本的获取方式，以官网页面实际显示为准。本仓库的 GitHub Release 当前只托管 Windows x64 压缩包。

## 下载入口

- GitHub Releases（本仓库的安装包）：<https://github.com/ZhangMochen1314/deepresvalue/releases>
- 官方网站：<https://deepresvalue.com/download>

只从官方入口下载。第三方转发的安装包无法保证未被篡改。本仓库的文档与代码采用 [CC BY 4.0](LICENSE)；该许可不适用于安装包，安装包可免费使用，但未经许可不得再分发或逆向工程。

---

返回：[首页](./README.md) · [桌面端](./docs/desktop/README.md) · [文档中心](./docs/README.md)
