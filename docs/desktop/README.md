# 桌面端 / Desktop

DeepResValue 桌面端是**可选的**原生客户端：基于 Chromium 的原生窗口，复用网页端的同一套实现，
并额外提供一项网页端做不到的能力——**用户显式选择后，在本机原生执行任务**。
本仓库的 GitHub Releases 当前托管 **Windows x64** 与 **macOS Apple Silicon（arm64，13 及以上）** 的 0.1.82 未签名安装包；Intel Mac 与 Linux 暂不提供桌面端。

> 不装桌面端也能用。网页端（手机 / 平板 / 电脑浏览器）是全功能主入口；桌面端解决的是
> "需要原生窗口体验"和"需要在本机跑东西"两类需求。

| 语言 / Language | Windows 安装与升级 | macOS 安装与升级 | 本地执行与隐私 | 常见问题 |
|-----------------|-------------------|-----------------|----------------|----------|
| 中文 | [install.zh.md](./install.zh.md) | [install-macos.zh.md](./install-macos.zh.md) | [local-execution.zh.md](./local-execution.zh.md) | [faq.zh.md](./faq.zh.md) |
| English | [install.en.md](./install.en.md) | [install-macos.en.md](./install-macos.en.md) | [local-execution.en.md](./local-execution.en.md) | [faq.en.md](./faq.en.md) |

## 一句话定位

| 场景 | 建议用哪个端 |
|------|--------------|
| 分析、写作、排版、文献检索 | 网页端即可（零安装） |
| 长时间任务、需要原生通知、多窗口 | 桌面端 |
| 要处理本机文件、调用本机软件或内网资源 | 桌面端 + 显式选择"本机执行" |
| 手机上随手用 | 小程序端 / 手机浏览器 |

## 版本与校验

**当前公开版本：0.1.82**。Windows x64 为 2026-12-17 构建；macOS arm64 为 2026-12-18 重打的 **r2** 修正包。可在 [GitHub Release v0.1.82](https://github.com/ZhangMochen1314/deepresvalue/releases/tag/v0.1.82) 下载：

| 平台 | 文件 | 大小 | SHA256（前 16 位） |
|------|------|------|---------------------|
| Windows x64 | `DeepResValue-0.1.82-win64-unsigned.zip` | 388,060,142 B | `F42B7A92AD09E229…` |
| macOS arm64（主下载） | `DeepResValue-0.1.82-macos-arm64-unsigned.dmg` | 460,690,627 B | `D61E0D0B884F0F1B…` |
| macOS arm64（备用） | `DeepResValue-0.1.82-macos-arm64-unsigned.zip` | 451,295,046 B | `5E0A2E49493CE7B3…` |

完整 SHA256 见 [RELEASES.md](../../RELEASES.md)；另有统一校验清单 `SHA256SUMS.txt`。[发布说明](./release-notes/v0.1.82.md)。

- Windows 支持 Windows 10 / 11 x64，安装包约 388 MB；macOS 支持 macOS 13+、Apple Silicon，非 r2 旧 macOS 包请勿使用。
- 安装包**未取得代码签名证书**：Windows 首次运行显示 SmartScreen「未知发布者」，确认 SHA256 后由你决定是否点「更多信息 → 仍要运行」；macOS 首次打开需右键应用 →「打开」一次。不要关闭系统安全防护。
- **无自动更新 / 无应用内自动升级**；新版本须手动下载、校验。
- **安装 0.1.82 前先备份工作区并彻底清理旧版，不要直接覆盖安装**；详见 [Windows 安装文档](./install.zh.md)、[macOS 安装文档](./install-macos.zh.md)与包内安装说明。

## 数据放在哪

- 会话、上传件、正式产物：**云端**（换设备可见）。
- 桌面端的本机文件：留在你的电脑上，**不构成持久化**；要跨设备查看必须回传云端。
- 默认不在你的电脑上执行任何东西；本机执行需要你在界面上主动选择。

---

相关文档：[平台架构](../architecture/README.md) · [文档中心](../README.md) · [返回首页](../../README.md)
