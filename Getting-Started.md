# Getting Started

## 1. Initialize Your Workspace

Open a folder for your research project and run:

```
/init
```

This creates the 8-phase directory structure if it doesn't exist.

## 2. Search Prior Art

```
/search solid-state electrolyte lithium battery
```

Trinno searches patents, papers, and technical solutions in parallel (EN + ZH).

## 3. Analyze Contradictions

```
/contradiction
```

TRIZ contradiction matrix analysis to identify technical bottlenecks.

## 4. Explore Inventive Principles

```
/principles
```

Browse 40 TRIZ inventive principles to find solutions.

## 5. Download Papers

```
/download 10.1038/nenergy.2016.141
```

Downloads from the fastest available source (arXiv, biorxiv, OpenAlex, etc.).

## 6. Draft Your Patent

Type naturally in the chat:

```
patent a gas diffusion layer with gradient pore structure
```

The agent writes incrementally, section by section, grounding content in real research.

## AutoResearch Loop

For autonomous iterative research:

```
/auto <your hypothesis>
```

This runs a propose→act→evaluate→ratchet loop with jj-backed snapshots.

## Quick Reference

| Command | Purpose |
|---|---|
| `/init` | Scaffold workspace |
| `/search <query>` | Find prior art |
| `/contradiction` | TRIZ analysis |
| `/principles` | Browse solutions |
| `/s-curve` | Tech maturity |
| `/download <DOI>` | Get paper |
| `/auto <hypothesis>` | AutoResearch |
| `/compact` | Compact context |

## Next Steps

- See [Usage](Usage) for detailed command documentation
- See [Configuration](Configuration) to customize your setup