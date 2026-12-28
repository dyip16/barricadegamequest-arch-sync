# BarricadeGameQuest -- Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-28T10:37:06-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `982efba6678953da122c3844537f3018b637f80d`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
```

## Last 20 Commits (Newest First)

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

### `b01c1ba` -- chore(backlog): seed bl-230 (MT-230) and bl-231 (MT-231) tickets
- **Commit SHA:** `b01c1ba84b257330a9c2e448d3227131388a77b1`
- **Timestamp:** `2026-12-27T22:54:54-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 42 ++++++++++++++++++++++++++++++++++++++++--
 1 file changed, 40 insertions(+), 2 deletions(-)
```

### `cdb216b` -- MT-228: Resolve cf-001 lockout/calibration parity, clamp wide pod button labels & pad mirror wing clearance
- **Commit SHA:** `cdb216b36d6430b76cd84ec172bfa3ac61c4f425`
- **Timestamp:** `2026-12-27T22:48:57-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 .../Editor/ChaosCombatPhysicsAndWaveScenarios.cs   |  15 ++-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 121 ++++++++++++++-------
 ...ssionLaunchGateController.UnalignedJoinerHud.cs |  25 ++++-
 .../Gameplay/SessionLaunchGateController.cs        | 108 +++++++++++++-----
 .../Scripts/XR/MRPlayspaceStationPlanner.cs        |  35 ++++--
 .../_Project/Scripts/XR/World3DPushButton.cs       |  91 ++++++++++++++++
 7 files changed, 311 insertions(+), 92 deletions(-)
```

### `8f33a43` -- chore(backlog): seed bl-229 (MT-229) ticket
- **Commit SHA:** `8f33a43d7240b5d64d201ecd3994f28ace9947fd`
- **Timestamp:** `2026-12-27T22:40:14-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 19 +++++++++++++++++++
 1 file changed, 19 insertions(+)
```

### `a2a7668` -- feat(toolbelt): MT-227 single-truth ActiveLocalBelt, reliable hip draw, zero pistol duplication & co-op interiorWalls sync (bl-227)
- **Commit SHA:** `a2a7668e3db6d84e869e4eb0cb18fccafd0dd23d`
- **Timestamp:** `2026-12-27T22:34:14-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 ...ltDrawAndZeroPistolDuplicationQAVerification.cs | 675 +++++++++++++++++++++
 ...wAndZeroPistolDuplicationQAVerification.cs.meta |   2 +
 .../Gameplay/MainGameplayMatchController.cs        | 199 +++++-
 .../Scripts/Gameplay/Weapons/VRHolsterableItem.cs  |  70 ++-
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  |  92 ++-
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      |  65 +-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  | 189 +++++-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     | 508 ++++++++++++----
 9 files changed, 1616 insertions(+), 192 deletions(-)
```

### `cc7960b` -- chore(backlog): seed bl-228 (MT-228) ticket
- **Commit SHA:** `cc7960b0e1cda2153bd7b3b8381af86617aedb9e`
- **Timestamp:** `2026-12-27T22:27:27-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 21 ++++++++++++++++++++-
 1 file changed, 20 insertions(+), 1 deletion(-)
```

### `6030535` -- chore(backlog): seed bl-227 authoritative implementation prompt
- **Commit SHA:** `6030535edcafcf0da1b56ae56f45779ac1b35604`
- **Timestamp:** `2026-12-27T22:14:12-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 8 ++++----
 1 file changed, 4 insertions(+), 4 deletions(-)
```

### `5ca4cb9` -- MT-225 (bl-225): Fast incremental LZ4/Vulkan-only Quest APK build pipeline, dead-package purge & Dashboard clean-cache toggle
- **Commit SHA:** `5ca4cb959cbeee341b1b9420a8f26bbd55632452`
- **Timestamp:** `2026-12-27T21:50:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |  20 ++-
 dashboard/index.html                               |  11 +-
 docs/project-state.json                            |  12 +-
 scripts/start-dashboard.ps1                        |  75 +++++++++--
 .../MT110QuestLevel0SerializationQAVerification.cs |  35 +++++
 ...tIncrementalQuestBuildPipelineQAVerification.cs | 146 +++++++++++++++++++++
 ...ementalQuestBuildPipelineQAVerification.cs.meta |   2 +
 .../_Project/Editor/QuestProjectConfigurator.cs    |  96 +++++++++++++-
 .../Scripts/Testing/DevRoomPlayerCosmeticRig.cs    |  10 ++
 .../Scripts/XR/LobbyMirrorCalibrationStation.cs    |  17 ++-
 unity/Packages/manifest.json                       |   5 -
 unity/Packages/packages-lock.json                  |  77 -----------
 unity/ProjectSettings/EditorBuildSettings.asset    |   1 -
 unity/ProjectSettings/ProjectSettings.asset        |   6 +-
 14 files changed, 389 insertions(+), 124 deletions(-)
```

### `91e4f4e` -- feat(xr,ui): MT-226 0.67x kiosk/mirror, middle-wall occlusion, zero-dup reset crates & crisp 4-6ft pod fonts (bl-226)
- **Commit SHA:** `91e4f4e5b9bd7ebb667b42a24ebe7f3e3353e2ca`
- **Timestamp:** `2026-12-27T21:04:21-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    12 +-
 .../Art/Materials/Mat_Occluded3DText_Display.mat   |     4 +-
 .../Art/Materials/Mat_Occluded3DText_UI.mat        |     4 +-
 .../_Project/Art/Shaders/Occluded3DText.shader     |    29 +-
 ...oskScaleMiddleWallResetAndFontQAVerification.cs |  1277 ++
 ...aleMiddleWallResetAndFontQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    23 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 19158 +++++++++----------
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  |    54 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |   407 +-
 .../Gameplay/LobbyInteractivePanelsController.cs   |    81 +-
 .../Gameplay/SessionLaunchGateController.cs        |    56 +-
 .../Scripts/XR/LobbyMirrorCalibrationStation.cs    |    18 +-
 .../Scripts/XR/MRPlayspaceStationPlanner.cs        |    27 +-
 .../XR/MRRoomBoundaryMeshBuilder.BreachCutouts.cs  |     4 +
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |   539 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |   597 +-
 .../_Project/Scripts/XR/RoomProfilePersistence.cs  |   368 +
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |    79 +-
 .../_Project/Scripts/XR/World3DPushButton.cs       |     4 +-
 20 files changed, 12752 insertions(+), 9991 deletions(-)
```

### `0d1d653` -- chore(backlog): refine bl-225 notes and align category
- **Commit SHA:** `0d1d653a704c5583b3b3cfc5ce4524776ec6a21f`
- **Timestamp:** `2026-12-27T20:11:13-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
```

### `99ff652` -- chore(backlog): seed bl-225, bl-226, and bl-227 tickets
- **Commit SHA:** `99ff6525fcaa1ceaf28f547be830a316db88dbdb`
- **Timestamp:** `2026-12-27T19:42:59-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 65 ++++++++++++++++++++++++++++++++++++++++++++++---
 1 file changed, 61 insertions(+), 4 deletions(-)
```

### `53196df` -- feat(gameplay,xr): implement MT-224 per-wave entryway ramp and fitted wall/crate purple breach portals
- **Commit SHA:** `53196dfdc9c3a7776faadb0dbf513dfb135aaa2b`
- **Timestamp:** `2026-12-27T18:58:34-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   11 +-
 ...ywaysAndCrateWallBreachPortalsQAVerification.cs | 1037 ++++++++++++++++++++
 ...AndCrateWallBreachPortalsQAVerification.cs.meta |    2 +
 .../_Project/Scripts/AI/PortalEntryAnchor.cs       |   42 +-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   52 +-
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |   93 +-
 ...MainGameplayMatchController.WaveEntrywayRamp.cs | 1020 +++++++++++++++++++
 ...ameplayMatchController.WaveEntrywayRamp.cs.meta |    2 +
 .../Gameplay/MainGameplayMatchController.cs        |  119 ++-
 .../_Project/Scripts/Gameplay/WaveManager.cs       |   14 +
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  |  123 +++
 .../XR/MRRoomBoundaryMeshBuilder.BreachCutouts.cs  |  961 ++++++++++++++++++
 ...MRRoomBoundaryMeshBuilder.BreachCutouts.cs.meta |    2 +
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |   61 +-
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  |  205 ++--
 .../_Project/Scripts/XR/RoomPortalManager.cs       |  203 +++-
 .../_Project/Shaders/PortalVistaStencilFog.shader  |   30 +-
 17 files changed, 3843 insertions(+), 134 deletions(-)
```

### `cb2d2e2` -- docs: seed bl-224 (MT-224) per-wave entryway ramp and breach portals
- **Commit SHA:** `cb2d2e2acebce738bc742d2bf5ca81ca7e8f6be3`
- **Timestamp:** `2026-12-27T17:37:24-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md      |  1 +
 docs/project-state.json | 22 ++++++++++++++++++++--
 2 files changed, 21 insertions(+), 2 deletions(-)
```

### `9074853` -- feat(xr-ux): MT-223 Frame-1 boot passthrough, unaligned joiner lazy-follow HUD, 12-frame nose-tip filter & close-range torso safety
- **Commit SHA:** `90748536daa5f05400a73afa1717601d7c3e7145`
- **Timestamp:** `2026-12-27T17:33:10-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   12 +-
 ...ChaosPeriodicLobbySyncAndOriginResetScenario.cs |   34 +
 ...VoidVisibilityAndPalmAlignmentQAVerification.cs |   81 +-
 ...BlackoutAndEditMRAlignmentLockQAVerification.cs |   25 +-
 ...toOpenWallPodsAndErrorHandlingQAVerification.cs |   14 +-
 ...ughAndUnalignedJoinerCleanGateQAVerification.cs | 1176 ++++++++++++++++++++
 ...dUnalignedJoinerCleanGateQAVerification.cs.meta |    2 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |   23 +-
 ...ssionLaunchGateController.UnalignedJoinerHud.cs |  758 +++++++++++++
 ...LaunchGateController.UnalignedJoinerHud.cs.meta |    2 +
 .../Gameplay/SessionLaunchGateController.cs        |  183 ++-
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  |  186 +++-
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      |  253 ++++-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |   52 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |   11 +-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |   32 +-
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |  166 +++
 17 files changed, 2874 insertions(+), 136 deletions(-)
```

