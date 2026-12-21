# QA Gate MT-66 (`bl-66`) — Verification Report

- **Ticket:** `bl-66` (`MT-66`) — Stylized 4-Tier Conical Blender 5.3 Cabin Pine Trees, Title Card MR Badge Clearance & Front-Lit Squirts Spotlight
- **Status:** **PASS (`20/20` checks + `82/82` FBX budget audit, `0` CS errors/warnings, `0` over-budget assets)**

## Implemented Changes
1. **Stylized 4-Tier Conical Blender 5.3 Cabin Pine Trees (`art/scripts/build_stylized_cabin_pine.py`, `cabin_pine_tree.fbx`, `MainGameplaySceneBuilder.cs`):**
   - Authored and ran headless Blender 5.3 generator exporting `unity/Assets/_Project/Art/Models/cabin_pine_tree.fbx` in place (preserving `.fbx.meta` GUID): watertight 4-tier scalloped conical evergreen (`536` tris, `4.22 m` tall, `bottomR = 1.240 m`, `topQuarterR = 0.420 m`, taper ratio `0.339 < 0.45`).
   - Replaced primitive cube foliage (`Foliage_Low`/`Mid`/`Top`) in `MainGameplaySceneBuilder.BuildStylizedPineTree()` with `cabin_pine_tree.fbx` wired to persisted `ComicHorrorToon` materials (`_matTrimWood` bark + `Mat_CabinPine_Foliage.mat`), preserving `MT-37`'s trunk-only `0.28 m` `CapsuleCollider` (`7/7` trees, `minNorthTreeZ = 11.00 m`).
2. **Title Card `PART_MR_Badge` Clearance & Forward-Overhead `GateTheatricalSpotlight` (`SessionLaunchGateController.cs`, `MainGameplaySceneBuilder.cs`):**
   - Raised `BootVoid_TitleCard_BoardToDeathMR` (`localPosition.y = 0.85f`) and `Lobby_Hero_TitleCard_BoardToDeathMR` (`localPosition.y = 1.37f`) so `PART_MR_Badge` maintains `0.0818 m` (boot) and `0.0873 m` (lobby hero) clear vertical air gaps above the panels beneath (`>= 0.060 m`).
   - Adjusted `GateTheatricalSpotlight` (`spotAngle = 54.5°`, `innerSpotAngle = 48.0°`, `range = 5.0 m`, `intensity = 12.0`, `overheadPos = 0.65 * panelDist, y = 3.18 m`, `focusTarget = 1.88 * panelDist`) so Squirts' sculpted 3D face receives direct front-overhead key illumination (`faceDot = 0.463 >= 0.45`) while preserving pitch-black outer Cabin (`bgMeanLum = 0.00000`) and crisp floor shadow (`98.1%` drop).

## Verification Results
- **QA Gate `MT-66` (`MT66ConicalPinesAndTitleCardPolishQAVerification.RunQAGateMT66`, GPU):** **`3/3 PASS`**
  - `MT66-T1-ConicalPineFbxAndZeroCubeFoliage`: `tris=536 (300..750), bottomR=1.240m, topQuarterR=0.420m, taperRatio=0.339 (<0.45), trees=7/7, cubeFoliage=0, nullMats=0`
  - `MT66-T2-TitleCardMRBadgeClearance`: `heroGap=0.0873m (>=0.060m), bootGap=0.0818m (>=0.060m)`
  - `MT66-T3-SquirtsSpotlightAngleAndGPUShadow`: `faceDot=0.463 (>=0.45), bgMeanLum=0.00000 (<=0.008), litLum=0.2095 (>=0.14), shadowLum=0.0039, drop=98.1% (>=35%)`
- **QA Gate `MT-57` (GPU):** **`3/3 PASS`** (`bgMeanLum=0.00000`, `litLum=0.2095`, `drop=98.1%`, `activeAddShadowCasters=0`, `restoredBgMeanLum=0.3494`)
- **QA Gate `MT-34`:** **`4/4 PASS`**
- **QA Gate `MT-37`:** **`4/4 PASS`** (`7/7` tight `0.280m` trunk capsules, `foliageCols=0`, `minNorthTreeZ=11.00m`, `0 B` GC)
- **`QuestBudgetAuditor`:** **`82/82` FBXs (`OverBudget=0`, `MissingMats=0`)**
- **`MT-23` Suite 9:** **`6/6 PASS`**
