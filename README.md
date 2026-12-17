<!-- DeepResValue (深度研值) — Public Repository README -->
<!-- Keywords: AI research assistant, 科研 Agent, SaaS, academic, data analysis -->

<p align="center">
  <img src="assets/social-preview.png" alt="DeepResValue — AI Research Assistant" width="640" />
</p>

<h1 align="center">DeepResValue 深度研值</h1>

<p align="center">
  <strong>AI Research Assistant for the Whole of Science</strong><br/>
  <em>让科研回归本质，让工具服务于思想，让创造不被重复所困</em>
</p>

<p align="center">
  <a href="https://deepresvalue.com/">Website</a> · <a href="#desktop-client">Desktop</a> · <a href="#quick-start">Quick Start</a> · <a href="#documentation">Docs</a> · <a href="LICENSE">License</a>
</p>

---

## What is DeepResValue?

**DeepResValue (深度研值)** is an **AI for Science research AI Agent SaaS platform** built for researchers, graduate students, and faculty across all academic disciplines. It lets you drive complex research workflows with a single sentence in Chinese — the **科研 Agent** handles the rest: coding, data analysis, literature search, writing, and professional typesetting.

> *"让科研回归本质，让工具服务于思想，让创造不被重复所困"*

**深度研值**是面向全学科科研工作者的 **AI for Science 科研 AI Agent SaaS 平台**。一句中文驱动，Agent 自动完成编码分析、文献检索、论文写作与专业排版——让科研回归本质。

Guided by **129 Research Experts**, the desktop client connects to a broad local plugin ecosystem — **Stata, Zotero, SPSS, MATLAB, Origin, Word, Excel, WPS, Obsidian, WJX (问卷星), Tencent Survey, Baidu Netdisk, Figma, Photoshop and Illustrator** — and works as a **native AI coding agent for research toolchains**, writing, running and debugging code directly in local **Stata, R** and other environments.

平台由 **129 位科研专家**协同驱动；桌面端接入 **Stata、Zotero、SPSS、MATLAB、Origin、Word、Excel、WPS、Obsidian、问卷星、腾讯问卷、百度网盘、Figma、Photoshop、Illustrator** 等科研与本机应用插件，并作为面向科研工具链的 **原生 AI coding agent**，可以直接为 **Stata、R** 等本机环境编写、运行、调试代码并交付结果。

---

## Core Capabilities

### Zero-Config Full-Stack Environment

All four compute kernels + Word/LaTeX typesetting engine are **pre-configured in the cloud**. No installation, no setup — open your browser and you have a full research environment ready. Works identically on **phone, tablet, and desktop** — one account, synced data, seamless switching.

> **网页端零安装**：打开浏览器即用。桌面端是**可选**的原生客户端，只在需要原生窗口体验或**在本机执行任务**时才需要安装。

### Four Compute Kernels

| Kernel | Language | Use Cases |
|--------|----------|-----------|
| 🐍 Python | Python 3 | Data analysis, machine learning, NLP, visualization |
| 📊 R | R | Statistical modeling, econometrics, bioinformatics |
| 🔬 MATLAB / Octave | MATLAB-compatible | Signal processing, control systems, numerical computing |
| ⚡ SPICE (ngspice) | SPICE netlist | Circuit simulation, analog/digital design verification |

### Professional Typesetting

- **Word** — Automated report generation with institutional templates
- **LaTeX** — Publication-ready papers, equations, and bibliography management

### Dozens of MCP Connectors

Connect external data sources and tools via Model Context Protocol — **dozens of connectors** already integrated **and continuously expanding**:

| Connector | Domain |
|-----------|--------|
| **PatSnap (智慧芽)** | 34 patent & IP intelligence services: patent search/analysis/valuation/landscape, clinical trials, drug assets, target-disease mapping, regulatory guidance, TRIZ innovation engine, and more |
| **PKULaw (北大法宝)** | Legal search — Chinese laws, regulations, judicial cases |
| **Wind (万得)** | Financial data — listed company financials, macro, industry |
| **iFinD (同花顺)** | A-share, public funds, macro, bonds, financial news |
| **Qichacha (企查查)** | Business registration, risk, IP, operations, historical data |
| **Baidu AI Academic Search** | Academic literature AI search |
| **Baidu Wenku / OCR** | Document parsing, literature image recognition |
| **Open Academic Suite** | arXiv, PubMed, Crossref, Semantic Scholar (no auth required) |
| **Tencent Maps** | Geocoding, POI search, route planning |
| **Tencent Survey / Meeting** | Survey research, meeting minutes |
| **TickDB** | Forex, precious metals, indices, US/HK/A-share, crypto quantitative data |

### BYOK (Bring Your Own Key)

Plug in your own LLM provider keys (DeepSeek, OpenAI, Qwen, or any OpenAI-compatible API).

### One Sentence, Full Traceability

- 中文一句话驱动复杂科研全流程
- Every reasoning step, code execution, and data transformation is **fully traceable** and auditable
- All research data built-in, the Agent calls data sources autonomously

> **129 位科研专家**（129 Research Experts）围绕各自学科指导 Agent 完成专业工作流，每位专家都封装了该领域的专业方法、工作流与工具。Agent 在专家指导下实时写码并执行：云端覆盖 Python / R / MATLAB-Octave / SPICE；桌面端进一步成为 **Stata、R 等科研工具链的原生 AI coding agent**，接入 **Stata、Zotero、SPSS、MATLAB、Origin、Word、Excel、WPS、Obsidian、问卷星、腾讯问卷、百度网盘、Figma、Photoshop、Illustrator** 等本机科研与应用插件，在本机直接运行与迭代。

---

## Supported Disciplines & Scenarios

- **Social Sciences & Humanities (社会科学/人文)** — Survey analysis, qualitative coding, content analysis, bibliometrics
- **Psychology & Education (心理学/教育学)** — IRT, behavioral experiments, educational assessment, corpus linguistics
- **Management & Marketing (管理学/营销)** — SEM (结构方程), scale reliability (Cronbach's α / CFA), mediation/moderation, experimental design (RCT/quasi-experimental)
- **Epidemiology & Public Health (流行病学/公共卫生)** — Cohort/case-control studies, meta-analysis, survival & competing risks (Cox/Fine-Gray), PSM
- **Bayesian Statistics (贝叶斯统计)** — Bayesian inference, MCMC (Stan/PyMC), hierarchical models, Bayesian optimization
- **Machine Learning & AI (机器学习/AI)** — Deep learning (CNN/RNN/Transformer), NLP text mining, model interpretability (SHAP/LIME)
- **STEM & Engineering (工科计算)** — Statistical inference, simulation, signal processing, circuit design, control systems (PID/state-space)
- **Civil/Mechanical/Automation (土木/机械/自动化)** — FEA, mechanical simulation, electronic circuits & PCB design, signal processing
- **Medical & Life Sciences (生物医学/生信)** — Survival analysis, meta-analysis, clinical data processing, bioinformatics (genomics/transcriptomics/proteomics)
- **Finance & Economics (经济金融)** — Panel data, time-series forecasting, event studies, risk modeling
- **Spatial & Geography (空间计量/地理)** — Spatial econometrics (SAR/SEM/SDM), spatial autocorrelation, GWR, remote sensing & GIS
- **Agriculture & Energy (农业/能源/环境)** — Agricultural economics, energy econometrics, carbon accounting, EKC analysis
- **Engineering & CAD (CAD 分析/工程)** — Computer-aided design analysis, engineering drafting, 3D modeling data
- **Advanced Econometrics (高级计量)** — GMM, DID, IV, RDD, synthetic control, survival analysis
- **National Competitions (国家级竞赛)** — Mathematical Modeling (数学建模 CUMCM/MCM-ICM), Challenge Cup (挑战杯), Innovation & Entrepreneurship (三创赛)
- **Interdisciplinary (跨学科)** — Literature review (文献综述), systematic review, reproducibility workflows, data analysis (数据分析), scientific computing (科学计算), paper writing (论文写作)

---

## Research Pain Points → DeepResValue Solutions

| Pain Point | DeepResValue Solution |
|------------|----------------------|
| Repetitive coding for standard analyses | Agent auto-writes and runs code in 4 compute kernels |
| Scattered literature across databases | Integrated literature search + structured extraction |
| Formatting papers to journal specs | Word & LaTeX professional typesetting built-in |
| Hard to reproduce past analyses | Full execution trace with data provenance |
| Limited by one programming language | Multi-kernel: Python, R, MATLAB/Octave, ngspice |
| Need external data sources | MCP connector framework for extensible data access |

---

## Desktop Client

**可选的原生桌面客户端（Windows x64 / macOS Apple Silicon）**：基于 Chromium 的原生窗口，复用网页端同一套实现，
并额外提供一项网页端做不到的能力——**用户显式选择后，在本机原生执行任务**（处理本机文件、调用本机软件、
使用本机环境变量），权限分成「只读 / 工作区读写 / 完全访问」三档，可随时取消。

桌面端的本机插件生态既有 **Stata、Zotero** 等内置直连，也支持按需装配 **SPSS、MATLAB、Origin、Word、Excel、WPS、Obsidian、问卷星、腾讯问卷、百度网盘、Figma、Photoshop、Illustrator** 等推荐应用；部分插件需要本机已安装并授权对应软件，具体可用列表以设置页「本机应用」显示为准。

它同时可作为 **Stata、R 等工具链的原生 AI coding agent**：直接在本机编写、运行、调试代码，操作已安装的科研软件并读取结果，而不只是给出一段需要你手动复制的代码。

<p align="center">
  <a href="docs/desktop/README.md"><strong>桌面端文档</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/architecture/platform.zh.md">平台架构</a>
  &nbsp;·&nbsp;
  <a href="RELEASES.md">版本与校验</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ZhangMochen1314/deepresvalue/releases/tag/v0.1.82">下载 0.1.82</a>
</p>

> **发布状态（2026-12-18）**：[GitHub Release v0.1.82](https://github.com/ZhangMochen1314/deepresvalue/releases/tag/v0.1.82) 已公开未签名安装包：**Windows x64** zip（`DeepResValue-0.1.82-win64-unsigned.zip`，388,060,142 B）与 **macOS arm64 重打 r2** 的 DMG（主下载，460,690,627 B）及备用 ZIP（451,295,046 B），附统一 `SHA256SUMS.txt`。版本、大小与 SHA256 见 [RELEASES.md](RELEASES.md)。支持 Windows 10 / 11 x64 与 macOS 13+ Apple Silicon；Intel Mac、Linux 暂不提供。**无自动更新，安装前请先校验并彻底卸载旧版；macOS 请使用 r2 修正包。**

| 你需要什么 | 用哪个端 |
|------------|----------|
| 分析、写作、排版、文献检索 | 网页端（零安装，现在就能用） |
| 原生窗口、系统通知、长时间任务 | 桌面端（Windows x64 与 macOS Apple Silicon 均可在 GitHub Release 下载） |
| 处理本机文件、调用本机软件、内网资源 | 桌面端 + 显式选择「本机执行」 |
| 手机上随手用 | 小程序端 / 手机浏览器 |

- 默认**不在你的电脑上执行**任何任务；本机执行需要你在界面上主动选择。
- 本机文件留在你的电脑上，**不是持久化数据**；正式交付物需回传云端才能跨设备查看。
- 桌面端**未取得代码签名证书**：Windows 首次运行会有 SmartScreen 提示（确认 SHA256 后由你决定是否点「更多信息 → 仍要运行」）；macOS 首次打开需右键应用 →「打开」一次。没有自动更新或应用内自动升级，不要关闭系统安全防护。

详细文档：[Windows 安装与升级](docs/desktop/install.zh.md) · [macOS 安装与升级](docs/desktop/install-macos.zh.md) · [本地执行与隐私](docs/desktop/local-execution.zh.md) · [常见问题](docs/desktop/faq.zh.md)

---

## Quick Start & Pricing

1. Visit **[deepresvalue.com](https://deepresvalue.com/)** and sign up
2. Select your research mode (Academic / Mentor / Professional)
3. Describe your research task in one sentence — the AI Agent takes it from there

**开始使用**：访问 [deepresvalue.com](https://deepresvalue.com/)，注册后选择科研模式，一句中文描述任务即可开始。

| | |
|---|---|
| 🆓 **Free on signup** | New users receive a free usage quota upon registration |
| 💳 **Pay as you go** | Top up credits on demand when your quota runs out |
| 🎁 **Invite & earn** | Share your invite code to earn credit rewards — rewards have no cap |

---

## Documentation

This repository contains the public documentation and product introduction for DeepResValue.

| Document | Path | Description |
|----------|------|-------------|
| Documentation Hub | [`docs/README.md`](docs/README.md) | Documentation index |
| Product Intro (中文) | [`docs/product-intro.zh.md`](docs/product-intro.zh.md) | 产品定位、核心能力、学科场景、验证里程碑 |
| Product Intro (English) | [`docs/product-intro.en.md`](docs/product-intro.en.md) | Product positioning, core capabilities, discipline scenarios, milestones |
| User Guide (中文) | [`docs/user-guide.zh.md`](docs/user-guide.zh.md) | 用户指南 |
| User Guide (English) | [`docs/user-guide.en.md`](docs/user-guide.en.md) | User guide |
| Getting Started | [`docs/getting-started/`](docs/getting-started/) | Setup, interface overview, quick start |
| **Desktop Client** | [`docs/desktop/`](docs/desktop/) | 安装升级、本地执行与隐私、FAQ（中英双语） |
| **Platform Architecture** | [`docs/architecture/`](docs/architecture/) | 对外平台架构：端形态、能力层、执行模型、数据与边界（中英双语） |
| **Releases** | [`RELEASES.md`](RELEASES.md) | 版本索引、安装包大小与 SHA256 |
| Features | [`docs/features/`](docs/features/) | Academic writing, data analysis, AIGC detection, etc. |
| Account | [`docs/account/`](docs/account/) | Credits, ambassador, invites, settings |
| Research Modes | [`docs/modes/`](docs/modes/) | Academic, Mentor, Professional modes |
| FAQ | [`docs/faq/`](docs/faq/) | Frequently asked questions |

For AI agents and coding assistants, see [`AGENTS.md`](AGENTS.md) and [`llms.txt`](llms.txt).

---

## License

This documentation repository is licensed under [**Creative Commons Attribution 4.0 International (CC BY 4.0)**](LICENSE).

SPDX License Identifier: `CC-BY-4.0`

You are free to share and adapt this material for any purpose, provided you give appropriate credit.

---

<p align="center">
  <sub>© 2024–2026 DeepResValue 深度研值 · <a href="https://deepresvalue.com/">deepresvalue.com</a></sub>
</p>
