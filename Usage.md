# Usage

## Slash Commands

| Command | Description |
|---|---|
| `/init` | Scaffold 8-phase workspace |
| `/search <query>` | Search patents, papers, solutions (aliases: `/s`, `/find`) |
| `/contradiction` | TRIZ contradiction matrix (aliases: `/c`, `/contra`) |
| `/principles` | Browse 40 inventive principles (aliases: `/p`, `/princ`) |
| `/s-curve` | Technology maturity + Hype Cycle (aliases: `/sc`, `/scurve`) |
| `/ideality` | Evaluate system ideality (aliases: `/i`, `/ideal`) |
| `/su-field` | Substance-Field model (aliases: `/sf`, `/sufield`) |
| `/download <DOI>` | Download paper by DOI/arXiv/PMID (aliases: `/d`, `/dl`, `/get`) |
| `/auto <hypothesis>` | AutoResearch loop (aliases: `/a`, `/autoresearch`) |
| `/undo` | Undo last AI prompt via jj (alias: `/u`) |
| `/goal` | Set/track research goal (alias: `/g`) |
| `/ping` | Probe LLM token limits |
| `/sandbox` | Inspect sandbox mode (alias: `/sb`) |
| `/compact` | Compact conversation context |
| `/recover` | Trim stale messages on token limit |

## File References

Reference workspace files with `@`:

```
Please analyze the patents in @01_Discover/patents.json
```

## Session Management

- **New session**: `Ctrl+N`
- **Delete session**: `Ctrl+Z`
- **Switch model**: Click the model button in the status bar
- **Interrupt generation**: Press `Esc` or click ■

## Auto-Methodology Selection

Trinno automatically selects the right research method:

| Problem Type | Method |
|---|---|
| Technical bottleneck | TRIZ contradiction |
| Strategic/competitor | SWOT + PEST |
| Evidence synthesis | PRISMA |
| Clinical/biomedical | PICO → PRISMA |
| Emerging tech | PEST → SWOT |
| Undefined | 5W1H |

## Subagent Orchestration

Spawn background research agents:

| Tool | Purpose |
|---|---|
| `spawn_agent` | Launch subagent with skill + goal |
| `list_agents` | List running agents |
| `get_agent_result` | Pull agent output |
| `stop_subagent` | Cancel running agent |

Subagents are read-only by design and can load custom skills.

## Incremental Drafting

For patents and papers, content is written section by section to prevent context overflow. Each section is marker-anchored and can be revised independently.

## Next Steps

- See [Configuration](Configuration) for advanced settings
- See [Development](Development) for contributing