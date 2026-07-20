# Trinno Research Assist

**AI copilot for patent · paper · academic research.**

Trinno guides you through a structured 8-phase TRIZ innovation analysis — from discovering prior art to drafting a patent/paper to autonomous iterative research. It integrates an AI research assistant directly into your editor, so you never leave your workflow.

## Quick Start

1. **Install** from [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Open1s.trinno-research)
2. **Open** a workspace folder — Trinno auto-detects or creates the 8-phase directory structure
3. **Set your API key** in `~/.bos/conf/config.toml`
4. **Open the panel** — click the Research Assistant icon in the activity bar or press `Cmd+Shift+C`
5. **Start with `/init`** to scaffold your project, then `/search <topic>` to find prior art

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

## Features

- **TRIZ-powered**: 40 inventive principles, contradiction matrix, S-curve, su-field analysis
- **Multi-methodology**: TRIZ, PRISMA, SWOT, PEST, 5W1H, PICO
- **Multilingual search**: EN + ZH queries in parallel
- **Paper downloader**: races 9+ sources (arXiv, biorxiv, OpenAlex, Zenodo, etc.)
- **Subagent orchestration**: parallel background research with notifications
- **AutoResearch loop**: autonomous iterative research with jj-backed undo
- **Incremental drafting**: patent/paper written section by section

## Links

- [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Open1s.trinno-research)
- [GitHub Repository](https://github.com/open1s/trinno)
- [Report Issue](https://github.com/open1s/trinno/issues)