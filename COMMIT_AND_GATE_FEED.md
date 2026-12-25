# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-25T11:19:36-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `bc185cbdcd9477331865c0b3427d1212a403744e`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M unity/Assets/Settings/Mobile_RPAsset.asset
 M unity/Assets/Settings/UniversalRenderPipelineGlobalSettings.asset
 M unity/Assets/_Project/Art/Materials/Mat_UI_Controller_Quest3Touch.mat
 D unity/Assets/_Project/Editor/MT34TheatricalSpotlightAndCabinRevealQAVerification.cs
 D unity/Assets/_Project/Editor/MT34TheatricalSpotlightAndCabinRevealQAVerification.cs.meta
 D unity/Assets/_Project/Editor/MT37CabinLobbyZombiesAndFramesQAVerification.cs
 D unity/Assets/_Project/Editor/MT37CabinLobbyZombiesAndFramesQAVerification.cs.meta
 D unity/Assets/_Project/Editor/MT51ProceduralShadowsQAVerification.cs
 D unity/Assets/_Project/Editor/MT51ProceduralShadowsQAVerification.cs.meta
 D unity/Assets/_Project/Editor/MT53NailGunGripAlignmentQAVerification.cs
 D unity/Assets/_Project/Editor/MT53NailGunGripAlignmentQAVerification.cs.meta
 D unity/Assets/_Project/Editor/MT57PreLobbySpotlightShadowAndBlackoutQAVerification.cs
 D unity/Assets/_Project/Editor/MT57PreLobbySpotlightShadowAndBlackoutQAVerification.cs.meta
 D unity/Assets/_Project/Editor/MT66PreLobbyThreeKeylightsAndPinesQAVerification.cs
 D unity/Assets/_Project/Editor/MT66PreLobbyThreeKeylightsAndPinesQAVerification.cs.meta
 D unity/Assets/_Project/Editor/UnifiedRoadmapFinalQASuite.cs
 D unity/Assets/_Project/Editor/UnifiedRoadmapFinalQASuite.cs.meta
```

## Last 20 Commits (Newest First)

### `bc185cb` — feat(MT-187): 6-weapon sight-in v2 trigger-guard saddles, overhand flashlight & over-top extinguisher
- **Commit SHA:** `bc185cbdcd9477331865c0b3427d1212a403744e`
- **Timestamp:** `2026-12-25T11:19:24-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   6 +-
 .../Data/Weapons/WeaponDef_FireExtinguisher.asset  |   6 +-
 .../_Project/Data/Weapons/WeaponDef_Flaregun.asset |   2 +-
 .../Data/Weapons/WeaponDef_Flashlight.asset        |   8 +-
 .../_Project/Data/Weapons/WeaponDef_NailGun.asset  |   4 +-
 .../_Project/Data/Weapons/WeaponDef_Pistol.asset   |   2 +-
 .../_Project/Data/Weapons/WeaponDef_Shotgun.asset  |   2 +-
 ...8PlayerToolbeltsAndWeaponGripsQAVerification.cs |  20 +-
 ...erNailGunErgonomicsAndBeltGearQAVerification.cs |  10 +-
 ...iveAimPalmPoseAndWeaponSightInQAVerification.cs | 119 +++++++++---
 .../Editor/WeaponDefinitionAssetGenerator.cs       |  42 ++--
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |  16 +-
 .../Prefabs/Weapons/Weapon_FireExtinguisher.prefab |   8 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         | 148 +++++++-------
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |  10 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |  80 ++++----
 .../Prefabs/Weapons/Weapon_Revolver.prefab         | 214 ++++++++++-----------
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab | 190 +++++++++---------
 .../Scripts/Gameplay/Weapons/WeaponDefinitionSO.cs |  31 +--
 .../_Project/Scripts/XR/VRWeaponGripProfile.cs     |   4 +-
 20 files changed, 498 insertions(+), 424 deletions(-)
```

### `7af359b` — chore(backlog): seed and sync MT-177..MT-187 Pure-MR polish & sight-in v2 tickets
- **Commit SHA:** `7af359b6db56f35cec30965d672012d9ec2da998`
- **Timestamp:** `2026-12-25T11:00:09-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .agent/rules/windows-report-links.md |  4 ++--
 docs/project-state.json              | 45 ++++++++++++++++++++++--------------
 2 files changed, 30 insertions(+), 19 deletions(-)
```

### `e00b9c8` — chore(backlog): install Windows link-safety rule & seed MT-178..MT-186 AAA MR graphics/gameplay fix batch
- **Commit SHA:** `e00b9c8fb16e09cfbab4a1cc051cd1f0beb0d4db`
- **Timestamp:** `2026-12-25T09:05:15-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .agent/rules/windows-report-links.md |  5 ++
 docs/project-state.json              | 94 +++++++++++++++++++++++++++++++++++-
 2 files changed, 97 insertions(+), 2 deletions(-)
```

### `ea9cb53` — feat(xr): MT-176 native OpenXR aim/palm pose & headless 6-weapon Quest 3 sight-in
- **Commit SHA:** `ea9cb53e0037f2d68a465efd1a0963d2e89f0276`
- **Timestamp:** `2026-12-25T08:57:23-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   6 +-
 .../XR/Settings/OpenXR Package Settings.asset      |   4 +-
 .../Data/Weapons/WeaponDef_FireExtinguisher.asset  |   2 +-
 .../_Project/Data/Weapons/WeaponDef_Flaregun.asset |   2 +-
 .../Data/Weapons/WeaponDef_Flashlight.asset        |   4 +-
 .../_Project/Data/Weapons/WeaponDef_Pistol.asset   |   2 +-
 .../_Project/Data/Weapons/WeaponDef_Shotgun.asset  |   2 +-
 ...erNailGunErgonomicsAndBeltGearQAVerification.cs |  25 +-
 ...iveAimPalmPoseAndWeaponSightInQAVerification.cs | 918 +++++++++++++++++++++
 ...mPalmPoseAndWeaponSightInQAVerification.cs.meta |   2 +
 .../_Project/Editor/QuestProjectConfigurator.cs    |  15 +-
 .../Editor/WeaponDefinitionAssetGenerator.cs       |  19 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |  41 +-
 .../Prefabs/Weapons/Weapon_FireExtinguisher.prefab |  60 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         | 102 +--
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       | 132 ++-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab | 126 +--
 .../Prefabs/Weapons/Weapon_Revolver.prefab         | 166 ++--
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab | 222 +++--
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |  30 +-
 .../Scripts/Gameplay/Weapons/WeaponDefinitionSO.cs |  32 +-
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    | 448 +++++++++-
 .../Scripts/XR/DevRoomVRPointerInteractor.cs       |   9 +-
 .../_Project/Scripts/XR/VRWeaponGripProfile.cs     |   8 +-
 24 files changed, 1951 insertions(+), 426 deletions(-)
```

### `ac2e2d0` — chore(backlog): seed MT-176 OpenXR aim/palm weapon sight-in and MT-177 Pure-MR QA housekeeping
- **Commit SHA:** `ac2e2d030533ee98af07fbcb0c551448502c0694`
- **Timestamp:** `2026-12-25T07:20:58-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 20 ++++++++++++++++++++
 1 file changed, 20 insertions(+)
```

### `5906a78` — feat(xr,art): MT-175 bake ASTC 6x6 hero normal/grunge maps, add 36 Hz lobby planar mirror & bump v0.9.131 APK
- **Commit SHA:** `5906a78d526517abd41936e54ee7acd8098bf86d`
- **Timestamp:** `2026-12-25T07:18:24-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  17 +-
 .../Art/Materials/Cabin/mat_cabin_trim_wood.mat    |  22 +-
 .../Materials/Cabin/mat_cabin_wall_logs_dark.mat   |  22 +-
 .../Environment/MAT_Cellar_Cinderblock_CMU.mat     |  60 +-
 .../Environment/MAT_Cellar_Rough_Concrete.mat      |  60 +-
 .../Environment/MAT_House_Drywall_Plaster.mat      |  60 +-
 .../Environment/MAT_House_Hardwood_Planks.mat      |  60 +-
 .../Environment/MAT_Industrial_Dark_Steel.mat      |  60 +-
 .../Environment/MAT_Industrial_Weathered_Brick.mat |  60 +-
 .../Art/Materials/Mat_Wep_flare_launcher.mat       |  48 +-
 .../Art/Materials/Mat_Wep_pump_shotgun.mat         |  48 +-
 .../_Project/Art/Materials/Mat_Wep_revolver.mat    |  48 +-
 .../Art/Materials/mat_fire_extinguisher.mat        |  48 +-
 .../_Project/Art/Materials/mat_flashlight.mat      |  48 +-
 .../Assets/_Project/Art/Materials/mat_nail_gun.mat |  29 +-
 .../_Project/Art/Materials/mat_plank_oak.mat       |  48 +-
 .../_Project/Art/Materials/mat_plank_pine.mat      |  48 +-
 .../Art/Materials/mat_plank_reinforced.mat         |  48 +-
 .../_Project/Art/Textures/GeneratedDetailMaps.meta |   8 +
 .../MAT_Cellar_Cinderblock_CMU_HeroGrunge.png      |   3 +
 .../MAT_Cellar_Cinderblock_CMU_HeroGrunge.png.meta | 130 ++++
 .../MAT_Cellar_Cinderblock_CMU_HeroNormal.png      |   3 +
 .../MAT_Cellar_Cinderblock_CMU_HeroNormal.png.meta | 130 ++++
 .../MAT_Cellar_Rough_Concrete_HeroGrunge.png       |   3 +
 .../MAT_Cellar_Rough_Concrete_HeroGrunge.png.meta  | 130 ++++
 .../MAT_Cellar_Rough_Concrete_HeroNormal.png       |   3 +
 .../MAT_Cellar_Rough_Concrete_HeroNormal.png.meta  | 130 ++++
 .../MAT_House_Drywall_Plaster_HeroGrunge.png       |   3 +
 .../MAT_House_Drywall_Plaster_HeroGrunge.png.meta  | 130 ++++
 .../MAT_House_Drywall_Plaster_HeroNormal.png       |   3 +
 .../MAT_House_Drywall_Plaster_HeroNormal.png.meta  | 130 ++++
 .../MAT_House_Hardwood_Planks_HeroGrunge.png       |   3 +
 .../MAT_House_Hardwood_Planks_HeroGrunge.png.meta  | 130 ++++
 .../MAT_House_Hardwood_Planks_HeroNormal.png       |   3 +
 .../MAT_House_Hardwood_Planks_HeroNormal.png.meta  | 130 ++++
 .../MAT_Industrial_Dark_Steel_HeroGrunge.png       |   3 +
 .../MAT_Industrial_Dark_Steel_HeroGrunge.png.meta  | 130 ++++
 .../MAT_Industrial_Dark_Steel_HeroNormal.png       |   3 +
 .../MAT_Industrial_Dark_Steel_HeroNormal.png.meta  | 130 ++++
 .../MAT_Industrial_Weathered_Brick_HeroGrunge.png  |   3 +
 ..._Industrial_Weathered_Brick_HeroGrunge.png.meta | 130 ++++
 .../MAT_Industrial_Weathered_Brick_HeroNormal.png  |   3 +
 ..._Industrial_Weathered_Brick_HeroNormal.png.meta | 130 ++++
 .../Mat_Wep_flare_launcher_HeroGrunge.png          |   3 +
 .../Mat_Wep_flare_launcher_HeroGrunge.png.meta     | 130 ++++
 .../Mat_Wep_flare_launcher_HeroNormal.png          |   3 +
 .../Mat_Wep_flare_launcher_HeroNormal.png.meta     | 130 ++++
 .../Mat_Wep_pump_shotgun_HeroGrunge.png            |   3 +
 .../Mat_Wep_pump_shotgun_HeroGrunge.png.meta       | 130 ++++
 .../Mat_Wep_pump_shotgun_HeroNormal.png            |   3 +
 .../Mat_Wep_pump_shotgun_HeroNormal.png.meta       | 130 ++++
 .../Mat_Wep_revolver_HeroGrunge.png                |   3 +
 .../Mat_Wep_revolver_HeroGrunge.png.meta           | 130 ++++
 .../Mat_Wep_revolver_HeroNormal.png                |   3 +
 .../Mat_Wep_revolver_HeroNormal.png.meta           | 130 ++++
 .../mat_cabin_trim_wood_HeroGrunge.png             |   3 +
 .../mat_cabin_trim_wood_HeroGrunge.png.meta        | 130 ++++
 .../mat_cabin_trim_wood_HeroNormal.png             |   3 +
 .../mat_cabin_trim_wood_HeroNormal.png.meta        | 130 ++++
 .../mat_cabin_wall_logs_dark_HeroGrunge.png        |   3 +
 .../mat_cabin_wall_logs_dark_HeroGrunge.png.meta   | 130 ++++
 .../mat_cabin_wall_logs_dark_HeroNormal.png        |   3 +
 .../mat_cabin_wall_logs_dark_HeroNormal.png.meta   | 130 ++++
 .../mat_fire_extinguisher_HeroGrunge.png           |   3 +
 .../mat_fire_extinguisher_HeroGrunge.png.meta      | 130 ++++
 .../mat_fire_extinguisher_HeroNormal.png           |   3 +
 .../mat_fire_extinguisher_HeroNormal.png.meta      | 130 ++++
 .../mat_flashlight_HeroGrunge.png                  |   3 +
 .../mat_flashlight_HeroGrunge.png.meta             | 130 ++++
 .../mat_flashlight_HeroNormal.png                  |   3 +
 .../mat_flashlight_HeroNormal.png.meta             | 130 ++++
 .../mat_nail_gun_HeroGrunge.png                    |   3 +
 .../mat_nail_gun_HeroGrunge.png.meta               | 130 ++++
 .../mat_nail_gun_HeroNormal.png                    |   3 +
 .../mat_nail_gun_HeroNormal.png.meta               | 130 ++++
 .../mat_plank_oak_HeroGrunge.png                   |   3 +
 .../mat_plank_oak_HeroGrunge.png.meta              | 130 ++++
 .../mat_plank_oak_HeroNormal.png                   |   3 +
 .../mat_plank_oak_HeroNormal.png.meta              | 130 ++++
 .../mat_plank_pine_HeroGrunge.png                  |   3 +
 .../mat_plank_pine_HeroGrunge.png.meta             | 130 ++++
 .../mat_plank_pine_HeroNormal.png                  |   3 +
 .../mat_plank_pine_HeroNormal.png.meta             | 130 ++++
 .../mat_plank_reinforced_HeroGrunge.png            |   3 +
 .../mat_plank_reinforced_HeroGrunge.png.meta       | 130 ++++
 .../mat_plank_reinforced_HeroNormal.png            |   3 +
 .../mat_plank_reinforced_HeroNormal.png.meta       | 130 ++++
 .../_Project/Editor/HeroPBRDetailMapBaker.cs       | 754 +++++++++++++++++++++
 .../_Project/Editor/HeroPBRDetailMapBaker.cs.meta  |   2 +
 ...aderFilmicFresnelNoiseCausticsQAVerification.cs |  10 +-
 ...NormalMapsAndLobbyPlanarMirrorQAVerification.cs | 606 +++++++++++++++++
 ...lMapsAndLobbyPlanarMirrorQAVerification.cs.meta |   2 +
 .../Editor/MT59VisualProofScreencapRunner.cs       |   5 +
 .../Scripts/XR/LobbyMirrorCalibrationStation.cs    | 566 +++++++++++++++-
 unity/ProjectSettings/ProjectSettings.asset        |   2 +-
 95 files changed, 7138 insertions(+), 173 deletions(-)
```

### `a1c3dbd` — feat(xr-rendering): MT-174 36ft soft directional shadows & single merged MR floor shadow/AO catcher
- **Commit SHA:** `a1c3dbd92a08c5c5ca9807f6f046401ff6a654e2`
- **Timestamp:** `2026-12-25T06:47:01-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   9 +-
 unity/Assets/Settings/Mobile_RPAsset.asset         |   8 +-
 .../MT164TexturedMRPortalFramesQAVerification.cs   |   5 +
 ...ssthroughSoftShadowsAndFloorAOQAVerification.cs | 473 +++++++++++++++++
 ...oughSoftShadowsAndFloorAOQAVerification.cs.meta |   2 +
 unity/Assets/_Project/Resources/Shaders.meta       |   8 +
 .../Shaders/MRPassthroughFloorShadowCatcher.shader |  93 ++++
 .../MRPassthroughFloorShadowCatcher.shader.meta    |   9 +
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        | 575 +++++++++++++++++++++
 9 files changed, 1175 insertions(+), 7 deletions(-)
```

### `0c2d56f` — feat(shaders): MT-173 inline ACES filmic shoulder, Fresnel rim, triplanar wood/iron/caustics & breach halos
- **Commit SHA:** `0c2d56fbfd4c83380249212f34795eac9b72b9e1`
- **Timestamp:** `2026-12-25T06:31:21-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   9 +-
 ...aderFilmicFresnelNoiseCausticsQAVerification.cs | 459 +++++++++++++++++++++
 ...ilmicFresnelNoiseCausticsQAVerification.cs.meta |   2 +
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  |  31 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader | 270 +++++++++++-
 .../_Project/Shaders/PortalVistaStencilFog.shader  |  23 +-
 6 files changed, 767 insertions(+), 27 deletions(-)
```

### `25419a7` — chore(backlog): seed MT-173..MT-175 Quest 3S Passthrough MR visual polish batch
- **Commit SHA:** `25419a726ba4e64b923f57e545483799586eda5c`
- **Timestamp:** `2026-12-25T06:17:01-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 30 ++++++++++++++++++++++++++++++
 1 file changed, 30 insertions(+)
```

### `bf9b891` — feat(release): complete MT-172 Pure-MR MASTER_GDD overhaul, 15-shot D3D12 proofs & clean-cache Quest MR APK
- **Commit SHA:** `bf9b89147200a35788564c35565c257a79ad4900`
- **Timestamp:** `2026-12-25T03:15:22-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |  191 ++-
 docs/project-state.json                            |   11 +-
 .../Assets/_Project/Editor/DevRoomSceneBuilder.cs  |    5 +-
 ...MT120LobbyPodErgonomicsAndHelpQAVerification.cs |    3 +-
 .../MT140MetaOpenXR211AndBoundaryQAVerification.cs |   11 +-
 ...2CalibrationGaugeAndPodRealignQAVerification.cs |    8 +-
 ...tiveSpaceSetupAndOccluderBoxesQAVerification.cs |   15 +-
 .../MT172PureMRFullRegressionQAVerification.cs     |  199 +++
 ...MT172PureMRFullRegressionQAVerification.cs.meta |    2 +
 .../Editor/MT21LobbyFireDevRoomVerification.cs     |   22 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       | 1745 ++++++++------------
 11 files changed, 1004 insertions(+), 1208 deletions(-)
```

### `60cc4d2` — feat(dashboard): complete MT-171 zero-VR catalog scrub, Valve Index preview purge & RunQAGateMT171
- **Commit SHA:** `60cc4d22de1561ae8e54b581b962ee6f9ef021ed`
- **Timestamp:** `2026-12-25T02:22:54-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../models/asset-UI-Controller_Valve_Index.glb     |   3 -
 dashboard/previews/models/models-manifest.json     |  46 ---
 docs/project-state.json                            | 139 ++++-----
 .../Art/Materials/Mat_UI_Controller_ValveIndex.mat |  74 -----
 .../Mat_UI_Controller_ValveIndex.mat.meta          |   8 -
 .../Models/UI/controller_valve_index_knuckles.fbx  |   3 -
 .../UI/controller_valve_index_knuckles.fbx.meta    | 116 --------
 .../UI/tex_controller_valve_index_albedo.png       |   3 -
 .../UI/tex_controller_valve_index_albedo.png.meta  | 130 --------
 ...MT144ChaosAuditStudioDashboardQAVerification.cs |   3 +-
 .../MT171DashboardPureMRCleanupQAVerification.cs   | 326 +++++++++++++++++++++
 ...171DashboardPureMRCleanupQAVerification.cs.meta |   2 +
 12 files changed, 382 insertions(+), 471 deletions(-)
```

### `a731b01` — feat(dashboard): MT-170 Quest-APK-only Release card, Pure-MR Chaos Studio & zero-VR frontend scrub
- **Commit SHA:** `a731b0142f3847a26232f9e7d299852c792fc48a`
- **Timestamp:** `2026-12-25T02:14:56-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js        | 91 ++++++++++++++++++++++++-------------------------
 dashboard/index.html    | 65 +++++++++++------------------------
 docs/project-state.json |  9 +++--
 3 files changed, 70 insertions(+), 95 deletions(-)
```

### `e2a1eb3` — feat(dashboard): MT-169 backend Quest-APK-only /api/builds/* cleanup & PCVR retirement
- **Commit SHA:** `e2a1eb3f3322ec35da50c656e092976531820cb8`
- **Timestamp:** `2026-12-25T02:10:32-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json          |  9 ++--
 scripts/export_dashboard_glbs.py |  3 +-
 scripts/start-dashboard.ps1      | 88 ++++++++--------------------------------
 3 files changed, 24 insertions(+), 76 deletions(-)
```

### `59c6045` — feat(qa): MT-168 update Chaos Audit suite & catalog for Pure Passthrough MR
- **Commit SHA:** `59c6045f3e457200d7a224437cd7798175918a7c`
- **Timestamp:** `2026-12-25T02:04:22-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/chaos-catalog.json                            |  54 +++--
 docs/project-state.json                            |   9 +-
 unity/Assets/_Project/Editor/ChaosAuditRunner.cs   |   8 +-
 .../Assets/_Project/Editor/ChaosCatalogExporter.cs |  33 ++--
 .../Editor/ChaosCombatPhysicsAndWaveScenarios.cs   | 207 +++++++++++++++++--
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    | 219 +++++++++++++++------
 .../MT138ChaosCoreAndWatchdogQAVerification.cs     |  10 +-
 ...MT144ChaosAuditStudioDashboardQAVerification.cs |   2 +-
 .../Scripts/Testing/ChaosAuditContracts.cs         |  12 +-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |   9 -
 10 files changed, 408 insertions(+), 155 deletions(-)
```

### `0095956` — feat(xr): MT-167 purge Valve Index PCVR builder/profile & set DevRoom Editor-only
- **Commit SHA:** `0095956f70b0f9b1c72f0b49465b251f01489fba`
- **Timestamp:** `2026-12-25T01:53:37-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   9 +-
 .../XR/Settings/OpenXR Package Settings.asset      |   2 +-
 .../Editor/HardeningBatchAQAVerification.cs        |  10 +-
 .../Editor/MT167ValveIndexPurgeQAVerification.cs   | 262 +++++++++++++++++++++
 .../MT167ValveIndexPurgeQAVerification.cs.meta     |   2 +
 .../Editor/MT21LobbyFireDevRoomVerification.cs     |  28 +--
 ...5SinglePodLobbyUIDeduplicationQAVerification.cs |  42 ++--
 .../MT38VRScreenshotAndReleaseQAVerification.cs    |   2 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       |   5 +-
 .../MT63LobbyHideAndOccludedTextQAVerification.cs  |   2 +-
 .../MT68OfficialControllerMeshesQAVerification.cs  |  64 ++---
 .../MT69CustomComicHorrorFontsQAVerification.cs    |   2 +-
 .../Editor/MT88DarkOakPlankFramesQAVerification.cs |   8 +-
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |  23 +-
 .../_Project/Editor/QuestProjectConfigurator.cs    |  15 +-
 .../Editor/ValveIndexProjectConfigurator.cs        | 209 ----------------
 .../Editor/ValveIndexProjectConfigurator.cs.meta   |   2 -
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         | 112 ++++-----
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab | 130 +++++-----
 .../Prefabs/Weapons/Weapon_Revolver.prefab         | 138 +++++------
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab | 200 ++++++++--------
 unity/Assets/_Project/Scenes/MainGameplay.unity    |   1 -
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 123 +++++-----
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    |  22 +-
 unity/ProjectSettings/EditorBuildSettings.asset    |   2 +-
 25 files changed, 715 insertions(+), 700 deletions(-)
```

### `62d2557` — feat(mr): strip CabinLivingRoomLobby/skybox, enforce 0%-dim MR Lobby & detach gameplay teleporter (MT-166)
- **Commit SHA:** `62d2557f64cea4d605789f0f5fa7fe89b4cac4d5`
- **Timestamp:** `2026-12-25T01:42:41-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |     9 +-
 .../Art/Materials/Cabin/mat_cabin_ceiling_wood.mat |     1 +
 .../Art/Materials/Cabin/mat_cabin_floor_planks.mat |     1 +
 .../Art/Materials/Cabin/mat_cabin_stone.mat        |     1 +
 .../Art/Materials/Cabin/mat_cabin_trim_wood.mat    |     1 +
 .../Art/Materials/Cabin/mat_cabin_wall_logs.mat    |     1 +
 .../Materials/Cabin/mat_cabin_wall_logs_dark.mat   |     1 +
 .../Art/Materials/Cabin/mat_cabin_wrought_iron.mat |     6 +
 .../Art/Materials/Cabin/mat_vfx_flame_outer.mat    |     6 +
 .../MT166PureMRSceneAndLocomotionQAVerification.cs |   345 +
 ...6PureMRSceneAndLocomotionQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |   351 +-
 .../Assets/_Project/Editor/XROriginSceneHelper.cs  |     4 +-
 .../Prefabs/Furniture/FURN_Armchair.prefab         |     1 +
 .../_Project/Prefabs/Furniture/FURN_Bed.prefab     |     1 +
 .../_Project/Prefabs/Furniture/FURN_Chair.prefab   |     1 +
 .../Prefabs/Furniture/FURN_Dining_Table.prefab     |     1 +
 .../_Project/Prefabs/Furniture/FURN_Dresser.prefab |     1 +
 .../Prefabs/Furniture/FURN_Loveseat.prefab         |     1 +
 .../_Project/Prefabs/Furniture/FURN_Shelf.prefab   |     1 +
 .../Prefabs/Furniture/FURN_Side_Table.prefab       |     1 +
 .../_Project/Prefabs/Furniture/Plank_Oak.prefab    |     1 +
 .../_Project/Prefabs/Furniture/Plank_Pine.prefab   |     1 +
 .../Prefabs/Furniture/Plank_Reinforced.prefab      |     1 +
 .../Prefabs/Furniture/SPECIAL_Drop_Crate.prefab    |     1 +
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   576 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |   112 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |   166 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |   160 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |   210 +-
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |     2 +-
 unity/Assets/_Project/Scenes/DevRoom.unity         |   165 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 46175 +++----------------
 .../_Project/Scripts/XR/HeadClipFadeBlocker.cs     |    62 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |    49 +-
 .../Assets/_Project/Scripts/XR/WindowSafetyZone.cs |    42 +-
 .../_Project/Scripts/XR/XRFloorHeightGuard.cs      |    67 +-
 37 files changed, 8785 insertions(+), 39742 deletions(-)
```

### `c595da8` — feat(mr): retire ProceduralVRRoomGenerator, wire Host Pod 4-style frame cycler & MR room-volume acoustics (MT-165)
- **Commit SHA:** `c595da8e4a74d33540de298139fd04a603a9513b`
- **Timestamp:** `2026-12-25T01:31:16-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    9 +-
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    |   20 +-
 .../Editor/HardeningBatchCQAVerification.cs        |   17 +-
 .../Editor/HardeningBatchHQAVerification.cs        |  738 +-----
 ...roceduralVRPurgeAndFrameCyclerQAVerification.cs |  532 +++++
 ...uralVRPurgeAndFrameCyclerQAVerification.cs.meta |    2 +
 .../MT19SpatialAudioAndOcclusionVerification.cs    |   58 +-
 .../MT31InteriorLightingAndWiringQAVerification.cs |  385 +--
 ...lushBarricadeAndFragileCautionQAVerification.cs |  328 +--
 ...salBarricadeAndInteriorArchwayQAVerification.cs |  700 +-----
 .../Editor/MT51ProceduralShadowsQAVerification.cs  |   49 +-
 .../MT52FlushBarricadeNailsQAVerification.cs       |   30 +-
 ...55FlatPlanksAndSillFreeWindowsQAVerification.cs |  382 +--
 .../MT56StarterFurnitureStagingQAVerification.cs   |  110 +-
 ...MT58GameOverBoardWallClearanceQAVerification.cs |   72 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       |   67 +-
 ...MRHazardBoxAndVisibleRadioTuneQAVerification.cs |    3 -
 .../MT73MRHolographicHazardTunnelQAVerification.cs |    3 -
 ...97MRMultiRoomHallwayNavigationQAVerification.cs |    4 +-
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |   92 +-
 .../_Project/Editor/PlayspaceThemeScreenshotter.cs |  128 +-
 .../Editor/ValveIndexProjectConfigurator.cs        |    5 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    |   22 -
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |    7 +-
 .../Audio/EnvironmentAcousticsController.cs        |  562 ++---
 .../Scripts/Gameplay/BonusObjectiveManager.cs      |   11 +-
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      |   49 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  101 +-
 .../_Project/Scripts/Gameplay/LobbyHubManager.cs   |  112 +-
 .../Gameplay/LobbyInteractivePanelsController.cs   |   13 +-
 .../Gameplay/MainGameplayMatchController.cs        |  354 +--
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |    5 +-
 .../Scripts/Gameplay/VirtualFurnitureSpawner.cs    |   94 +-
 .../_Project/Scripts/Gameplay/WaveManager.cs       |  101 +-
 .../_Project/Scripts/XR/HeadClipFadeBlocker.cs     |   28 +-
 .../Scripts/XR/MRPortalFrameMaterialCatalog.cs     |   12 +
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |  444 +++-
 .../_Project/Scripts/XR/PlayspaceModeManager.cs    |    7 -
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  |    4 +-
 .../Scripts/XR/ProceduralVRRoomGenerator.cs        | 2454 --------------------
 .../Scripts/XR/ProceduralVRRoomGenerator.cs.meta   |    2 -
 .../_Project/Scripts/XR/VRDevRoomTeleporter.cs     |   34 +-
 .../_Project/Scripts/XR/XRFloorHeightGuard.cs      |   16 -
 43 files changed, 2025 insertions(+), 6141 deletions(-)
```

### `51cefee` — feat(mr-portals): MT-164 repurpose 4 2048x2048 trim palettes with 2.0m world-UVs onto MR portal frames
- **Commit SHA:** `51cefee649a7243efdd6e66ab60bd7ca52c56472`
- **Timestamp:** `2026-12-25T00:59:28-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   9 +-
 .../MT164TexturedMRPortalFramesQAVerification.cs   | 576 +++++++++++++++++++++
 ...164TexturedMRPortalFramesQAVerification.cs.meta |   2 +
 .../Scripts/XR/MRPortalFrameMaterialCatalog.cs     | 286 ++++++++++
 .../XR/MRPortalFrameMaterialCatalog.cs.meta        |   2 +
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  |  91 +++-
 .../_Project/Scripts/XR/RoomPortalManager.cs       | 155 +++++-
 7 files changed, 1076 insertions(+), 45 deletions(-)
```

### `0c5a8a6` — feat(mr-lobby): MT-163 Host Pod 3.6ft gaze spawn, distinct wall-nestled stations & 360-deg cabinets
- **Commit SHA:** `0c5a8a6369367d05e0fab7ae31de2a25d78d3f90`
- **Timestamp:** `2026-12-25T00:50:29-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   9 +-
 ...obbyWallNestlingAnd360BackingsQAVerification.cs | 715 ++++++++++++++++
 ...allNestlingAnd360BackingsQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 945 +++++++++++++++++++--
 .../Gameplay/LobbyInteractivePanelsController.cs   | 278 +++++-
 .../Scripts/XR/LobbyMirrorCalibrationStation.cs    |  54 +-
 .../Scripts/XR/MRPlayspaceStationPlanner.cs        | 642 ++++++++++++++
 7 files changed, 2567 insertions(+), 78 deletions(-)
```

### `9e2a620` — feat(xr,gameplay): fix Lobby/Wave toolbelt grab & enforce .SetActive(false) Lobby teardown (MT-162)
- **Commit SHA:** `9e2a62015b7d9bddfee7c0685b3cb5a75143ed9e`
- **Timestamp:** `2026-12-25T00:27:49-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   9 +-
 ...62ToolbeltGrabAndLobbyTeardownQAVerification.cs | 404 +++++++++++++++++++
 ...lbeltGrabAndLobbyTeardownQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/LobbyFloorTransition.cs       | 155 +++++---
 .../Gameplay/MainGameplayMatchController.cs        | 438 +++++++++++++++++----
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |  46 ++-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  | 126 +++---
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     | 226 +++++++++--
 8 files changed, 1174 insertions(+), 232 deletions(-)
```

