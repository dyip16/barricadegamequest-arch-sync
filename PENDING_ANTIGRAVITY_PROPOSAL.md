# BarricadeGameQuest — BGQ Beta Tester MR Playspace Chaos Audit (`MT-133`)

- **Generated:** `2026-12-22 09:06:18` (Live Direct3D12 Unity Execution — NO `-nographics`)
- **Hard Gate `MT-131` (Single Laser & Floating Hand Fix):** `PASS`
- **Hard Gate `MT-132` (MR Setup Zero-Occlusion & Boot Origin Watchdog):** `PASS`
- **Cataloged Defect / Polish Findings:** `3`

## Scenario Telemetry Summary (`S1`–`S8`)

1. **S1 (Boot & Menu Orientation Chaos):** Min gaze dot = `1.000` (`>= 0.92` PASS), max aim-origin drift = `1.18 in` (`<= 5.9 in` PASS), laser violations = `0`, button collider overlaps = `0`.
2. **S2 (Through-the-Wall & Crouch 2.2 ft Reach Chaos):** Active depth occluders across Steps 1–3 = `0` (`0` PASS), `AROcclusionManager` enabled during setup = `False` (`False` PASS), max `HeadClipFadeAlpha` = `0.000` (`0.000` PASS).
3. **S3 (Extreme & Weird Room Geometries):** `Tiny 7x8 Office: wallCols=4, meshes=1, floorSlab=True; Narrow 12x4 Hallway: wallCols=4, meshes=1, floorSlab=True; L-Shaped 16x14: wallCols=6, meshes=1, floorSlab=True; 3-Cell House 16x13+10x4+12x11: wallCols=23, meshes=1, floorSlab=True; ` Undo/Redo `4->3->4`, net leaked meshes = `0`.
4. **S4 (Portal & Mirror Edge-Case Chaos):** Overlap accepted=`True` (tracked by `MT-121`), wide-portal on 4 ft wall clamped width=`3.67 ft`, mirror-over-window valid=`False` (`False` PASS), mirror-on-solid-wall valid=`True`.
5. **S5 (MR Barricade Nailing & Window Safety):** Spawned portals=`3`, `WindowSafetyZone` count=`1`, flush barricade stand-off=`0.79 in` (`<= 1.4 in` PASS).
6. **S6 (MR Zombie Spawn & Concave/Multi-Room Pathing):** L-shape reflex containment=`True` (`PASS`), 3-cell `ActiveMRFloorplan` cells=`3`, exterior lobby window zombies=`2`.
7. **S7 (4-Player Co-Located MR Stations):** Tiny 7'x8' office -> LobbyPods=`False`, PopUpShops=`False` (scale `0.74`); L-shaped 16'x14' -> LobbyPods=`True`, PopUpShops=`True` (scale `0.90`).
8. **S8 (Quest 3S Performance Budget Audit):** Active MeshRenderers=`151`, static mesh tris=`16,228` (budget `< 250,000`), active lights=`4`, active `ParticleSystem`s=`0`, Mono heap=`1110 MB`.

## Prioritized MR Defect & UX Polish Findings

| Severity | Scenario | Finding | Details | Root-Cause Pointer |
|---|---|---|---|---|
| **MEDIUM** | `S2` | Step 1 floor corner placement did not append corner when aiming through furniture obstacle | Corners stayed at 4 -> 4 (active cell may already be closed loop, blocking new corner append without Erase/Split). | `MRSpaceSetupWizardController.cs (AddFloorCorner on already-closed re-edit profile)` |
| **HIGH** | `S4` | Overlapping Windows can currently be stamped on the same wall (confirms MT-121 priority) | Two overlapping 4 ft windows centered at X=0.0 ft and X=+0.66 ft on the north wall were both accepted (portals 0 -> 2) with 0 overlap rejection. | `RoomPortalManager.cs & MRSpaceSetupWizardController.cs (Scheduled for MT-121 >= 12 in portal non-overlap guard)` |
| **UX-POLISH** | `S7` | 4-player Pop-Up Shop solver could not fit 4 non-overlapping shops inside a tiny 7' x 8' office | 7'x8' (56 sq ft) office returned PlanPopUpShopSlotsForPlayers=False (scale=0.74). Consider shared/rotating 2-station fallback for < 70 sq ft rooms with 4 players. | `MRPlayspaceStationPlanner.cs (PlanPopUpShopSlotsForPlayers adaptive fallback)` |

