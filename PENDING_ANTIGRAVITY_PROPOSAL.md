# QA Gate `MT-33` (`bl-33`) — Universal 'Barricade Anywhere' Backing & Multi-Room Interior Archway Zombie Breach/Flank AI

- **Timestamp:** `2026-12-20 20:26 -05:00`
- **Status:** **`17/17 PASS`** (`QA Gate MT-33` `5/5 PASS` + `MT-23` Suite 9 `6/6 PASS` + `QA Gate MT-32` Regression `6/6 PASS`), `0` CS errors, `0` warnings, `0 B` steady-state GC.

## Changes Implemented
1. **Universal 'Barricade Anywhere' Backing (`ProceduralVRRoomGenerator.cs` & `NailableObject.cs`):**
   - Added non-trigger static `BoxCollider`s (`ArchJambL_*`, `ArchJambR_*`, `ArchHeader_*`) strictly outside the `1.80m` clear archway width inside `AddInteriorArchwayTrim(...)` so players can nail planks cleanly onto any `1.80m` interior archway jamb or header without obstructing zombie/player traversal.
   - Verified exterior walls (`Wall_*`), interior partition walls, floors (`FloorCol_*`), and MR room boundary walls/floors (`MR_WallCol_*`, `MR_PhysicsFloorSlab`) expose valid non-trigger static colliders.
   - Hardened `NailableObject.PreviewNailPlacement` with `EnsureInitialized()`, preserved `fallbackDir` on flush seam overlaps in `FindNearestSeamBacking`, filtered non-nailable dynamic Rigidbodies out of `IsValidBackingCandidate`, and removed the hot-path `Debug.Log` allocation in `RemoveNailAtIndex`.
2. **Zero-GC Interior Multi-Room Archway Zombie Breach, Squirts Gap & Tracksuit Flank AI (`ProceduralVRRoomGenerator.VRMultiRoomFloorplan` & `ZombieBreachAndLimbAI.cs`):**
   - Added zero-GC `TryGetNextDoorwayLinkAndWaypointXZ(fromXZ, toXZ, blockedLinkMask, ...)` using preallocated static BFS scratch arrays (`<= 64` cells, `0 B` GC) plus `IsPointClearOfAllDoorwaysXZ` / `ComputeMinDistanceToAnyDoorwayXZ` on `VRMultiRoomFloorplan`.
   - Added zero-GC `TryDetectInteriorArchwayBarricade` (`OverlapBoxNonAlloc`), `TryDetectInteriorPathBarricade` (`OverlapSphereNonAlloc` + forward `SphereCastNonAlloc`), and `EvaluateInteriorArchwaySquirtsClearance` (`>= 0.28m` / `11 in` vertical/horizontal clearance bands) on `ZombieBreachAndLimbAI`:
     - `Watercooler` / `Brutee` / `Pinata`: detect and smash player-nailed interior archway planks and blocking furniture.
     - `Squirts`: checks `>= 0.28m` (`11 in`) vertical/horizontal clearance across the interior archway to `DuckUnder` / `SqueezeThrough` / `JumpOver` partial boards, or attacks the sealing barricade if `< 0.28m` clearance remains.
     - `Tracksuit`: scans interior archway links via zero-GC `ulong blockedLinkMask` to take an alternate unblocked `VRInteriorDoorwayLink` flank route whenever available, falling back to smashing only when all interior routes are sealed.
3. **Pop-Up Shop Archway Clearance (`PerPlayerPopUpShopStation.cs`):**
   - Enforced `MinInteriorArchwayClearanceMeters = 1.10f` inside `ComputeSafeStationPose` (room center + 2 concentric 16-point rings + cross-room spillover + max-clearance fallback) so Pop-Up Shops never plug `1.80m` interior archways.

## Headless Verification Output (`17/17 PASS`)
- **`QA Gate MT-33` (`MT33_EXIT=0`, `builds/qa_mt33.log`) — `5/5 PASS`:**
  - `[PASS] Test1_UniversalBarricadeAnywhereBacking`: `walls=51, floors=6, archJambs=12, archHeaders=6, invalidCols=0, obstructedArchways=0, wallNailed=True, archJambNailed=True, floorNailed=True, mrWallNailed=True, mrFloorNailed=True`
  - `[PASS] Test2_WatercoolerInteriorArchwaySmashAndZeroGC`: `plankAnchored=True, detectedSmash=True, smashCount=1, damageDealt=24.0, steadyStateAllocBytes=0`
  - `[PASS] Test3_TracksuitInteriorFlankAndSealedFallback`: `choseLink1=True, flankCount=1, zMoved=-1.90->-0.49, smashedWhileFlanking=False, smashedWhenAllSealed=True, sealedDamage=18.0`
  - `[PASS] Test4_SquirtsInteriorArchwayGapAndSealedAttack`: `partialGap=True(DuckUnder), bypassedToRoomA=True, sealedGap=False, squirtsAttackedSealed=True, sealedDmg=12.0`
  - `[PASS] Test5_PopUpShopArchwayClearance`: `stationsChecked=12, violationsWithin1.10m=0, minArchwayClearance=1.102m (>= 1.100m)`
- **`MT-23` Suite 9 (`MT23_EXIT=0`, `builds/qa_mt33_mt23.log`) — `6/6 PASS`** (`uncleanedLeaks=0, testingImports=0, hotPathViolations=0, unguardedOVR=0, hoverGC=0B`)
- **`QA Gate MT-32` Regression (`MT32_EXIT=0`, `builds/qa_mt33_mt32.log`) — `6/6 PASS`**

## Next Recommended Backlog Items
- `bl-34` (`MT-34`): Theatrical Pre-Lobby Overhead Spotlight, Movement/Teleport Lock & Smooth Widening Cabin Reveal
- `bl-36` (`MT-36`): Tactical Glove Isolated-Finger Vertex Weight Cleanup in Blender 5.3
- `bl-39` (`MT-39`): Shared Blender 5.3 Constructive Carpentry Kit & Cycles 2048px Master Furniture Atlas
