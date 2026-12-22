# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-22T07:14:26-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `ddf6e9bd4215cd91d3c4a3b03b66785119339a9c`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M unity/Assets/Settings/Mobile_RPAsset.asset
 M unity/Assets/Settings/UniversalRenderPipelineGlobalSettings.asset
 M "unity/Assets/XR/Settings/OpenXR Package Settings.asset"
 M unity/ProjectSettings/ProjectSettings.asset
```

## Last 20 Commits (Newest First)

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

### `822f1cc` — feat(xr): implement MT-113 two-handed MR room & portal setup with wrist poke, bimanual edge drag & live ghost framing
- **Commit SHA:** `822f1ccd7177d0a90530f80088341f84ceb7541b`
- **Timestamp:** `2026-12-21T23:41:27-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            | 496 ++++++-------
 .../MT113MRTwoHandedMappingQAVerification.cs       | 342 +++++++++
 .../MT113MRTwoHandedMappingQAVerification.cs.meta  |   2 +
 .../Scripts/XR/MRSpaceSetupWizardController.cs     | 787 ++++++++++++++++++++-
 4 files changed, 1358 insertions(+), 269 deletions(-)
```

### `089c0c5` — feat(xr): implement MT-112 MR zero-blackout walking & 3-mode non-blocking MR Wizard window
- **Commit SHA:** `089c0c528d8cba557b8860bd0ff070817f2af8fc`
- **Timestamp:** `2026-12-21T23:35:35-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 ...112MRZeroBlackoutAndPanelModesQAVerification.cs | 325 +++++++++++++++
 ...ZeroBlackoutAndPanelModesQAVerification.cs.meta |   2 +
 .../Gameplay/SessionLaunchGateController.cs        |  16 +-
 .../_Project/Scripts/XR/HeadClipFadeBlocker.cs     |  60 ++-
 .../Scripts/XR/MRSpaceSetupWizardController.cs     | 436 +++++++++++++++++++--
 .../_Project/Scripts/XR/XRFloorHeightGuard.cs      |  24 +-
 7 files changed, 825 insertions(+), 42 deletions(-)
```

### `2c26075` — chore(backlog): add bl-117 45ft finger-pinch laser magnetism, bl-118 Editor MR playtest simulator & bl-119 Quest APK gate
- **Commit SHA:** `2c260759b0c9db219545bf1ab1b288f5ff5bcdd0`
- **Timestamp:** `2026-12-21T23:24:51-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 26 +++++++++++++++++++++++---
 1 file changed, 23 insertions(+), 3 deletions(-)
```

### `3650335` — chore(backlog): seed bl-112..bl-117 MR Wizard zero-blackout, wrist dock, 2-hand mapping & direct perimeter/portal editing
- **Commit SHA:** `36503350b25a63be2cd4ada4cf15272ee41436e4`
- **Timestamp:** `2026-12-21T23:13:28-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 82 ++++++++++++++++++++++---------------------------
 1 file changed, 37 insertions(+), 45 deletions(-)
```

### `36918b3` — chore(release): mark bl-111 done after verified 15s crash-free Meta Quest 3S boot (PID 11943, 0 crashes)
- **Commit SHA:** `36918b39678674a4a22baeb81ecb3718219257b4`
- **Timestamp:** `2026-12-21T22:50:20-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 10 +++++-----
 1 file changed, 5 insertions(+), 5 deletions(-)
```

### `9f26438` — chore(state): update bl-111 in_progress (APK built & gates passed, awaiting Quest 3S ADB auth) & restore bl-106/bl-110 done
- **Commit SHA:** `9f26438f4aac93feed8f392e0dc83a1591a0cae6`
- **Timestamp:** `2026-12-21T22:48:41-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 32 ++++++++++++++++++++++++--------
 1 file changed, 24 insertions(+), 8 deletions(-)
```

### `7a8c2b9` — fix(quest): MT-111 extract PortalEntryAnchor.cs to clear embedded MonoScript, add tools:replace manifest fix & rebuild clean-cache Quest APK
- **Commit SHA:** `7a8c2b93759cee2ecc7a23d1eec8e3e130a09ae1`
- **Timestamp:** `2026-12-21T22:48:20-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../Editor/QuestAndroidManifestPostProcessor.cs    |  8 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 25 ++----
 .../_Project/Scripts/AI/PortalEntryAnchor.cs       | 97 ++++++++++++++++++++++
 .../_Project/Scripts/AI/PortalEntryAnchor.cs.meta  |  2 +
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   | 89 --------------------
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      |  2 +
 6 files changed, 113 insertions(+), 110 deletions(-)
```

### `dc55cc8` — feat(ui): MT-109 non-overlapping Wave HUD & DarkOak-framed Bonus Objective sub-banner slot
- **Commit SHA:** `dc55cc85ff615313565d55b30664a970da375e51`
- **Timestamp:** `2026-12-21T22:10:14-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   2 +-
 .../Editor/MT18BonusObjectivesVerification.cs      | 210 ++++++++++++++++++++-
 .../Scripts/Gameplay/BonusObjectiveManager.cs      | 130 ++++++++++---
 .../Gameplay/MainGameplayMatchController.cs        |  88 +++++++--
 .../Scripts/UI/DarkOakPlankFrameBuilder.cs         |   1 +
 5 files changed, 384 insertions(+), 47 deletions(-)
```

### `39a8af4` — feat(xr): MT-108 3-4 player compact MR room Pop-Up Shop OBB anti-crowding solver & adaptive stall scaling
- **Commit SHA:** `39a8af442b2276b80da2ae116303ad39b2df041f`
- **Timestamp:** `2026-12-21T22:03:41-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   2 +-
 .../Editor/MT17ShopAndGrabOwnershipVerification.cs | 251 +++++++++
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  | 105 +++-
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      |  20 +-
 .../Scripts/XR/MRPlayspaceStationPlanner.cs        | 601 ++++++++++++++++++++-
 5 files changed, 958 insertions(+), 21 deletions(-)
```

### `0a67381` — fix(rendering): MT-107 add stereo-safe SurfaceDecalAlpha shader and eliminate opaque white decal quads
- **Commit SHA:** `0a67381cd881f3807e7214618e277d16a6a6f3ad`
- **Timestamp:** `2026-12-21T21:55:16-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            | 449 +--------------------
 .../Art/Textures/Decals/decal_bullet_hole.png.meta |   2 +-
 .../Decals/decal_extinguisher_smudge.png.meta      |   2 +-
 .../Art/Textures/Decals/decal_fire_burn.png.meta   |   2 +-
 .../Textures/Decals/decal_flare_scorch.png.meta    |   2 +-
 .../Art/Textures/Decals/decal_nail_hole.png.meta   |   2 +-
 .../Textures/Decals/decal_pinata_jelly.png.meta    |   2 +-
 .../MT107SurfaceDecalTransparencyQAVerification.cs | 281 +++++++++++++
 ...7SurfaceDecalTransparencyQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/SurfaceDecalManager.cs        |  53 ++-
 .../_Project/Shaders/SurfaceDecalAlpha.shader      | 105 +++++
 .../_Project/Shaders/SurfaceDecalAlpha.shader.meta |  10 +
 unity/ProjectSettings/GraphicsSettings.asset       |   1 +
 13 files changed, 453 insertions(+), 460 deletions(-)
```

### `ccb8e17` — fix(networking): MT-106 keep pooled NetworkObject zombies at scene root to eliminate NGO SpawnStateException
- **Commit SHA:** `ccb8e17089d5d9a3bdc639787e22af3253599b0b`
- **Timestamp:** `2026-12-21T21:52:07-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            | 580 ++++++++++-----------
 .../MT16NetworkedWaveAndCombatVerification.cs      |  88 +++-
 .../MT22ObjectPoolingAndLightCapVerification.cs    |  31 +-
 .../Scripts/Core/VFXAndEntityPoolManager.cs        |  75 ++-
 .../Gameplay/MainGameplayMatchController.cs        |  10 +
 5 files changed, 452 insertions(+), 332 deletions(-)
```

### `0bd269a` — fix(quest): MT-110 resolve Quest 3S level0 serialization crash, harden IL2CPP stripping & link.xml, inject USE_SCENE manifest
- **Commit SHA:** `0bd269a2c5969f364fa6fab2ce5c1df5cd45eb45`
- **Timestamp:** `2026-12-21T21:40:19-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 .../MT110QuestLevel0SerializationQAVerification.cs | 449 +++++++++++++++++++++
 ...0QuestLevel0SerializationQAVerification.cs.meta |   2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |  11 +
 .../Editor/QuestAndroidManifestPostProcessor.cs    | 144 +++++++
 .../QuestAndroidManifestPostProcessor.cs.meta      |   2 +
 .../_Project/Editor/QuestProjectConfigurator.cs    |   6 +-
 unity/Assets/_Project/Scenes/DevRoom.unity         |   6 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 194 +--------
 .../_Project/Scripts/UI/Fredoka3DMeshText.cs       |  15 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |  41 +-
 unity/Assets/link.xml                              |  13 +
 unity/Assets/link.xml.meta                         |   7 +
 unity/ProjectSettings/ProjectSettings.asset        |   5 +-
 14 files changed, 706 insertions(+), 197 deletions(-)
```

