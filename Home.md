# Trinno Research Assist

**从一个想法，到一份专利草稿 / 论文初稿 —— 全程不离开编辑器。**
**From an idea to a patent draft — without leaving the editor.**

[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Open1s.trinno-research) · [Open VSX](https://open-vsx.org/extension/Open1s/trinno-research) · [GitHub](https://github.com/open1s/trinno) · MIT

---

## 为什么是 Trinno

大多数 AI 助手止步于"给你几条搜索结果"。Trinno 把整件事做完：检索**真实**的现有技术，用结构化创新方法（TRIZ）分析问题，把文献 PDF 拉进你的工作区，再**逐节**起草专利或论文 —— 看得见、随时可干预、每条引用可核验。

| | 通用 AI 聊天 | 带检索的 AI | **Trinno** |
|---|---|---|---|
| 检索 | 凭记忆（会编） | 有网就搜，来源混杂 | **五大权威库并行**，中英双语，来源逐条可点 |
| 方法 | 无结构 | 提示词模板 | **TRIZ / PRISMA / SWOT / 5W1H 内建引擎**，有推理链 |
| 产物 | 一段文字 | 一段带链接的文字 | **落盘的项目结构**：8 个阶段文件夹 + 真实 PDF + 逐节成稿 |
| 引用 | 不可核验 | 链接可能失效 | **必须指向已下载文件**，下载不到就标 `manual-url` 交给人 |
| 可复现 | 无 | 无 | **实验日志 + 棘轮 + jj 快照回滚** |
| 模型 | 绑定一家 | 绑定一家 | **任何 OpenAI 兼容端点**（本地 / 托管），MCP + 自定义技能 |

**一条卖点一句话：**

- 🔍 **真实检索，拒绝幻觉** —— `/search` 并行查询 Google Patents、USPTO PatentsView、OpenAlex、Crossref、Semantic Scholar（中英同时发起）；`/download` 竞速 **12 个开放源**，把真正的 PDF 落到 `06_References/`。
- 🧠 **TRIZ 内建，而非外挂** —— 经交叉校验的 39×39 矛盾矩阵（623 个有效格 / 1 482 组参数对）、40 条发明原理、物场模型、ARIZ-85C、理想度评分、S 曲线 + 技术成熟度（Hype Cycle），每项一条斜杠命令。
- ✍️ **文档自己长出来** —— 逐节起草专利与论文（锚点定位续写），每条引用必须指向它真实下载过的文件，杜绝"幽灵参考文献"。
- 🔁 **研究自动跑起来** —— AutoResearch 按"提出 → 行动 → 评估 → 棘轮"推进假设，每次实验有日志，失败自动回滚。
- 👁 **它知道你在哪** —— 每轮对话自动注入编辑器状态、git 状态、项目指令、当前时间与当前人格，展开回答上方的提示条即可看到原文。
- 🔌 **模型随你接** —— 任何 OpenAI 兼容端点（本地中转或托管模型），外加 MCP 服务器与自定义技能。

→ **完整推广素材（话术 / 对比表 / 异议处理 / Demo 脚本 / 可复用文案）见 [推广 · Promotion Kit](Promotion)。**

---

## Quick Start

1. **Install** from [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Open1s.trinno-research)（VSCodium / Theia / code-server 用 [Open VSX](https://open-vsx.org/extension/Open1s/trinno-research)）
2. **Open** a workspace folder — Trinno auto-detects or creates the 8-phase directory structure
3. **Set your API key** in `~/.bos/conf/config.toml`
4. **Open the panel** — the Research Assistant icon in the activity bar, or `Cmd+Shift+C`
5. **Start with `/init`**, then `/search <topic>` for prior art

---

## Core Workflow

```
01_Discover → 02_TRL → 03_Analyze → 04_Synthesize → 05_Deliver → 06_References → 07_Patent → 08_AutoResearch
```

| Phase | What you do | Output |
|---|---|---|
| **01_Discover** | Search patents, papers, technical solutions | `patents.md`, `papers.md` |
| **02_TRL** | Assess technology maturity & S-curve with Hype Cycle overlay | `s_curve.svg`, `trl_assessment.md` |
| **03_Analyze** | Identify contradictions & ideality gaps | `contradictions.md`, `su_field_analysis.md` |
| **04_Synthesize** | Apply 40 TRIZ inventive principles | `solutions.md`, `roadmap.md` |
| **05_Deliver** | Write research paper | `paper.md` |
| **06_References** | Download & organize references | PDFs, `library.md`, `catalog.md` |
| **07_Patent** | Incrementally draft patent | `patent.md` |
| **08_AutoResearch** | Autonomous iterative research (propose→act→evaluate→ratchet) | `scope.md`, `eval.md`, `experiments/log_N.md` |

---

## 文档导航 · Documentation

| 页面 | 内容 |
|---|---|
| [快速上手 Getting Started](Getting-Started) | 安装、密钥、第一次会话 |
| [使用手册 Usage](Usage) | 斜杠命令全表、面板操作、人格与上下文 |
| [TRIZ 方法 TRIZ Methods](TRIZ-Methods) | 矛盾矩阵、40 原理、物场、ARIZ-85C、S 曲线 |
| [AutoResearch](AutoResearch) | 自主研究循环、棘轮、日志与回滚 |
| [配置说明 Configuration](Configuration) | 端点、模型、工具开关、权限与沙箱 |
| [开发指南 Development](Development) | 构建、测试、发布流程 |
| [推广 · Promotion Kit](Promotion) | 卖点、对比表、异议处理、Demo 脚本、可复用文案 |

---

## Links

- [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Open1s.trinno-research)
- [Open VSX](https://open-vsx.org/extension/Open1s/trinno-research)
- [GitHub Repository](https://github.com/open1s/trinno)
- [Report Issue](https://github.com/open1s/trinno/issues)
