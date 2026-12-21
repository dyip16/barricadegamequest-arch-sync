# QA Gate MT-56 — Randomized 4–6 Staged Starter Furniture (`bl-56`)

- **Status:** **PASS (`MT-56` `5/5`, `MT-33` `5/5`, `QuestBudgetAuditor` `82/82`, `MT-23` Suite 9 `6/6`, `0` CS Errors/Warnings)**
- **Backlog Item:** `bl-56` (`MT-56`) — marked `"done"` in `docs/project-state.json` (`UTF-8 BOM = False`)
- **Files Modified / Created:**
  - `unity/Assets/_Project/Scripts/Gameplay/VirtualFurnitureSpawner.cs`
  - `unity/Assets/_Project/Scripts/Gameplay/MainGameplayMatchController.cs`
  - `unity/Assets/_Project/Editor/MT56StarterFurnitureStagingQAVerification.cs` *(NEW)*
  - `docs/project-state.json`

## Key Changes
1. **Seeded Interior Room-Staging Planner (`VirtualFurnitureSpawner.SpawnStarterPlayspaceFurniture`):**
   - Picks `4` to `6` pieces (`rng.Next(4, 7)`) from the 8 canonical `FURN_*` prefabs with `FURN_Bed` strictly capped at `<= 1` per match and theme-sensible weights (`LivingRoom`/`Cabin` domestic vs. `Warehouse`/`Basement` storage/workbench/break-corner).
   - Distributes pieces proportionally across non-hallway `VRMultiRoomFloorplan` cells (`2–3` pieces guaranteed in Room 0, remainder spread across connected multiplayer rooms).
   - **Wall-Backed Placement:** Aligns `FURN_Shelf`, `FURN_Dresser`, `FURN_Bed`, and `FURN_Loveseat` flush & parallel against unobstructed `VRInteriorWallSegment`s (`backOffset = wallHalfThick + halfDepth + 0.08m`, aligned `0.00°` to `inwardNormal`).
   - **Cohesive Functional Groupings:** Pairs `FURN_Dining_Table` with `1–2` tucked facing `FURN_Chair`s (`0.60–0.75m`) and pairs `FURN_Loveseat`/`FURN_Armchair` with adjacent `FURN_Side_Table`.
   - **Strict Keep-Outs & OBB SAT Clearance:** Enforces `>= 1.15m` exterior portal clearance, `>= 1.20m` interior archway clearance, `>= 1.25m` player spawn & Room 0 loose starter plank/tool keep-out clearance, `>= 0.35m` unpaired OBB XZ gap, flush `floorY` resting height, and `ShadowCastingMode.On`.
   - **Strict NGO Server Authority:** Enforces `if (NetworkManager.Singleton.IsListening && !NetworkManager.Singleton.IsServer) return 0;` and calls `netObj.Spawn(true)` on Server/Host so clients receive replicated `FURN_*` instances with `0` local duplicates.
2. **Match-Start & Cleanup Wiring (`MainGameplayMatchController.cs`):**
   - Wired Full-VR `HandleSpawnWave1StarterKit` to pass `_activeMatchRoomSeed`, `ActiveBlueprint.theme`, `playerCount`, and Room 0 keep-out points to `SpawnStarterPlayspaceFurniture`, with full `ClearSpawnedFurniture()` cleanup on Game Over / Return to Lobby.

## Verification Gate Results
- **`RunQAGateMT56` (`5/5 PASS` across `12` seeds, Singleplayer `1p` + Multiplayer `2p/4p`, all 4 themes, `60` physics steps each):**
  - `MT56_1_CountRange4To6DiversityAndBedCap`: `prefabs=8/8`, `diversity(4,5,6)=True`, `bedCapOk=True`, counts `[5,4,5,6,6,5,5,5,5,6,6,5]`.
  - `MT56_2_ZeroOverlapsAndZeroTippedAfter60PhysicsSteps`: `63` pieces, `0` overlaps, `0` tipped (`worstTilt = 0.00°`).
  - `MT56_3_PortalArchwayAndPlayerSpawnKeepOutClearances`: `minPortal = 1.39m` (`>= 1.15m`), `minArchway = 1.23m` (`>= 1.20m`), `minSpawn = 1.31m` (`>= 1.25m`), `0` violations.
  - `MT56_4_WallBackedAlignmentWithin5Degrees`: `15` wall-backed pieces checked, `0` violations (`worstAlign = 0.00°`).
  - `MT56_5_NGOAuthorityNetworkPrefabsAndCleanDespawn`: `netObj=8/8`, `DefaultNetworkPrefabsList=8/8`, `cleanAfterClear=True`, `serverGuard=True`.
- **`RunQAGateMT33`: `5/5 PASS`**
- **`QuestBudgetAuditor`: `82/82 PASS` (`OverBudget=0, MissingMats=0`)**
- **`MT-23` Suite 9: `6/6 PASS`**

## Next Queued Task
- `bl-57` (`MT-57`): Pre-Lobby Theatrical Spotlight True Pitch-Black Cabin Surround & Real-Time Spotlight Cast Shadows.
