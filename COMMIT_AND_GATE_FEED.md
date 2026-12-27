# BarricadeGameQuest -- Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-27T17:31:55-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `1e8669861b4af8cb4599529fe7de91e5600f8da0`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
M  docs/project-state.json
M  unity/Assets/_Project/Editor/ChaosPeriodicLobbySyncAndOriginResetScenario.cs
M  unity/Assets/_Project/Editor/MT194GloveBootVoidVisibilityAndPalmAlignmentQAVerification.cs
M  unity/Assets/_Project/Editor/MT202BootVoidPortalBlackoutAndEditMRAlignmentLockQAVerification.cs
M  unity/Assets/_Project/Editor/MT213LanLobbyAutoOpenWallPodsAndErrorHandlingQAVerification.cs
A  unity/Assets/_Project/Editor/MT223BootPassthroughAndUnalignedJoinerCleanGateQAVerification.cs
A  unity/Assets/_Project/Editor/MT223BootPassthroughAndUnalignedJoinerCleanGateQAVerification.cs.meta
M  unity/Assets/_Project/Scripts/Gameplay/LobbyFloatingPodManager.cs
A  unity/Assets/_Project/Scripts/Gameplay/SessionLaunchGateController.UnalignedJoinerHud.cs
A  unity/Assets/_Project/Scripts/Gameplay/SessionLaunchGateController.UnalignedJoinerHud.cs.meta
M  unity/Assets/_Project/Scripts/Gameplay/SessionLaunchGateController.cs
M  unity/Assets/_Project/Scripts/Networking/MRRoomLayoutNetworkSync.cs
M  unity/Assets/_Project/Scripts/XR/CoLocatedPlayerRig.cs
M  unity/Assets/_Project/Scripts/XR/MRRoomBoundaryMeshBuilder.cs
M  unity/Assets/_Project/Scripts/XR/PassthroughAndDepthBootstrap.cs
M  unity/Assets/_Project/Scripts/XR/RoomPortalManager.cs
M  unity/Assets/_Project/Scripts/XR/SpatialAlignmentManager.cs
```

## Last 20 Commits (Newest First)

### `1e86698` -- docs(governance): implement BL-222 Token-Lean Execution Protocol in MASTER_GDD Sections 9 & 9.1
- **Commit SHA:** `1e8669861b4af8cb4599529fe7de91e5600f8da0`
- **Timestamp:** `2026-12-27T16:03:31-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                | 11 +++++++----
 docs/project-state.json           | 38 ++++++++++++++++++++++++++++++++++++--
 scripts/sync_backlog_to_phases.py |  2 ++
 3 files changed, 45 insertions(+), 6 deletions(-)
```

### `cbc5677` -- feat(chaos): complete MT-221 crate vision/physics watchdog, 12 setup varieties & 6P sync
- **Commit SHA:** `cbc567781127557fa2fe38dba59e447346dcfac2`
- **Timestamp:** `2026-12-27T12:43:23-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |   2 +-
 dashboard/index.html                               |   2 +-
 docs/chaos-catalog.json                            |  12 +-
 docs/project-state.json                            |  11 +-
 .../Assets/_Project/Editor/ChaosCatalogExporter.cs |   6 +-
 ...ChaosPeriodicLobbySyncAndOriginResetScenario.cs |  98 +++-
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    |  38 +-
 ...aosSpaceSetupVarietiesAndLobbyWanderScenario.cs | 331 +++++++++++---
 ...aosMRSetupLobbyWanderAnd6PSyncQAVerification.cs | 430 ------------------
 ...SetupLobbyWanderAnd6PSyncQAVerification.cs.meta |   2 -
 ...etupLobbyWanderCratesAnd6PSyncQAVerification.cs | 499 +++++++++++++++++++++
 ...obbyWanderCratesAnd6PSyncQAVerification.cs.meta |   2 +
 .../Scripts/Testing/ChaosArtifactWatchdog.cs       | 328 +++++++++++++-
 13 files changed, 1234 insertions(+), 527 deletions(-)
```

### `ff2ca4d` -- feat(xr): MT-220 replace obstacle boxes with batched immovable heavy game crates & full-OBB physics
- **Commit SHA:** `ff2ca4da5a8ece854ed8d1f788df39d49ffb7a5a`
- **Timestamp:** `2026-12-27T12:27:28-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  21 +-
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    |   4 +-
 ...mpoundFurnitureAndHeldPushbackQAVerification.cs |  73 +-
 ...ceZombieClipAndHollowOccludersQAVerification.cs |  69 +-
 ...teriorWallPortalDepthOcclusionQAVerification.cs | 281 ++++---
 ...eamsSixtyFootVistaAndZeroTwistQAVerification.cs | 851 +++++++++++++++++++++
 ...ixtyFootVistaAndZeroTwistQAVerification.cs.meta |   2 +
 ...eamsSixtyFootVistaAndZeroTwistQAVerification.cs | 469 ------------
 ...ixtyFootVistaAndZeroTwistQAVerification.cs.meta |   2 -
 ...aosMRSetupLobbyWanderAnd6PSyncQAVerification.cs |   2 +-
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  | 152 ++++
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        | 652 ++++++++++------
 12 files changed, 1708 insertions(+), 870 deletions(-)
```

### `304a1c9` -- feat(chaos,xr): complete MT-220 MR vista/stencil/zero-twist fixes & MT-221 12-variety Chaos Studio + 6P sync/origin-reset suite
- **Commit SHA:** `304a1c9ae06ed337d8caf308ca7489e453b9c3a6`
- **Timestamp:** `2026-12-27T12:08:32-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |    59 +-
 dashboard/index.html                               |    18 +-
 docs/chaos-catalog.json                            |    52 +-
 docs/project-state.json                            |    14 +-
 scripts/start-dashboard.ps1                        |     1 +
 .../Art/Materials/Mat_TitleCard_Illustrated.mat    |     5 +-
 .../Art/Models/UI/titlecard_board_to_death_mr.fbx  |     4 +-
 .../UI/tex_titlecard_board_to_death_mr.png         |     4 +-
 .../UI/tex_titlecard_board_to_death_mr.png.meta    |     2 +-
 unity/Assets/_Project/Editor/ChaosAuditRunner.cs   |    18 +-
 .../Assets/_Project/Editor/ChaosCatalogExporter.cs |     4 +-
 ...ChaosPeriodicLobbySyncAndOriginResetScenario.cs |  1201 ++
 ...PeriodicLobbySyncAndOriginResetScenario.cs.meta |     2 +
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    |    10 +-
 ...aosSpaceSetupVarietiesAndLobbyWanderScenario.cs |  1563 ++
 ...aceSetupVarietiesAndLobbyWanderScenario.cs.meta |     2 +
 ...MT144ChaosAuditStudioDashboardQAVerification.cs |    18 +-
 ...T158PortalExteriorVistasAndFogQAVerification.cs |    25 +-
 .../MT164TexturedMRPortalFramesQAVerification.cs   |     7 +-
 ...eamsSixtyFootVistaAndZeroTwistQAVerification.cs |   469 +
 ...ixtyFootVistaAndZeroTwistQAVerification.cs.meta |     2 +
 ...aosMRSetupLobbyWanderAnd6PSyncQAVerification.cs |   430 +
 ...SetupLobbyWanderAnd6PSyncQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |     2 +
 .../_Project/Editor/TitleCardPrefabBuilder.cs      |    22 +-
 .../UI/SPECIAL_TitleCard_BoardToDeathMR.prefab     |    16 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 15782 ++++++++++---------
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |   109 +-
 .../Scripts/Gameplay/PlayerProfilePersistence.cs   |    10 +-
 .../Gameplay/SessionLaunchGateController.cs        |    24 +-
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  |    81 +-
 .../Scripts/Testing/ChaosArtifactWatchdog.cs       |   642 +-
 .../Scripts/Testing/ChaosAuditContracts.cs         |    22 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |    16 +-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |   140 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |   583 +-
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  |   320 +-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |    14 +-
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |   333 +-
 .../Assets/_Project/Scripts/XR/WindowSafetyZone.cs |   149 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |    12 +
 .../_Project/Shaders/PortalVistaStencilFog.shader  |    23 +-
 42 files changed, 13939 insertions(+), 8273 deletions(-)
```

### `c9c6ac2` -- fix(dashboard): BL-219 in-memory ADB runner, 4500ms USB PnP grace, 1.2s /api/quests cache & /api/adb/status alias
- **Commit SHA:** `c9c6ac21d98068a682d7de4fd01ecd998b0f51fd`
- **Timestamp:** `2026-12-27T10:48:37-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                  | 20 +++++++++---
 docs/project-state.json           | 59 ++++++++++++++++++++++++++++++---
 scripts/deploy-quests.ps1         |  7 ++--
 scripts/start-dashboard.ps1       | 69 +++++++++++++++++++++++++++++++++------
 scripts/sync_backlog_to_phases.py |  3 ++
 scripts/verify-dashboard.ps1      | 10 ++++--
 6 files changed, 145 insertions(+), 23 deletions(-)
```

### `ec1db93` -- fix(dashboard): BL-218 purge bare (if CommandAst crashes, fix PairWifi/ADB daemon, green USB-C cards
- **Commit SHA:** `ec1db9396f67a76785e717204dcb127e04c7931f`
- **Timestamp:** `2026-12-27T10:24:08-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                  |  75 +++++++++++----
 dashboard/index.html              |   2 +-
 docs/project-state.json           |  23 ++++-
 scripts/deploy-quests.ps1         | 190 ++++++++++++++++++++++++++++++++++----
 scripts/start-dashboard.ps1       | 120 ++++++++++++++++++------
 scripts/sync_backlog_to_phases.py |   1 +
 scripts/verify-dashboard.ps1      |  55 ++++++++---
 7 files changed, 389 insertions(+), 77 deletions(-)
```

### `a1a2125` -- feat(tooling): BL-217 zero-Unity dashboard CLI verifier and GDD governance update
- **Commit SHA:** `a1a21259d33150b1006059856c68525d34fc0168`
- **Timestamp:** `2026-12-27T10:05:46-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md           |  11 +-
 docs/project-state.json      |   8 +-
 scripts/verify-dashboard.ps1 | 479 +++++++++++++++++++++++++++++++++++++++++++
 3 files changed, 489 insertions(+), 9 deletions(-)
```

### `7e40fcc` -- chore(backlog): seed BL-217 zero-Unity dashboard CLI verifier and GDD governance update
- **Commit SHA:** `7e40fcca762893f99711417ace841bd14409e814`
- **Timestamp:** `2026-12-27T10:01:27-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 25 +++++++++++++++++++++----
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 22 insertions(+), 5 deletions(-)
```

### `a44e8b3` -- chore(qa): include MT-216 in MT-215 10-gate Direct3D12 release sweep (zero auto-sideload)
- **Commit SHA:** `a44e8b3d172ef7fc115cad864011851c173e050b`
- **Timestamp:** `2026-12-27T10:00:06-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 ...omotionHitStopReleaseAndBudgetQAVerification.cs | 29 +++++++++++++---------
 1 file changed, 17 insertions(+), 12 deletions(-)
```

### `2ac177a` -- feat(dashboard): MT-216 persistent request/error console, detached temp-file ADB runner & USB-C priority
- **Commit SHA:** `2ac177aa6ecb32e4359f9db25fa88daed54d7eaf`
- **Timestamp:** `2026-12-27T09:53:44-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 482 ++++++++++++-----
 dashboard/index.html                               |  32 +-
 dashboard/styles.css                               | 169 +++++-
 docs/project-state.json                            |   8 +-
 scripts/deploy-quests.ps1                          | 261 ++++++++--
 scripts/start-dashboard.ps1                        | 578 +++++++++++++++++----
 ...equestConsoleAndUsbWirelessAdbQAVerification.cs | 446 ++++++++++++++++
 ...tConsoleAndUsbWirelessAdbQAVerification.cs.meta |   2 +
 8 files changed, 1696 insertions(+), 282 deletions(-)
```

### `8db4199` -- chore(backlog): seed bl-216 dashboard request console & USB-C/wireless ADB fix
- **Commit SHA:** `8db41991ca1e866155a4255a31329fd6a5973f50`
- **Timestamp:** `2026-12-27T09:44:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 21 +++++++++++++++++++--
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 20 insertions(+), 3 deletions(-)
```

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

