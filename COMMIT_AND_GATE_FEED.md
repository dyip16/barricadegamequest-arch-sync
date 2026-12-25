# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-25T00:04:44-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `caa6eee461dbcb8c9f0de59f66d3ec0c92f05154`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M unity/Assets/_Project/Scripts/XR/PassthroughAndDepthBootstrap.cs
 M unity/Assets/_Project/Scripts/XR/SpatialAlignmentManager.cs
?? unity/Assets/_Project/Editor/MT161OriginResetRoomLockQAVerification.cs
?? unity/Assets/_Project/Editor/MT161OriginResetRoomLockQAVerification.cs.meta
```

## Last 20 Commits (Newest First)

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

