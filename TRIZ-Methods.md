# TRIZ Methods

Trinno implements several core TRIZ methods for systematic innovation.

## Contradiction Matrix

Identify technical contradictions between system parameters and find resolving principles from the 40 inventive principles.

**Command**: `/contradiction` or `/contra`

The analysis outputs:
- Problem description
- Improving parameter
- Worsening parameter
- Suggested inventive principles

## 40 Inventive Principles

1. Segmentation
2. Extraction
3. Local quality
4. Asymmetry
5. Merging
6. Universality
7. Nested doll
8. Anti-weight
9. Preliminary anti-action
10. Preliminary action
11. Beforehand cushioning
12. Equipotentiality
13. The other way round
14. Spheroidality
15. Dynamicity
16. Partial or excessive actions
17. Another dimension
18. Mechanical vibration
19. Periodic action
20. Continuity of useful action
21. Skipping
22. Blessing in disguise
23. Feedback
24. Intermediary
25. Self-service
26. Copying
27. Cheap short-living
28. Mechanics substitution
29. Pneumatics/hydraulics
30. Flexible shells/thin film
31. Porous material
32. Color changes
33. Homogeneity
34. Discarding/recovering
35. Parameter changes
36. Phase transitions
37. Thermal expansion
38. Accelerated oxidation
39. Inert atmosphere
40. Composite materials

**Command**: `/principles` or `/princ`

## S-Curve / TRL Assessment

Technology maturity assessment with S-curve visualization and Gartner Hype Cycle overlay.

**Command**: `/s-curve` or `/sc`

Output includes:
- SVG chart saved to `02_TRL/s_curve.svg`
- TRL assessment (1-9)
- Hype Cycle phase mapping

Lifecycle phases: emergence → growth → maturity → decline → exit

## Substance-Field Analysis

Model systems as interactions between two substances and a field to find standardized solutions.

**Command**: `/su-field` or `/sf`

## Ideality Evaluation

Calculate system ideality as the ratio of useful to harmful functions.

**Command**: `/ideality` or `/ideal`

## Related

- See [Usage](Usage) for command reference
- See [Getting-Started](Getting-Started) for workflow guide