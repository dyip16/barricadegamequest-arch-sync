# BarricadeGameQuest -- Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-27T09:43:06-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `bc4392a9d6c928777ddc2d96b6e10a4869996440`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
```

## Last 20 Commits (Newest First)

### `bc4392a` -- release(quest): MT-215 v0.9.141 full locomotion/hit-stop regression, budget audit & wireless deploy
- **Commit SHA:** `bc4392a9d6c928777ddc2d96b6e10a4869996440`
- **Timestamp:** `2026-12-27T09:43:02-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  10 +-
 ...MT156ZombieLodSpeedAndCooldownQAVerification.cs |  17 +-
 ...ZombieMeleeLOSWindupAndCrawlerQAVerification.cs |  16 +-
 ...omotionHitStopReleaseAndBudgetQAVerification.cs | 296 +++++++++++++++++++++
 ...onHitStopReleaseAndBudgetQAVerification.cs.meta |   2 +
 unity/ProjectSettings/ProjectSettings.asset        |   2 +-
 6 files changed, 335 insertions(+), 8 deletions(-)
```

### `ecf339a` -- feat(ai): MT-214 proportional 0.10s zombie accel/decel + turn boost, localized 40ms/90ms hit stop & 52 Plainspeak tunables
- **Commit SHA:** `ecf339aadf8fd71ced9bbe76a0a6c031f28e3194`
- **Timestamp:** `2026-12-27T09:29:56-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |  69 ++-
 dashboard/index.html                               |  14 +-
 docs/project-state.json                            |  21 +-
 scripts/start-dashboard.ps1                        |  15 +-
 .../_Project/Editor/DashboardTunableWatcher.cs     |  15 +
 ...alIPPurgeAndPlainspeakTunablesQAVerification.cs |  10 +-
 ...GroundAccelTurnBoostAndHitStopQAVerification.cs | 565 +++++++++++++++++++++
 ...dAccelTurnBoostAndHitStopQAVerification.cs.meta |   2 +
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |  72 ++-
 .../_Project/Scripts/AI/SquirtsWornFaceProxy.cs    |  40 ++
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   | 229 ++++++++-
 .../_Project/Scripts/AI/ZombieEyeGazeTracker.cs    |   2 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      | 282 +++++++++-
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |   5 +
 .../_Project/Scripts/Core/GameTunablesConfig.cs    |   7 +-
 15 files changed, 1287 insertions(+), 61 deletions(-)
```

### `2c821bc` -- chore(backlog): seed MT-214 zombie accel/turn-boost/hit-stop & MT-215 v0.9.141 release
- **Commit SHA:** `2c821bcbf2a253426c1d8c77cc058c0bb19cf7db`
- **Timestamp:** `2026-12-27T09:15:34-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 44 ++++++++++++++++++++++++++++++++++-----
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 40 insertions(+), 6 deletions(-)
```

### `68025c0` -- feat(release): complete MT-211 combined regression, binary manifest audit & v0.9.140 Quest APK
- **Commit SHA:** `68025c0afa7463d45c1dc2a0b273d5adae5793aa`
- **Timestamp:** `2026-12-26T22:52:15-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   6 +-
 .../MT172PureMRFullRegressionQAVerification.cs     |  15 +-
 ...essionManifestAndReleaseDeployQAVerification.cs | 308 +++++++++++++++++++++
 ...nManifestAndReleaseDeployQAVerification.cs.meta |   2 +
 unity/ProjectSettings/ProjectSettings.asset        |   2 +-
 5 files changed, 326 insertions(+), 7 deletions(-)
```

### `46a7eeb` -- feat(lan-coop): MT-213 instant LAN auto-open, MulticastLock, Direct-IP, 6P wall pods, group fist-bump sync & error banners
- **Commit SHA:** `46a7eeb4664d279f6d55bad4a1ef15c5c65cc167`
- **Timestamp:** `2026-12-26T22:35:45-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    8 +-
 .../MT110QuestLevel0SerializationQAVerification.cs |   14 +-
 ...160PureMRAndMandatoryMetaSpaceQAVerification.cs |   17 +-
 ...toOpenWallPodsAndErrorHandlingQAVerification.cs | 1092 +++++++++++++++++++
 ...nWallPodsAndErrorHandlingQAVerification.cs.meta |    2 +
 .../Editor/QuestAndroidManifestPostProcessor.cs    |   26 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  677 +++++++++++-
 .../Gameplay/SessionLaunchGateController.cs        |  645 ++++++++++-
 .../Scripts/Networking/DualModeNetworkManager.cs   |  600 +++++++++--
 .../Scripts/Networking/LanDiscoveryService.cs      |  328 +++++-
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  | 1128 ++++++++++++++++++--
 .../Scripts/XR/MRPlayspaceStationPlanner.cs        |   25 +-
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |   54 +-
 13 files changed, 4328 insertions(+), 288 deletions(-)
```

### `356fa1c` -- feat(mt-212): complete external-IP debranding & overhaul 47-parameter Plainspeak Live Gameplay Tunables
- **Commit SHA:** `356fa1c7059df16d9dd10220fc6a6a4aba1d60fe`
- **Timestamp:** `2026-12-26T22:02:31-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 997 ++++++++++++++++++++-
 dashboard/index.html                               |  51 +-
 dashboard/previews/models/models-manifest.json     |   4 +-
 dashboard/styles.css                               | 219 +++++
 docs/GDD.md                                        |   2 +-
 docs/MASTER_GDD.md                                 |  12 +-
 docs/MR_BETA_TEST_FINDINGS.md                      |   4 +-
 docs/TECHNICAL_AUDIT_HANDOFF_PACKET.md             |  14 +-
 docs/project-state.json                            |  58 +-
 scripts/start-dashboard.ps1                        |  16 +-
 scripts/sync_backlog_to_phases.py                  |  14 +
 .../Editor/BreakableFurniturePrefabBuilder.cs      |   2 +-
 .../_Project/Editor/DashboardTunableWatcher.cs     | 158 +++-
 .../Editor/HardeningBatchGQAVerification.cs        |  56 +-
 .../MT171DashboardPureMRCleanupQAVerification.cs   |  27 +-
 ...iedLaserShopHolsterAndNailHaloQAVerification.cs |   4 +-
 ...alIPPurgeAndPlainspeakTunablesQAVerification.cs | 626 +++++++++++++
 ...urgeAndPlainspeakTunablesQAVerification.cs.meta |   2 +
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |   8 +-
 unity/Assets/_Project/Scenes/DevRoom.unity         |   2 +-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   4 +-
 .../_Project/Scripts/Core/GameTunablesConfig.cs    |  56 +-
 .../Scripts/Gameplay/ModularBreakableFurniture.cs  |   8 +-
 .../Scripts/Gameplay/MultiHandPhysicsGrab.cs       |  34 +-
 .../Scripts/Gameplay/Weapons/VRHolsterableItem.cs  |   2 +-
 .../Scripts/Gameplay/Weapons/WeaponDefinitionSO.cs |   4 +-
 .../Scripts/Testing/DevRoomSpawnerPanel.cs         |   2 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |   2 +-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |  10 +-
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |   2 +-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     |   4 +-
 .../_Project/Scripts/XR/VRWeaponGripProfile.cs     |   2 +-
 .../_Project/Scripts/XR/VRWeaponRecoilSpring.cs    |   2 +-
 33 files changed, 2276 insertions(+), 132 deletions(-)
```

### `aeae274` -- feat(xr): implement MT-210 furniture & interior peninsula wall solid 6-face passthrough depth occlusion
- **Commit SHA:** `aeae2744f392bf82e7346e4bedc8fa2a12360db4`
- **Timestamp:** `2026-12-26T21:37:16-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    6 +-
 ...tiveSpaceSetupAndOccluderBoxesQAVerification.cs |    3 +
 ...ceZombieClipAndHollowOccludersQAVerification.cs |   12 +-
 ...teriorWallPortalDepthOcclusionQAVerification.cs | 1103 +++++++++++++++++++
 ...rWallPortalDepthOcclusionQAVerification.cs.meta |    2 +
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  |   74 ++
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |  332 ++++--
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     | 1107 +++++++++++++++++++-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |  123 ++-
 .../_Project/Shaders/PortalVistaStencilFog.shader  |    2 +
 10 files changed, 2607 insertions(+), 157 deletions(-)
```

### `86bb3f7` -- chore(backlog): upsert MT-210..MT-213 (occlusion, debranding/tunables, LAN 6-player fist-bump sync, v0.9.140 release)
- **Commit SHA:** `86bb3f7f6f6b3b6a664d98d468c74eb384bc1ee4`
- **Timestamp:** `2026-12-26T21:10:04-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 29 +++++++++++++++++++++++------
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 24 insertions(+), 7 deletions(-)
```

### `5a0f5c9` -- chore(backlog): seed MT-212 external-IP debranding & plainspeak 47-parameter tunables overhaul
- **Commit SHA:** `5a0f5c9b48d963656c5aa6c3d5964864d7a6c4bc`
- **Timestamp:** `2026-12-26T19:58:40-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 25 +++++++++++++++++++++----
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 22 insertions(+), 5 deletions(-)
```

### `244e5ac` -- fix(dashboard): fix PowerShell 5.1 UTF-8 BOM/ASCII parsing & ship 3-column deploy UX + ADB timeouts
- **Commit SHA:** `244e5ac1b14c478546121ea7c698d000f9263823`
- **Timestamp:** `2026-12-26T19:00:49-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                         | 633 ++++++++++++++++++++-----------
 dashboard/index.html                     |  93 +++--
 dashboard/styles.css                     |  96 ++++-
 scripts/capture-qa-screencaps.ps1        |   2 +-
 scripts/capture-quest-soak-telemetry.ps1 |   2 +-
 scripts/check-env.ps1                    |   2 +-
 scripts/deploy-quests.ps1                |  16 +-
 scripts/foley-ingest-transcode.ps1       |   2 +-
 scripts/launchdashboard.bat              |   2 +-
 scripts/start-dashboard.ps1              | 245 ++++++++++--
 scripts/sync-gemini-spec.ps1             |  26 +-
 11 files changed, 808 insertions(+), 311 deletions(-)
```

### `cac4e2b` -- chore(backlog): seed MT-210 furniture/interior wall depth occlusion & MT-211 v0.9.140 release APK
- **Commit SHA:** `cac4e2b0f9e56cf7e6e059ce52a952f663d4e7b0`
- **Timestamp:** `2026-12-26T18:57:11-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 42 +++++++++++++++++++++++++++++++++++----
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 39 insertions(+), 5 deletions(-)
```

### `1a15c17` -- feat(release): MT-209 BOUNDARYLESS_APP binary APK manifest audit, full regression sweep & v0.9.139 build (bl-209)
- **Commit SHA:** `1a15c179e2dc2f131e2bc7019a542db068fe5cc2`
- **Timestamp:** `2026-12-26T16:33:34-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   6 +-
 .../MT172PureMRFullRegressionQAVerification.cs     |  12 +-
 .../MT206FullRegressionAndBudgetQAVerification.cs  |  32 ++-
 ...ssReleaseManifestAndRegressionQAVerification.cs | 226 +++++++++++++++++++++
 ...easeManifestAndRegressionQAVerification.cs.meta |   2 +
 unity/ProjectSettings/ProjectSettings.asset        |   2 +-
 6 files changed, 269 insertions(+), 11 deletions(-)
```

### `3e767e4` -- feat(ui): MT-208 3D mesh-surface button highlight dots & parallax-free cylinder callouts on Quest 3 Touch Plus
- **Commit SHA:** `3e767e498f7c29368c1b0876b1534d256d7e0782`
- **Timestamp:** `2026-12-26T16:20:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 ...lusExactButtonCalloutAlignmentQAVerification.cs | 753 +++++++++++++++++++++
 ...actButtonCalloutAlignmentQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 394 ++++++++---
 4 files changed, 1048 insertions(+), 109 deletions(-)
```

### `5fb8506` -- feat(mt-207): enable BOUNDARYLESS_APP manifest, purge roomscale clamps & extract full multi-zone ARMesh union
- **Commit SHA:** `5fb850628a2dc16d5c3eb27e99fa89acd83c46fa`
- **Timestamp:** `2026-12-26T15:41:35-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  12 +-
 .../XR/Settings/OpenXR Package Settings.asset      |   2 +-
 .../MT110QuestLevel0SerializationQAVerification.cs |  17 +-
 .../MT140MetaOpenXR211AndBoundaryQAVerification.cs |  25 +-
 .../Editor/MT167ValveIndexPurgeQAVerification.cs   |   1 -
 .../MT172PureMRFullRegressionQAVerification.cs     |  15 +-
 ...FullEnvironmentalMeshPlayspaceQAVerification.cs | 662 +++++++++++++++++++++
 ...nvironmentalMeshPlayspaceQAVerification.cs.meta |   2 +
 .../Editor/QuestAndroidManifestPostProcessor.cs    |  32 +
 .../_Project/Editor/QuestProjectConfigurator.cs    |  17 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  22 +-
 .../Gameplay/LobbyInteractivePanelsController.cs   |  16 +-
 .../Gameplay/MainGameplayMatchController.cs        |  33 +-
 .../_Project/Scripts/XR/HeadClipFadeBlocker.cs     |  27 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |   5 +
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |  35 ++
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     | 526 ++++++++++++++--
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |  14 +
 .../_Project/Scripts/XR/VRDevRoomTeleporter.cs     |  31 +-
 19 files changed, 1379 insertions(+), 115 deletions(-)
```

### `5a396fd` -- chore(backlog): seed MT-207 boundaryless whole-home MR, MT-208 3D Touch callouts & MT-209 v0.9.139 APK
- **Commit SHA:** `5a396fdeecc77b5adf1b5817e4596c767a60697a`
- **Timestamp:** `2026-12-26T15:24:02-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 59 ++++++++++++++++++++++++++++++++++++---
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 56 insertions(+), 5 deletions(-)
```

### `0bfa722` -- release(mt-206): pass full MT-202..MT-205 regression, bump v0.9.138 & deploy Quest 3S APK
- **Commit SHA:** `0bfa722ba3347f48042994915cb25fe570626968`
- **Timestamp:** `2026-12-26T15:10:16-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  14 +-
 .../MT172PureMRFullRegressionQAVerification.cs     |  27 +++-
 ...rizonOSNativeTrackableRecenterQAVerification.cs |   8 +-
 ...BlackoutAndEditMRAlignmentLockQAVerification.cs |   8 +-
 ...nelGrainAndTouchPopupClearanceQAVerification.cs |   8 +-
 ...istantTreesAndFourSidedZombiesQAVerification.cs |   8 +-
 .../MT206FullRegressionAndBudgetQAVerification.cs  | 170 +++++++++++++++++++++
 ...06FullRegressionAndBudgetQAVerification.cs.meta |   2 +
 unity/ProjectSettings/ProjectSettings.asset        |   2 +-
 9 files changed, 232 insertions(+), 15 deletions(-)
```

### `8c59e34` -- feat(weapons): MT-205 ergonomic +18 deg neutral-wrist flashlight grip & pooled 3D flying nail projectile
- **Commit SHA:** `8c59e348b913d2c91e2e01ebb421d54479dcc26e`
- **Timestamp:** `2026-12-26T14:57:06-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   11 +-
 .../Data/Weapons/WeaponDef_Flashlight.asset        |    6 +-
 ...iveAimPalmPoseAndWeaponSightInQAVerification.cs |   14 +-
 ...shlightAndFlyingNailProjectileQAVerification.cs | 1009 ++++++++++++++++++++
 ...htAndFlyingNailProjectileQAVerification.cs.meta |    2 +
 .../Editor/WeaponDefinitionAssetGenerator.cs       |    8 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |    2 +-
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |    6 +-
 .../_Project/Scripts/Gameplay/NailVisualPool.cs    |  415 +++++++-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |   35 +-
 10 files changed, 1475 insertions(+), 33 deletions(-)
```

### `43c780d` -- feat(mt-204): slim window frames/mullions, 24.6 ft pine vista horizon & 4-sided outdoor zombie outskirts
- **Commit SHA:** `43c780d44a44d78db9a289fced756c0230b0f981`
- **Timestamp:** `2026-12-26T14:26:03-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   7 +-
 .../MT164TexturedMRPortalFramesQAVerification.cs   |   6 +-
 ...istantTreesAndFourSidedZombiesQAVerification.cs | 352 +++++++++++++++++++++
 ...tTreesAndFourSidedZombiesQAVerification.cs.meta |   2 +
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        | 152 ++++++---
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  |  89 +++---
 .../_Project/Scripts/XR/RoomPortalManager.cs       |  18 +-
 .../_Project/Shaders/PortalVistaStencilFog.shader  |   6 +-
 8 files changed, 531 insertions(+), 101 deletions(-)
```

### `96d3341` -- fix(mt-203): object-space wood/iron panel grain & front-offset Touch Plus popup with Right callouts
- **Commit SHA:** `96d33412a8f866354d0f17059caf3a3fedd83eac`
- **Timestamp:** `2026-12-26T14:19:04-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   7 +-
 ...nelGrainAndTouchPopupClearanceQAVerification.cs | 436 +++++++++++++++++++++
 ...ainAndTouchPopupClearanceQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 104 ++++-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader | 109 ++++--
 5 files changed, 603 insertions(+), 55 deletions(-)
```

### `3cd5668` -- fix(mt-202): true boot black-void portal blackout & Edit-MR World-Zero coordinate lock
- **Commit SHA:** `3cd566811cf153c1b1974d5e119d5ff6c2fb2130`
- **Timestamp:** `2026-12-26T14:12:38-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  11 +-
 ...BlackoutAndEditMRAlignmentLockQAVerification.cs | 412 +++++++++++++++++++++
 ...outAndEditMRAlignmentLockQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |   2 +-
 .../Gameplay/SessionLaunchGateController.cs        |   9 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |  14 +-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |  36 ++
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |  24 +-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |  58 +++
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |  44 ++-
 10 files changed, 593 insertions(+), 19 deletions(-)
```

