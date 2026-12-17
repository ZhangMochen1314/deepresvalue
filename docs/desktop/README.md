# 桌面端 / Desktop

DeepResValue 桌面端是**可选的**原生客户端：基于 Chromium 的原生窗口，复用网页端的同一套实现，
并额外提供一项网页端做不到的能力——**用户显式选择后，在本机原生执行任务**。
本仓库的 GitHub Releases 当前托管 **Windows x64** 0.1.82 未签名压缩包；其他平台（包括 macOS）的桌面端提供情况以[官网下载页](https://deepresvalue.com/download)实际显示为准。

> 不装桌面端也能用。网页端（手机 / 平板 / 电脑浏览器）是全功能主入口；桌面端解决的是
> "需要原生窗口体验"和"需要在本机跑东西"两类需求。

| 语言 / Language | 安装与升级 | 本地执行与隐私 | 常见问题 |
|-----------------|-----------|----------------|----------|
| 中文 | [install.zh.md](./install.zh.md) | [local-execution.zh.md](./local-execution.zh.md) | [faq.zh.md](./faq.zh.md) |
| English | [install.en.md](./install.en.md) | [local-execution.en.md](./local-execution.en.md) | [faq.en.md](./faq.en.md) |

## 一句话定位

| 场景 | 建议用哪个端 |
|------|--------------|
| 分析、写作、排版、文献检索 | 网页端即可（零安装） |
| 长时间任务、需要原生通知、多窗口 | 桌面端 |
| 要处理本机文件、调用本机软件或内网资源 | 桌面端 + 显式选择"本机执行" |
| 手机上随手用 | 小程序端 / 手机浏览器 |

## 版本与校验

**当前公开版本：0.1.82（Windows x64，2026-12-17 构建）**，可在 [GitHub Release v0.1.82](https://github.com/ZhangMochen1314/deepresvalue/releases/tag/v0.1.82) 下载 `DeepResValue-0.1.82-win64-unsigned.zip` 与 `SHA256SUMS.txt`。[发布说明](./release-notes/v0.1.82.md) · [完整版本与校验值](../../RELEASES.md)。

- 当前压缩包约 388 MB，安装后约占 1.3 GB；支持 Windows 10 / 11 x64。
- 安装包**未取得代码签名证书**，首次运行会显示 SmartScreen「未知发布者」提示；确认 SHA256 一致后，由你决定是否点「更多信息 → 仍要运行」。处理方式见[安装文档](./install.zh.md)。
- **无自动更新 / 无应用内自动升级**；新版本须手动下载、校验。
- **安装 0.1.82 前必须先备份并彻底卸载旧版，不要覆盖安装**；详见[安装文档](./install.zh.md)与压缩包内 `安装说明.txt`。

## 数据放在哪

- 会话、上传件、正式产物：**云端**（换设备可见）。
- 桌面端的本机文件：留在你的电脑上，**不构成持久化**；要跨设备查看必须回传云端。
- 默认不在你的电脑上执行任何东西；本机执行需要你在界面上主动选择。

---

相关文档：[平台架构](../architecture/README.md) · [文档中心](../README.md) · [返回首页](../../README.md)
