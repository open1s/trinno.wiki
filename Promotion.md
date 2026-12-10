# 推广 · Promotion Kit

> 一句话：**Trinno 把一个研究想法推进到可交付的专利草稿 / 论文初稿，全程留在编辑器里，每一步都可核验。**
>
> 这不是"又一个 AI 聊天框"——它检索真实专利与论文、用 TRIZ 结构化求解、把 PDF 落进你的工作区、逐节成稿，并且每条引用都指向它真的下载过的文件。

---

## 1. 电梯陈述（30 秒）

> 大多数 AI 助手到"给你几条搜索结果"就停了。Trinno 把整件事做完：并行检索五大真实数据库（中英双语）、用 TRIZ 矛盾矩阵把技术瓶颈变成发明原理、把 PDF 拉到本地、逐节起草专利或论文——而且引用的每一篇都能在 `06_References/` 里点开。装一次，`/init` 之后就能跑，模型接任何 OpenAI 兼容端点。

**三个词记住它：真实（检索）、结构化（TRIZ）、可核验（引用落盘）。**

---

## 2. 客户画像与痛点（谁最该装）

| 画像 | 他的原话 | 现在的代价 | Trinno 接过去的那一段 |
|---|---|---|---|
| **博士 / 课题组** | "综述和现状检索花了三周，还没开始写" | 数据库翻来覆去、PDF 一篇篇下、引用格式反复对 | `/search` 五库并行 + `/download` 12 源竞速落盘 + PRISMA 筛选，直接把 `01_Discover/` 做出来 |
| **企业研发 / 专利工程师** | "交底书要写，但不知道新颖性边界在哪" | 检索不到位 → 权利要求写宽了被驳、写窄了没保护 | `/prior-art` 找现有技术 + `/contradiction` 用 39×39 矩阵找出别人怎么绕开同一矛盾 + `/patent` 逐节起草 |
| **创新咨询 / 代理所** | "客户要方案，我们要差异化" | 每家都在做 SWOT，讲不出技术洞察 | TRIZ 原理 + 物场模型 + ARIZ-85C + 理想度评分，给的是**解法**不是幻灯片 |
| **研究者 / 实验室** | "实验跑完，记录散落在十几个文件里" | 失败不记、成功不复现 | AutoResearch 的**提出 → 行动 → 评估 → 棘轮**闭环，每次实验有日志，失败自动回滚 |

---

## 3. 三大主张（每条都给"为什么为真"和"怎么验"）

### 主张一：**它检索真的库，不编文献**

- **机制**：`/search` 并行查询 Google Patents、USPTO PatentsView、OpenAlex、Crossref、Semantic Scholar，中英文两路同时发起；`/download` 同时竞速 **12 个开放源**，第一个成功的 PDF 落进 `06_References/`。任何一个库挂了，其余照常返回并标注缺口。
- **硬约束**：成稿阶段的每条引用**必须**指向它真实下载过的文件；下载失败的来源被标成 `manual-url` 交给你，AI 生成的示例被明确标为 `illustrative`。"幽灵参考文献"在结构上写不出来。
- **30 秒自验**：`/search metallic bipolar plate forming process` → 打开 `01_Discover/`，每一条都能点回原始来源。

### 主张二：**TRIZ 是内建的引擎，不是提示词装饰**

- **机制**：39×39 矛盾矩阵（623 个有效格 / 1 482 组参数对，逐对交叉校验）、40 条发明原理、物场模型、ARIZ-85C、理想度评分、S 曲线 + 技术成熟度（Hype Cycle）。每一项都是一条斜杠命令，输出带推理过程。
- **对客户的意义**：别人给"5 条建议"，Trinno 给"历史上真正化解过这类取舍的 3 条原理，以及为什么"。这是可辩护的技术论证，不是文案。
- **不用先学 TRIZ**：大白话提问，方法自动匹配（技术瓶颈 → 矛盾分析，证据综合 → PRISMA，问题没想清 → 5W1H 追问）。
- **30 秒自验**：`/contradiction forming accuracy vs manufacturing cost`。

### 主张三：**研究能自己跑起来，而且跑坏了能退回去**

- **机制**：AutoResearch 按"提出 → 行动 → 评估 → 棘轮"推进假设，每轮实验写日志，只有更好的结果才被接受（棘轮）；失败自动回滚，底层是 jj 快照。
- **对客户的意义**：把"跑一批实验然后人工挑"变成一条可审计的流水线；每一轮都有记录，评审和复现时有据可查。
- **30 秒自验**：跑一轮 AutoResearch，翻 `08_AutoResearch/` 的日志。

---

## 4. 和"别的 AI 助手"的对比（销售最常被问）

| 维度 | 通用 AI 聊天 | 带检索的 AI | **Trinno** |
|---|---|---|---|
| 检索 | 凭记忆（会编） | 有网就搜，来源混杂 | 五大权威库并行，中英双语，**来源逐条可点** |
| 方法 | 无结构 | 提示词模板 | **TRIZ / PRISMA / SWOT / 5W1H 内建引擎**，有推理链 |
| 产物 | 一段文字 | 一段带链接的文字 | **落盘的项目结构**：8 个阶段文件夹 + 真实 PDF + 逐节成稿 |
| 引用 | 不可核验 | 链接可能失效 | **必须指向已下载文件**，否则标 `manual-url` |
| 可复现 | 无 | 无 | **实验日志 + 棘轮 + 快照回滚** |
| 上下文 | 你手动贴 | 你手动贴 | **自动注入**编辑器状态、git 状态、项目指令、时间、当前人格——可展开看原文 |
| 模型 | 绑定一家 | 绑定一家 | **任何 OpenAI 兼容端点**（本地中转 / 托管模型），MCP + 自定义技能 |

---

## 5. 异议处理（准备好这六句）

| 客户说 | 你答 |
|---|---|
| **"AI 会编参考文献吧？"** | 结构上编不出来：成稿引用必须指向工作区里真实存在的下载文件，下载失败标 `manual-url` 交给人，示例内容标 `illustrative`。 |
| **"要额外付费 / 订阅吗？"** | MIT 开源，无订阅。模型费用由**你自己的 endpoint** 决定——接本地中转可以零边际成本，接托管模型按你自己的账单价。 |
| **"我们用的模型能用吗？"** | 任何 OpenAI 兼容端点，`responses` 与 `chat` 两种模式，可调 reasoning effort。换模型是改一行配置，不是换产品。 |
| **"数据安全怎么保证？"** | 端点由你控制（可全本地）；密钥存 VS Code secret storage；运行时只显示 endpoint origin，不打印密钥。 |
| **"得先学 TRIZ 才能用？"** | 不用。直接问，`/contradiction`、`/principles` 这些命令是给想深入的人准备的后门。 |
| **"会不会把我仓库改坏？"** | 文件工具 + 权限/沙箱、可配置的写入策略；上下文注入只读；实验走快照，随时可回退。 |

---

## 6. 十分钟 Demo 脚本（照着念就行）

```text
每分钟一句,十句讲完。
```

1. **开场（0:00）**：打开空文件夹，「我要把"金属双极板成形"这个方向做成一篇专利。」
2. **`/init`**（0:30）：8 个阶段文件夹 + `AGENTS.md` 自动长出来——"研究是有结构的，不是聊天记录。"
3. **`/search`**（1:30）：看着五个库并行返回，"这些不是我编的，你随时点开原始来源。"
4. **`/contradiction`**（3:00）："成形精度 vs 制造成本"→ 39×39 矩阵 → 原理 10、35、19 + 推理。
5. **`/download`**（4:30）：12 源竞速，PDF 落到 `06_References/`——"引用从此有实物。"
6. **`/s-curve`**（5:30）：S 曲线 + Hype Cycle 图直接存进 `02_TRL/`。
7. **`/patent`**（6:30）：逐节起草，每条引用指向刚下载的文件。
8. **收尾（8:30）**："全程没离开编辑器，没有一个字是'信我'——每步都能查。"
9. **加一句钩子（9:00）**："AutoResearch 还能让它自己跑实验，跑坏了自动回滚。"

---

## 7. 可复用文案块

### 7.1 朋友圈 / 微博（短）

> 写专利最贵的不是写，是"不知道自己不知道"。
> Trinno：五库并行检索 → TRIZ 矛盾矩阵找解法 → PDF 全部落盘 → 逐节成稿，引用条条能点开。
> 装在 VS Code 里，模型用你自己的。MIT 开源。

### 7.2 微信群 / 群公告（一条消息）

> 推荐个写专利/综述的工具 **Trinno Research Assist**（VS Code 扩展，MIT 开源）。
> 干的活：`/search` 并行 Google Patents + USPTO + OpenAlex + Crossref + Semantic Scholar，`/download` 12 个源抢 PDF，`/contradiction` 用 39×39 TRIZ 矩阵给发明原理，`/patent` 逐节起草——引用必须是真下载过的文件，不许编。
> 模型接你自己的 OpenAI 兼容端点（本地也行）。装完 `/init` 就能用。链接：[Marketplace](https://marketplace.visualstudio.com/items?itemName=Open1s.trinno-research)

### 7.3 公众号 / 知乎开头（痛点切入）

> 一个课题组做现状检索，通常是这样开始的：打开五个数据库、十几个标签页、三个 Excel 表，两周后写了三页笔记，还不敢确定"漏没漏关键专利"。
>
> 问题不在于不努力，而在于**检索、分析、成稿是三个割裂的动作**，中间全靠人肉搬运。
>
> Trinno 把这三段接成一条流水线：检索（五库并行、中英双语）→ 分析（TRIZ 矛盾矩阵、S 曲线、PRISMA）→ 成稿（逐节起草，引用指向真实下载的文件）。人只负责判断，搬运交给它。

### 7.4 私信 / 邮件（B2B，给研发或代理所）

> 主题：把"检索→分析→交底书"压进一个工作区
>
> X 总，
> 看到贵司在做 ______ 方向的专利布局。我们做了个 VS Code 扩展 **Trinno**，把研发侧最耗时的三段接起来了：现有技术检索（五库并行、中英双语）、TRIZ 结构化求解（39×39 矛盾矩阵 + 40 原理 + ARIZ）、交底书逐节起草（每条引用指向已下载文件，导出为 Markdown 可直接进流程）。
> 两个点可能对你们特别有用：① 引用可核验——不存在"AI 编的参考文献"，下载失败的来源会明确标出来等人处理；② 模型可以接你们自己的端点，数据不出企业。
> 要不要我用你们一个真实选题跑一遍 15 分钟演示？MIT 开源，装上就能试。

### 7.5 GitHub Discussion / Hacker News 简介（EN）

> **Trinno Research Assist** — a VS Code extension that takes a research idea all the way to a patent draft or paper draft without leaving the editor.
>
> It searches five real databases in parallel (Google Patents, USPTO PatentsView, OpenAlex, Crossref, Semantic Scholar; EN+ZH), races 12 open sources for the actual PDF, applies a 39×39 TRIZ contradiction matrix (623 cross-validated cells) to the technical bottleneck, then drafts section by section — where every citation must point at a file it actually downloaded, and every unreachable one is flagged `manual-url` instead of invented. AutoResearch runs the propose → act → evaluate → ratchet loop with per-run logs and snapshot rollback. Bring your own OpenAI-compatible endpoint (local relay or hosted). MIT.

---

## 8. 现场可引用的硬事实（都有出处）

| 事实 | 出处（可直接打开核对） |
|---|---|
| 8 阶段流水线 `01_Discover` … `08_AutoResearch` | `src/bos/slash-commands/init.ts`、`src/bos/infrastructure/persistence/phase_writer.ts` |
| `/search` 五库并行（Google Patents / USPTO PatentsView / OpenAlex / Crossref / Semantic Scholar） | `src/bos/infrastructure/search/multi_source_search.ts` 及各库 adapter |
| `/download` 12 个开放源竞速落盘 | `src/papers/sources/`（arxiv、biorxiv、crossref、europe_pmc、openalex、pubscholar、publisher_direct、sci_hub、semantic_scholar、unpaywall、zenodo、direct_url） |
| 39×39 矩阵、623 个有效格 / 1 482 组参数对 | `src/bos/domain/contradiction/matrix.ts`、`src/bos/infrastructure/triz/contradiction_matrix_store.ts`、CHANGELOG v2.0.0 |
| 40 原理 / ARIZ-85C / 物场 / 理想度 / S 曲线 | `src/bos/slash-commands/`：`principles.ts`、`ariz.ts`、`su-field.ts`、`ideality.ts`、`s-curve.ts` |
| 引用必须指向真实下载文件（`manual-url` / `illustrative`） | `src/bos/prompts/`、`docs/prompts.md` |
| AutoResearch 提出 → 行动 → 评估 → 棘轮（状态落 `08_AutoResearch/auto_state.json`，最多 50 轮） | `src/bos/slash-commands/auto.ts` |
| `/undo` 用 jj 快照回退（端到端有测试覆盖） | `src/bos/slash-commands/undo.ts`、`src/test/suite/undo-e2e.test.ts` |
| 每轮自动注入编辑器 / git / 项目指令 / 时间 / 人格，可展开看原文 | `src/chat/auto_context.ts`、`/context` |
| 任何 OpenAI 兼容端点 + MCP + 技能 | `src/bos/infrastructure/config/`、`docs/configuration.md` |
| 250 个自动化用例通过、CI 全绿、Marketplace + Open VSX 双渠道 | `npm run test:tools`、`.github/workflows/ci.yml` |

> 不要编数字：**用户量、转化率、节省时间百分比**一律不写进文案，除非有真实数据支撑。上面这张表就是全部可引用的量化事实。

---

## 9. 行动号召

1. **装**：[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Open1s.trinno-research) · [Open VSX](https://open-vsx.org/extension/Open1s/trinno-research)（VSCodium / Theia / code-server / Gitpod 用 Open VSX）
2. **配**：一条 OpenAI 兼容端点 + 一个 Key，存进 secret storage
3. **跑**：`Cmd+Shift+C` 打开面板 → `/init <你的选题>` → `/search <技术关键词>` → `/contradiction <瓶颈>`
4. **问**：[GitHub Issues](https://github.com/open1s/trinno/issues) · [常见用法](Usage) · [配置说明](Configuration)

---

## 10. 渠道投放建议（按杠杆排序）

| 渠道 | 内容形态 | 用上面的哪一块 |
|---|---|---|
| GitHub README 首屏 + Marketplace 描述 | 一句话 + 30 秒认识 | §1、§7.5 |
| 小红书 / B 站 / 知乎 | Demo 录屏（10 分钟脚本） | §6 |
| 微信公众号 / 知乎专栏 | 痛点长文 + 一次真实跑通 | §7.3 |
| 科研微信群 / 导师群 / 课题组 | 一条消息 + 链接 | §7.2 |
| 企业研发 / 代理所 BD | 私信 + 15 分钟定制演示 | §7.4、§5 |
| 学术会议 / 展会 | 3 分钟现场演示（§6 压缩版） | §6 的 1/2/4/7 步 |

---

**相关**：[首页](Home) · [快速上手](Getting-Started) · [使用手册](Usage) · [TRIZ 方法](TRIZ-Methods) · [AutoResearch](AutoResearch) · [配置说明](Configuration)
