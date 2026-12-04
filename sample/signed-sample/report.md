# CAIN-A75-075 Delegation Measurement Review

**Verdict:** VERIFIED

> Recomputes a study of work delegated to agents: each unit's task, authority, observed duration from its run record, result, rework and human reviewer, with estimated and observed effort kept apart and time saved counted only against a measured baseline.

| # | Verdict | Units | Rework rate | Agent minutes | Estimated minutes | Observed time saved | Failed checks |
|---|---|---|---|---|---|---|---|
| 0 | SOUND | 5 | 0.2 | 103.5 | 555.0 | 112.0 |  |

## What this proves and what it does not
- Proves: every delegated unit was a hashed task delegated by a named human under a valid, covering grant; its duration equals its run record; its result was reviewed by a named human other than the agent, with rework recorded; estimated and observed effort are reported apart and observed time saved is counted only against measured baselines; and the published totals and method match.
- Does not prove: that the run records are complete, that the baseline humans worked at a normal pace, or that the sample is representative. It is a study-record review.
- Verify offline: `python3 verify_offline.py run.json --pinned-key jerqOxjl2Jr3aABkAGvF4V9Asct/Y2uDnMqTDV90eOE=`
