# KSR-14 — fixed-depth operator content (mined vs random)

**Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED

**Verdict:** **NOT_SUPPORTED**, powered at **MDE 0.0428 INT / 0.0433 BOOL**.

| domain | BASE | MINED | RANDOM | HUMAN | 2× compute |
|---|---|---|---|---|---|
| INT | 0.419 | **0.557** | 0.477 | 0.535 | 0.419 |
| BOOL | 0.338 | **0.534** | 0.565 | 0.470 | 0.338 |

- vs baseline: **+0.139 / +0.196**
- vs 2× compute: same
- vs random content: **+0.080 INT / −0.031 BOOL**
- vs human library: **+0.023 INT / +0.064 BOOL**

The content effect is **domain-specific**: it beats random on INT, loses on BOOL; beats human on BOOL, not INT. Under the both-domain rule, **NOT_SUPPORTED**.

## Conclusion
Holding depth fixed removes the earlier confound: there is no stable "mined content" advantage across domains at this scale. The operator-content line is not a general lever.

## Next bottleneck
Test cross-salt stability of the INT effect and a **conditional/selection operator** (not a flat primitive). If neither transfers, close the operator-content line as domain-specific.

AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED.
