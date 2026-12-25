# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-25T02:04:32-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `59c6045f3e457200d7a224437cd7798175918a7c`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
```

## Last 20 Commits (Newest First)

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

### `096a423` — feat(xr): fix OpenXR origin reset via roomOriginRoot-only dual-authority lock (MT-161)
- **Commit SHA:** `096a423e7b583da38035e1021e621e6623dff94b`
- **Timestamp:** `2026-12-25T00:12:32-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   9 +-
 .../MT161OriginResetRoomLockQAVerification.cs      | 256 +++++++++++
 .../MT161OriginResetRoomLockQAVerification.cs.meta |   2 +
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |  35 +-
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs | 508 +++++++++++++++++----
 5 files changed, 727 insertions(+), 83 deletions(-)
```

### `caa6eee` — chore(backlog): add MT-169..MT-171 full Dashboard VR/PCVR retirement subtasks & move final APK gate to MT-172
- **Commit SHA:** `caa6eee461dbcb8c9f0de59f66d3ec0c92f05154`
- **Timestamp:** `2026-12-25T00:04:41-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 46 ++++++++++++++++++++++++++++++++++++++--------
 1 file changed, 38 insertions(+), 8 deletions(-)
```

### `7ecba3a` — feat(mt-160): lock Pure Passthrough MR mode, incompatible-device lockout & mandatory Meta Space Setup
- **Commit SHA:** `7ecba3a6a8cb12031bf740d17731734a987b73be`
- **Timestamp:** `2026-12-24T23:55:08-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   9 +-
 ...SelectorAutoGameOverAndVersionQAVerification.cs |  24 +-
 ...160PureMRAndMandatoryMetaSpaceQAVerification.cs | 284 +++++++++++++++++
 ...reMRAndMandatoryMetaSpaceQAVerification.cs.meta |   2 +
 .../Gameplay/SessionLaunchGateController.cs        | 339 ++++++++++-----------
 .../Scripts/Networking/DualModeNetworkManager.cs   |  38 ++-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     | 253 ++++++++++++---
 .../_Project/Scripts/XR/PlayspaceModeManager.cs    | 141 +++++----
 8 files changed, 779 insertions(+), 311 deletions(-)
```

### `274b680` — feat(mt-159): attached-headset installed app version inspector & named saved Wi-Fi Quest roster
- **Commit SHA:** `274b6807370a12832024270295634c889386f3b4`
- **Timestamp:** `2026-12-24T23:46:50-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 324 +++++++++++--
 dashboard/index.html                               |  11 +-
 docs/project-state.json                            |   9 +-
 scripts/start-dashboard.ps1                        | 528 +++++++++++++++++----
 ...T159HeadsetVersionAndNamedWifiQAVerification.cs | 276 +++++++++++
 ...eadsetVersionAndNamedWifiQAVerification.cs.meta |   2 +
 6 files changed, 1025 insertions(+), 125 deletions(-)
```

### `c308124` — chore(backlog): seed MT-159..MT-169 Pure Passthrough MR pivot, Quest 3S playtest fixes & headset version/naming
- **Commit SHA:** `c30812427700b5a9901412623cebf3fb299088c0`
- **Timestamp:** `2026-12-24T23:38:46-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 137 ++++++++++++++++++++++++++++++++++++++++++++----
 1 file changed, 126 insertions(+), 11 deletions(-)
```

### `5b31a2c` — release(mt-24): complete 15-min 2P LAN soak, Quest 3S PSS audit & Quest/PCVR release packages
- **Commit SHA:** `5b31a2c7314b39bd3e47e61e86d944b484be80c6`
- **Timestamp:** `2026-12-24T23:28:48-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                             | 13 +++++++------
 unity/Assets/_Project/Editor/ChaosAuditRunner.cs    | 21 +++++++++++++++++----
 .../_Project/Scripts/Core/StaticRegistryResetter.cs |  1 +
 .../Scripts/Testing/ChaosArtifactWatchdog.cs        | 12 +++++++++++-
 .../_Project/Scripts/XR/VRWeaponRecoilSpring.cs     | 12 ++++++++----
 5 files changed, 44 insertions(+), 15 deletions(-)
```

### `38cf48d` — release(mt-119): pass 37/37 active QA gates, 15/15 GPU proofs, clean-cache Quest APK & deploy
- **Commit SHA:** `38cf48d187dc9a84bec737073d284f3831ddcce1`
- **Timestamp:** `2026-12-24T21:52:42-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            | 17 +++++++++-------
 scripts/deploy-quests.ps1                          | 17 ++++++++++++++--
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  | 23 ++++++++++++++++++++++
 3 files changed, 48 insertions(+), 9 deletions(-)
```

### `9301acc` — feat(dashboard/chaos): implement bl-144 Chaos Audit Studio UI tab, 7 endpoints & 1-click backlog promoter
- **Commit SHA:** `9301acc9b2692e055275102b506210245df2ab9e`
- **Timestamp:** `2026-12-24T21:14:55-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 689 +++++++++++++++++++++
 dashboard/index.html                               | 178 ++++++
 docs/chaos-catalog.json                            |   2 +-
 docs/project-state.json                            |   4 +-
 scripts/start-dashboard.ps1                        | 512 +++++++++++++++
 ...MT144ChaosAuditStudioDashboardQAVerification.cs | 357 +++++++++++
 ...ChaosAuditStudioDashboardQAVerification.cs.meta |   2 +
 7 files changed, 1741 insertions(+), 3 deletions(-)
```

### `cfe7807` — feat(qa): implement bl-139 8-category 10m Direct3D12 Chaos Scenario Suite & Watch-Live Play Mode driver
- **Commit SHA:** `cfe7807de18aba5cb92fcea6c9c5195c93263140`
- **Timestamp:** `2026-12-24T20:58:32-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/chaos-catalog.json                            |  82 +-
 docs/project-state.json                            |   4 +-
 unity/Assets/_Project/Editor/ChaosAuditRunner.cs   | 563 ++++++++++++
 .../_Project/Editor/ChaosAuditRunner.cs.meta       |   2 +
 .../Editor/ChaosCombatPhysicsAndWaveScenarios.cs   | 972 +++++++++++++++++++++
 .../ChaosCombatPhysicsAndWaveScenarios.cs.meta     |   2 +
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    | 821 +++++++++++++++++
 .../ChaosPlayspaceAndNetworkScenarios.cs.meta      |   2 +
 .../Scripts/Testing/ChaosLivePlayModeDriver.cs     | 374 ++++++++
 .../Testing/ChaosLivePlayModeDriver.cs.meta        |   2 +
 10 files changed, 2813 insertions(+), 11 deletions(-)
```

### `bc7bce5` — feat(qa/chaos): implement bl-138 zero-token chaos audit core, chaos-catalog auto-discovery & 3-run D3D12 watchdog
- **Commit SHA:** `bc7bce56a1102b7558329139c20c0b03ed6d6d7e`
- **Timestamp:** `2026-12-24T20:39:15-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/chaos-catalog.json                            | 187 ++++
 docs/project-state.json                            |   4 +-
 .../Assets/_Project/Editor/ChaosCatalogExporter.cs | 281 ++++++
 .../_Project/Editor/ChaosCatalogExporter.cs.meta   |   2 +
 .../MT138ChaosCoreAndWatchdogQAVerification.cs     | 239 +++++
 ...MT138ChaosCoreAndWatchdogQAVerification.cs.meta |   2 +
 .../Scripts/Testing/ChaosArtifactWatchdog.cs       | 966 +++++++++++++++++++++
 .../Scripts/Testing/ChaosArtifactWatchdog.cs.meta  |   2 +
 .../Scripts/Testing/ChaosAuditContracts.cs         | 396 +++++++++
 .../Scripts/Testing/ChaosAuditContracts.cs.meta    |   2 +
 10 files changed, 2079 insertions(+), 2 deletions(-)
```

### `f008336` — docs(arch/cleanup): complete bl-148 MASTER_GDD native multi-room mesh overhaul & working-tree YAML hygiene
- **Commit SHA:** `f0083369c8aca17719e2787180a155db04876100`
- **Timestamp:** `2026-12-24T20:32:23-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 | 437 ++++++---------------
 docs/MR_BETA_TEST_FINDINGS.md                      |  35 +-
 docs/project-state.json                            |   4 +-
 .../XR/Settings/OpenXR Package Settings.asset      |   8 +-
 .../MT147DeprecatedMRWizardPurgeQAVerification.cs  |  13 +-
 unity/ProjectSettings/ProjectSettings.asset        |   2 +-
 6 files changed, 155 insertions(+), 344 deletions(-)
```

### `4557404` — feat(ui/profile): implement bl-125 login & pod 3D name selector keyboard, screen-0 version badge & auto game-over
- **Commit SHA:** `4557404f60ebd6b04990426f0f75042854fa6979`
- **Timestamp:** `2026-12-24T20:27:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 ...SelectorAutoGameOverAndVersionQAVerification.cs | 395 +++++++++++++++++++
 ...torAutoGameOverAndVersionQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      | 149 ++++++-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 429 ++++++++++++++++++++-
 .../_Project/Scripts/Gameplay/PopUpShopEconomy.cs  |   4 +
 .../Gameplay/SessionLaunchGateController.cs        | 363 ++++++++++++++++-
 7 files changed, 1322 insertions(+), 24 deletions(-)
```

### `7a12cde` — feat(profile/lobby): implement bl-124 name-keyed profile roster, lifetime career stats & 2.6ft mirror gaze plaque
- **Commit SHA:** `7a12cde2bc44d49bb11b598359a1c8dc4129825c`
- **Timestamp:** `2026-12-24T20:19:45-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  11 +-
 ...eKeyedCareerStatsAndMirrorZoneQAVerification.cs | 371 ++++++++++++
 ...dCareerStatsAndMirrorZoneQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/MatchPlayerStatsTracker.cs    |  23 +
 .../Scripts/Gameplay/PlayerHealthAndRevive.cs      |   3 +
 .../Scripts/Gameplay/PlayerProfilePersistence.cs   | 550 +++++++++++++++++-
 .../_Project/Scripts/Gameplay/PopUpShopEconomy.cs  |  21 +-
 .../Scripts/XR/LobbyMirrorCalibrationStation.cs    | 641 ++++++++++++++++++++-
 8 files changed, 1584 insertions(+), 38 deletions(-)
```

