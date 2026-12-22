# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-22T17:41:33-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `2a413e365738a21028dc06537d2802f42e0232af`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M unity/Assets/Settings/Mobile_RPAsset.asset
 M unity/Assets/Settings/UniversalRenderPipelineGlobalSettings.asset
 M "unity/Assets/XR/Settings/OpenXR Package Settings.asset"
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Flaregun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_NailGun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Revolver.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Shotgun.prefab
 M unity/ProjectSettings/ProjectSettings.asset
```

## Last 20 Commits (Newest First)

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

### `f92b747` — feat(xr): implement MT-146 MRNativeSpaceSetupController 3-choice native mesh flow & PassthroughDepthOccluder obstacle boxes
- **Commit SHA:** `f92b747bf60d2a0f5e6fa796afe0dd4c012602c3`
- **Timestamp:** `2026-12-22T16:36:47-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    7 +-
 ...tiveSpaceSetupAndOccluderBoxesQAVerification.cs |  186 +++
 ...paceSetupAndOccluderBoxesQAVerification.cs.meta |    2 +
 .../Gameplay/SessionLaunchGateController.cs        |   30 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     | 1221 ++++++++++++++++++++
 .../XR/MRNativeSpaceSetupController.cs.meta        |    2 +
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |  105 +-
 7 files changed, 1545 insertions(+), 8 deletions(-)
```

### `737b4d8` — feat(xr): implement MT-145 multi-room native Quest mesh extractor & chunked Host-to-Joiner shared mesh sync
- **Commit SHA:** `737b4d86bc13d274f3467e56ea510fe5ad4acfcd`
- **Timestamp:** `2026-12-22T16:27:20-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   7 +-
 ...ltiRoomNativeMeshAndSharedSyncQAVerification.cs | 214 +++++++
 ...omNativeMeshAndSharedSyncQAVerification.cs.meta |   2 +
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  | 677 ++++++++++++++++++++-
 .../Scripts/Testing/EditorMRPlaytestSimulator.cs   | 289 ++++++++-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     | 639 ++++++++++++++++++-
 .../_Project/Scripts/XR/RoomProfilePersistence.cs  |  24 +
 7 files changed, 1812 insertions(+), 40 deletions(-)
```

### `7f2d999` — chore(backlog): replace manual MR wizard with Spatial-Zombies Native Multi-Room Quest Mesh & Shared Joiner Mesh (bl-145..148)
- **Commit SHA:** `7f2d999865c55a949526e02a755c01c8cc77fe35`
- **Timestamp:** `2026-12-22T15:37:44-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 154 ++++++++++++++++++++++++++++++------------------
 1 file changed, 97 insertions(+), 57 deletions(-)
```

### `68cd206` — chore(backlog): seed bl-144 Chaos Audit Studio UI tab and align bl-125/bl-119 post-MT-130
- **Commit SHA:** `68cd206274c745fc173e0b33fd15780257adfdbe`
- **Timestamp:** `2026-12-22T15:01:17-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 18 ++++++++++++++----
 1 file changed, 14 insertions(+), 4 deletions(-)
```

### `d6789c9` — feat(devops): implement MT-130 dashboard server controls, guided Wi-Fi ADB wizard & app version sync
- **Commit SHA:** `d6789c99f0f17abaeb8ed740ad6303a67c02381a`
- **Timestamp:** `2026-12-22T14:49:09-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 156 ++++++++++++++++++--
 dashboard/index.html                               |  34 +++--
 docs/project-state.json                            |   8 +-
 scripts/start-dashboard.ps1                        | 159 +++++++++++++++++++++
 .../_Project/Editor/DashboardTunableWatcher.cs     | 124 ++++++++++++++++
 .../Gameplay/SessionLaunchGateController.cs        |  31 ++++
 6 files changed, 488 insertions(+), 24 deletions(-)
```

### `399c794` — chore(backlog): fold guided 1-click Wi-Fi ADB headset setup walkthrough into bl-130
- **Commit SHA:** `399c794c7c32ea21f9432ea9d4989dff7ae45a7e`
- **Timestamp:** `2026-12-22T13:23:26-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 6 +++---
 1 file changed, 3 insertions(+), 3 deletions(-)
```

### `a82b420` — chore(backlog): fold 1-click Pair/Reconnect Wi-Fi ADB Quest button into bl-130
- **Commit SHA:** `a82b420793be8d4c622c203e5eb9667a6e68fa7e`
- **Timestamp:** `2026-12-22T13:21:45-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 6 +++---
 1 file changed, 3 insertions(+), 3 deletions(-)
```

### `b2dcff4` — feat(ui): implement MT-142 live Imperial calibration gauge & Guest MR pod RE-ALIGN MR button
- **Commit SHA:** `b2dcff4a7d53f33349d59fff5e444530427071a1`
- **Timestamp:** `2026-12-22T13:04:45-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 ...2CalibrationGaugeAndPodRealignQAVerification.cs | 258 +++++++++++++++++++++
 ...brationGaugeAndPodRealignQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  97 +++++++-
 .../Gameplay/SessionLaunchGateController.cs        | 144 +++++++++++-
 5 files changed, 492 insertions(+), 17 deletions(-)
```

### `3f24723` — feat(xr): implement MT-141 multi-room wide-baseline calibration, local ARAnchors & controller ring beacon
- **Commit SHA:** `3f24723c3e278794219b2b16d7f49bae816a5fb8`
- **Timestamp:** `2026-12-22T11:36:36-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 .../MT141MultiRoomAnchorAndBeaconQAVerification.cs | 319 ++++++++++++++++++++
 ...1MultiRoomAnchorAndBeaconQAVerification.cs.meta |   2 +
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  | 330 +++++++++++++++++++++
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs | 262 +++++++++++++++-
 5 files changed, 905 insertions(+), 12 deletions(-)
```

### `10a8577` — chore(backlog): seed discrete playable MR tasks bl-140..143
- **Commit SHA:** `10a8577fb036901d507d168bb19be9bb63a06280`
- **Timestamp:** `2026-12-22T11:17:22-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 28 +++++++++++++++++++---------
 1 file changed, 19 insertions(+), 9 deletions(-)
```

### `4a94157` — feat(xr): implement MT-140 Meta OpenXR 2.1.1, BoundaryVisibilityFeature suppression, USE_ANCHOR_API & window-clipped ARMesh physics
- **Commit SHA:** `4a94157f9d1fe1694086eb60009b6a1ade922d72`
- **Timestamp:** `2026-12-22T11:12:25-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   7 +-
 .../XR/Settings/OpenXR Package Settings.asset      |   2 +-
 .../MT140MetaOpenXR211AndBoundaryQAVerification.cs | 214 +++++++++++++++++++
 ...0MetaOpenXR211AndBoundaryQAVerification.cs.meta |   2 +
 .../Editor/QuestAndroidManifestPostProcessor.cs    |   8 +
 .../_Project/Editor/QuestProjectConfigurator.cs    |   4 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     | 226 ++++++++++++++++++++-
 unity/Packages/manifest.json                       |   2 +-
 unity/Packages/packages-lock.json                  |   2 +-
 9 files changed, 458 insertions(+), 9 deletions(-)
```

### `352b7ff` — chore(backlog): seed bl-140..142 Meta OpenXR 2.1.1, guided multi-room calibration & MR real-world furniture/tool physics
- **Commit SHA:** `352b7ff549faed1c9f81207f20280c67b9a8b67a`
- **Timestamp:** `2026-12-22T11:08:18-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 526 +++++++++++++++++++++++++-----------------------
 1 file changed, 278 insertions(+), 248 deletions(-)
```

### `7620ce7` — feat(dashboard): restore all 93 deleted DONE backlog items & hide DONE by default with Show Done toggle
- **Commit SHA:** `7620ce7d47d108929b53abb2573f4b4df4c80142`
- **Timestamp:** `2026-12-22T10:50:03-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js        |   45 +-
 dashboard/index.html    |    4 +
 docs/project-state.json | 1062 ++++++++++++++++++++++++++++++++++++++++++++++-
 3 files changed, 1106 insertions(+), 5 deletions(-)
```

### `61f6b89` — feat(xr): implement MT-128 per-player torso-fitted toolbelts, unheld gear visibility, comic nametags & all-6-weapon vertex grip alignment
- **Commit SHA:** `61f6b89f11a0ccfda37415030096a6f87ba1c674`
- **Timestamp:** `2026-12-22T10:44:00-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   9 +-
 .../Data/Weapons/WeaponDef_FireExtinguisher.asset  |   2 +-
 .../_Project/Data/Weapons/WeaponDef_Flaregun.asset |   2 +-
 .../Data/Weapons/WeaponDef_Flashlight.asset        |   2 +-
 .../_Project/Data/Weapons/WeaponDef_NailGun.asset  |   2 +-
 .../_Project/Data/Weapons/WeaponDef_Pistol.asset   |   2 +-
 .../_Project/Data/Weapons/WeaponDef_Shotgun.asset  |   4 +-
 ...8PlayerToolbeltsAndWeaponGripsQAVerification.cs | 338 ++++++++++++++++++
 ...erToolbeltsAndWeaponGripsQAVerification.cs.meta |   2 +
 .../Editor/WeaponDefinitionAssetGenerator.cs       |  20 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |   6 +-
 .../Prefabs/Weapons/Weapon_FireExtinguisher.prefab |   2 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |  94 ++---
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |   2 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab | 184 +++++-----
 .../Prefabs/Weapons/Weapon_Revolver.prefab         | 160 ++++-----
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab | 118 +++----
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      | 385 ++++++++++++++++++++-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     | 100 +++++-
 19 files changed, 1109 insertions(+), 325 deletions(-)
```

### `8fac736` — chore(backlog): seed bl-138..bl-139 + upsert bl-130 10-min zero-token Chaos Audit Studio & fold WindowSafetyZone HBA2 fix into bl-123
- **Commit SHA:** `8fac7361b06d7d461a5fb1cf76904a19e5f82b4f`
- **Timestamp:** `2026-12-22T10:29:10-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 8 ++++----
 1 file changed, 4 insertions(+), 4 deletions(-)
```

### `2a79cf5` — chore(backlog): seed bl-138..bl-139 + upsert bl-130 10-min zero-token Chaos Audit Studio & fold WindowSafetyZone HBA2 fix into bl-123
- **Commit SHA:** `2a79cf5a189c2571e81167743abc5bce5ed046f0`
- **Timestamp:** `2026-12-22T10:27:40-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 36 ++++++++++++++++++++++++++++--------
 1 file changed, 28 insertions(+), 8 deletions(-)
```

### `32ac976` — feat(xr): implement MT-134 1-click Quest room scan import (ARPlane/BoundingBox/Mesh/Raycast Android) & physical trip-hazard laser blocking with amber 3D outline tracer
- **Commit SHA:** `32ac976b19a1fe2b822d30a71e4f735fc1bffe56`
- **Timestamp:** `2026-12-22T10:06:12-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MR_BETA_TEST_FINDINGS.md                      |   4 +-
 docs/project-state.json                            |   9 +-
 .../XR/Settings/OpenXR Package Settings.asset      |   8 +-
 ...T134QuestScanAndObstacleTracerQAVerification.cs | 280 +++++++++++
 ...uestScanAndObstacleTracerQAVerification.cs.meta |   2 +
 .../_Project/Editor/QuestProjectConfigurator.cs    |   7 +-
 .../Scripts/Testing/EditorMRPlaytestSimulator.cs   | 116 +++++
 .../Scripts/XR/MRSpaceSetupWizardController.cs     | 550 ++++++++++++++++++++-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     | 306 ++++++++++++
 9 files changed, 1271 insertions(+), 11 deletions(-)
```

### `aa10c41` — feat(xr): implement MT-121 controller-first MR wizard overhaul (12 in portal non-overlap, framed timber breach, wall-space difficulty, DOORS/PORTALS steppers, stick resize, A/X erase, B/Y cycle, auto-mirror SAVE & PLAY, closed-loop edge insert)
- **Commit SHA:** `aa10c41f60141f7329222016a8f503880416ca37`
- **Timestamp:** `2026-12-22T09:50:08-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MR_BETA_TEST_FINDINGS.md                      |  10 +-
 docs/project-state.json                            | 536 ++++++++--------
 .../Editor/MT121MRWizardOverhaulQAVerification.cs  | 341 ++++++++++
 .../MT121MRWizardOverhaulQAVerification.cs.meta    |   2 +
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    |  49 ++
 .../Scripts/XR/MRSpaceSetupWizardController.cs     | 708 ++++++++++++++++++---
 .../_Project/Scripts/XR/RoomPortalManager.cs       | 292 ++++++++-
 7 files changed, 1544 insertions(+), 394 deletions(-)
```

