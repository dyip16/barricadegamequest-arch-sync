# QA Gate MT-120 — Regression Re-Check (2026-12-22 09:31)

`bl-120` (`MT-120`) was already implemented in commit `2c63fd5` and marked `done`. Re-ran `RunQAGateMT120` after the `bl-131`..`bl-133` changes (headless, EXIT=0).

| Check | Result | Details |
|---|---|---|
| MT120-T1 Pod half scale, height & lectern pitch | PASS | scale=0.500, heightY=1.050 m, pitch=15.00°, topAwayDot=0.259 |
| MT120-T2 Wing inward concave fold | PASS | dotToPlayer=0.9841 (>0.9781), dotToMain=0.9683 (<0.9848) |
| MT120-T3 Pod red [X] close & [? CONTROLS] toggle | PASS | topRight, init, closedX, reopened, toggledOff all True |
| MT120-T4 Host Room Setup controls toggle (Gate + Wizard) | PASS | gate & wizard: open, 0.5x scale, close [X] all True |

**SUMMARY: 4/4 PASS** — no regressions, no code changes. Next queued: `bl-121` (`MT-121`).
