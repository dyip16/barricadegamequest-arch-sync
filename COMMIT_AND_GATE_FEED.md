# BarricadeGameQuest -- Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-29T13:39:04-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `82b193966fa1ccaf4dcde0568c11872001e68f2b`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M docs/chaos-regression-seeds.json
 M unity/Assets/Settings/UniversalRenderPipelineGlobalSettings.asset
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Flaregun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Flashlight.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_NailGun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Revolver.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Shotgun.prefab
```

## Last 20 Commits (Newest First)

### `82b1939` -- BL-264: Floor-clamped climbs, zero furniture blast, red hit-blink, 1s hit-stop & v0.9.264 APK
- **Commit SHA:** `82b193966fa1ccaf4dcde0568c11872001e68f2b`
- **Timestamp:** `2026-12-29T13:38:58-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |  12 +-
 docs/MASTER_GDD.md                                 |   6 +-
 docs/project-state.json                            |  12 +-
 .../_Project/Editor/DashboardTunableWatcher.cs     |   8 +-
 ...GroundAccelTurnBoostAndHitStopQAVerification.cs |  68 ++++----
 ...oopLimpCrawlAndChaosKinematicsQAVerification.cs |  15 +-
 .../Editor/MT23ArchitectureAndPerformanceGuard.cs  |  33 +++-
 .../_Project/Scripts/AI/SquirtsWornFaceProxy.cs    |  56 ++++++
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |  90 +++++++---
 .../Scripts/AI/ZombiePhysicalHitController.cs      | 191 +++++++++++++++++----
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   | 139 ++++++++++++++-
 .../_Project/Scripts/Core/GameTunablesConfig.cs    |   4 +-
 .../Scripts/Gameplay/ModularBreakableFurniture.cs  |  15 ++
 .../Scripts/Gameplay/MultiHandPhysicsGrab.cs       |   7 +-
 .../_Project/Scripts/Gameplay/NailableObject.cs    |   5 +
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   | 142 +++++++++++----
 .../ChaosArtifactWatchdog.ZombieKinematics.cs      |   3 +
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      |  25 +++
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |   4 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |   2 +-
 unity/ProjectSettings/ProjectSettings.asset        |   4 +-
 21 files changed, 676 insertions(+), 165 deletions(-)
```

### `439357b` -- BL-263: Compact Screen-0 menu, -70 deg sync wing & two-hand bouncy Squirts
- **Commit SHA:** `439357b13114a5a34a974e3c0843e5f192968955`
- **Timestamp:** `2026-12-29T13:15:28-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   5 +
 docs/project-state.json                            |  30 +-
 .../Editor/HardeningBatchGQAVerification.cs        |   4 +-
 .../_Project/Scripts/AI/SquirtsWornFaceProxy.cs    |  65 +++-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   | 348 ++++++++++++++++++++-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 121 ++++---
 .../Gameplay/SessionLaunchGateController.cs        | 151 ++++++++-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  | 290 ++++++++++++++---
 8 files changed, 898 insertions(+), 116 deletions(-)
```

### `6f27598` -- BL-262: Clear-floor furniture spawn, visible zombies & 72 FPS Wave 1 APK (v0.9.262)
- **Commit SHA:** `6f275983556dc322612cba9bd6d4fcded2a00a0b`
- **Timestamp:** `2026-12-29T12:35:05-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            | 19474 +++++++++----------
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |    58 +-
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |   127 +-
 .../_Project/Scripts/Audio/ComicAudioManager.cs    |    25 +
 ...MainGameplayMatchController.WaveEntrywayRamp.cs |    47 +
 .../Gameplay/MainGameplayMatchController.cs        |    38 +-
 .../Scripts/Gameplay/ModularBreakableFurniture.cs  |    25 +
 .../Scripts/Gameplay/VirtualFurnitureSpawner.cs    |   296 +-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |   110 +-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |     3 +-
 .../Scripts/XR/XRRefreshRatePhysicsSync.cs         |    19 +-
 12 files changed, 10286 insertions(+), 9937 deletions(-)
```

### `b188b56` -- BL-261: Fix Screen-0 9 FPS ARMesh lag, tactical reload & exterior flashlight grip
- **Commit SHA:** `b188b567a3584c85b733164073622c83fc5ed485`
- **Timestamp:** `2026-12-29T12:24:19-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   3 +-
 docs/project-state.json                            |  30 ++-
 .../ChaosGameplayBlindspotsAndUXScenarios.cs       |  65 +++++
 .../Editor/MT23ArchitectureAndPerformanceGuard.cs  |   8 +-
 .../QuestPerformanceProfilerHUD.FlightRecorder.cs  |  35 ++-
 .../Gameplay/SessionLaunchGateController.cs        |  10 +
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |   7 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |  17 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     | 265 ++++++++++++++++-----
 .../_Project/Scripts/XR/RoomPortalManager.cs       |   4 +
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |  73 +++---
 11 files changed, 391 insertions(+), 126 deletions(-)
```

### `c4e2e8c` -- BL-260: Fix Android CS0176 compile failure, align Suite 9 reload test, build v0.9.260 APK
- **Commit SHA:** `c4e2e8ce17a4749db317bc19317804378a1e17a7`
- **Timestamp:** `2026-12-29T12:01:32-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     3 +-
 docs/project-state.json                            | 19424 ++++++++++---------
 .../Editor/MT23ArchitectureAndPerformanceGuard.cs  |     5 +-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |     2 +-
 4 files changed, 9817 insertions(+), 9617 deletions(-)
```

### `ddb29ab` -- BL-259: Reliable Dashboard restart, hung-server .bat & build error preview
- **Commit SHA:** `ddb29abe24c59d1e3568c4b17af93c387afcf416`
- **Timestamp:** `2026-12-29T11:56:31-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js             |  85 +++++++---
 dashboard/index.html         |   7 +
 docs/MASTER_GDD.md           |   3 +-
 docs/project-state.json      |  32 +++-
 scripts/launchdashboard.bat  |  28 +++-
 scripts/start-dashboard.ps1  | 372 +++++++++++++++++++++++++++++++++++++------
 scripts/verify-dashboard.ps1 |  66 +++++++-
 7 files changed, 520 insertions(+), 73 deletions(-)
```

### `6b3fa5e` -- BL-258: Multi-session Quest log retention, batch ADB pull, auto-prune & Clear Quest Logs
- **Commit SHA:** `6b3fa5e4f62033ddc3871761c6125ee9ca3e020a`
- **Timestamp:** `2026-12-29T11:33:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |  66 +-
 dashboard/index.html                               |   3 +-
 docs/MASTER_GDD.md                                 |   3 +-
 docs/project-state.json                            |  14 +-
 scripts/start-dashboard.ps1                        | 712 ++++++++++++++++-----
 scripts/verify-dashboard.ps1                       |  26 +-
 .../QuestPerformanceProfilerHUD.FlightRecorder.cs  | 122 ++--
 7 files changed, 744 insertions(+), 202 deletions(-)
```

### `303b93c` -- BL-257: 72 FPS Edit MR & Wave 1 zombies, block Lobby intrusion & fix window breach
- **Commit SHA:** `303b93c49c767b6fc4eb02d49d40ff68fded677c`
- **Timestamp:** `2026-12-29T11:28:30-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     4 +-
 docs/project-state.json                            | 19370 +++++++++----------
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |   108 +-
 .../_Project/Scripts/AI/PortalEntryAnchor.cs       |    30 +-
 .../Scripts/AI/ZombieBreachAndLimbAI.Navigation.cs |    13 +
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   222 +-
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |   141 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |   101 +-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |   137 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |    44 +-
 10 files changed, 10264 insertions(+), 9906 deletions(-)
```

### `53e4ed3` -- BL-256: Fix weapon psychic grab, NailGun ammo HUD, waist-bend belt & passive impacts
- **Commit SHA:** `53e4ed3dbe433478b856df767b148ebab8bf3dcf`
- **Timestamp:** `2026-12-29T11:17:16-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     4 +-
 docs/project-state.json                            | 19357 ++++++++++---------
 .../Scripts/Gameplay/SurfaceDecalManager.cs        |    11 +-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |   205 +-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |   420 +-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     |   106 +-
 6 files changed, 10472 insertions(+), 9631 deletions(-)
```

### `80173ef` -- BL-254: Fix MR Dev Room trigger, Quick Menu entry & Hold-Menu+Trigger bug chord
- **Commit SHA:** `80173efe298f616bd67637dd805fdf36941c1851`
- **Timestamp:** `2026-12-29T11:11:21-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   4 +-
 docs/project-state.json                            |  45 +++-
 .../ChaosGameplayBlindspotsAndUXScenarios.cs       |  95 ++++++-
 .../ChaosGameplayBlindspotsAndUXScenarios.cs.meta  |   2 +
 unity/Assets/_Project/Resources/Sprites.meta       |   8 +
 .../Resources/Sprites/ComicHit_Biff.png.meta       | 130 +++++++++
 .../Resources/Sprites/ComicHit_Pow.png.meta        | 130 +++++++++
 .../Resources/Sprites/ComicHit_Wham.png.meta       | 130 +++++++++
 ...stPerformanceProfilerHUD.FlightRecorder.cs.meta |   2 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 296 +++++++++++++++++----
 .../Scripts/Gameplay/MRDevRangeTarget.cs.meta      |   2 +
 .../MainGameplayMatchController.MRDevRoom.cs       |  10 +-
 .../MainGameplayMatchController.MRDevRoom.cs.meta  |   2 +
 .../SessionLaunchGateController.InGameQuickMenu.cs | 151 ++++++++++-
 ...ionLaunchGateController.InGameQuickMenu.cs.meta |   2 +
 .../Gameplay/SessionLaunchGateController.cs        |  93 +++++++
 .../Scripts/XR/VRScreenshotCaptureController.cs    |  48 +++-
 17 files changed, 1076 insertions(+), 74 deletions(-)
```

### `074ff0f` -- fix(dashboard): avoid HTTP 503 when strong wildcard http://+:8787/ ACL is registered
- **Commit SHA:** `074ff0f0921d07637866e592229ba971c476cc18`
- **Timestamp:** `2026-12-29T10:51:31-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 scripts/start-dashboard.ps1 | 20 ++++++++++++++++++++
 1 file changed, 20 insertions(+)
```

### `3ce5418` -- BL-255: Fix playtest report pull crash & add per-headset multi-report compare
- **Commit SHA:** `3ce54186be0c9fcf046590af8011060c436c876c`
- **Timestamp:** `2026-12-29T10:47:59-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js             |  346 +++++++++++--
 dashboard/index.html         |   18 +-
 dashboard/styles.css         |  121 +++++
 docs/MASTER_GDD.md           |    4 +-
 docs/project-state.json      |   19 +-
 scripts/start-dashboard.ps1  | 1149 ++++++++++++++++++++++++++++--------------
 scripts/verify-dashboard.ps1 |   16 +-
 7 files changed, 1251 insertions(+), 422 deletions(-)
```

### `b6baf63` -- BL-253: Playtest Witness Studio (timestamped screencaps, gaze dump, watchdogs, narrative cards & how-to)
- **Commit SHA:** `b6baf63cda593d2f29ecd1a41da560e1e70f9007`
- **Timestamp:** `2026-12-29T10:34:09-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 428 +++++++++++-
 dashboard/index.html                               |  66 +-
 dashboard/styles.css                               | 275 ++++++++
 docs/MASTER_GDD.md                                 |   8 +-
 docs/project-state.json                            |  12 +-
 scripts/start-dashboard.ps1                        | 364 ++++++++++-
 scripts/verify-dashboard.ps1                       |  23 +-
 .../QuestPerformanceProfilerHUD.FlightRecorder.cs  | 716 ++++++++++++++++++++-
 .../SessionLaunchGateController.InGameQuickMenu.cs |  16 +-
 .../Scripts/XR/VRScreenshotCaptureController.cs    |  73 ++-
 10 files changed, 1893 insertions(+), 88 deletions(-)
```

### `880bc77` -- BL-252: Chaos 4x2 card fix, dashboard emojis & BTD pill GDD navigator
- **Commit SHA:** `880bc7761bc699c2781d1ae57e3d62359452f497`
- **Timestamp:** `2026-12-29T10:26:36-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 403 +++++++++++++++++----
 dashboard/index.html                               | 127 ++++---
 dashboard/styles.css                               | 286 ++++++++++++++-
 docs/MASTER_GDD.md                                 |   9 +-
 docs/chaos-catalog.json                            |   2 +-
 docs/project-state.json                            |  34 +-
 scripts/start-dashboard.ps1                        |   4 +-
 scripts/verify-dashboard.ps1                       |  22 +-
 .../Assets/_Project/Editor/ChaosCatalogExporter.cs |   2 +-
 9 files changed, 755 insertions(+), 134 deletions(-)
```

### `047a4ab` -- fix(editor): initialize out locals before short-circuit && in MT220 QA gate
- **Commit SHA:** `047a4ab45dd27b8b035d7092c9562e51655b5e39`
- **Timestamp:** `2026-12-29T10:21:19-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 ...esOcclusionCrossBeamsSixtyFootVistaAndZeroTwistQAVerification.cs | 6 ++++--
 1 file changed, 4 insertions(+), 2 deletions(-)
```

### `99e070b` -- BL-247: Close all 6 Chaos gameplay blindspots across 4 auto-discovered scenario modules
- **Commit SHA:** `99e070b355acbe9236d59345dbd06f0e41391517`
- **Timestamp:** `2026-12-29T10:12:11-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |    4 +-
 docs/chaos-catalog.json                            |   30 +-
 docs/project-state.json                            |   10 +-
 .../ChaosGameplayBlindspotsAndUXScenarios.cs       | 1361 ++++++++++++++++++++
 4 files changed, 1398 insertions(+), 7 deletions(-)
```

### `a873ece` -- BL-251: Dashboard v2.0 4-tab consolidation, outdated-table purge & dynamic search/filter UX
- **Commit SHA:** `a873ece36df8492d0a631f76bba30668e2953a75`
- **Timestamp:** `2026-12-29T10:04:55-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |  812 ++---
 dashboard/index.html                               | 1620 ++++-----
 dashboard/styles.css                               |  477 ++-
 docs/MASTER_GDD.md                                 |   10 +-
 docs/project-state.json                            | 3652 +-------------------
 scripts/sync_backlog_to_phases.py                  |    7 +-
 scripts/verify-dashboard.ps1                       |   16 +
 .../MT171DashboardPureMRCleanupQAVerification.cs   |    4 +-
 8 files changed, 1515 insertions(+), 5083 deletions(-)
```

### `251cf13` -- BL-250: Quest live playtest flight recorder, bug marker & 1-click dashboard ADB .md pull (App v0.9.250)
- **Commit SHA:** `251cf1372922455aa6df9d89f9a4e7e70d15f51c`
- **Timestamp:** `2026-12-29T09:49:00-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |   88 ++
 dashboard/index.html                               |   19 +
 docs/MASTER_GDD.md                                 |    5 +-
 docs/project-state.json                            |   31 +-
 scripts/start-dashboard.ps1                        |  121 ++
 scripts/verify-dashboard.ps1                       |   13 +
 .../QuestPerformanceProfilerHUD.FlightRecorder.cs  | 1188 ++++++++++++++++++++
 .../Scripts/Core/QuestPerformanceProfilerHUD.cs    |   15 +-
 .../SessionLaunchGateController.InGameQuickMenu.cs |   28 +
 .../Scripts/XR/VRScreenshotCaptureController.cs    |    3 +
 10 files changed, 1502 insertions(+), 9 deletions(-)
```

### `a5464d2` -- BL-249: Smooth wood trim/planks/crates, 38-deg straight-wrist weapon aim, zero held jitter & side-grip flashlight
- **Commit SHA:** `a5464d2361ed889b49ab500dac1f3d99b13bb375`
- **Timestamp:** `2026-12-29T09:43:07-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |  5 ++-
 docs/project-state.json                            |  8 ++--
 .../Art/Materials/Cabin/mat_cabin_ceiling_wood.mat | 10 ++---
 .../Art/Materials/Cabin/mat_cabin_floor_planks.mat | 10 ++---
 .../Art/Materials/Cabin/mat_cabin_trim_wood.mat    | 10 ++---
 .../Art/Materials/Cabin/mat_cabin_wall_logs.mat    | 10 ++---
 .../Materials/Cabin/mat_cabin_wall_logs_dark.mat   | 10 ++---
 .../_Project/Art/Materials/Crate_FrameWood.mat     | 10 ++---
 .../_Project/Art/Materials/Crate_PineWood.mat      | 10 ++---
 .../Environment/MAT_House_Hardwood_Planks.mat      | 10 ++---
 .../Environment/MAT_House_Wood_Molding.mat         | 10 ++---
 .../Materials/MAT_House_Hardwood_Planks.001.mat    | 10 ++---
 .../Art/Materials/MAT_House_Wood_Molding.001.mat   | 10 ++---
 unity/Assets/_Project/Art/Materials/Plank_Oak.mat  | 10 ++---
 .../_Project/Art/Materials/Plank_OakTrim.mat       | 10 ++---
 unity/Assets/_Project/Art/Materials/Plank_Pine.mat | 10 ++---
 .../_Project/Art/Materials/Plank_PineGrain.mat     | 10 ++---
 .../Art/Materials/Plank_ReinforcedWood.mat         | 10 ++---
 .../_Project/Art/Materials/mat_drop_crate.001.mat  | 10 ++---
 .../_Project/Art/Materials/mat_drop_crate.002.mat  | 10 ++---
 .../_Project/Art/Materials/mat_drop_crate.003.mat  | 10 ++---
 .../_Project/Art/Materials/mat_drop_crate.mat      | 10 ++---
 .../_Project/Art/Materials/mat_plank_oak.mat       | 10 ++---
 .../_Project/Art/Materials/mat_plank_pine.mat      | 10 ++---
 .../Art/Materials/mat_plank_reinforced.mat         | 10 ++---
 .../_Project/Data/Weapons/WeaponDef_Flaregun.asset |  2 +-
 .../Data/Weapons/WeaponDef_Flashlight.asset        |  4 +-
 .../_Project/Data/Weapons/WeaponDef_NailGun.asset  |  2 +-
 .../_Project/Data/Weapons/WeaponDef_Pistol.asset   |  2 +-
 .../_Project/Data/Weapons/WeaponDef_Shotgun.asset  |  2 +-
 .../_Project/Editor/HeroPBRDetailMapBaker.cs       | 27 +++++++++++-
 ...iveAimPalmPoseAndWeaponSightInQAVerification.cs | 51 ++++++++++++++--------
 .../Editor/WeaponDefinitionAssetGenerator.cs       | 23 +++++-----
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |  8 ++--
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |  2 +-
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |  4 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |  2 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |  2 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |  2 +-
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  | 33 +++++++++-----
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |  5 ++-
 .../Scripts/Gameplay/Weapons/WeaponDefinitionSO.cs | 16 +++----
 .../Scripts/XR/MRPortalFrameMaterialCatalog.cs     | 10 +++++
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  | 35 ++++++++++++---
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       | 39 ++++++++++++++---
 .../_Project/Scripts/XR/VRWeaponGripProfile.cs     |  6 +--
 46 files changed, 318 insertions(+), 202 deletions(-)
```

### `b6f6f3e` -- BL-248: Static scene-mesh occlusion, native OpenXR floor host lock & invisible furniture blockers
- **Commit SHA:** `b6f6f3ed6e7b45d6383679dd3e6a417eef329176`
- **Timestamp:** `2026-12-29T09:36:33-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   5 +-
 docs/project-state.json                            |  86 ++++-
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    |  16 +-
 ...aosSpaceSetupVarietiesAndLobbyWanderScenario.cs |  18 +-
 ...eamsSixtyFootVistaAndZeroTwistQAVerification.cs |  72 ++--
 ...etupLobbyWanderCratesAnd6PSyncQAVerification.cs |   2 +-
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |   3 +
 .../_Project/Editor/QuestProjectConfigurator.cs    |  69 ++--
 unity/Assets/_Project/Scenes/MainGameplay.unity    |   2 +-
 .../Scripts/Testing/ChaosArtifactWatchdog.cs       | 146 +++----
 .../Scripts/XR/LobbyMirrorCalibrationStation.cs    |   4 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |   8 +-
 .../XR/MRRoomBoundaryMeshBuilder.BreachCutouts.cs  |  97 +++++
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        | 153 ++------
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     | 419 +++++++++++++++++----
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs | 287 ++++++++------
 16 files changed, 889 insertions(+), 498 deletions(-)
```

