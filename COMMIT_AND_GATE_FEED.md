# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-24T20:27:56-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `4557404f60ebd6b04990426f0f75042854fa6979`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M unity/Assets/Settings/Mobile_RPAsset.asset
 M unity/Assets/Settings/UniversalRenderPipelineGlobalSettings.asset
 M "unity/Assets/XR/Settings/OpenXR Package Settings.asset"
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_ceiling_wood.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_floor_planks.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_soft_particle.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_stone.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_trim_wood.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_wall_logs.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_wall_logs_dark.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_wrought_iron.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_evening_sunset_skybox.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_vfx_flame_core.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_vfx_flame_outer.mat
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Armchair.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Bed.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Chair.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Dining_Table.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Dresser.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Loveseat.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Shelf.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Side_Table.prefab
 M unity/Assets/_Project/Prefabs/Furniture/Plank_Oak.prefab
 M unity/Assets/_Project/Prefabs/Furniture/Plank_Pine.prefab
 M unity/Assets/_Project/Prefabs/Furniture/Plank_Reinforced.prefab
 M unity/Assets/_Project/Prefabs/Furniture/SPECIAL_Drop_Crate.prefab
 M unity/Assets/_Project/Prefabs/NetworkPlayerRig.prefab
 M unity/Assets/_Project/Prefabs/VFX/VFX_Pooled_Burst.prefab
 M unity/Assets/_Project/Prefabs/VFX/VFX_Pooled_Fire.prefab
 M unity/Assets/_Project/Prefabs/VFX/VFX_Pooled_Smoke.prefab
 M unity/Assets/_Project/Prefabs/VFX/VFX_Pooled_Splinters.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Flaregun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_NailGun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Revolver.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Shotgun.prefab
 M unity/Assets/_Project/Prefabs/Zombies/Zombie_Squirts.prefab
 M unity/Assets/_Project/Scenes/MainGameplay.unity
 M unity/ProjectSettings/ProjectSettings.asset
```

## Last 20 Commits (Newest First)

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

### `e4ffc32` — feat(co-op/xr): implement bl-123 shop owner marquees, 7x8 dual-kiosk fallback, ghost phantoms & outdoor window ignore
- **Commit SHA:** `e4ffc322c92d2b0042f368032004525e5e418256`
- **Timestamp:** `2026-12-24T20:10:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 ...hopOwnerCompactKioskAndPhantomQAVerification.cs | 534 ++++++++++++++++
 ...nerCompactKioskAndPhantomQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  | 671 +++++++++++++++++++--
 .../Scripts/Gameplay/PinataHallucinationManager.cs | 228 ++++++-
 .../Scripts/XR/MRPlayspaceStationPlanner.cs        | 508 +++++++++++++++-
 .../Assets/_Project/Scripts/XR/WindowSafetyZone.cs |  28 +-
 7 files changed, 1879 insertions(+), 100 deletions(-)
```

### `c0bf901` — feat(xr-colocation): implement MT-153 ARAnchor sleep/wake auto-snap, 2-point floor leveling, 1.8s mesh shimmer & Guest RAM wipe
- **Commit SHA:** `c0bf90145a52ad215fea7b30ac12052992a92555`
- **Timestamp:** `2026-12-24T19:38:58-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 ...chorResnapFloorLevelAndShimmerQAVerification.cs | 296 +++++++++++++++++++++
 ...esnapFloorLevelAndShimmerQAVerification.cs.meta |   2 +
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  |  99 ++++++-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |  36 +++
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs | 279 ++++++++++++++++++-
 6 files changed, 705 insertions(+), 15 deletions(-)
```

### `1dbb4b4` — feat(xr-lifecycle): implement MT-152 USE_SCENE gate, 1.5s cached-scan warm-up, pause manager refresh & Host RE-SCAN SPACE
- **Commit SHA:** `1dbb4b4f4c399ea6acb6ff232aa036182b1ff96a`
- **Timestamp:** `2026-12-24T19:32:16-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 ...T152OfflineSpaceSetupLifecycleQAVerification.cs | 268 +++++++++++++++
 ...fflineSpaceSetupLifecycleQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  83 ++++-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     | 151 ++++++++-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     | 364 +++++++++++++++++++--
 6 files changed, 829 insertions(+), 43 deletions(-)
```

### `c234556` — feat(vistas): implement MT-158 stencil-masked 10ft-opaque Moody Grey Pine & Demonic Breach Portal exterior vistas
- **Commit SHA:** `c234556f19fdab96671885016a5bb966fd4afc2d`
- **Timestamp:** `2026-12-24T19:25:03-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 ...T158PortalExteriorVistasAndFogQAVerification.cs | 451 +++++++++++++
 ...ortalExteriorVistasAndFogQAVerification.cs.meta |   2 +
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  | 736 ++++++++++++++++++++-
 .../Scripts/XR/ProceduralVRRoomGenerator.cs        |   7 +
 .../_Project/Scripts/XR/RoomPortalManager.cs       | 137 ++--
 .../_Project/Shaders/PortalVistaStencilFog.shader  | 197 ++++++
 .../Shaders/PortalVistaStencilFog.shader.meta      |   9 +
 unity/ProjectSettings/GraphicsSettings.asset       |   1 +
 9 files changed, 1488 insertions(+), 60 deletions(-)
```

### `fd6f448` — feat(mr-ux): implement MT-157 MR setup eraser tool, closed 6-face window stamps, draggable P1..P4 pods & Host-Pod title card
- **Commit SHA:** `fd6f448f4e53dd0c3c3cae033b77c8b22acb62d6`
- **Timestamp:** `2026-12-24T19:13:16-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 ...serWindowFacesAndDraggablePodsQAVerification.cs | 329 +++++++++++
 ...ndowFacesAndDraggablePodsQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 619 ++++++++++++++++++++-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     | 503 +++++++++++++++--
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  | 285 +++++++++-
 6 files changed, 1664 insertions(+), 82 deletions(-)
```

### `766e1f4` — fix(ai): unified full-body zombie visibility, 0.44 m/s Watercooler doorframe speed clamp & >=2.40s shared attack cooldown (MT-156)
- **Commit SHA:** `766e1f4907a6a6cb8b9c1aca6ba06d850088a2fb`
- **Timestamp:** `2026-12-24T18:59:38-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 .../_Project/Editor/DashboardTunableWatcher.cs     |  28 +
 ...MT156ZombieLodSpeedAndCooldownQAVerification.cs | 388 +++++++++++
 ...ZombieLodSpeedAndCooldownQAVerification.cs.meta |   2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    | 176 ++---
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 770 +--------------------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 510 +-------------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab | 758 +-------------------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 510 +-------------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      | 512 +-------------
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   | 125 +++-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |  67 +-
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |  28 +-
 13 files changed, 712 insertions(+), 3166 deletions(-)
```

### `ad1f26f` — feat(gameplay): proud 3D nails w/ 96-nail FIFO cap, pre-game arena purge & global 6.0s spawn cadence (MT-155)
- **Commit SHA:** `ad1f26f2bb600751999c8e8bd79df641aeb4618f`
- **Timestamp:** `2026-12-24T18:55:45-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 ...ibleNailsCleanupAndGlobalSpawnQAVerification.cs | 419 +++++++++++++++++++++
 ...ailsCleanupAndGlobalSpawnQAVerification.cs.meta |   2 +
 .../Gameplay/MainGameplayMatchController.cs        | 129 ++++++-
 .../_Project/Scripts/Gameplay/NailVisualPool.cs    | 192 +++++++++-
 .../_Project/Scripts/Gameplay/NailableObject.cs    | 130 +++++--
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |  20 +
 7 files changed, 856 insertions(+), 40 deletions(-)
```

### `447b0cb` — feat(xr): +18 deg controller pointer pitch, 31 deg Nail Gun ergonomics & local belt gear meshes (MT-154)
- **Commit SHA:** `447b0cbd4761cc5c462b523da6932f334700c22a`
- **Timestamp:** `2026-12-24T18:50:49-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 .../_Project/Data/Weapons/WeaponDef_NailGun.asset  |   2 +-
 ...erNailGunErgonomicsAndBeltGearQAVerification.cs | 313 +++++++++++++++
 ...lGunErgonomicsAndBeltGearQAVerification.cs.meta |   2 +
 .../Editor/WeaponDefinitionAssetGenerator.cs       |   3 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |   2 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab | 198 +++++-----
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    |  72 +++-
 .../Scripts/XR/DevRoomVRPointerInteractor.cs       |  24 +-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     | 420 ++++++++++++++++++++-
 10 files changed, 920 insertions(+), 120 deletions(-)
```

### `b891da5` — fix(deploy): gate legacy com.barricadegamequest.mr uninstall behind pm list packages pre-check (MT-151)
- **Commit SHA:** `b891da534a0a0e24e091aa2664a0d43f87478144`
- **Timestamp:** `2026-12-24T18:39:54-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json   | 10 +++++-----
 scripts/deploy-quests.ps1 | 19 +++++++++++++++----
 2 files changed, 20 insertions(+), 9 deletions(-)
```

### `62e98e7` — chore(backlog): seed MT-154..MT-158 Quest 3S playtest fixes & exterior vistas + upsert todo queue
- **Commit SHA:** `62e98e7930a11328a9f21e6fd1597be6cc873f0f`
- **Timestamp:** `2026-12-24T09:45:02-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 80 +++++++++++++++++++++++++++++++++++++++----------
 1 file changed, 65 insertions(+), 15 deletions(-)
```

### `61dea82` — chore(backlog): seed bl-151..153 clean ADB pre-check, Host Space Setup lifecycle & offline ARAnchor sleep/wake lock
- **Commit SHA:** `61dea823f4795e60ec01ec8b0a8a4dcfadde53e2`
- **Timestamp:** `2026-12-23T14:04:44-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 46 ++++++++++++++++++++++++++++++++++++++--------
 1 file changed, 38 insertions(+), 8 deletions(-)
```

### `66f1e06` — fix(xr): MT-150 1:1 controller laser ray, zero sticky lock, modal scoping & shoulder-to-pinch hand aim
- **Commit SHA:** `66f1e069c962411706bfdc71d88e1ea7a59a6ed5`
- **Timestamp:** `2026-12-22T21:34:11-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 ...50ControllerAndHandLaserAimFixQAVerification.cs | 285 +++++++++++++++++++++
 ...trollerAndHandLaserAimFixQAVerification.cs.meta |   2 +
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    | 209 +++++++++------
 .../Scripts/XR/DevRoomVRPointerInteractor.cs       | 148 ++++++++---
 5 files changed, 531 insertions(+), 117 deletions(-)
```

### `62964f2` — chore(backlog): seed bl-150 controller 1:1 laser ray, sticky-lock removal & fresh APK build
- **Commit SHA:** `62964f28993665227bca1cbe20d10bb32d657e05`
- **Timestamp:** `2026-12-22T21:19:47-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 16 +++++++++++++---
 1 file changed, 13 insertions(+), 3 deletions(-)
```

### `153379a` — fix(xr): restore Quest 3S UI selection laser across Launch Gate, MRNativeSpaceSetup, Lobby & Shop (MT-149)
- **Commit SHA:** `153379a215e7be92f0194f2776eb23d113492bc6`
- **Timestamp:** `2026-12-22T20:54:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 ...1SingleLaserAndFloatingHandFixQAVerification.cs |  11 +-
 ...MT149SelectionLaserRestorationQAVerification.cs | 288 +++++++++++++++++
 ...SelectionLaserRestorationQAVerification.cs.meta |   2 +
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    |  77 ++++-
 .../Scripts/XR/DevRoomVRPointerInteractor.cs       | 344 ++++++++++++++++-----
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |  10 +-
 7 files changed, 626 insertions(+), 110 deletions(-)
```

### `adc331e` — chore(backlog): prioritize bl-149 critical Quest 3S UI selection laser hotfix
- **Commit SHA:** `adc331e1feaff06b9d3af2dd255c46d251d99750`
- **Timestamp:** `2026-12-22T20:45:43-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 26 ++++++++++++++++++++------
 1 file changed, 20 insertions(+), 6 deletions(-)
```

### `ee73870` — fix(vfx,ai): implement MT-122 slime particle cleanup, Brutee exclusive LOD0/LOD1 helmet swap, hardhat ding SFX & limbs_broken stat
- **Commit SHA:** `ee73870198fa603085254ac741df8c1f8527729d`
- **Timestamp:** `2026-12-22T18:17:01-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   2 +-
 .../MT122VfxAndBruteeHelmetQAVerification.cs       | 197 +++++++++++++++++++++
 .../MT122VfxAndBruteeHelmetQAVerification.cs.meta  |   2 +
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |   2 +-
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |   2 +
 .../Scripts/AI/ZombiePhysicalHitController.cs      | 174 +++++++++++++-----
 .../Scripts/Core/VFXAndEntityPoolManager.cs        |  60 ++++++-
 .../Scripts/Gameplay/DualModeVFXManager.cs         | 110 +++++++++++-
 8 files changed, 494 insertions(+), 55 deletions(-)
```

### `2a413e3` — feat(xr): implement MT-143 compound obstacle colliders, O(1) 2D zombie steering, held-weapon pushback & dynamic fire extinguisher
- **Commit SHA:** `2a413e365738a21028dc06537d2802f42e0232af`
- **Timestamp:** `2026-12-22T17:41:29-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   6 +-
 ...mpoundFurnitureAndHeldPushbackQAVerification.cs | 304 +++++++++++++++++++++
 ...dFurnitureAndHeldPushbackQAVerification.cs.meta |   2 +
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |  45 ++-
 .../Scripts/Gameplay/FireExtinguisherTool.cs       |  22 +-
 .../Scripts/Gameplay/MultiHandPhysicsGrab.cs       | 118 +++++++-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        | 286 +++++++++++++++++++
 7 files changed, 773 insertions(+), 10 deletions(-)
```

### `fb0678d` — refactor(xr): implement MT-147 purge deprecated MRSpaceSetupWizardController & 8 obsolete QA scripts, rewire MainGameplay.unity
- **Commit SHA:** `fb0678d16094a98bcc5d5cbd663f25c56c74d7fe`
- **Timestamp:** `2026-12-22T16:49:30-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    7 +-
 .../Batch4MRMappingAndBoundaryVerification.cs      |  285 -
 .../Batch4MRMappingAndBoundaryVerification.cs.meta |    2 -
 .../Editor/HardeningBatchAQAVerification.cs        |   25 +-
 .../Editor/HardeningBatchCQAVerification.cs        |   84 +-
 ...112MRZeroBlackoutAndPanelModesQAVerification.cs |  325 -
 ...ZeroBlackoutAndPanelModesQAVerification.cs.meta |    2 -
 .../MT113MRTwoHandedMappingQAVerification.cs       |  342 --
 .../MT113MRTwoHandedMappingQAVerification.cs.meta  |    2 -
 ...14MRWizardNavigationAndHistoryQAVerification.cs |  245 -
 ...izardNavigationAndHistoryQAVerification.cs.meta |    2 -
 .../MT115MRPerimeterDirectEditQAVerification.cs    |  266 -
 ...T115MRPerimeterDirectEditQAVerification.cs.meta |    2 -
 .../MT116MRSnapTapeAndPortalEditQAVerification.cs  |  251 -
 ...16MRSnapTapeAndPortalEditQAVerification.cs.meta |    2 -
 ...MT118EditorMRPlaytestSimulatorQAVerification.cs |   76 +-
 ...MT120LobbyPodErgonomicsAndHelpQAVerification.cs |   26 +-
 .../Editor/MT121MRWizardOverhaulQAVerification.cs  |  341 --
 .../MT121MRWizardOverhaulQAVerification.cs.meta    |    2 -
 ...1SingleLaserAndFloatingHandFixQAVerification.cs |   61 +-
 ...etupZeroOcclusionAndBootOriginQAVerification.cs |   31 +-
 .../Editor/MT133MRPlayspaceChaosBetaTester.cs      |  144 +-
 ...T134QuestScanAndObstacleTracerQAVerification.cs |  212 +-
 ...tiveSpaceSetupAndOccluderBoxesQAVerification.cs |    2 +
 .../MT147DeprecatedMRWizardPurgeQAVerification.cs  |  197 +
 ...47DeprecatedMRWizardPurgeQAVerification.cs.meta |    2 +
 .../MT95MRMultiRoomWizardAndSyncQAVerification.cs  |  406 --
 ...5MRMultiRoomWizardAndSyncQAVerification.cs.meta |    2 -
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |   11 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    |  187 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |    2 +-
 .../Gameplay/SessionLaunchGateController.cs        |   12 +-
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  |    6 +-
 .../Scripts/Testing/EditorMRPlaytestSimulator.cs   |  110 +-
 .../Scripts/XR/DevRoomVRPointerInteractor.cs       |    8 +-
 .../_Project/Scripts/XR/HeadClipFadeBlocker.cs     |    4 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |    9 +-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |    4 +-
 .../Scripts/XR/MRSpaceSetupWizardController.cs     | 6468 --------------------
 .../XR/MRSpaceSetupWizardController.cs.meta        |    2 -
 .../Assets/_Project/Scripts/XR/WindowSafetyZone.cs |    2 +-
 .../_Project/Scripts/XR/XRFloorHeightGuard.cs      |    4 +-
 42 files changed, 573 insertions(+), 9600 deletions(-)
```

