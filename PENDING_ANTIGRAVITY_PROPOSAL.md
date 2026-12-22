# QA Gate MT-121 — 2-Step Controller-First MR Wizard Overhaul (2026-12-22)

**Result: `RunQAGateMT121` 7/7 PASS** (headless, EXIT=0, 0 CS errors/warnings)

| Check | Result | Details |
|---|---|---|
| T1 Portal non-overlap ≥ 12 in (MT-133 S4) | PASS | overlap & 8 in gap rejected, 16 in gap accepted, ghost red + `OVERLAPS EXISTING OPENING`, RoomPortalManager rejects overlapping door |
| T2 Framed timber Breach Rift | PASS | 0 capsules, 0 purple glow apertures, dark void + splintered frame, 19 renderers |
| T3 Wall-space formula + difficulty | PASS | 10'x10'→4, 16'x13'→6, 24'x18'→9; VERY EASY / EASY / MEDIUM (BALANCED) / HARD / VERY HARD (REC. MAX) |
| T4 DOORS / PORTALS steppers | PASS | 2 doors + 1 portal auto-placed, 0 overlaps (also at cap), capped at rec. max, balance nag disabled |
| T5 Stick resize / [A/X] erase / [B/Y] cycle | PASS | ±3 in W/H, aimed erase + Undo, Window→Door→Breach Portal→Window, badge text |
| T6 Step 2 SAVE & PLAY auto-mirror | PASS | mirror on longest clear wall, clear of all portals, wizard closed |
| T7 Closed-loop edge insert (MT-133 S2) | PASS | 4→5 corners on nearest wall; mid-room stray click still rejected |

**Regression:** MT-112 6/6, MT-113 5/5, MT-114 4/4, MT-116 5/5, MT-120 4/4, MT-131 4/4, MT-132 3/3, MT-32 6/6, MT-95 PASS, Batch 4 10/10, MT-133 chaos audit PASS (findings 3 → 1).

**Pre-existing (not caused by MT-121):** Hardening Batch A 4/5 — `HBA2_WindowSafetyZoneMinusZ outdoorIgnored=False`; identical failure on a baseline run with the MT-121 changes stashed.

**Behavior notes:** [A/X] deletes only when aimed at a portal/corner/wall (otherwise keeps MT-112 summon / wrist-dock); [B/Y] cycles tools in Step 2 and keeps MT-114 quick-undo in Step 1/3; W/H ±6 in buttons replaced by thumbstick resize.

Next queued: `bl-134` (`MT-134`).
