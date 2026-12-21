# QA Gate MT-37 (`bl-37`) — Unstick Exterior Cabin Lobby Zombies from Pine Trees & Add 3D Carved Timber Mirror/Station Frames

- **Timestamp:** `2026-12-20 21:08 EST`
- **Status:** **PASSED (`19/19` Headless QA Assertions PASS across `MT-37`, `MT-23`, `QA Gate HF`, and `MT-35`, `0` CS Errors, `0` Project Warnings)**
- **Honest-Gate Lock Check:** `bl-24`, `Phase 6`, `Phase 8`, and `Phase 8 -> p7-2` remain strictly `"in_progress"` pending physical Meta Quest 3 live 15-minute hardware soak.

## Files Modified / Created
1. `unity/Assets/_Project/Scripts/AI/LobbyExteriorZombieWanderer.cs`
   - Added zero-GC `IsWaypointClearOfStaticObstacles(Vector3 candidateWorld, float minClearanceXZ)` using static `WanderOverlapBuffer` (`Physics.OverlapSphereNonAlloc`) rejecting candidate waypoints within `1.20m` XZ of any pine tree trunk or static obstacle collider.
   - Added zero-GC `< 0.10m` over `0.75s` stall detection & automatic fresh-waypoint reroll (`StallRerollCount`, `_stallSamplePos`, `_stallSampleTimer`, `minPauseSeconds = 1.05f`, `maxPauseSeconds = 1.45f`).
2. `unity/Assets/_Project/Editor/MainGameplaySceneBuilder.cs` + `unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_wrought_iron.mat` + re-baked `unity/Assets/_Project/Scenes/MainGameplay.unity`
   - Stripped all `BoxCollider`s from `Foliage_Low`, `Foliage_Mid`, and `Foliage_Top` across all `7` `SPECIAL_Cabin_Pine_Tree_*` instances, keeping strictly `1` tight `0.28m`-radius unit-scale `CapsuleCollider` on each trunk (`TrunkCollider`).
   - Moved North exterior pine trees to `z >= 11.00m` (`>= 10.8m`) and repositioned all `4` `LobbyYard_WanderingZombies` squarely inside the scenic `[6.2m .. 9.2m]` North window parade lane.
   - Upgraded `CreateStationCard` to unit-scale `(1, 1, 1)` roots and added `BuildStation3DTimberFrame(...)` building non-colliding `Station_3D_TimberFrame` rustic carved-timber + wrought-iron corner-bracket frames (`75` active frame meshes total, `0` colliders, `0` null materials) around `Shared_FullBody_Mirror` (with grounded base stand feet, carved top header plaque, and `0` obstruction over `MirrorGlass`), `Host_Control_Board` (preserving `Lobby_Hero_TitleCard_BoardToDeathMR`), and `ZToken_Unlock_Kiosk`, plus tidy Lobby prop walkways.
3. `unity/Assets/_Project/Editor/MT37CabinLobbyZombiesAndFramesQAVerification.cs` *(NEW)* — Headless `QA Gate MT-37` suite.
4. `docs/project-state.json` (UTF-8 **no BOM**) & `docs/MASTER_GDD.md` updated in lockstep.

## Verification Output (`19/19 PASS`)
1. **`QA Gate MT-37` (`MT37CabinLobbyZombiesAndFramesQAVerification.RunQAGateMT37`, `MT37_EXIT=0`, `4/4 PASS`):**
   - `MT37_PineTreeCollidersAndPositions`: `trees=7, foliageCols=0, tightTrunkCapsules=7/7 (maxR=0.280m), extraCols=0, minNorthTreeZ=11.00m (req>=10.8m)`.
   - `MT37_Wanderer30SecZeroStallAndZeroGC`: `frames=1800, globalMin5s=1.54m (req>=1.50m), gc120f=0B, minZ=6.77m, minTrunkDist=2.81m | [Watercooler:min5s=2.05m/tot=12.8m, Pinata:min5s=1.54m/tot=14.1m, Tracksuit:min5s=2.63m/tot=19.3m, Squirts:min5s=2.86m/tot=21.0m]`.
   - `MT37_WaypointTreeRejectionAndStallAutoReroll`: `rejects0.95mFromTrunk=True, acceptsClear7.5m=True, stallRerolls=1`.
   - `MT37_Station3DFramesAndUnobstructedMirror`: `framedStations=3/3 (meshes=75, frameCols=0, nullMats=0), mirrorFeet=True, mirrorPlaque=True, ironBrackets=True, mirrorGlassActive=True, mirrorObstructions=0, heroFoldOk=True`.
2. **`MT-23` Suite 9 (`MT23_EXIT=0`, `6/6 PASS`):** `0` material leaks, `0` Testing imports, `0` hot-path violations.
3. **`QA Gate HF` (`HardeningBatchFQAVerification.RunAllChecks`, `HBF_EXIT=0`, `4/4 PASS`):** `HBF4_ZeroGCExteriorTreeObstacleAvoidance` `wanderSteers=146, wanderMinSurf=0.640m, wanderCleared=True (finalZ=2.13)`.
4. **`QA Gate MT-35` (`MT35SinglePodLobbyUIDeduplicationQAVerification.RunQAGateMT35`, `MT35_EXIT=0`, `5/5 PASS`).**

## Next Recommended Backlog Ticket
- **`bl-39` (`MT-39`)** — Shared Blender 5.3 Constructive Carpentry Kit (`art/scripts/blender_carpentry_kit.py`) & Cycles `2048x2048` Master Furniture Atlas (`Mat_Furniture_MasterAtlas.mat`).
