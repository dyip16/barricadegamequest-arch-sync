# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-22T10:44:05-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `61f6b89f11a0ccfda37415030096a6f87ba1c674`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M unity/Assets/Settings/Mobile_RPAsset.asset
 M unity/Assets/Settings/UniversalRenderPipelineGlobalSettings.asset
 M unity/ProjectSettings/ProjectSettings.asset
```

## Last 20 Commits (Newest First)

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

### `c509de0` — chore(backlog): consolidate bl-121..bl-137 into 8 file-aligned todo turns to minimize token & recompile overhead
- **Commit SHA:** `c509de0318cb5058ce105e2cd3316513c31a2ac2`
- **Timestamp:** `2026-12-22T09:22:23-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 94 ++++++++++++++++++++++---------------------------
 1 file changed, 42 insertions(+), 52 deletions(-)
```

### `55f552b` — feat(qa): MT-133 BGQ Beta Tester autonomous MR playspace chaos fuzzing bot & defect audit
- **Commit SHA:** `55f552bb42f6db3420c424708c9ee81975401d79`
- **Timestamp:** `2026-12-22T09:06:47-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MR_BETA_TEST_FINDINGS.md                      |  26 +
 docs/project-state.json                            |   4 +-
 .../Editor/MT133MRPlayspaceChaosBetaTester.cs      | 731 +++++++++++++++++++++
 .../Editor/MT133MRPlayspaceChaosBetaTester.cs.meta |   2 +
 4 files changed, 761 insertions(+), 2 deletions(-)
```

### `18c5106` — feat(xr): MT-132 MR Setup zero-occlusion suspension & origin-anchored boot gaze-recenter watchdog
- **Commit SHA:** `18c5106169a700ba562b126e212a79c0f04f7e00`
- **Timestamp:** `2026-12-22T09:02:46-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 ...etupZeroOcclusionAndBootOriginQAVerification.cs | 189 +++++++++++++++++++++
 ...eroOcclusionAndBootOriginQAVerification.cs.meta |   2 +
 .../Gameplay/SessionLaunchGateController.cs        | 115 ++++++++++++-
 .../Scripts/XR/MRSpaceSetupWizardController.cs     |  47 ++++-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |  29 +++-
 6 files changed, 373 insertions(+), 13 deletions(-)
```

### `0750e11` — feat(xr): MT-131 Camera Offset aimPose world transform, single active laser & local rig glove culling
- **Commit SHA:** `0750e116c799e65f3b60551ff57ebff07f443305`
- **Timestamp:** `2026-12-22T08:57:55-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 ...1SingleLaserAndFloatingHandFixQAVerification.cs | 237 +++++++++++++++++++++
 ...leLaserAndFloatingHandFixQAVerification.cs.meta |   2 +
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      |  45 +++-
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    |  83 +++++++-
 .../Scripts/XR/DevRoomVRPointerInteractor.cs       |  59 ++++-
 .../Scripts/XR/MRSpaceSetupWizardController.cs     |  88 ++++++--
 7 files changed, 473 insertions(+), 45 deletions(-)
```

### `119dcf1` — chore(backlog): prioritize bl-131..bl-133 single-laser/floating-hand fix, MR setup zero-occlusion/boot-origin fix & BGQ Beta Tester MR chaos audit
- **Commit SHA:** `119dcf13a9e979740c6b62ebe83293e821f1c892`
- **Timestamp:** `2026-12-22T08:49:44-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 38 ++++++++++++++++++++++++++++++++++----
 1 file changed, 34 insertions(+), 4 deletions(-)
```

### `36af0dd` — chore(backlog): add bl-130 dashboard restart/stop controls and unified app/dashboard version display
- **Commit SHA:** `36af0dd8d37e2a364e7a12befb6b702c8f82ced1`
- **Timestamp:** `2026-12-22T07:32:17-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 23 ++++++++++++-----------
 1 file changed, 12 insertions(+), 11 deletions(-)
```

### `a1f5fb5` — fix(devops): implement MT-129 dashboard Unity/ADB path resolution, pre-flight build log & atomic APK swap
- **Commit SHA:** `a1f5fb5401fdd8612fa4008447f5e355f2881fae`
- **Timestamp:** `2026-12-22T07:22:57-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   7 +-
 scripts/deploy-quests.ps1                          |  15 +-
 scripts/start-dashboard.ps1                        | 200 +++++++++++++--------
 .../_Project/Editor/QuestProjectConfigurator.cs    |  25 ++-
 4 files changed, 166 insertions(+), 81 deletions(-)
```

### `ddf6e9b` — chore(backlog): add bl-129 dashboard 1-click APK/PCVR build path & log fix before bl-119
- **Commit SHA:** `ddf6e9bd4215cd91d3c4a3b03b66785119339a9c`
- **Timestamp:** `2026-12-22T07:14:21-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 504 ++++++++++++++++++++++++------------------------
 1 file changed, 257 insertions(+), 247 deletions(-)
```

### `2c63fd5` — feat(ui): implement MT-120 half-size lowered inward-folded lobby pods, red [X] closeable controller help & host room-setup controls toggle
- **Commit SHA:** `2c63fd5978b1bc3e88df8f038a9ae65cdd98c7e3`
- **Timestamp:** `2026-12-22T07:02:03-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            | 568 +++++++++------------
 ...MT120LobbyPodErgonomicsAndHelpQAVerification.cs | 257 ++++++++++
 ...LobbyPodErgonomicsAndHelpQAVerification.cs.meta |   2 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    |   5 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 187 ++++++-
 .../Gameplay/SessionLaunchGateController.cs        |  44 +-
 .../Scripts/XR/MRSpaceSetupWizardController.cs     |  43 +-
 7 files changed, 760 insertions(+), 346 deletions(-)
```

### `58d4a76` — chore(backlog): seed bl-120..bl-128 playtest cosmetic/UX/belt/grip fixes before bl-119 Quest APK gate
- **Commit SHA:** `58d4a7676287be9a1081e90e2976c0da9f82361d`
- **Timestamp:** `2026-12-22T06:51:28-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 96 +++++++++++++++++++++++++++++++++++++++++++++++--
 1 file changed, 93 insertions(+), 3 deletions(-)
```

### `bfe45da` — feat(qa): MT-118 1-click Unity Editor Play Mode MR Space, Wrist-Dock & Dual-Hand/Finger-Laser simulator
- **Commit SHA:** `bfe45da0ff4ee7b3401f6f886a3867ac239e162a`
- **Timestamp:** `2026-12-22T00:12:39-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   2 +-
 .../Assets/_Project/Editor/EditorMRPlaytestMenu.cs |  72 ++
 .../_Project/Editor/EditorMRPlaytestMenu.cs.meta   |   2 +
 ...MT118EditorMRPlaytestSimulatorQAVerification.cs | 210 +++++
 ...EditorMRPlaytestSimulatorQAVerification.cs.meta |   2 +
 .../Scripts/Testing/EditorMRPlaytestSimulator.cs   | 984 +++++++++++++++++++++
 .../Testing/EditorMRPlaytestSimulator.cs.meta      |   2 +
 .../_Project/Scripts/XR/PlayspaceModeManager.cs    |   8 +-
 8 files changed, 1280 insertions(+), 2 deletions(-)
```

### `3114c66` — feat(xr): MT-117 45ft MetaHandTrackingAim/aimPose finger-pinch laser, sticky pinch-recoil magnetism & swept finger-poke
- **Commit SHA:** `3114c66b31209c7b74f37b1934d0a7b6ac63a4d9`
- **Timestamp:** `2026-12-22T00:02:10-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   7 +-
 .../XR/Settings/OpenXR Package Settings.asset      |   6 +-
 ...17FingerLaserAndPinchMagnetismQAVerification.cs | 231 ++++++++++++++
 ...gerLaserAndPinchMagnetismQAVerification.cs.meta |   2 +
 .../_Project/Editor/QuestProjectConfigurator.cs    |  19 +-
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    | 282 +++++++++++++++-
 .../Scripts/XR/DevRoomVRPointerInteractor.cs       | 355 +++++++++++++++++----
 .../Scripts/XR/MRSpaceSetupWizardController.cs     |  11 +-
 .../_Project/Scripts/XR/World3DPushButton.cs       |  67 +++-
 9 files changed, 908 insertions(+), 72 deletions(-)
```

### `9bfdf64` — feat(xr): MT-116 Passthrough precision (3.5ft ghost ribbon, 90deg snap, loop lock, Imperial tape & portal erase/slide)
- **Commit SHA:** `9bfdf64bff26abc3ee4aa981925373fd0ba93da4`
- **Timestamp:** `2026-12-21T23:58:08-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    7 +-
 .../MT116MRSnapTapeAndPortalEditQAVerification.cs  |  251 ++++
 ...16MRSnapTapeAndPortalEditQAVerification.cs.meta |    2 +
 .../Scripts/XR/MRSpaceSetupWizardController.cs     | 1333 +++++++++++++++++++-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |   33 +
 5 files changed, 1569 insertions(+), 57 deletions(-)
```

### `edf32da` — feat(xr): MT-115 Step 1 direct perimeter editing (erase corner/line, move/split, cell tabs & delete)
- **Commit SHA:** `edf32da39dcd4fdd093c94592f3e8ef964cb3f41`
- **Timestamp:** `2026-12-21T23:51:48-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   7 +-
 .../MT115MRPerimeterDirectEditQAVerification.cs    | 266 ++++++
 ...T115MRPerimeterDirectEditQAVerification.cs.meta |   2 +
 .../Scripts/XR/MRSpaceSetupWizardController.cs     | 971 ++++++++++++++++++++-
 4 files changed, 1224 insertions(+), 22 deletions(-)
```

### `579195d` — feat(xr): implement MT-114 non-destructive MR Wizard navigation, 20-step Undo/Redo & in-place saved room editing
- **Commit SHA:** `579195d9e2e5e07a33aa3cb031148e95c254ad55`
- **Timestamp:** `2026-12-21T23:45:45-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 ...14MRWizardNavigationAndHistoryQAVerification.cs | 245 ++++++++++
 ...izardNavigationAndHistoryQAVerification.cs.meta |   2 +
 .../Scripts/XR/MRSpaceSetupWizardController.cs     | 536 ++++++++++++++++++---
 4 files changed, 722 insertions(+), 65 deletions(-)
```

