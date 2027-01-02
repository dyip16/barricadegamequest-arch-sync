# Board to Death MR — Chaos Audit Report for Gemini Architect

## Run Header
- **Run ID:** `run_20270102_080152_seed139600`
- **Base Seed:** `139600`
- **Mode / Pipeline:** `Headless Direct3D12`
- **Planned / Elapsed Duration:** `16 s (0.3 m)` / `19.0 s` *(Completed)*
- **Enabled Suites & Categories:** 8 suites/categories recorded
- **Unique Consolidated Findings:** `9` (from `9` total raw occurrences)
- **Unique Witness PNG Count:** `7`

## Consolidated Findings (CRITICAL -> ERROR -> WARNING, Highest Repeats First)

### [1] [FAILURE] Quest Space Setup variety 'WalkAndAdjustStampEraseRescan' failed zero-twist, crate, or cross-beam invariant (Repeated 1x)
- **Canonical Group Key:** `nativemeshsetup::space_setup_12_varieties_and_ai_lobby_wander::space_variety_invariant`
- **Category / Scenario:** `NativeMeshSetup` / `space_setup_12_varieties_and_ai_lobby_wander`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (WalkAndAdjustStampEraseRescan)`
- **Suspected Script & Target Symbols:** `PassthroughAndDepthBootstrap.cs / MRRoomBoundaryMeshBuilder.cs | PassthroughAndDepthBootstrap.cs, MRRoomBoundaryMeshBuilder.cs, MRRoomBoundaryMeshBuilder.BuildFromProfile`
- **Failing Assertion:** `space_variety_invariant_WalkAndAdjustStampEraseRescan (WallTwist=0.000 deg, Crates=4 (1 batches), OriginDrift=0.000 in, CrossBeams=4/4)`
- **Imperial Telemetry (First & Worst):** `WallTwist=0.000 deg, Crates=4 (1 batches), OriginDrift=0.000 in, CrossBeams=4/4`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270102_080152_seed139600\witness_02_space_variety_invariant_walkandadjus.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=NativeMeshSetup
Focus=(0.00, 3.94, 0.00) ft
Assert=[space_variety_invariant_WalkAndAdjustStampEraseRescan (WallTwist=0.000 deg, Crates=4 (1 batches), OriginDrift=0.000 in, CrossBeams=4/4)]
ExpectedVsActual=[WallTwist=0.000 deg, Crates=4 (1 batches), OriginDrift=0.000 in, CrossBeams=4/4]
NearbyObjects(26)=[MR_UnifiedPortalClippedARMeshRoot{layer=Default,col=MeshCollider,d=0.00ft}; MR_PhysicsFloorSlab{layer=Default,col=BoxCollider,d=3.94ft}; ChaosStage_Floor{layer=Default,col=BoxCollider,d=3.94ft}; WindowOutlineBottomCasing{layer=Default,col=BoxCollider,d=6.23ft}; WindowOutlineBottom{layer=Default,col=BoxCollider,d=6.27ft}; SideCasing_R{layer=Default,col=BoxCollider,d=6.67ft}; SideCasing_L{layer=Default,col=BoxCollider,d=6.67ft}; SideJamb_R{layer=Default,col=BoxCollider,d=6.69ft}]
RenderQueues=[MRPassthroughDepthOccluder(q=1980), MRPassthroughFloorShadowCatcher(q=2495), Lit(q=2000), MRHazardWarningBox(q=3020), Default(q=3000), Occluded3DText(q=3000)]
ZombiePlayables=[0-active]
```

### [2] [VISUAL_ARTIFACT] Unintended dark/blackout frame detected (luma 0.0018 < 0.015) (Repeated 1x)
- **Canonical Group Key:** `nativemeshsetup::unexpected_blackout_watchdog::visual_blackout_nativemeshsetup`
- **Category / Scenario:** `NativeMeshSetup` / `unexpected_blackout_watchdog`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (visual_blackout_NativeMeshSetup)`
- **Suspected Script & Target Symbols:** `HeadClipFadeBlocker.cs / SessionLaunchGateController.cs | HeadClipFadeBlocker.cs, SessionLaunchGateController.cs`
- **Failing Assertion:** `visual_blackout_NativeMeshSetup (MeanLuma=0.0018)`
- **Imperial Telemetry (First & Worst):** `MeanLuma=0.0018`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270102_080152_seed139600\hero_02_NativeMeshSetup.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=NativeMeshSetup
Focus=(2.62, 4.10, 7.22) ft
Assert=[visual_blackout_NativeMeshSetup (MeanLuma=0.0018)]
ExpectedVsActual=[MeanLuma=0.0018]
NearbyObjects(32)=[SideCasing_R{layer=Default,col=BoxCollider,d=0.39ft}; SideJamb_R{layer=Default,col=BoxCollider,d=0.42ft}; MR_UnifiedPortalClippedARMeshRoot{layer=Default,col=MeshCollider,d=0.72ft}; WindowOutlineBottom{layer=Default,col=BoxCollider,d=1.17ft}; WindowOutlineBottomCasing{layer=Default,col=BoxCollider,d=1.28ft}; TopJamb{layer=Default,col=BoxCollider,d=2.92ft}; TopCrownCasing{layer=Default,col=BoxCollider,d=3.05ft}; Btn_ToggleControllerHelp{layer=Default,col=BoxCollider,d=3.49ft}]
RenderQueues=[Default(q=3000), PortalVistaStencilFog(q=2462,stencil=18), PortalVistaStencilFog(q=2462,stencil=21), ComicHorrorToon(q=2000), Unlit(q=2000), PortalVistaStencilFog(q=2460,stencil=18)]
ZombiePlayables=[0-active]
```

### [3] [VISUAL_ARTIFACT] Unintended dark/blackout frame detected (luma 0.0005 < 0.015) (Repeated 1x)
- **Canonical Group Key:** `network::unexpected_blackout_watchdog::visual_blackout_network`
- **Category / Scenario:** `Network` / `unexpected_blackout_watchdog`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (visual_blackout_Network)`
- **Suspected Script & Target Symbols:** `HeadClipFadeBlocker.cs / SessionLaunchGateController.cs | HeadClipFadeBlocker.cs, SessionLaunchGateController.cs`
- **Failing Assertion:** `visual_blackout_Network (MeanLuma=0.0005)`
- **Imperial Telemetry (First & Worst):** `MeanLuma=0.0005`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270102_080152_seed139600\hero_04_Network.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=Network
Focus=(0.00, 3.12, 3.61) ft
Assert=[visual_blackout_Network (MeanLuma=0.0005)]
ExpectedVsActual=[MeanLuma=0.0005]
NearbyObjects(6)=[SharedQuestMeshChunk_0{layer=Default,col=MeshCollider,d=0.00ft}; Cat4_ConnectedPlayerPillar_1{layer=Default,col=BoxCollider,d=0.00ft}; Cat4_SharedHeldWeaponOnDrop{layer=Default,col=BoxCollider,d=1.79ft}; ChaosStage_Floor{layer=Default,col=BoxCollider,d=3.12ft}; Cat4_ConnectedPlayerPillar_2{layer=Default,col=BoxCollider,d=3.53ft}; Cat4_ConnectedPlayerPillar_0{layer=Default,col=BoxCollider,d=3.53ft}]
RenderQueues=[Lit(q=2000), MRPassthroughDepthOccluder(q=1980)]
ZombiePlayables=[0-active]
```

### [4] [FAILURE] 2P Periodic Lobby Fist-Bump Sync or 6-Headset Meta Origin Reset invariant failed (Repeated 1x)
- **Canonical Group Key:** `playersandmodes::periodic_2p_3p_6p_lobby_sync_and_origin_resets::periodic_sync_or_origin_reset_2p`
- **Category / Scenario:** `PlayersAndModes` / `periodic_2p_3p_6p_lobby_sync_and_origin_resets`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (periodic_sync_or_origin_reset_2p)`
- **Suspected Script & Target Symbols:** `SpatialAlignmentManager.cs / MRRoomLayoutNetworkSync.cs | SpatialAlignmentManager.cs, MRRoomLayoutNetworkSync.cs, SpatialAlignmentManager.HandleSystemOriginRecenter`
- **Failing Assertion:** `periodic_sync_or_origin_reset_2p (CoLoc30ft=0.000 in, Recenter=0.0000 in / 0.0000 deg, HuddleSpacing=2.35 ft)`
- **Imperial Telemetry (First & Worst):** `CoLoc30ft=0.000 in, Recenter=0.0000 in / 0.0000 deg, HuddleSpacing=2.35 ft`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270102_080152_seed139600\witness_03_periodic_sync_or_origin_reset_2p.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=PlayersAndModes
Focus=(4.40, 3.61, 2.10) ft
Assert=[periodic_sync_or_origin_reset_2p (CoLoc30ft=0.000 in, Recenter=0.0000 in / 0.0000 deg, HuddleSpacing=2.35 ft)]
ExpectedVsActual=[CoLoc30ft=0.000 in, Recenter=0.0000 in / 0.0000 deg, HuddleSpacing=2.35 ft]
NearbyObjects(77)=[MR_WallCol_C0_E1_5{layer=Default,col=BoxCollider,d=0.00ft}; SideCasing_L{layer=Default,col=BoxCollider,d=0.01ft}; SideJamb_L{layer=Default,col=CapsuleCollider,d=0.07ft}; MR_WallCol_C1_E3_17{layer=Default,col=BoxCollider,d=0.40ft}; ObstacleCrateOBB{layer=Default,col=BoxCollider,d=1.37ft}; ObstacleCrateOBB{layer=Default,col=BoxCollider,d=3.35ft}; TopJamb{layer=Default,col=BoxCollider,d=3.42ft}; MR_WallCol_C0_E1_4{layer=Default,col=BoxCollider,d=3.46ft}]
RenderQueues=[ComicHorrorToon(q=2000), MRPassthroughDepthOccluder(q=1980), MRPassthroughFloorShadowCatcher(q=2495), Lit(q=2000), PortalVistaStencilFog(q=2462,stencil=18), Unlit(q=2000)]
ZombiePlayables=[0-active]
```

### [5] [FAILURE] 3P Periodic Lobby Fist-Bump Sync or 6-Headset Meta Origin Reset invariant failed (Repeated 1x)
- **Canonical Group Key:** `playersandmodes::periodic_2p_3p_6p_lobby_sync_and_origin_resets::periodic_sync_or_origin_reset_3p`
- **Category / Scenario:** `PlayersAndModes` / `periodic_2p_3p_6p_lobby_sync_and_origin_resets`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (periodic_sync_or_origin_reset_3p)`
- **Suspected Script & Target Symbols:** `SpatialAlignmentManager.cs / MRRoomLayoutNetworkSync.cs | SpatialAlignmentManager.cs, MRRoomLayoutNetworkSync.cs, SpatialAlignmentManager.HandleSystemOriginRecenter`
- **Failing Assertion:** `periodic_sync_or_origin_reset_3p (CoLoc30ft=0.000 in, Recenter=0.0001 in / 0.0000 deg, HuddleSpacing=2.35 ft)`
- **Imperial Telemetry (First & Worst):** `CoLoc30ft=0.000 in, Recenter=0.0001 in / 0.0000 deg, HuddleSpacing=2.35 ft`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270102_080152_seed139600\witness_04_periodic_sync_or_origin_reset_3p.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=PlayersAndModes
Focus=(4.40, 3.61, 2.10) ft
Assert=[periodic_sync_or_origin_reset_3p (CoLoc30ft=0.000 in, Recenter=0.0001 in / 0.0000 deg, HuddleSpacing=2.35 ft)]
ExpectedVsActual=[CoLoc30ft=0.000 in, Recenter=0.0001 in / 0.0000 deg, HuddleSpacing=2.35 ft]
NearbyObjects(94)=[MR_WallCol_C0_E1_5{layer=Default,col=BoxCollider,d=0.00ft}; SideCasing_L{layer=Default,col=BoxCollider,d=0.01ft}; SideJamb_L{layer=Default,col=CapsuleCollider,d=0.07ft}; MR_WallCol_C1_E3_17{layer=Default,col=BoxCollider,d=0.40ft}; ObstacleCrateOBB{layer=Default,col=BoxCollider,d=1.37ft}; Holster_Slot2_Flashlight{layer=HolsterZone,col=SphereCollider(trig),d=1.57ft}; Holster_Slot3_Ranged{layer=HolsterZone,col=SphereCollider(trig),d=2.37ft}; Holster_Slot1_NailGun{layer=HolsterZone,col=SphereCollider(trig),d=2.48ft}]
RenderQueues=[MRPassthroughDepthOccluder(q=1980), ComicHorrorToon(q=2000), Lit(q=2000), Occluded3DText(q=3000), Unlit(q=2000), MRPassthroughFloorShadowCatcher(q=2495)]
ZombiePlayables=[0-active]
```

### [6] [FAILURE] 6P Periodic Lobby Fist-Bump Sync or 6-Headset Meta Origin Reset invariant failed (Repeated 1x)
- **Canonical Group Key:** `playersandmodes::periodic_2p_3p_6p_lobby_sync_and_origin_resets::periodic_sync_or_origin_reset_6p`
- **Category / Scenario:** `PlayersAndModes` / `periodic_2p_3p_6p_lobby_sync_and_origin_resets`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (periodic_sync_or_origin_reset_6p)`
- **Suspected Script & Target Symbols:** `SpatialAlignmentManager.cs / MRRoomLayoutNetworkSync.cs | SpatialAlignmentManager.cs, MRRoomLayoutNetworkSync.cs, SpatialAlignmentManager.HandleSystemOriginRecenter`
- **Failing Assertion:** `periodic_sync_or_origin_reset_6p (CoLoc30ft=0.000 in, Recenter=0.0001 in / 0.0000 deg, HuddleSpacing=2.35 ft)`
- **Imperial Telemetry (First & Worst):** `CoLoc30ft=0.000 in, Recenter=0.0001 in / 0.0000 deg, HuddleSpacing=2.35 ft`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270102_080152_seed139600\witness_05_periodic_sync_or_origin_reset_6p.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=PlayersAndModes
Focus=(4.40, 3.61, 2.10) ft
Assert=[periodic_sync_or_origin_reset_6p (CoLoc30ft=0.000 in, Recenter=0.0001 in / 0.0000 deg, HuddleSpacing=2.35 ft)]
ExpectedVsActual=[CoLoc30ft=0.000 in, Recenter=0.0001 in / 0.0000 deg, HuddleSpacing=2.35 ft]
NearbyObjects(145)=[MR_WallCol_C0_E1_5{layer=Default,col=BoxCollider,d=0.00ft}; SideCasing_L{layer=Default,col=BoxCollider,d=0.01ft}; SideJamb_L{layer=Default,col=CapsuleCollider,d=0.07ft}; MR_WallCol_C1_E3_17{layer=Default,col=BoxCollider,d=0.40ft}; Tab_Controls{layer=Default,col=BoxCollider,d=0.84ft}; Btn_Sub_CycleGrab{layer=Default,col=BoxCollider,d=1.01ft}; Btn_Sub_ToggleBeltHand{layer=Default,col=BoxCollider,d=1.05ft}; Btn_PodNameChip_ZOE{layer=Default,col=BoxCollider,d=1.33ft}]
RenderQueues=[ComicHorrorToon(q=2000), MRPassthroughDepthOccluder(q=1980), Unlit(q=2000), Occluded3DText(q=3000), Lit(q=2000), MRPassthroughFloorShadowCatcher(q=2495)]
ZombiePlayables=[0-active]
```

### [7] [FAILURE] Missing solid full-OBB obstacle colliders or > 2 invisible occluder draw-call batches (Repeated 1x)
- **Canonical Group Key:** `space::space_multiroom_geometry_and_occluders::space_compound_furniture_missing`
- **Category / Scenario:** `Space` / `space_multiroom_geometry_and_occluders`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (space_compound_furniture_missing)`
- **Suspected Script & Target Symbols:** `MRRoomBoundaryMeshBuilder.cs | MRRoomBoundaryMeshBuilder.cs, MRRoomBoundaryMeshBuilder.BuildFromProfile`
- **Failing Assertion:** `space_compound_furniture_missing (CrateBoxes=4, Crates=4, CrateBatches=1/2)`
- **Imperial Telemetry (First & Worst):** `CrateBoxes=4, Crates=4, CrateBatches=1/2`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270102_080152_seed139600\witness_01_space_compound_furniture_missing.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=Space
Focus=(0.00, 3.28, 0.00) ft
Assert=[space_compound_furniture_missing (CrateBoxes=4, Crates=4, CrateBatches=1/2)]
ExpectedVsActual=[CrateBoxes=4, Crates=4, CrateBatches=1/2]
NearbyObjects(26)=[MR_UnifiedPortalClippedARMeshRoot{layer=Default,col=MeshCollider,d=0.00ft}; ChaosStage_Floor{layer=Default,col=BoxCollider,d=3.28ft}; MR_PhysicsFloorSlab{layer=Default,col=BoxCollider,d=3.28ft}; WindowOutlineBottomCasing{layer=Default,col=BoxCollider,d=6.15ft}; WindowOutlineBottom{layer=Default,col=BoxCollider,d=6.21ft}; SideCasing_R{layer=Default,col=BoxCollider,d=6.67ft}; SideCasing_L{layer=Default,col=BoxCollider,d=6.67ft}; SideJamb_L{layer=Default,col=BoxCollider,d=6.69ft}]
RenderQueues=[MRPassthroughDepthOccluder(q=1980), MRPassthroughFloorShadowCatcher(q=2495), Lit(q=2000), MRHazardWarningBox(q=3020), Default(q=3000), Occluded3DText(q=3000)]
ZombiePlayables=[0-active]
```

### [8] [FAILURE] BL-308 6-Player Radial-Fan Flashlight Occlusion Or 32x6 Polar LUT Failed (Repeated 1x)
- **Canonical Group Key:** `space::spatial_engine_7trap_torture_room::bl308_6player_radial_fan_flashlight_occlusion_failed`
- **Category / Scenario:** `Space` / `spatial_engine_7trap_torture_room`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (bl308_6player_radial_fan_flashlight_occlusion_fa)`
- **Suspected Script & Target Symbols:** `PassthroughAndDepthBootstrap.cs / VRWeaponInstance.cs / MRBlackoutFlashlightShroud.shader / ComicHorrorToon.shader | PassthroughAndDepthBootstrap.cs, VRWeaponInstance.cs, MRBlackoutFlashlightShroud.shader, ComicHorrorToon.shader`
- **Failing Assertion:** `6 active flashlights (150 jobified spokes -> 32x6 LUT) stop crisply on 6-in pillar, hollow island, and 2.8-ft sofa edges across shroud & ComicHorrorToon`
- **Imperial Telemetry (First & Worst):** `Spokes=150, P1=1.14m, ShroudA=0.30->0.91, Toon=0.92->0.73`
- **Witness PNG:** `none`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=Space
Focus=(0.00, 0.00, 0.00) ft
Assert=[6 active flashlights (150 jobified spokes -> 32x6 LUT) stop crisply on 6-in pillar, hollow island, and 2.8-ft sofa edges across shroud & Com...]
ExpectedVsActual=[Spokes=150, P1=1.14m, ShroudA=0.30->0.91, Toon=0.92->0.73]
NearbyObjects(50)=[MR_UnifiedPortalClippedARMeshRoot{layer=Default,col=MeshCollider,d=0.00ft}; Btn_DeleteHovered{layer=Default,col=BoxCollider,d=0.07ft}; Btn_EraserTool{layer=Default,col=BoxCollider,d=0.07ft}; Btn_ScanMoreRooms{layer=Default,col=BoxCollider,d=0.13ft}; Btn_CycleTool{layer=Default,col=BoxCollider,d=0.13ft}; Btn_BackToChoices{layer=Default,col=BoxCollider,d=0.24ft}; Btn_SaveAndPlay{layer=Default,col=BoxCollider,d=0.24ft}; MR_PhysicsFloorSlab{layer=Default,col=BoxCollider,d=0.52ft}]
RenderQueues=[MRBlackoutFlashlightShroud(q=2975), Unlit(q=3000), Unlit(q=2000), MRPassthroughDepthOccluder(q=1980), Text Shader(q=3000), Occluded3DText(q=3000)]
ZombiePlayables=[0-active]
```

### [9] [HIGH] BL-296 Wave Status Board Flipped, Oversized, Or Too Far From Wall (Repeated 1x)
- **Canonical Group Key:** `economyandperf::ui_laser_text_overflow_mr_dev_room_ztokens_and_audio_pool::bl296_wave_hud_orientation_or_size_failed`
- **Category / Scenario:** `EconomyAndPerf` / `ui_laser_text_overflow_mr_dev_room_ztokens_and_audio_pool`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (bl296_wave_hud_orientation_or_size_failed)`
- **Suspected Script & Target Symbols:** `MainGameplayMatchController.cs | MainGameplayMatchController.cs`
- **Failing Assertion:** `inwardDot > 0.90 && width <= 1.05m && height <= 0.26m && standoff <= 0.06m`
- **Imperial Telemetry (First & Worst):** `dot=-1.00 w=0.98 h=0.24`
- **Witness PNG:** `none`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=EconomyAndPerf
Focus=(0.00, 6.65, -6.45) ft
Assert=[inwardDot > 0.90 && width <= 1.05m && height <= 0.26m && standoff <= 0.06m]
ExpectedVsActual=[dot=-1.00 w=0.98 h=0.24]
NearbyObjects(15)=[Btn_PhaseAction{layer=Default,col=BoxCollider,d=0.09ft}; Btn_ReturnLobby{layer=Default,col=BoxCollider,d=0.23ft}; BL296_DistractorPlank{layer=Default,col=BoxCollider,d=5.34ft}; ChaosStage_Floor{layer=Default,col=BoxCollider,d=6.65ft}; Col_Grip{layer=Default,col=BoxCollider,d=6.76ft}; Col_BarrelFrame{layer=Default,col=BoxCollider,d=7.06ft}; Starter_NailGun{layer=Default,col=BoxCollider,d=8.73ft}; Starter_Flashlight{layer=Default,col=BoxCollider,d=8.73ft}]
RenderQueues=[Unlit(q=2000), Occluded3DText(q=3000), Lit(q=2000), ComicHorrorToon(q=2000), Unlit(q=3010), Unlit(q=3000)]
ZombiePlayables=[0-active]
```

## Category Pass & Telemetry Summary
- **1. Space & Multi-Room Geometry:** Executed 1 seed pass(es) (replayed=0, 5 space permutations across 7'x8' office @ 6.5 ft ceiling, 16'x3.5' hallway, L-reflex, 35 deg wedge @ 14.0 ft, plus 3-room native Quest scan house), 3.3 ft seated & 6.4 ft tall eye heights, 4 Immovable Heavy Game Crates (1/2 batches), MT-143 held pushback & MT-140 Guardian suppression.
- **2. Native Quest Mesh Setup & Occluder Boxes:** Executed 1 seed pass(es) (replayed=0, 6 3-Choice/Walk-Adjust/Eraser permutations: MT-160 Mandatory Meta Space Setup w/ 0 Quick-Box bypass, 1-Click 3-room build, cyan ARMesh wireframe, 2 shared-wall InteriorPassages, < 12.0 in overlap rejection, +3.0 in stick resize, 65 in TV & crate stamps, 3.0 ft wall walk-through, MT-157 Eraser & <= 2 batched crate draw calls). || Executed 1 seed pass(es) (replayed=0) across 11/12 Quest Space Setup variety permutations (max wall twist 0.000 deg < 0.25 deg, roomOrigin drift 0.000 in, 22 Immovable Heavy Game Crates in <= 1/3 batches, 23/23 windows w/ cross-beams, <= 2 boot clicks) + 6 AI Lobby Explorer Bots walked 1278.7 ft at 3.8-4.8 ft/s (12 crate orbits, 8 crate rays blocked, 6 windows triggered within 10.0 in, 0 visual/crate breaches).
- **3. Players & Co-Located Passthrough MR:** Executed 1 seed pass(es) (replayed=0, 3 tier simulations across 2/3/6P staggered MR Lobby joins & 2-Huddle GROUP FIST-BUMP SYNC: min huddle spacing 2.35 ft >= 1.60 ft, max 30.0 ft co-location drift 0.000 in < 1.80 in, mid-huddle Host/Joiner + simultaneous/rolling 6-headset +135/-165 deg Meta Origin Resets 0.0001 in / 0.0000 deg, waist belt drift 0.00 in <= 3.00 in, 60/120 batches, 95,902/250k tris). || Executed 1 seed pass(es) (replayed=0, 1 recenters cycling 6P + Spectator, MT-160 Incompatible-Device boot & NGO lockout dialog, MT-161 OpenXR Origin-Reset roomOriginRoot re-snap w/ 0.00 in XROrigin shift, 1x <= 12 KB shared mesh chunks, 747 tris, Red/Amber/Green gauge, 2.8 ft reject, 8.2 ft lock, 1.5 in rug leveling, 1.8 s lock-in shimmer, Guest RAM wipe & CabinTimber frames).
- **4. Network Jitter, Drop/Reconnect & Quorum:** Executed 1 seed pass(es) (replayed=0, simulated 129 ms packet jitter), mid-wave drop while gripping shared weapon (released cleanly), name-keyed reconnect (`name:KADEN` restored $275 cash, 52 Z-Tokens & 1 shared mesh chunks), and Shopping Break 4th-player drop READY quorum recovery (3/4 @ 120s -> 3/3 clamped to 5.0s).
- **5. Weapons, Waist Belts, Friendly Fire & Revive:** BL-247 Reload/Curl/QuickMenu: 1 pass(es), 4 reload-loop checks, 6 6-kind hand-curl checks, Quick-Menu modal gating & Solo Pause verified.
- **6. Barricade Nailing, MR Windows & Furniture Shatter:** BL-247 Fire/Extinguish: 1 pass(es) verified plank-to-plank spread (<= 1.50 m), burnout breach gap detection, PlayerFireStatus ignition, and FireExtinguisherTool full extinguishment.
- **7. Zombies, Multi-Room Pathing & 150x NGO Pools:** Executed 1 seed pass(es) (replayed=1) across all 5 NGO zombie prefabs (100% full-body anatomy at 30.0 ft, Watercooler 1.44 ft/s & >= 2.40 s attack spacing, Brutee single-head, Pinata 0-capsule phantoms, Squirts >= 11.0 in gap & face-latch), AI Combat Bot 4-detector kinematics audit, 150x NGO pool cycles, 2-vs-6 spawn invariance (3 == 3), plus 1x End-to-End Wave 1->8 Match & ReturnToLobby Leak Soak cycle(s) (8 waves, 5 purple wall/crate Breach Portals, 0 mesh/portal leaks).
- **8. Pop-Up Shop, Profiles, Mirror Zone & Quest Budgets:** BL-247 UI/DevRoom/ZTokens/Audio: 1 pass(es), 18 UI buttons scanned (<= 1.15x width, 3.2 ft clear ray), MR Dev Room 0-leak isolation, Z-Token OBB clearance, bounded 3D audio pool & VIP Radio Song->Static->Silence verified.
