# AutoResearch Loop

The AutoResearch loop implements an autonomous iterative research cycle based on Karpathy's research agent pattern.

## How It Works

```
propose → act → evaluate → ratchet
```

1. **Propose**: Define a hypothesis and research scope
2. **Act**: Execute experiments or modifications
3. **Evaluate**: Compare results against fixed metrics
4. **Ratchet**: Keep successful changes, revert failures

## Starting AutoResearch

```
/auto <your hypothesis>
```

Examples:
```
/auto improving battery cycle life through electrolyte additive optimization
/auto reducing catalyst poisoning in fuel cells
```

## Research Scope

Define boundaries in `08_AutoResearch/scope.md`:
- Research questions
- Constraints
- Available resources
- Forbidden approaches

## Evaluation Metrics

Define fixed metrics in `08_AutoResearch/eval.md`:
- Primary metric (must improve)
- Secondary metrics (side effects to track)
- Pass/fail thresholds

## Experiment Logging

Every iteration is logged to:
```
08_AutoResearch/experiments/log_{N}.md
```

Each log entry contains:
- Hypothesis
- Before/after metrics
- Verdict (kept or reverted)

## Undo Support

AutoResearch uses `jj` (jujutsu) for version control. Each iteration is snapshotted, enabling granular undo.

**Command**: `/undo` — reverts the last AI prompt

For AutoResearch specifically, failed experiments auto-revert to the last good snapshot.

## Related

- See [Getting-Started](Getting-Started) for basic workflow
- See [Usage](Usage) for all commands