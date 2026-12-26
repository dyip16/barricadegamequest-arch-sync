# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-26T11:11:34-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `2ebbd2c8b6439468ffc0b51411445a388f6b689c`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
```

## Last 20 Commits (Newest First)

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

### `ff20f02` — docs(gdd): add Section 9.1 Rule 5 inline Markdown copy-box isolation
- **Commit SHA:** `ff20f02c452814521b30085916464b87687034f0`
- **Timestamp:** `2026-12-26T08:42:53-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md | 1 +
 1 file changed, 1 insertion(+)
```

### `71d0219` — chore(qa): mark bl-24 done after live 2-headset Quest 3S v0.9.134 deploy, meminfo & logcat pass
- **Commit SHA:** `71d0219d4afd11cb883b085c6081239c667cd095`
- **Timestamp:** `2026-12-26T08:40:43-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 12 ++++++------
 1 file changed, 6 insertions(+), 6 deletions(-)
```

### `963f06a` — chore(qa): record live 2-headset Quest 3S v0.9.134 deploy, meminfo & logcat telemetry on bl-24
- **Commit SHA:** `963f06ac00cff442440ab4d6f5578cf37af9c4ad`
- **Timestamp:** `2026-12-26T08:38:21-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 12 ++++++------
 1 file changed, 6 insertions(+), 6 deletions(-)
```

### `e189a7b` — chore(backlog): seed MT-194 glove visibility/palm alignment/ghost-skin calibration & MT-195 v0.9.135 APK
- **Commit SHA:** `e189a7bfd623cfa9f603a20fa1826109593a765d`
- **Timestamp:** `2026-12-26T08:30:00-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 38 ++++++++++++++++++++++++++++++++++++--
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 37 insertions(+), 3 deletions(-)
```

### `efa83fa` — feat(xr): MT-193 view-cone recenter hardening, pre-APK serialized asset audit & v0.9.134 release APK
- **Commit SHA:** `efa83fadbbd908b40869ef52f36d0ac75ce0401a`
- **Timestamp:** `2026-12-26T00:16:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  22 +-
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    |  16 +-
 .../MT172PureMRFullRegressionQAVerification.cs     |  15 +-
 ...T193ViewConeAndCleanReleaseAPKQAVerification.cs | 365 +++++++++++++++++++++
 ...iewConeAndCleanReleaseAPKQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 137 ++++++--
 .../Gameplay/SessionLaunchGateController.cs        |  40 ++-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |  43 ++-
 unity/ProjectSettings/ProjectSettings.asset        |   2 +-
 9 files changed, 578 insertions(+), 64 deletions(-)
```

### `c295542` — feat(xr): MT-192 unified World-Zero XROrigin inverse recenter, awaitable ARAnchor persistence & co-op invariance
- **Commit SHA:** `c295542dcf482de88d396f399c7a9f778c837bb4`
- **Timestamp:** `2026-12-25T23:56:40-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   4 +-
 docs/project-state.json                            |  16 +-
 .../MT161OriginResetRoomLockQAVerification.cs      |  44 +-
 ...setSavedRoomAndHostPodViewConeQAVerification.cs |  39 +-
 ...nifiedWorldZeroRecenterAndCoOpQAVerification.cs | 456 ++++++++++++++++++
 ...dWorldZeroRecenterAndCoOpQAVerification.cs.meta |   2 +
 .../_Project/Editor/QuestProjectConfigurator.cs    |  34 ++
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |  11 +-
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs | 515 +++++++++++++++++----
 .../_Project/Scripts/XR/XRFloorHeightGuard.cs      |  21 +-
 10 files changed, 1002 insertions(+), 140 deletions(-)
```

### `b1309cf` — feat(xr-editor): MT-191 idempotent scene/prefab builders, serialized XR refs & QA gate
- **Commit SHA:** `b1309cfb8820628174bc670ecec31a261935c174`
- **Timestamp:** `2026-12-25T23:48:19-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    16 +-
 ...empotentBuilderAndPrefabWiringQAVerification.cs |   275 +
 ...entBuilderAndPrefabWiringQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |   120 +-
 .../Assets/_Project/Editor/XROriginSceneHelper.cs  |     6 +
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   269 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 18648 ++++++++++---------
 7 files changed, 9920 insertions(+), 9416 deletions(-)
```

### `f0cd98b` — chore(backlog): seed bite-sized MT-191 builder hardening, MT-192 world-zero XROrigin recenter & MT-193 clean v0.9.134 APK
- **Commit SHA:** `f0cd98be23aaa485e69810caa67a07a2509d0c38`
- **Timestamp:** `2026-12-25T23:22:46-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 61 +++++++++++++++++++++++++++++++++++----
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 57 insertions(+), 6 deletions(-)
```

### `b208e14` — chore(arch-sync): mirror docs/MASTER_GDD.md to public architect sync repo
- **Commit SHA:** `b208e140859d147587685cbe548272ae0f529a3d`
- **Timestamp:** `2026-12-25T22:53:46-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 scripts/sync-gemini-spec.ps1 | 17 ++++++++++++++++-
 1 file changed, 16 insertions(+), 1 deletion(-)
```

### `10fbb14` — chore(arch-sync): add cross-script dependency & QA coverage index and GDD Gemini Architect contract
- **Commit SHA:** `10fbb14ee0d08777716f59ef544a6b8bc7f0e203`
- **Timestamp:** `2026-12-25T22:35:50-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md           |  49 ++-
 scripts/sync-gemini-spec.ps1 | 732 +++++++++++++++++++++++++++++++++++++++----
 2 files changed, 726 insertions(+), 55 deletions(-)
```

### `1e5a1f0` — feat(MT-190): true Meta-button origin reset, async local ARAnchor, live ARPlane registration & Host Pod 3.6ft view-cone recenter (v0.9.133)
- **Commit SHA:** `1e5a1f0229043a3e58ae7b13f75930d315cfaf3c`
- **Timestamp:** `2026-12-25T22:19:28-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  16 +-
 .../MT172PureMRFullRegressionQAVerification.cs     |   4 +-
 ...setSavedRoomAndHostPodViewConeQAVerification.cs | 167 ++++++++
 ...vedRoomAndHostPodViewConeQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  59 +++
 .../Gameplay/SessionLaunchGateController.cs        |  32 ++
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |  26 ++
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs | 418 ++++++++++++++++++++-
 unity/ProjectSettings/ProjectSettings.asset        |   2 +-
 9 files changed, 702 insertions(+), 24 deletions(-)
```

### `07b8e85` — feat(MT-189): pre-serialized OpenXR actions, non-destructive TrackedPoseDriver & XRNode/XRHand pose fallback
- **Commit SHA:** `07b8e850d7c8ffb489ba2eabaaec4f2c4676e7bf`
- **Timestamp:** `2026-12-25T22:15:03-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    16 +-
 ...enuHandTrackingAndPoseFallbackQAVerification.cs |   167 +
 ...ndTrackingAndPoseFallbackQAVerification.cs.meta |     2 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 19238 ++++++++++---------
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    |   195 +-
 5 files changed, 10191 insertions(+), 9427 deletions(-)
```

### `0020176` — chore(backlog): seed MT-189 main-menu hand tracking fix & MT-190 origin-reset saved-room + host-pod recenter
- **Commit SHA:** `00201768a4a2e63f7809d3ee88ca5487de081255`
- **Timestamp:** `2026-12-25T22:11:46-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 48 +++++++++++++++++++++++++++++++++------
 scripts/sync_backlog_to_phases.py |  2 +-
 2 files changed, 42 insertions(+), 8 deletions(-)
```

### `b908ab1` — feat(MT-186): smooth outlines, starburst muzzle, caustics, hit-flash, 5/5 limb mats, Resources cracks, 2x MSAA & v0.9.132 APK
- **Commit SHA:** `b908ab110e40b9aaa72d7a86789e07bcbd695d95`
- **Timestamp:** `2026-12-25T12:43:05-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/chaos-catalog.json                            |   2 +-
 docs/project-state.json                            |  24 +-
 unity/Assets/Settings/Mobile_RPAsset.asset         |   8 +-
 .../Editor/ChaosCombatPhysicsAndWaveScenarios.cs   |   3 +-
 .../MT172PureMRFullRegressionQAVerification.cs     |  27 +-
 ...MT186VisualPolishAndReleaseAPKQAVerification.cs | 281 +++++++++++++++++++++
 ...VisualPolishAndReleaseAPKQAVerification.cs.meta |   2 +
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |   2 +-
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |   2 +-
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |   2 +-
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |   2 +-
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |   2 +-
 unity/Assets/_Project/Resources/VFX.meta           |   8 +
 .../_Project/Resources/VFX/PlankCrackStage_1.png   |   3 +
 .../Resources/VFX/PlankCrackStage_1.png.meta       | 130 ++++++++++
 .../_Project/Resources/VFX/PlankCrackStage_2.png   |   3 +
 .../Resources/VFX/PlankCrackStage_2.png.meta       | 130 ++++++++++
 .../_Project/Resources/VFX/PlankCrackStage_3.png   |   3 +
 .../Resources/VFX/PlankCrackStage_3.png.meta       | 130 ++++++++++
 .../Scripts/AI/ZombiePhysicalHitController.cs      |  65 +++++
 .../Scripts/Gameplay/WoodDamageCrackVisualizer.cs  |  49 ++--
 .../_Project/Scripts/XR/VRWeaponRecoilSpring.cs    | 131 +++++++++-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |  43 +++-
 unity/ProjectSettings/ProjectSettings.asset        |   2 +-
 24 files changed, 983 insertions(+), 71 deletions(-)
```

