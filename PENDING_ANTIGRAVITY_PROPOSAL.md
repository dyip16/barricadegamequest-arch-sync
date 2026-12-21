# QA Gate MT-49 (`bl-49`) — Verification Report

- **Ticket:** `bl-49` / `MT-49` — Hazmat / Hazard Gloves (`player_gloves_hazard_left/right.fbx`) Blender 5.3 Finger-Weight Isolation & Live Swap Pose Re-Bind
- **Status:** **PASS (`12/12` glove checks + `QuestBudgetAuditor` `82/82` + `MT-23` Suite 9 `6/6`, `0` CS errors, `0` CS warnings, `UTF-8 BOM = False`)**

## Changes Implemented
1. **Blender 5.3 Isolated-Finger Skinning (`art/scripts/fix_tactical_glove_finger_weights.py`):**
   - Extended cleft-blocked multi-source geodesic Dijkstra weight isolation to process all 4 glove FBXs (`player_gloves_tactical_left/right.fbx` + `player_gloves_hazard_left/right.fbx`) with dedicated bone-aligned & mesh-gap-measured cleft profiles (`TACTICAL_CLEFT_PROFILE`, `HAZARD_CLEFT_PROFILE`), reducing Hazard glove cross-finger vertices from `729 -> 0` while preserving `.fbx.meta` GUIDs, `26`-bone / `19`-joint OpenXR armatures, and `Mat_Cos_player_gloves_hazard` material bindings.
2. **Dynamic Live Swap Pose Re-Bind (`VRHandPoseBlender.cs` & `DevRoomPlayerCosmeticRig.cs`):**
   - Added `VRHandPoseBlender.SetVisualHandRoot(Transform newVisualHandRoot)` to cleanly clear stale joint/renderer caches, re-bind all 19 finger joints and rest bind poses, recalibrate local hinge/splay/twist axes, preserve any active weapon anchor lock at unit scale, and immediately apply the active pose blend.
   - Wired `DevRoomPlayerCosmeticRig.EquipGloves()` to call `VRHandPoseBlender.SetVisualHandRoot(...)` on Left and Right hand anchors whenever gloves are swapped.
3. **All-4-Glove + Live Swap QA Suite (`GloveSkinningIsolationQAVerification.cs`):**
   - Extended to audit all 4 glove FBXs (`Tactical Left/Right` + `Hazard Left/Right`) plus live runtime Tactical -> Hazard swap re-binding and 19-joint weapon grip presets (`Flashlight`, `Pistol`, `NailGun`) + live index trigger curl.

## Headless QA Gate Results
- **`QA Gate MT-49`:** `12/12 PASS (0 FAIL)`
  - Tactical & Hazard `.fbx.meta` GUIDs preserved (`Hazard L=f86fe45a0891a980138c1c245c45b4de`, `Hazard R=96be5fd983f3d941bfb197f1b23360be`), `smrBones=26`, `boundJoints=19/19`.
  - All 4 gloves: `crossFingerVerts=0`, `zeroVerts=0`, `nonUnit=0`, `maxIndexChainDisp=0.0000mm`, `maxGeoDistalIndexDisp=0.0000mm` (`<= 2.000mm`) at `85 deg` Middle/Ring/Little curl (`117.18mm` Hazard / `125.12mm` Tactical deformation).
  - Live Swap Tactical -> Hazard (Left & Right): `tacBound=19/19`, `hazBound=19/19`, `hazardChildJoints=True`, `presetsAndTriggerOk=True`, `anchorLockOk=True`.
- **`QuestBudgetAuditor`:** `82/82 PASS` (`OverBudget=0`, `MissingMats=0`).
- **`MT-23` Suite 9:** `6/6 PASS` (`uncleanedLeaks=0`, `testingImports=0`, `hotPathViolations=0`, `unguardedOVR=0`, `hoverGC=0B`).
