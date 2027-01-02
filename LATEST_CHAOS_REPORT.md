# Board to Death MR — Chaos Audit Report for Gemini Architect

## Run Header
- **Run ID:** `run_20270102_100416_seed139600`
- **Base Seed:** `139600`
- **Mode / Pipeline:** `Headless Direct3D12`
- **Planned / Elapsed Duration:** `16 s (0.3 m)` / `9.8 s` *(Completed)*
- **Enabled Suites & Categories:** 8 suites/categories recorded
- **Unique Consolidated Findings:** `3` (from `3` total raw occurrences)
- **Unique Witness PNG Count:** `2`

## Consolidated Findings (CRITICAL -> ERROR -> WARNING, Highest Repeats First)

### [1] [FAILURE] Dense 10-Portal Room SharedMirror Failed Perimeter-Wall Mount (<= 0.25 m) (Repeated 1x)
- **Canonical Group Key:** `nativemeshsetup::space_setup_12_varieties_and_ai_lobby_wander::bl294_dense_10portal_mirror_centroid_fallback`
- **Category / Scenario:** `NativeMeshSetup` / `space_setup_12_varieties_and_ai_lobby_wander`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (bl294_dense_10portal_mirror_centroid_fallback)`
- **Suspected Script & Target Symbols:** `MRPlayspaceStationPlanner.cs | MRPlayspaceStationPlanner.cs`
- **Failing Assertion:** `bl294_dense_10portal_mirror_centroid_fallback (denseWallDist=999.000m, fbWallDist=999.000m)`
- **Imperial Telemetry (First & Worst):** `denseWallDist=999.000m, fbWallDist=999.000m`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270102_100416_seed139600\witness_01_bl294_dense_10portal_mirror_centroid.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=NativeMeshSetup
Focus=(0.00, 0.00, 0.00) ft
Assert=[bl294_dense_10portal_mirror_centroid_fallback (denseWallDist=999.000m, fbWallDist=999.000m)]
ExpectedVsActual=[denseWallDist=999.000m, fbWallDist=999.000m]
NearbyObjects(198)=[MR_PhysicsFloorSlab{layer=Default,col=BoxCollider,d=0.00ft}; MR_WallCol_C0_E3_11{layer=Default,col=BoxCollider,d=1.12ft}; MR_WallCol_C0_E2_10{layer=Default,col=BoxCollider,d=1.12ft}; ObstacleCrateOBB{layer=Default,col=BoxCollider,d=1.40ft}; Btn_MirrorCalibrate{layer=Default,col=BoxCollider,d=2.21ft}; Mirror_GhostSkinCalibrationButton{layer=Default,col=BoxCollider,d=2.66ft}; PodGrabHandle{layer=Default,col=BoxCollider,d=3.53ft}; Btn_PlayerReady{layer=Default,col=BoxCollider,d=3.71ft}]
RenderQueues=[MRPassthroughDepthOccluder(q=1980), MRPassthroughFloorShadowCatcher(q=2495), ComicHorrorToon(q=2000), Unlit(q=2000), Unlit(q=3000), Occluded3DText(q=3000)]
ZombiePlayables=[0-active]
```

### [2] [FAILURE] First-Click SelectSolo Jumped XROrigin Or Corrupted Custom Portal Reprojection (Repeated 1x)
- **Canonical Group Key:** `nativemeshsetup::space_setup_12_varieties_and_ai_lobby_wander::bl294_first_click_solo_stale_anchor_jump`
- **Category / Scenario:** `NativeMeshSetup` / `space_setup_12_varieties_and_ai_lobby_wander`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (bl294_first_click_solo_stale_anchor_jump)`
- **Suspected Script & Target Symbols:** `SessionLaunchGateController.cs | SessionLaunchGateController.cs`
- **Failing Assertion:** `bl294_first_click_solo_stale_anchor_jump (xrHorizErr=0.0000m, xrYawErr=0.000deg)`
- **Imperial Telemetry (First & Worst):** `xrHorizErr=0.0000m, xrYawErr=0.000deg`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270102_100416_seed139600\witness_02_bl294_first_click_solo_stale_anchor.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=NativeMeshSetup
Focus=(0.00, 0.00, 0.00) ft
Assert=[bl294_first_click_solo_stale_anchor_jump (xrHorizErr=0.0000m, xrYawErr=0.000deg)]
ExpectedVsActual=[xrHorizErr=0.0000m, xrYawErr=0.000deg]
NearbyObjects(227)=[MR_PhysicsFloorSlab{layer=Default,col=BoxCollider,d=0.00ft}; MR_PhysicsFloorSlab{layer=Default,col=BoxCollider,d=0.00ft}; ObstacleCrateOBB{layer=Default,col=BoxCollider,d=1.10ft}; MR_WallCol_C0_E3_11{layer=Default,col=BoxCollider,d=1.12ft}; MR_WallCol_C0_E2_10{layer=Default,col=BoxCollider,d=1.12ft}; ObstacleCrateOBB{layer=Default,col=BoxCollider,d=1.40ft}; Btn_MirrorCalibrate{layer=Default,col=BoxCollider,d=2.21ft}; PodGrabHandle{layer=Default,col=BoxCollider,d=2.63ft}]
RenderQueues=[MRPassthroughDepthOccluder(q=1980), MRPassthroughFloorShadowCatcher(q=2495), ComicHorrorToon(q=2000), Unlit(q=2000), Unlit(q=3000), Occluded3DText(q=3000)]
ZombiePlayables=[0-active]
```

### [3] [FAILURE] BL-311 Hybrid OBB/Wall Occlusion, Portal Scrub, Mirror Zone, Title Card Gap, Or Wrist Shift Failed (Repeated 1x)
- **Canonical Group Key:** `space::spatial_engine_7trap_torture_room::bl311_hybrid_obb_portal_mirror_or_ui_failed`
- **Category / Scenario:** `Space` / `spatial_engine_7trap_torture_room`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (bl311_hybrid_obb_portal_mirror_or_ui_failed)`
- **Suspected Script & Target Symbols:** `PassthroughAndDepthBootstrap.cs / MRRoomBoundaryMeshBuilder.cs / MRPlayspaceStationPlanner.cs / LobbyFloatingPodManager.cs / MainGameplayMatchController.MRDevWristTablet.cs | PassthroughAndDepthBootstrap.cs, MRRoomBoundaryMeshBuilder.cs, MRPlayspaceStationPlanner.cs, LobbyFloatingPodManager.cs, MainGameplayMatchController.MRDevWristTablet.cs, MRRoomBoundaryMeshBuilder.BuildFromProfile`
- **Failing Assertion:** `ARMesh visual depth OFF, Other + 4-in wall OBB occluders ON + live toggle, bookshelf/ghost windows scrubbed, mirror reachable OpenFullHeight zone, Title Card 1.4..2.2 in gap, & wrist non-dominant/auto-empty shift`
- **Imperial Telemetry (First & Worst):** `ARMeshMute=False, HybridOcc=False, Portals=True, Mirror=True, TitleGap=-190.0cm, Wrist=False`
- **Witness PNG:** `none`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=Space
Focus=(0.00, 0.00, 0.00) ft
Assert=[ARMesh visual depth OFF, Other + 4-in wall OBB occluders ON + live toggle, bookshelf/ghost windows scrubbed, mirror reachable OpenFullHeight...]
ExpectedVsActual=[ARMeshMute=False, HybridOcc=False, Portals=True, Mirror=True, TitleGap=-190.0cm, Wrist=False]
NearbyObjects(53)=[MR_UnifiedPortalClippedARMeshRoot{layer=Default,col=MeshCollider,d=0.00ft}; Btn_EraserTool{layer=Default,col=BoxCollider,d=0.07ft}; Btn_DeleteHovered{layer=Default,col=BoxCollider,d=0.07ft}; Btn_ScanMoreRooms{layer=Default,col=BoxCollider,d=0.13ft}; Btn_CycleTool{layer=Default,col=BoxCollider,d=0.13ft}; Btn_SaveAndPlay{layer=Default,col=BoxCollider,d=0.24ft}; Btn_BackToChoices{layer=Default,col=BoxCollider,d=0.24ft}; MR_PhysicsFloorSlab{layer=Default,col=BoxCollider,d=0.52ft}]
RenderQueues=[Unlit(q=2000), Unlit(q=3000), Text Shader(q=3000), Occluded3DText(q=3000), ComicHorrorToon(q=2000), PortalVistaStencilFog(q=2460,stencil=18)]
ZombiePlayables=[0-active]
```

## Category Pass & Telemetry Summary
- **1. Space & Multi-Room Geometry:** Executed 2 seed pass(es) (replayed=1, 10 space permutations across 7'x8' office @ 6.5 ft ceiling, 16'x3.5' hallway, L-reflex, 35 deg wedge @ 14.0 ft, plus 3-room native Quest scan house), 3.3 ft seated & 6.4 ft tall eye heights, 4 Immovable Heavy Game Crates (1/2 batches), MT-143 held pushback & MT-140 Guardian suppression.
- **2. Native Quest Mesh Setup & Occluder Boxes:** Executed 2 seed pass(es) (replayed=1, 12 3-Choice/Walk-Adjust/Eraser permutations: MT-160 Mandatory Meta Space Setup w/ 0 Quick-Box bypass, 1-Click 3-room build, cyan ARMesh wireframe, 2 shared-wall InteriorPassages, < 12.0 in overlap rejection, +3.0 in stick resize, 65 in TV & crate stamps, 3.0 ft wall walk-through, MT-157 Eraser & <= 2 batched crate draw calls). || Executed 1 seed pass(es) (replayed=1) across 12/12 Quest Space Setup variety permutations (max wall twist 0.000 deg < 0.25 deg, roomOrigin drift 0.000 in, 22 Immovable Heavy Game Crates in <= 1/3 batches, 23/23 windows w/ cross-beams, <= 2 boot clicks) + 6 AI Lobby Explorer Bots walked 1258.6 ft at 3.8-4.8 ft/s (12 crate orbits, 8 crate rays blocked, 6 windows triggered within 10.0 in, 2 visual/crate breaches).
- **3. Players & Co-Located Passthrough MR:** Executed 1 seed pass(es) (replayed=1, 3 tier simulations across 2/3/6P staggered MR Lobby joins & 2-Huddle GROUP FIST-BUMP SYNC: min huddle spacing 2.35 ft >= 1.60 ft, max 30.0 ft co-location drift 0.000 in < 1.80 in, mid-huddle Host/Joiner + simultaneous/rolling 6-headset +135/-165 deg Meta Origin Resets 0.0001 in / 0.0000 deg, waist belt drift 0.00 in <= 3.00 in, 57/120 batches, 91,452/250k tris). || Executed 2 seed pass(es) (replayed=1, 2 recenters cycling 6P/1P + Spectator, MT-160 Incompatible-Device boot & NGO lockout dialog, MT-161 OpenXR Origin-Reset roomOriginRoot re-snap w/ 0.00 in XROrigin shift, 1x <= 12 KB shared mesh chunks, 747 tris, Red/Amber/Green gauge, 2.8 ft reject, 8.2 ft lock, 1.5 in rug leveling, 1.8 s lock-in shimmer, Guest RAM wipe & CraftsmanLiving frames).
- **4. Network Jitter, Drop/Reconnect & Quorum:** Executed 2 seed pass(es) (replayed=1, simulated 129 ms packet jitter), mid-wave drop while gripping shared weapon (released cleanly), name-keyed reconnect (`name:KADEN` restored $275 cash, 52 Z-Tokens & 1 shared mesh chunks), and Shopping Break 4th-player drop READY quorum recovery (3/4 @ 120s -> 3/3 clamped to 5.0s).
- **5. Weapons, Waist Belts, Friendly Fire & Revive:** BL-247 Reload/Curl/QuickMenu: 1 pass(es), 4 reload-loop checks, 6 6-kind hand-curl checks, Quick-Menu modal gating & Solo Pause verified.
- **6. Barricade Nailing, MR Windows & Furniture Shatter:** BL-247 Fire/Extinguish: 1 pass(es) verified plank-to-plank spread (<= 1.50 m), burnout breach gap detection, PlayerFireStatus ignition, and FireExtinguisherTool full extinguishment.
- **7. Zombies, Multi-Room Pathing & 150x NGO Pools:** Executed 4 seed pass(es) (replayed=4) across all 5 NGO zombie prefabs (100% full-body anatomy at 30.0 ft, Watercooler 1.44 ft/s & >= 2.40 s attack spacing, Brutee single-head, Pinata 0-capsule phantoms, Squirts >= 11.0 in gap & face-latch), AI Combat Bot 4-detector kinematics audit, 150x NGO pool cycles, 2-vs-6 spawn invariance (3 == 3), plus 1x End-to-End Wave 1->8 Match & ReturnToLobby Leak Soak cycle(s) (8 waves, 5 purple wall/crate Breach Portals, 0 mesh/portal leaks).
- **8. Pop-Up Shop, Profiles, Mirror Zone & Quest Budgets:** BL-247 UI/DevRoom/ZTokens/Audio: 2 pass(es), 44 UI buttons scanned (<= 1.15x width, 3.2 ft clear ray), MR Dev Room 0-leak isolation, Z-Token OBB clearance, bounded 3D audio pool & VIP Radio Song->Static->Silence verified.
