# QA Gate MT-36 (`bl-36`) — Tactical Glove Isolated-Finger Vertex Weight Cleanup in Blender 5.3

- **Timestamp:** `2026-12-20 20:57 EST`
- **Status:** **PASSED (`19/19` Headless QA Assertions PASS + `QuestBudgetAuditor` PASS, `0` CS Errors, `0` Project Warnings)**
- **Honest-Gate Lock Check:** `bl-24`, `Phase 6`, `Phase 8`, and `Phase 8 -> p7-2` remain strictly `"in_progress"` pending physical Meta Quest 3 live 15-minute hardware soak.

## Root Cause Found Before Cleanup
- Headless inspection of `player_gloves_tactical_left.fbx` and `player_gloves_tactical_right.fbx` revealed **`508 / 1,829` vertices** carried cross-finger bone weights (`48 / 146` distal Index vertices were partially or `100%` weighted to `Middle*` bones due to legacy nearest-bone fallback skinning + bone-Z offset relative to mesh finger centroids).

## Files Modified / Created
1. `art/scripts/fix_tactical_glove_finger_weights.py` *(NEW)* — Deterministic headless Blender 5.3 script:
   - Builds an in-memory `0.5 mm` spatially welded surface topology graph (without mutating mesh vertices, polygons, normals, or UVs) so UV-seam duplicate vertices always receive identical region labels and weights.
   - Runs cleft-blocked multi-source geodesic Dijkstra propagation combined with slanted anatomical finger-cleft separating planes (`Index|Middle`, `Middle|Ring`, `Ring|Little`, and `Thumb|Index/Palm`) to partition every vertex into strictly one chain (`Base`, `Thumb`, `Index`, `Middle`, `Ring`, or `Little`).
   - Computes smooth C1 Hermite weight falloffs strictly between adjacent parent-child bones of the SAME finger chain (`Wrist <-> Palm <-> Metacarpal <-> Proximal <-> Intermediate <-> Distal`), normalized to `1.0`, `<= 2` bones/vertex, with `*Tip` bones marked `use_deform = False`.
   - Preserves all `26` OpenXR bone names, hierarchy, bind-pose matrices (`<= 0.000006` diff), and `Mat_Cos_player_gloves_tactical` material slot while re-exporting both FBXs in place (plus updating source `.blend` files) with `.fbx.meta` GUIDs untouched.
2. `unity/Assets/_Project/Art/Models/player_gloves_tactical_left.fbx` & `player_gloves_tactical_right.fbx` *(RE-EXPORTED IN PLACE, `.fbx.meta` GUIDs UNTOUCHED)* + `art/blender/player_gloves_tactical_left.blend` & `player_gloves_tactical_right.blend`.
3. `unity/Assets/_Project/Editor/GloveSkinningIsolationQAVerification.cs` *(NEW)* — Headless `QA Gate MT-36` suite checking `.fbx.meta` GUIDs, material binding, `19`-joint binding, per-vertex zero cross-finger bone weights, and `SkinnedMeshRenderer.BakeMesh` snapshot displacement at bind pose vs `Middle/Ring/Little = 85 deg curl, Index = 0 deg curl`.
4. `docs/project-state.json` (UTF-8 **no BOM**) & `docs/MASTER_GDD.md` updated in lockstep.

## Verification Output (`19/19 PASS` + `QuestBudgetAuditor` PASS)
1. **`QA Gate MT-36` (`GloveSkinningIsolationQAVerification.RunQAGateMT36`, `MT36_EXIT=0`, `5/5 PASS`):**
   - `MT36_MetaGuidsAndRigIntegrity`: `leftGuid=a6d79465ed93f8c70cd729c202c8fad6 (match=True)`, `rightGuid=72ca7db8305c77b87fd9b33514e9b621 (match=True)`, `Mat_Cos_player_gloves_tactical`, `smrBones=(L:26,R:26)`.
   - `MT36_LeftGlove_ZeroCrossFingerWeights`: `verts=2603, boundJoints=19/19, crossFingerVerts=0, zeroVerts=0, nonUnit=0, counts=(Base:920,Thumb:237,Idx:407,Mid:353,Ring:384,Lit:302)`.
   - `MT36_LeftGlove_85DegCurlIndexIsolation`: **`maxIndexChainDisp=0.0000mm (n=407)`**, **`maxGeoDistalIndexDisp=0.0000mm (n=193)`** (`<= 2.000mm`), `maxMiddleRingLittleDisp=125.12mm`.
   - `MT36_RightGlove_ZeroCrossFingerWeights`: `verts=2603, boundJoints=19/19, crossFingerVerts=0, zeroVerts=0, nonUnit=0, counts=(Base:920,Thumb:237,Idx:407,Mid:353,Ring:384,Lit:302)`.
   - `MT36_RightGlove_85DegCurlIndexIsolation`: **`maxIndexChainDisp=0.0000mm (n=407)`**, **`maxGeoDistalIndexDisp=0.0000mm (n=193)`** (`<= 2.000mm`), `maxMiddleRingLittleDisp=125.12mm`.
2. **`QA Gate HG3` (`HardeningBatchGQAVerification.RunAllChecks`, `HG3_EXIT=0`, `8/8 PASS`):**
   - `HBG2_NineteenJointPerBoneGripsAndMirroredWrists`: `joints=(R:19,L:19), distinctDeg=(F-R:44.2,R-N:24.1,F-N:34.3), trigIdx=(R:32.2/28.2,L:32.2/28.2), trigMidDrift=0.000, minAimDot=0.961, gc=0B`.
   - All `HBG1`–`HBG8` checks PASS (`0` regressions).
3. **`QuestBudgetAuditor` (`RunQuestBudgetAudit`, `BUDGET_EXIT=0`, `PASS`):**
   - `player_gloves_tactical_left.fbx`: `1,796` tris, `1` mat, `PASS`.
   - `player_gloves_tactical_right.fbx`: `1,796` tris, `1` mat, `PASS`.
   - Total library triangles: `119,016` | Over-budget (`>8k` tris): `0` | Missing materials: `0`.
4. **`MT-23` Suite 9 (`MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard`, `MT23_EXIT=0`, `6/6 PASS`):**
   - `0` material leaks, `0` Testing imports, `0` hot-path violations, `0` CS errors/warnings.

## Next Recommended Backlog Ticket
- **`bl-37` (`MT-37`)** — Exterior Cabin Lobby Zombie Tree-Unstick + Framed Wall Stations (`Shared_FullBody_Mirror`, `Host_Control_Board`, `ZToken_Unlock_Kiosk`), or **`bl-39` (`MT-39`)** — Shared Blender 5.3 Constructive Carpentry Kit & Cycles `2048px` Master Furniture Atlas.
