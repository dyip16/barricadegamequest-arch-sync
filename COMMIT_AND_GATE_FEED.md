# BarricadeGameQuest -- Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-29T02:40:08-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `1a054b90b1962ec691ad24cf081ec12290799856`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M docs/chaos-catalog.json
 M docs/chaos-regression-seeds.json
 M unity/Assets/Settings/UniversalRenderPipelineGlobalSettings.asset
 M unity/ProjectSettings/ProjectSettings.asset
```

## Last 20 Commits (Newest First)

### `1a054b9` -- BL-245: Chaos Audit Gemini Architect report, single-witness dedup & sunset MT naming after 244
- **Commit SHA:** `1a054b90b1962ec691ad24cf081ec12290799856`
- **Timestamp:** `2026-12-29T02:40:03-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 693 +++++++++++++--------
 dashboard/index.html                               |  25 +-
 docs/MASTER_GDD.md                                 |  17 +-
 docs/project-state.json                            |  16 +-
 scripts/start-dashboard.ps1                        |  31 +-
 scripts/verify-dashboard.ps1                       | 170 ++---
 ...aosSpaceSetupVarietiesAndLobbyWanderScenario.cs |  28 +-
 ...MT144ChaosAuditStudioDashboardQAVerification.cs | 101 ++-
 ...DurationsDiagnosticDumpAndSoakQAVerification.cs |  67 +-
 .../Scripts/Testing/ChaosArtifactWatchdog.cs       | 286 +++++++--
 .../Scripts/Testing/ChaosAuditContracts.cs         |   9 +-
 11 files changed, 891 insertions(+), 552 deletions(-)
```

### `511cb09` -- MT-244 (bl-244): Downscale Main Menu fonts (~17%) & add anytime Left-Menu floating Quick Menu (v0.9.244)
- **Commit SHA:** `511cb09cd4274ec7adcb7ed88042cf614214ee93`
- **Timestamp:** `2026-12-29T02:31:45-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   3 +-
 docs/project-state.json                            |  17 +-
 .../SessionLaunchGateController.InGameQuickMenu.cs | 998 +++++++++++++++++++++
 .../Gameplay/SessionLaunchGateController.cs        |  70 +-
 .../_Project/Scripts/Gameplay/WaveManager.cs       |  15 +
 .../Scripts/XR/DevRoomVRPointerInteractor.cs       |  21 +-
 .../_Project/Scripts/XR/World3DPushButton.cs       |  12 +-
 7 files changed, 1093 insertions(+), 43 deletions(-)
```

### `8b6a62d` -- MT-243 (bl-243): Dashboard tunable clip sizes/reload times, unified empty-clip A/X reload, cylindrical Flashlight grasp, 0.5x steel nails & clean B/Y
- **Commit SHA:** `8b6a62d30c02578c0939fd24bf4602ff1a6f41ed`
- **Timestamp:** `2026-12-29T02:25:42-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |  67 ++++++++++++-
 docs/MASTER_GDD.md                                 |   5 +-
 docs/project-state.json                            |  19 ++--
 scripts/start-dashboard.ps1                        |   7 +-
 .../_Project/Data/Weapons/WeaponDef_NailGun.asset  |   8 +-
 .../_Project/Editor/DashboardTunableWatcher.cs     |  73 +++++++++++++-
 ...alIPPurgeAndPlainspeakTunablesQAVerification.cs |   6 +-
 .../Editor/WeaponDefinitionAssetGenerator.cs       |   8 +-
 .../_Project/Scripts/Core/GameTunablesConfig.cs    |  32 ++++++
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |   2 +-
 .../_Project/Scripts/Gameplay/NailVisualPool.cs    |  21 ++--
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   | 111 ++++++++++++++++++---
 .../Scripts/Gameplay/Weapons/WeaponDefinitionSO.cs |   8 +-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |  25 +++--
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |  47 ++++-----
 15 files changed, 355 insertions(+), 84 deletions(-)
```

### `e4a6bd9` -- MT-242 (bl-242): Solo-only MR Dev Room sandbox with free armory, mirror cosmetics, 6/16/30ft range, door zombie & furniture spawners
- **Commit SHA:** `e4a6bd96fcf0d87e7f02a51d50094f304ca8767e`
- **Timestamp:** `2026-12-29T02:20:31-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |    5 +-
 docs/project-state.json                            |    9 +-
 .../_Project/Editor/QuestProjectConfigurator.cs    |   82 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    |   15 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  127 ++
 .../_Project/Scripts/Gameplay/MRDevRangeTarget.cs  |  404 ++++
 .../MainGameplayMatchController.MRDevRoom.cs       | 2087 ++++++++++++++++++++
 .../Gameplay/MainGameplayMatchController.cs        |   29 +
 .../Scripts/Gameplay/PlayerHealthAndRevive.cs      |   20 +
 .../Gameplay/SessionLaunchGateController.cs        |    7 +-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |   18 +
 11 files changed, 2796 insertions(+), 7 deletions(-)
```

### `9448b79` -- MT-241 (bl-241): Replace green zombie hit particle spray with pooled comic POW!/BIFF!/WHAM! hit markers
- **Commit SHA:** `9448b792bc8c7905235c861ee703f876d669ca29`
- **Timestamp:** `2026-12-29T02:06:51-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/generate_comic_hit_markers.py          | 541 +++++++++++++++++++++
 docs/MASTER_GDD.md                                 |   6 +-
 docs/project-state.json                            |   9 +-
 .../_Project/Resources/Sprites/ComicHit_Biff.png   |   3 +
 .../_Project/Resources/Sprites/ComicHit_Pow.png    |   3 +
 .../_Project/Resources/Sprites/ComicHit_Wham.png   |   3 +
 .../Scripts/Gameplay/DualModeVFXManager.cs         | 325 ++++++++++---
 7 files changed, 819 insertions(+), 71 deletions(-)
```

### `bb584b4` -- MT-240 (bl-240): Remove Watercooler blue halo, automate 0.9.MaxDoneBL versioning, auto-clear orphan UnityLockfile, enforce full-method C# scope reads
- **Commit SHA:** `bb584b46534726bf8d790fc1f64bc8bf78bacda7`
- **Timestamp:** `2026-12-29T02:02:06-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |     6 +-
 docs/MASTER_GDD.md                                 |    12 +-
 docs/project-state.json                            | 26071 +++++++++----------
 scripts/start-dashboard.ps1                        |   162 +-
 scripts/sync-gemini-spec.ps1                       |    31 +-
 scripts/verify-dashboard.ps1                       |    36 +-
 .../_Project/Editor/DashboardTunableWatcher.cs     |    42 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |    46 +-
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  |    21 +-
 9 files changed, 13286 insertions(+), 13141 deletions(-)
```

### `c96b296` -- MT-239 hotfix: fix duplicate local variable 'persistence' (CS0128) in TryHotRefreshLiveScannedObstacles
- **Commit SHA:** `c96b296a4bf8dfdfae9d72d8ce464a9eb528d689`
- **Timestamp:** `2026-12-28T23:12:37-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 unity/Assets/_Project/Scripts/XR/PassthroughAndDepthBootstrap.cs | 5 ++++-
 1 file changed, 4 insertions(+), 1 deletion(-)
```

### `dccb613` -- MT-239: Remove 2D ARMesh peninsula shortcut, direct ARMesh depth occlusion, tall-box occluders, [EDIT MR] Eraser & 4 alignment fixes (bl-239)
- **Commit SHA:** `dccb613196576b75403c9dac6271d443640c7225`
- **Timestamp:** `2026-12-28T20:49:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            | 25951 ++++++++++---------
 .../Gameplay/SessionLaunchGateController.cs        |    44 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |    22 +-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |   109 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |   606 +-
 .../_Project/Scripts/XR/RoomProfilePersistence.cs  |    68 +
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |   174 +-
 8 files changed, 13803 insertions(+), 13172 deletions(-)
```

### `3d80114` -- MT-236: Isolate prone-to-ragdoll root colliders, lift floor clearance, project joints & enforce <=1.25x bone tether (resolves bl-236 & bl-237)
- **Commit SHA:** `3d80114e9c4fd11baf4ab2c82e40603e7bb85d41`
- **Timestamp:** `2026-12-28T20:47:30-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            | 558 +++++++++++----------
 .../Scripts/AI/ZombiePhysicalHitController.cs      | 278 +++++++++-
 3 files changed, 552 insertions(+), 285 deletions(-)
```

### `ac76568` -- MT-237 (bl-238): Zero-BakeMesh foot-sole math, deferred Lobby PlayableGraph, async-only NavMeshData, ARMeshManager child self-migration
- **Commit SHA:** `ac765680b2494e5a8aecbb24e14d056783d78c8c`
- **Timestamp:** `2026-12-28T15:54:32-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            | 515 +++++++++++----------
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |  27 +-
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |  58 ++-
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |  65 ++-
 .../XR/MRRoomBoundaryMeshBuilder.NavMesh.cs        |  15 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     | 144 +++++-
 7 files changed, 509 insertions(+), 316 deletions(-)
```

### `c7df9f0` -- MT-235: Suppress pre-Lobby Screen 0 floor tools and make SOLO PLAY + runtime NavMesh non-blocking
- **Commit SHA:** `c7df9f06b9ace91f19bdc5cbb5e4cb678ddf0015`
- **Timestamp:** `2026-12-28T12:17:20-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   7 +-
 docs/project-state.json                            |  10 +-
 ...loorGearAndSoloPlayNonBlockingQAVerification.cs | 945 +++++++++++++++++++++
 ...earAndSoloPlayNonBlockingQAVerification.cs.meta |   2 +
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |  13 +-
 .../_Project/Scripts/AI/PortalEntryAnchor.cs       |  35 +-
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |  35 +-
 .../Gameplay/MainGameplayMatchController.cs        | 152 +++-
 .../Gameplay/SessionLaunchGateController.cs        | 114 ++-
 .../Scripts/Networking/LanDiscoveryService.cs      |   2 +
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |  19 +-
 .../XR/MRRoomBoundaryMeshBuilder.NavMesh.cs        | 402 +++++++--
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        | 163 +++-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     | 163 +++-
 .../_Project/Scripts/XR/PlayspaceModeManager.cs    |  12 +-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |  28 +
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     | 156 +++-
 17 files changed, 2038 insertions(+), 220 deletions(-)
```

### `543e7f2` -- chore(backlog): seed bl-235 (MT-235) & bl-236 (MT-236) and record Chaos regression seed 1094795
- **Commit SHA:** `543e7f25f8ff4e94c32707a4a70eb781ac375e7d`
- **Timestamp:** `2026-12-28T11:30:57-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/chaos-catalog.json          |  2 +-
 docs/chaos-regression-seeds.json | 26 ++++++++++++++++++++++++--
 docs/project-state.json          | 25 ++++++++++++++++++++++---
 3 files changed, 47 insertions(+), 6 deletions(-)
```

### `277c15f` -- chore(backlog): seed bl-235 (MT-235) boot floor-gear & SOLO PLAY hang hotfix
- **Commit SHA:** `277c15f0d666638bccc4bab7e40b831136231f06`
- **Timestamp:** `2026-12-28T11:01:36-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 27 +++++++++++++++++++++++----
 1 file changed, 23 insertions(+), 4 deletions(-)
```

### `982efba` -- MT-234: Add variable-height window climbs, gameplay cross-beam hide, crate-top landing & hybrid NavMesh doorway funnels
- **Commit SHA:** `982efba6678953da122c3844537f3018b637f80d`
- **Timestamp:** `2026-12-28T10:37:02-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |    4 +-
 docs/project-state.json                            |   12 +-
 ...aosSpaceSetupVarietiesAndLobbyWanderScenario.cs |   10 +-
 ...eamsSixtyFootVistaAndZeroTwistQAVerification.cs |   16 +-
 ...bsCrateLandingAndHybridNavMeshQAVerification.cs | 1355 ++++++++++++++++++++
 ...teLandingAndHybridNavMeshQAVerification.cs.meta |    2 +
 .../_Project/Scripts/AI/PortalEntryAnchor.cs       |  343 ++++-
 .../Scripts/AI/ZombieBreachAndLimbAI.Navigation.cs |  889 +++++++++++++
 .../AI/ZombieBreachAndLimbAI.Navigation.cs.meta    |    2 +
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |  185 +--
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |  904 +++++++++++--
 ...MainGameplayMatchController.WaveEntrywayRamp.cs |  125 +-
 .../Gameplay/MainGameplayMatchController.cs        |  115 +-
 .../ChaosArtifactWatchdog.ZombieKinematics.cs      |   33 +-
 .../Scripts/Testing/ChaosArtifactWatchdog.cs       |    7 +-
 .../XR/MRRoomBoundaryMeshBuilder.BreachCutouts.cs  |    1 +
 .../XR/MRRoomBoundaryMeshBuilder.NavMesh.cs        |  389 ++++++
 .../XR/MRRoomBoundaryMeshBuilder.NavMesh.cs.meta   |    2 +
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |    5 +
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  |   94 +-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |   72 +-
 21 files changed, 4192 insertions(+), 373 deletions(-)
```

### `9c4a2f2` -- MT-230 & MT-233: Fix zombie hit-loop, limp slip & crawler floor support; add Chaos kinematics watchers, multi-seed soak & diagnostic vault
- **Commit SHA:** `9c4a2f216e8bb5c5ae0f2b1c8065a6ffbed9924b`
- **Timestamp:** `2026-12-28T09:41:23-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   1 +
 docs/chaos-catalog.json                            |   2 +-
 docs/chaos-regression-seeds.json                   |   5 +
 docs/project-state.json                            |  20 +-
 scripts/start-dashboard.ps1                        |  27 +-
 unity/Assets/_Project/Editor/ChaosAuditRunner.cs   |  73 +-
 .../Editor/ChaosCombatPhysicsAndWaveScenarios.cs   | 595 ++++++++++++--
 .../Editor/ChaosEndToEndWaveMatchLeakSoakRunner.cs | 484 ++++++++++++
 .../ChaosEndToEndWaveMatchLeakSoakRunner.cs.meta   |   2 +
 ...ChaosPeriodicLobbySyncAndOriginResetScenario.cs |  55 +-
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    | 287 +++++--
 ...aosSpaceSetupVarietiesAndLobbyWanderScenario.cs |  83 +-
 ...MT144ChaosAuditStudioDashboardQAVerification.cs |  34 +-
 ...oopLimpCrawlAndChaosKinematicsQAVerification.cs | 870 +++++++++++++++++++++
 ...mpCrawlAndChaosKinematicsQAVerification.cs.meta |   2 +
 ...DurationsDiagnosticDumpAndSoakQAVerification.cs | 510 ++++++++++++
 ...ionsDiagnosticDumpAndSoakQAVerification.cs.meta |   2 +
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |   4 +-
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |   4 +-
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |   4 +-
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |   4 +-
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |   4 +-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   | 750 ++++++++++++++++--
 .../Scripts/AI/ZombiePhysicalHitController.cs      | 402 ++++++++--
 .../ChaosArtifactWatchdog.DiagnosticsAndVault.cs   | 574 ++++++++++++++
 ...aosArtifactWatchdog.DiagnosticsAndVault.cs.meta |   2 +
 .../ChaosArtifactWatchdog.ZombieKinematics.cs      | 589 ++++++++++++++
 .../ChaosArtifactWatchdog.ZombieKinematics.cs.meta |   2 +
 .../Scripts/Testing/ChaosArtifactWatchdog.cs       |  98 ++-
 .../Scripts/Testing/ChaosAuditContracts.cs         | 328 +++++++-
 .../Scripts/Testing/ChaosLivePlayModeDriver.cs     |  46 +-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |  27 +
 unity/ProjectSettings/TimeManager.asset            |   7 +-
 33 files changed, 5520 insertions(+), 377 deletions(-)
```

### `986ec69` -- chore(backlog): upsert bl-234 window climb, archetype routing, cross-beam hide & NavMesh spec
- **Commit SHA:** `986ec696fafb47f5170cd027b4eb9b1155e9c75c`
- **Timestamp:** `2026-12-28T08:57:44-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 6 +++---
 1 file changed, 3 insertions(+), 3 deletions(-)
```

### `95ffa40` -- chore(backlog): seed bl-234 (MT-234) ticket
- **Commit SHA:** `95ffa40dd9feb307fa5faf13a0667f1af00425ff`
- **Timestamp:** `2026-12-28T08:45:26-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 19 +++++++++++++++++++
 1 file changed, 19 insertions(+)
```

### `e1c1567` -- BL-232: Add Chaos per-category minute budgets, read-only pills & 1-click Token-Lean BL compiler
- **Commit SHA:** `e1c1567cc07a01f3deb315bd504a675ca5aa0c30`
- **Timestamp:** `2026-12-28T08:38:16-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                  | 751 +++++++++++++++++++++++++++++++++-----
 dashboard/index.html              |  75 ++--
 dashboard/styles.css              | 102 +++++-
 docs/project-state.json           |  18 +-
 scripts/start-dashboard.ps1       | 557 ++++++++++++++++++++++++----
 scripts/sync_backlog_to_phases.py |   1 +
 scripts/verify-dashboard.ps1      | 196 +++++++++-
 7 files changed, 1484 insertions(+), 216 deletions(-)
```

### `16fc6a5` -- chore(backlog): seed bl-232 (BL-232) and bl-233 (MT-233) tickets
- **Commit SHA:** `16fc6a5e3b630492489455dc9bca796d44b2f73a`
- **Timestamp:** `2026-12-27T23:21:19-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 46 ++++++++++++++++++++++++++++++++++++++++++----
 1 file changed, 42 insertions(+), 4 deletions(-)
```

### `c882c9a` -- MT-231: Fix pistol grip ergonomics and harden weapon sub-mesh isolation
- **Commit SHA:** `c882c9ac36fca25830f5b821e46699955249ce77`
- **Timestamp:** `2026-12-27T23:14:13-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 194 ++++++-
 dashboard/index.html                               |   1 +
 dashboard/styles.css                               |  33 ++
 docs/MASTER_GDD.md                                 |  14 +-
 docs/project-state.json                            |  34 +-
 scripts/launchdashboard.bat                        |   2 +-
 scripts/start-dashboard.ps1                        | 550 +++++++++++++++++-
 scripts/sync_backlog_to_phases.py                  |   2 +
 scripts/verify-dashboard.ps1                       | 205 ++++++-
 .../Materials/Mat_UI_Controller_Quest3Touch.mat    |  21 +-
 .../_Project/Data/Weapons/WeaponDef_Pistol.asset   |   2 +-
 ...8PlayerToolbeltsAndWeaponGripsQAVerification.cs |   2 +-
 ...1PistolGripAndSubMeshIsolationQAVerification.cs | 632 +++++++++++++++++++++
 ...olGripAndSubMeshIsolationQAVerification.cs.meta |   2 +
 .../Editor/WeaponDefinitionAssetGenerator.cs       |   4 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |  53 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         | 150 ++---
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab | 144 ++---
 .../Prefabs/Weapons/Weapon_Revolver.prefab         | 160 +++---
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab | 210 +++----
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |  46 +-
 .../Scripts/Gameplay/Weapons/WeaponDefinitionSO.cs |   4 +-
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |  21 +-
 .../_Project/Scripts/XR/VRWeaponRecoilSpring.cs    |  51 +-
 24 files changed, 2116 insertions(+), 421 deletions(-)
```

