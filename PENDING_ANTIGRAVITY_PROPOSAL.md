# QA Gate MT-143 Verification Report (`bl-143`)

- **Ticket:** `bl-143` (`MT-143`) — Native & Shared Quest Mesh Compound Obstacle Colliders (`Chair`/`Couch` `Seat+Backrest`, `Tabletop+4Legs`, Wall `TV` Slab), `O(1)` 2D Zombie Steering & Non-Penetrating Held-Weapon/Tool Pushback
- **Status:** **PASSED (6/6)** + Regressions **MT-128 (4/4 PASS)** & **MT-146 (4/4 PASS)**

## Changes Summary
- `unity/Assets/_Project/Scripts/XR/MRRoomBoundaryMeshBuilder.cs`:
  - Added `BuildScannedObstacleCompoundColliders` pairing every `RoomAnchorProfile.scannedObstacles` entry (`Couch`, `Chair`, `Table`, `TV`, `Bed`, `Storage`, `Other`) with invisible static (`0` Rigidbody) compound multi-box colliders under `MR_ScannedObstacleColliders`:
    - `Couch` / `Chair`: `SeatSlab` (`bottom 45%` height, `100%` W/D) + `BackrestSlab` (`100%` height, rear `25%` depth) + `ArmrestSlab_L/R` (`65%` H x `14%` W when width `>= 4.5 ft`).
    - `Table`: `TabletopSlab` (`top 20%` thickness) + `4` corner `3.0 in x 3.0 in` legs (`Leg_FL/FR/BL/BR`) leaving underside clear.
    - `TV`: slim protective `TVScreenSlab` OBB.
    - `Bed` / `Storage` / `Other`: fitted `ObstacleOBB`.
  - Left **Gap A 100% open** (`0` glass-pane blocker across unbarricaded MR window cutouts).
  - Registered zero-GC `MRFloorObstacleFootprint2D` footprints and added `IsPointClearOfFloorStandingObstaclesXZ` + `TryComputeFloorObstacleAvoidanceDirection` (skipping elevated wall-mounted `TV`s/shelves with `BottomY >= floorY + 3.5 ft`).
- `unity/Assets/_Project/Scripts/AI/ZombieBreachAndLimbAI.cs`:
  - Added `IsWaypointClearOfStaticObstacles` and `ComputeInteriorMRObstacleAvoidanceDirection` wired into interior movement so zombies steer around floor-standing `Couch`/`Chair`/`Table` footprints while walking freely underneath wall-mounted `TV`s (`>= 3.5 ft`).
- `unity/Assets/_Project/Scripts/Gameplay/MultiHandPhysicsGrab.cs`:
  - Added zero-allocation `ResolveHeldStaticEnvironmentPushback` (`Physics.OverlapBoxNonAlloc` + `Physics.ComputePenetration` against static walls, compound furniture/TV colliders, local `ARMesh`, and `HostSharedQuestMeshRoot`) with clamped depenetration, grip retention, and throttled wall-clunk haptics (`>= 0.18 s` cooldown).
- `unity/Assets/_Project/Scripts/Gameplay/FireExtinguisherTool.cs`:
  - Upgraded Rigidbody collision detection to `CollisionDetectionMode.ContinuousDynamic` and ensured `isKinematic = true` applies strictly while mounted on the wall or on remote network proxies, switching to dynamic gravity-enabled `ContinuousDynamic` on drop/throw.
- `unity/Assets/_Project/Editor/MT143MRCompoundFurnitureAndHeldPushbackQAVerification.cs`:
  - Added `RunQAGateMT143` headless physics verification suite.

## Headless QA Gate Output
- **`RunQAGateMT143` (`EXIT_CODE=0`, `0` errors/warnings):**
  - `[PASS] T1 OpenMRWindowCutoutPassThrough: built=True, windowBlocked=False, drywallHit=True (MR_WallCol_C0_E2_5)`
  - `[PASS] T2 DroppedNailGunRestsOnSeatSlab: obsRbs=0, couchParts=True, chairParts=True, settledY=0.475m (expected ~0.475m)`
  - `[PASS] T3 TableUnderClearAndTopSolid: parts=True, underBlocked=False (clear), topHit=True (y=0.700m)`
  - `[PASS] T4 ZombieSteeringFloorCouchVsWallTV: couchClear=False, couchSteer=95.0deg, underTvClear=True, tvSteer=0.0deg`
  - `[PASS] T5 HeldWeaponPushbackDrywallAndTV: wallPush=True (maxZ=2.500<=2.50), tvPush=True (minZ=-2.290>=-2.29), gripRetained=True, resolves=2`
  - `[PASS] T6 FireExtinguisherDynamicDropBounce: mountedKin=True, droppedDyn=True, endPos=(-2.24,0.24,2.36)`
- **`RunQAGateMT128` (`EXIT_CODE=0`):** `PASS (4/4)`
- **`RunQAGateMT146` (`EXIT_CODE=0`):** `4/4 PASSED`
