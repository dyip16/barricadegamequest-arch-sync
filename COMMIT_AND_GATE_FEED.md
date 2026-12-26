# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-26T16:21:04-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `3e767e498f7c29368c1b0876b1534d256d7e0782`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
```

## Last 20 Commits (Newest First)

### `3e767e4` — feat(ui): MT-208 3D mesh-surface button highlight dots & parallax-free cylinder callouts on Quest 3 Touch Plus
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

### `5fb8506` — feat(mt-207): enable BOUNDARYLESS_APP manifest, purge roomscale clamps & extract full multi-zone ARMesh union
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

### `5a396fd` — chore(backlog): seed MT-207 boundaryless whole-home MR, MT-208 3D Touch callouts & MT-209 v0.9.139 APK
- **Commit SHA:** `5a396fdeecc77b5adf1b5817e4596c767a60697a`
- **Timestamp:** `2026-12-26T15:24:02-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 59 ++++++++++++++++++++++++++++++++++++---
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 56 insertions(+), 5 deletions(-)
```

### `0bfa722` — release(mt-206): pass full MT-202..MT-205 regression, bump v0.9.138 & deploy Quest 3S APK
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

### `8c59e34` — feat(weapons): MT-205 ergonomic +18 deg neutral-wrist flashlight grip & pooled 3D flying nail projectile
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

### `43c780d` — feat(mt-204): slim window frames/mullions, 24.6 ft pine vista horizon & 4-sided outdoor zombie outskirts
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

### `96d3341` — fix(mt-203): object-space wood/iron panel grain & front-offset Touch Plus popup with Right callouts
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

### `3cd5668` — fix(mt-202): true boot black-void portal blackout & Edit-MR World-Zero coordinate lock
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

### `18d9e2a` — chore(backlog): seed MT-202..MT-206 playtest fixes (boot blackout, Edit-MR lock, panel grain, slim frames/4-side zombies, flashlight/nail projectile, v0.9.138)
- **Commit SHA:** `18d9e2a5f8e53acc6e94c737cbace97750974f2d`
- **Timestamp:** `2026-12-26T14:04:45-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 97 ++++++++++++++++++++++++++++++++++++---
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 92 insertions(+), 7 deletions(-)
```

### `4191ef1` — release(mt-201): bump v0.9.137, build clean-cache Quest APK & deploy to Quest 3S
- **Commit SHA:** `4191ef15c884bcb2d489d9e275481412fd247e9a`
- **Timestamp:** `2026-12-26T13:13:53-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                     | 9 +++++----
 unity/ProjectSettings/ProjectSettings.asset | 2 +-
 2 files changed, 6 insertions(+), 5 deletions(-)
```

### `7cc1320` — fix(mt-200): purge unmanaged ARAnchor dummies, gate stale XrSpace poses & verify Horizon OS native recenter
- **Commit SHA:** `7cc13205406522d8517cd61a88dad57b90eb6fb1`
- **Timestamp:** `2026-12-26T13:04:06-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  13 +-
 ...ResetBeltReattachAndDropBeaconQAVerification.cs |  36 +-
 ...rizonOSNativeTrackableRecenterQAVerification.cs | 389 +++++++++++++++++++++
 ...OSNativeTrackableRecenterQAVerification.cs.meta |   2 +
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs | 175 ++++++---
 5 files changed, 557 insertions(+), 58 deletions(-)
```

### `7f1fcf4` — chore(backlog): seed MT-200 Horizon OS native ARAnchor recenter fix & MT-201 v0.9.137 APK
- **Commit SHA:** `7f1fcf402a855c8861cddb86be26fb2c64113d7f`
- **Timestamp:** `2026-12-26T12:58:33-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 42 +++++++++++++++++++++++++++++++++++----
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 39 insertions(+), 5 deletions(-)
```

### `43155dc` — release(mt-199): serialize 0.34m holster snap radius, pass 9/9 Direct3D12 QA gates & build v0.9.136 APK
- **Commit SHA:** `43155dc332bc786ac38aacb331edd62214d8bfb2`
- **Timestamp:** `2026-12-26T12:42:59-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    11 +-
 .../MT172PureMRFullRegressionQAVerification.cs     |    14 +-
 ...T193ViewConeAndCleanReleaseAPKQAVerification.cs |    19 +-
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |     1 +
 .../Assets/_Project/Editor/XROriginSceneHelper.cs  |     1 +
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   336 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 18238 +++++++++----------
 unity/ProjectSettings/ProjectSettings.asset        |     2 +-
 8 files changed, 9323 insertions(+), 9299 deletions(-)
```

### `cd1bab4` — feat(mr): implement MT-198 direct Quest Mesh & Play flow, Occluded3DText fix, zero-seam Title Card, self-lit Touch popup & Host MAIN MENU
- **Commit SHA:** `cd1bab4b7ecc4bb3a8e63ac1f7cb5d2dc86bf1e9`
- **Timestamp:** `2026-12-26T11:23:48-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  13 +-
 .../Art/Materials/Mat_TitleCard_Illustrated.mat    |  14 +-
 .../_Project/Art/Shaders/Occluded3DText.shader     |  35 +-
 ...160PureMRAndMandatoryMetaSpaceQAVerification.cs |  11 +-
 ...tMeshUITextControlsAndMainMenuQAVerification.cs | 467 +++++++++++++++++++++
 ...UITextControlsAndMainMenuQAVerification.cs.meta |   2 +
 .../MT63LobbyHideAndOccludedTextQAVerification.cs  |  22 +-
 .../_Project/Editor/TitleCardPrefabBuilder.cs      |   5 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  86 +++-
 .../Gameplay/SessionLaunchGateController.cs        |  38 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |  39 +-
 11 files changed, 664 insertions(+), 68 deletions(-)
```

### `2ebbd2c` — feat(mr): implement MT-197 ceiling depth occluder, single 1/4-area host-pod crest & unified Y=0 exterior vista
- **Commit SHA:** `2ebbd2c8b6439468ffc0b51411445a388f6b689c`
- **Timestamp:** `2026-12-26T11:11:21-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   9 +-
 ...luderCompactCrestAndFloorVistaQAVerification.cs | 503 +++++++++++++++++++++
 ...CompactCrestAndFloorVistaQAVerification.cs.meta |   2 +
 ...7IllustratedTitleCardAndRopeMRQAVerification.cs |  26 +-
 .../Editor/TitleCardAndRebrandQAVerification.cs    |  38 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  40 +-
 .../Gameplay/SessionLaunchGateController.cs        |  77 +++-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |  95 +++-
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  | 126 ++++--
 .../_Project/Scripts/XR/RoomPortalManager.cs       |   8 +-
 10 files changed, 814 insertions(+), 110 deletions(-)
```

### `d42e72f` — feat(xr): MT-196 single-truth ARAnchor origin reset, visible waist belt lock, transferable weapons & glowing drop beacon
- **Commit SHA:** `d42e72fb95448d0f8267c5c00319b126fa819cb0`
- **Timestamp:** `2026-12-26T10:52:04-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  16 +-
 ...ResetBeltReattachAndDropBeaconQAVerification.cs | 595 +++++++++++++++++++++
 ...BeltReattachAndDropBeaconQAVerification.cs.meta |   2 +
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  | 121 +++++
 .../Scripts/Gameplay/FireExtinguisherTool.cs       |  75 +++
 .../Scripts/Gameplay/Weapons/VRHolsterableItem.cs  | 155 +++++-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |   3 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |   3 +
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |  93 ++--
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |  54 +-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     | 118 +++-
 11 files changed, 1146 insertions(+), 89 deletions(-)
```

### `fbf06fd` — chore(backlog): seed MT-196..MT-199 playtest fixes (visible belt lock, glowing drop sphere, ceiling/window vista, auto Quest Mesh & Play, v0.9.136)
- **Commit SHA:** `fbf06fd616731d60da0816dec2488e33718f8d2c`
- **Timestamp:** `2026-12-26T10:41:40-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 80 ++++++++++++++++++++++++++++++++++++---
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 75 insertions(+), 7 deletions(-)
```

### `ef60f3b` — chore(backlog): close bl-24 per user directive (15m LAN soak waived)
- **Commit SHA:** `ef60f3b36541f1e661b2b9e944afd0f6ec4b3835`
- **Timestamp:** `2026-12-26T09:45:25-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 16 ++++++++--------
 1 file changed, 8 insertions(+), 8 deletions(-)
```

### `4fefa8e` — release(mr): MT-195 post-glove Pure-MR regression sweep & clean-cache v0.9.135 Quest MR APK (bl-195)
- **Commit SHA:** `4fefa8ec8ce3388fe102a835257b9ff61b95224b`
- **Timestamp:** `2026-12-26T09:07:44-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            | 24 ++++++++++++----------
 ...T193ViewConeAndCleanReleaseAPKQAVerification.cs |  3 ++-
 unity/ProjectSettings/ProjectSettings.asset        |  2 +-
 3 files changed, 16 insertions(+), 13 deletions(-)
```

### `dec8dd0` — feat(xr,shader): MT-194 boot-void glove visibility, OpenXR palm/XRHand coaxial alignment & 45% Ghost-Skin calibration (bl-194)
- **Commit SHA:** `dec8dd0007d660dabdc469adea97e95ccb20b78a`
- **Timestamp:** `2026-12-26T08:55:46-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    16 +-
 .../Art/Materials/Mat_Cos_player_gloves_hazard.mat |    17 +-
 .../Materials/Mat_Cos_player_gloves_tactical.mat   |    17 +-
 .../Editor/GloveSkinningIsolationQAVerification.cs |    10 +-
 ...VoidVisibilityAndPalmAlignmentQAVerification.cs |   626 +
 ...isibilityAndPalmAlignmentQAVerification.cs.meta |     2 +
 .../Assets/_Project/Editor/XROriginSceneHelper.cs  |     7 +-
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   368 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 19533 ++++++++++---------
 .../Gameplay/SessionLaunchGateController.cs        |    10 +-
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      |    18 +-
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    |    71 +
 .../Scripts/XR/LobbyMirrorCalibrationStation.cs    |    62 +
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |   456 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |    14 +-
 15 files changed, 11238 insertions(+), 9989 deletions(-)
```

