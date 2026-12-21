# QA Gate MT-58 (`bl-58`) — Game Over Scoreboard Proud Wall-Mount Clearance Fix

**Status:** `PASS` (`20/20` combined checks across `MT-58`, `MT-47`, `QA Gate HD`, `QA Gate HH`, and `MT-23` Suite 9; `0` CS errors/warnings)

## Changes Implemented
1. **`GameOverLeaderboardUI.cs`:**
   - Updated `BoardWallMountOffsetMeters` from `0.045f` -> `0.095f` and tightened `ScoreboardBacking` depth constants (`BackingLocalCenterZ = 0.016f`, `BackingThicknessZ = 0.024f`, `BackingRearLocalDepthFromRoot = 0.028f`, `MinProudWallFaceClearanceMeters = 0.022f`).
   - Added zero-alloc `ComputeProudWallMountedBoardPosition(...)` using pre-allocated `Physics.RaycastNonAlloc` (`WallProbeHits[16]`) across a 9-point footprint (center, inner, and outer corners around MR window cutouts) probing along `-MountedWallInwardNormal` from `RequiredFrontStandingClearanceMeters` (`1.45m`) inward, clamping the board root forward along `MountedWallInwardNormal` so the rear face of `ScoreboardBacking` ALWAYS sits `>= 0.022m` (`0.87 in`) proud of the interior drywall collider face across all 4 Procedural Full-VR `0.14m` themes and MR `0.14m` boundary walls.
   - Kept the locked floor Game Over VIP Radio strictly untouched at `RadioWallStandoffMeters = 0.3048f` (`1.0 ft`, `0` `TUNE` buttons, `Zombie Game Over.wav`).
2. **Verification Suites:**
   - Added [MT58GameOverBoardWallClearanceQAVerification.cs](file:///e:/Antigravity%20Projects/BarricadeGameQuest/unity/Assets/_Project/Editor/MT58GameOverBoardWallClearanceQAVerification.cs) (`RunQAGateMT58`).
   - Updated [HardeningBatchHQAVerification.cs](file:///e:/Antigravity%20Projects/BarricadeGameQuest/unity/Assets/_Project/Editor/HardeningBatchHQAVerification.cs) `HBH4` wall-distance upper bound to accept proud collider-clamped offsets (`[0.090m..0.155m]`).

## Verification Results
- **`QA Gate MT-58`:** `3/3 PASS`
  - `MT58_1_ConstantsAndRadioStandoffParity`: `BoardWallMountOffsetMeters=0.095m`, `RadioWallStandoffMeters=0.3048m`
  - `MT58_2_ProceduralFullVR4ThemesProudClearanceAndZeroOcclusion`: `4/4` themes (`LivingRoom`, `Cabin`, `Warehouse`, `Basement`), `worstClearance=0.0220m (>=0.020)`, `occlusions=0`, `radio=0.3048m`, `tune=0`
  - `MT58_3_MRBoundaryWallProudClearanceAndZeroOcclusion`: `clearance=0.0670m (>=0.020)`, `occlusions=0`, `radioDist=0.3048m`, `tuneBtns=0`
- **`MT-47`:** `4/4 PASS`
- **`QA Gate HD` (`HardeningBatchDQAVerification`):** `3/3 PASS`
- **`QA Gate HH` (`HardeningBatchHQAVerification`):** `4/4 PASS`
- **`MT-23` Suite 9:** `6/6 PASS` (`uncleanedLeaks=0, testingImports=0, hotPathViolations=0, unguardedOVR=0`)

## Next Queued Backlog Items
- `bl-59` (`MT-59`): Automated 13-Shot 1920x1080 GPU Visual Proof Screencap Suite
- `bl-24` (`MT-24`) + `p7-2` remain `in_progress` pending physical Meta Quest 3 15-minute live hardware soak.
