# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-20T20:34:45-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `53ceed6e0270deb976599087bcd5fb4ab710767b`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M "unity/Assets/XR/Settings/OpenXR Package Settings.asset"
 M unity/Assets/_Project/Prefabs/NetworkPlayerRig.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Flaregun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_NailGun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Revolver.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Shotgun.prefab
 M unity/Assets/_Project/Scenes/DevRoom.unity
 M unity/Assets/_Project/Scenes/MainGameplay.unity
```

## Last 20 Commits (Newest First)

### `53ceed6` — feat(xr): MT-34 theatrical pre-lobby overhead spotlight, movement/teleport lock & smooth 1.8s widening Cabin reveal
- **Commit SHA:** `53ceed6e0270deb976599087bcd5fb4ab710767b`
- **Timestamp:** `2026-12-20T20:34:40-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |   6 +-
 .../Batch3LaunchGateAndRoomSchemaVerification.cs   |   8 +-
 ...atricalSpotlightAndCabinRevealQAVerification.cs | 276 ++++++++++++
 ...alSpotlightAndCabinRevealQAVerification.cs.meta |   2 +
 .../Editor/TitleCardAndRebrandQAVerification.cs    |  13 +-
 .../Gameplay/SessionLaunchGateController.cs        | 466 ++++++++++++++++++++-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |   4 +-
 .../_Project/Scripts/XR/VRDevRoomTeleporter.cs     |   7 +
 .../_Project/Scripts/XR/XRFloorHeightGuard.cs      | 127 +++---
 10 files changed, 828 insertions(+), 82 deletions(-)
```

### `b832d6f` — feat(gameplay): MT-33 universal barricade backing, zero-GC interior archway zombie breach/flank AI & shop doorway clearance
- **Commit SHA:** `b832d6f7ba48d78f5bb66213ddb3cac5a143ff82`
- **Timestamp:** `2026-12-20T20:26:38-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            | 522 ++++++++--------
 ...salBarricadeAndInteriorArchwayQAVerification.cs | 690 +++++++++++++++++++++
 ...rricadeAndInteriorArchwayQAVerification.cs.meta |   2 +
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   | 422 ++++++++++++-
 .../_Project/Scripts/Gameplay/NailableObject.cs    |  33 +-
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  | 142 ++++-
 .../Scripts/XR/ProceduralVRRoomGenerator.cs        | 203 +++++-
 8 files changed, 1680 insertions(+), 335 deletions(-)
```

### `4591d18` — chore(backlog): Seed-BL39-44 upsert MT-39..MT-44 modular Blender furniture rebuild ahead of MT-38
- **Commit SHA:** `4591d1811f5696a0845c772315ddf47e86b768e4`
- **Timestamp:** `2026-12-20T20:02:29-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 62 ++++++++++++++++++++++++++++++++++++++++++++++++-
 1 file changed, 61 insertions(+), 1 deletion(-)
```

### `28607f0` — feat(gameplay): MT-32 flush Full-VR/MR barricading and MR non-blocking FRAGILE caution (bl-32)
- **Commit SHA:** `28607f07b7770c26ebf30ffe2e57163e8d651c2c`
- **Timestamp:** `2026-12-20T19:59:17-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  10 +-
 .../Batch3LaunchGateAndRoomSchemaVerification.cs   |   9 +-
 .../Editor/HardeningBatchAQAVerification.cs        |  26 +-
 ...lushBarricadeAndFragileCautionQAVerification.cs | 336 +++++++++++++++++++++
 ...arricadeAndFragileCautionQAVerification.cs.meta |   2 +
 .../Gameplay/MainGameplayMatchController.cs        | 112 +++++--
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |  22 +-
 .../_Project/Scripts/XR/PlayspaceModeManager.cs    |   2 +
 .../Scripts/XR/ProceduralVRRoomGenerator.cs        |  14 +-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |  49 +--
 .../Assets/_Project/Scripts/XR/WindowSafetyZone.cs | 289 ++++++++++++++----
 11 files changed, 718 insertions(+), 153 deletions(-)
```

### `b932601` — feat(xr): MT-31 Full-VR interior lighting, front-face winding, ceiling shadow fix & generator wiring (bl-31)
- **Commit SHA:** `b93260124c5dbb90a39c996774b8af0fed1281e8`
- **Timestamp:** `2026-12-20T19:47:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |    10 +-
 .../MT31InteriorLightingAndWiringQAVerification.cs |   390 +
 ...InteriorLightingAndWiringQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    20 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 43346 +++++++++----------
 .../Scripts/Gameplay/BonusObjectiveManager.cs      |   141 +-
 .../Scripts/XR/ProceduralVRRoomGenerator.cs        |   246 +-
 7 files changed, 22437 insertions(+), 21718 deletions(-)
```

### `bd248a3` — chore(backlog): seed MT-31..MT-38 playtest upgrade cards (bl-31..bl-38)
- **Commit SHA:** `bd248a3f83503621b6bea2e1ad1d21d856ba5686`
- **Timestamp:** `2026-12-20T19:34:43-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 18020 +++++++++++++++++++++++-----------------------
 1 file changed, 8955 insertions(+), 9065 deletions(-)
```

### `8b53240` — Phase 8 TC-01/TC-02/RB-04/RB-05: 3D Board to Death MR Title Card, 360-deg black boot void, Lobby Hero sign & Layers 1-2 rebrand (QA Gate TC-RB05 28/28 PASS)
- **Commit SHA:** `8b5324004a0c8aae52c598ed0352217922791e29`
- **Timestamp:** `2026-12-20T18:49:01-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/blender/titlecard_board_to_death_mr.blend      |     3 +
 .../SPECIAL-TitleCard_BoardToDeathMR.png           |     3 +
 art/scripts/build_titlecard_board_to_death_mr.py   |   801 +
 dashboard/index.html                               |    10 +-
 .../SPECIAL-TitleCard_BoardToDeathMR.png           |     3 +
 docs/MASTER_GDD.md                                 |    12 +-
 docs/project-state.json                            |   123 +-
 scripts/capture-quest-soak-telemetry.ps1           |     6 +-
 scripts/deploy-quests.ps1                          |    36 +-
 scripts/sync-gemini-spec.ps1                       |    10 +
 .../Art/Materials/Mat_TitleCard_BonnetPink.mat     |    68 +
 .../Materials/Mat_TitleCard_BonnetPink.mat.meta    |     8 +
 .../Art/Materials/Mat_TitleCard_DiaperWhite.mat    |    68 +
 .../Materials/Mat_TitleCard_DiaperWhite.mat.meta   |     8 +
 .../Art/Materials/Mat_TitleCard_EyeWhite.mat       |    68 +
 .../Art/Materials/Mat_TitleCard_EyeWhite.mat.meta  |     8 +
 .../Art/Materials/Mat_TitleCard_InkDark.mat        |    68 +
 .../Art/Materials/Mat_TitleCard_InkDark.mat.meta   |     8 +
 .../Art/Materials/Mat_TitleCard_LightningGlow.mat  |   104 +
 .../Materials/Mat_TitleCard_LightningGlow.mat.meta |     8 +
 .../Art/Materials/Mat_TitleCard_NeonAmber.mat      |   104 +
 .../Art/Materials/Mat_TitleCard_NeonAmber.mat.meta |     8 +
 .../Art/Materials/Mat_TitleCard_NeonGreen.mat      |   104 +
 .../Art/Materials/Mat_TitleCard_NeonGreen.mat.meta |     8 +
 .../Art/Materials/Mat_TitleCard_NeonMagenta.mat    |   104 +
 .../Materials/Mat_TitleCard_NeonMagenta.mat.meta   |     8 +
 .../Art/Materials/Mat_TitleCard_RecessDark.mat     |    68 +
 .../Materials/Mat_TitleCard_RecessDark.mat.meta    |     8 +
 .../Art/Materials/Mat_TitleCard_RopeWood.mat       |    68 +
 .../Art/Materials/Mat_TitleCard_RopeWood.mat.meta  |     8 +
 .../Art/Materials/Mat_TitleCard_SlimeGreen.mat     |    68 +
 .../Materials/Mat_TitleCard_SlimeGreen.mat.meta    |     8 +
 .../Art/Materials/Mat_TitleCard_SquirtsSkin.mat    |    68 +
 .../Materials/Mat_TitleCard_SquirtsSkin.mat.meta   |     8 +
 .../Art/Materials/Mat_TitleCard_SquirtsSpot.mat    |    68 +
 .../Materials/Mat_TitleCard_SquirtsSpot.mat.meta   |     8 +
 .../Art/Materials/Mat_TitleCard_SteelMetal.mat     |    68 +
 .../Materials/Mat_TitleCard_SteelMetal.mat.meta    |     8 +
 .../Art/Materials/Mat_TitleCard_WoodDark.mat       |    68 +
 .../Art/Materials/Mat_TitleCard_WoodDark.mat.meta  |     8 +
 .../Art/Materials/Mat_TitleCard_WoodWarm.mat       |    68 +
 .../Art/Materials/Mat_TitleCard_WoodWarm.mat.meta  |     8 +
 .../Art/Models/UI/titlecard_board_to_death_mr.fbx  |     3 +
 .../Models/UI/titlecard_board_to_death_mr.fbx.meta |   111 +
 .../Batch3LaunchGateAndRoomSchemaVerification.cs   |    18 +-
 .../Assets/_Project/Editor/DevRoomSceneBuilder.cs  |    14 +-
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    22 +-
 .../_Project/Editor/QuestProjectConfigurator.cs    |     6 +-
 .../Editor/TitleCardAndRebrandQAVerification.cs    |   210 +
 .../TitleCardAndRebrandQAVerification.cs.meta      |     2 +
 .../_Project/Editor/TitleCardPrefabBuilder.cs      |   237 +
 .../_Project/Editor/TitleCardPrefabBuilder.cs.meta |     2 +
 .../Editor/ValveIndexProjectConfigurator.cs        |    13 +-
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   364 +-
 unity/Assets/_Project/Prefabs/UI.meta              |     8 +
 .../UI/SPECIAL_TitleCard_BoardToDeathMR.prefab     |   120 +
 .../SPECIAL_TitleCard_BoardToDeathMR.prefab.meta   |     7 +
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |   168 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |   178 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |   162 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |   110 +-
 unity/Assets/_Project/Scenes/DevRoom.unity         | 85516 ++++++++++---------
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 43307 +++++-----
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      |     2 +-
 .../Gameplay/LobbyInteractivePanelsController.cs   |     2 +-
 .../Gameplay/SessionLaunchGateController.cs        |   315 +-
 .../Scripts/Gameplay/TitleCardIdleAnimator.cs      |   178 +
 .../Scripts/Gameplay/TitleCardIdleAnimator.cs.meta |     2 +
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |    82 +-
 unity/ProjectSettings/ProjectSettings.asset        |     6 +-
 70 files changed, 69049 insertions(+), 64483 deletions(-)
```

### `e70b1ee` — Phase 8 RB-03: re-verify MT-23 6/6 PASS & lock Honest-Gate bl-24/p7-2 bindings in project-state.json
- **Commit SHA:** `e70b1ee830987684ab98693791091b310c09ddb0`
- **Timestamp:** `2026-12-20T18:22:47-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 110 ++++++++++++++++++++++++------------------------
 1 file changed, 55 insertions(+), 55 deletions(-)
```

### `0872dc3` — Phase 8 RB-03: bind bl-24 (MT-24), p7-2 & post-build MT-23 6/6 PASS to live soak gate
- **Commit SHA:** `0872dc3c9b005d619de571ac9230ec192c0699c9`
- **Timestamp:** `2026-12-20T18:17:18-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md      |  7 ++++---
 docs/project-state.json | 19 +++++++++++++------
 2 files changed, 17 insertions(+), 9 deletions(-)
```

### `ebd630a` — Phase 8 RB-01/RB-02: Quest 3 ARM64 APK + Valve Index PCVR release packaging & OpenXR MetaQuestFeature fix
- **Commit SHA:** `ebd630a6787e078b433f70ba8b3e36bfcede862a`
- **Timestamp:** `2026-12-20T18:14:21-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     7 +-
 docs/project-state.json                            | 17686 ++++++++++---------
 .../XR/Settings/OpenXR Package Settings.asset      |     2 +-
 .../_Project/Editor/QuestProjectConfigurator.cs    |    14 +-
 4 files changed, 8965 insertions(+), 8744 deletions(-)
```

### `eced341` — Phase 7 Batch H (HB-H1..HB-H5): Multi-room Full-VR complex, doorway graph AI, exterior head blackout & wall-mounted Game Over leaderboard
- **Commit SHA:** `eced341f470647c7d19b2d3e0a009721b75ae8ab`
- **Timestamp:** `2026-12-20T17:49:04-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     6 +-
 docs/project-state.json                            | 17662 ++++---
 .../Editor/HardeningBatchDQAVerification.cs        |     2 +-
 .../Editor/HardeningBatchHQAVerification.cs        |   734 +
 .../Editor/HardeningBatchHQAVerification.cs.meta   |     2 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 48121 ++++++++++---------
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   127 +-
 .../_Project/Scripts/Audio/BGMusicManager.cs       |    13 +-
 .../Audio/EnvironmentAcousticsController.cs        |    23 +-
 .../Scripts/Gameplay/BonusObjectiveManager.cs      |    98 +
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      |  1226 +-
 .../_Project/Scripts/Gameplay/LobbyHubManager.cs   |    17 +-
 .../Gameplay/MainGameplayMatchController.cs        |   143 +-
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |    80 +
 .../Scripts/Gameplay/VirtualFurnitureSpawner.cs    |    74 +-
 .../_Project/Scripts/Gameplay/WaveManager.cs       |   104 +-
 .../_Project/Scripts/XR/HeadClipFadeBlocker.cs     |   172 +-
 .../Scripts/XR/ProceduralVRRoomGenerator.cs        |  1970 +-
 .../_Project/Scripts/XR/VRDevRoomTeleporter.cs     |    50 +-
 .../_Project/Scripts/XR/XRFloorHeightGuard.cs      |    20 +-
 20 files changed, 36971 insertions(+), 33673 deletions(-)
```

### `7b61dfa` — Batch G.2 (HB-G8..HB-G9): Worn Squirts face proxy, dormant floor brain, skill-shot FF absorption & rip/whack (QA Gate HG3 50/50 PASS)
- **Commit SHA:** `7b61dfaa87a1873d1486adf8266ee539c90bb653`
- **Timestamp:** `2026-12-20T16:45:33-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     3 +-
 docs/project-state.json                            |    18 +-
 .../Editor/HardeningBatchGQAVerification.cs        |   347 +-
 .../_Project/Editor/MT14ZombieVerification.cs      |    27 +-
 .../Editor/MT23ArchitectureAndPerformanceGuard.cs  |    18 +-
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   364 +-
 .../Prefabs/Weapons/Weapon_FireExtinguisher.prefab |     2 +
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |   122 +-
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |     2 +
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |   180 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |   216 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |   168 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 44832 +++++++++----------
 .../_Project/Scripts/AI/SquirtsWornFaceProxy.cs    |   479 +
 .../Scripts/AI/SquirtsWornFaceProxy.cs.meta        |     2 +
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   345 +-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |    83 +-
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      |   119 +
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |   124 +-
 19 files changed, 24407 insertions(+), 23044 deletions(-)
```

### `072bd26` — Batch G.1 (HB-G6..HB-G7): Boneworks critically damped PD grabbing, tactile haptics & unbounded Nail Gun empty-slot reroute (QA Gate HG2 35/35 PASS)
- **Commit SHA:** `072bd266d057d0ff662cd9f2cb6c3406307d379f`
- **Timestamp:** `2026-12-20T16:28:33-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     7 +-
 docs/project-state.json                            |    25 +-
 .../Editor/HardeningBatchGQAVerification.cs        |   294 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |     4 +
 .../Prefabs/Furniture/FURN_Armchair.prefab         |    23 +-
 .../_Project/Prefabs/Furniture/FURN_Bed.prefab     |    23 +-
 .../_Project/Prefabs/Furniture/FURN_Chair.prefab   |    23 +-
 .../Prefabs/Furniture/FURN_Dining_Table.prefab     |    23 +-
 .../_Project/Prefabs/Furniture/FURN_Dresser.prefab |    23 +-
 .../Prefabs/Furniture/FURN_Loveseat.prefab         |    23 +-
 .../_Project/Prefabs/Furniture/FURN_Shelf.prefab   |    23 +-
 .../Prefabs/Furniture/FURN_Side_Table.prefab       |    23 +-
 .../_Project/Prefabs/Furniture/Plank_Oak.prefab    |    23 +-
 .../_Project/Prefabs/Furniture/Plank_Pine.prefab   |    23 +-
 .../Prefabs/Furniture/Plank_Reinforced.prefab      |    23 +-
 .../Prefabs/Furniture/SPECIAL_Drop_Crate.prefab    |    23 +-
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   364 +-
 .../Prefabs/Weapons/Weapon_FireExtinguisher.prefab |    23 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |   147 +-
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |    23 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |   101 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |   137 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |   131 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 49264 +++++++++----------
 .../Scripts/Gameplay/MultiHandPhysicsGrab.cs       |   524 +-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |    32 +-
 .../Assets/_Project/Scripts/XR/VRHapticsManager.cs |   113 +-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     |    56 +-
 28 files changed, 26261 insertions(+), 25260 deletions(-)
```

### `b759e26` — Hardening Batch G (HB-G1..HB-G5): Left-holster Nail Gun auto-return, empty-only spheres, 19-joint finger poses, Squirts stereo vision block, 3x furniture HP & 1-hit held smash (QA Gate HG 34/34 PASS)
- **Commit SHA:** `b759e262c803f4e9d92208e1ee014474a6e752f6`
- **Timestamp:** `2026-12-20T16:09:04-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |    13 +-
 docs/project-state.json                            |    43 +-
 .../Data/Weapons/WeaponDef_Flashlight.asset        |     6 +-
 .../_Project/Data/Weapons/WeaponDef_NailGun.asset  |     4 +-
 .../_Project/Data/Weapons/WeaponDef_Pistol.asset   |     2 +-
 .../Editor/HardeningBatchCQAVerification.cs        |     4 +-
 .../Editor/HardeningBatchGQAVerification.cs        |   660 +
 .../Editor/HardeningBatchGQAVerification.cs.meta   |     2 +
 .../HardeningPlaytestBatchPQAVerification.cs       |     8 +-
 .../Editor/MT23ArchitectureAndPerformanceGuard.cs  |     5 +-
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    11 +-
 .../Editor/WeaponDefinitionAssetGenerator.cs       |    12 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |    15 +-
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   382 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |    90 +-
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |     6 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |   144 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |   116 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |   162 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |     2 +
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |     2 +
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |     2 +
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |     2 +
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |     2 +
 unity/Assets/_Project/Scenes/DevRoom.unity         | 79822 +++++++++----------
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 46771 ++++++-----
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   203 +-
 .../_Project/Scripts/Gameplay/BreakablePart.cs     |    28 +-
 .../Gameplay/MainGameplayMatchController.cs        |    67 +-
 .../Scripts/Gameplay/ModularBreakableFurniture.cs  |   296 +-
 .../Scripts/Gameplay/Weapons/VRHolsterableItem.cs  |    27 +-
 .../Scripts/Gameplay/Weapons/WeaponDefinitionSO.cs |    15 +-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |   125 +-
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |   833 +-
 .../_Project/Scripts/XR/VRStereoScreenOverlay.cs   |    24 +-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     |   109 +-
 .../_Project/Scripts/XR/VRWeaponGripProfile.cs     |   110 +-
 37 files changed, 65983 insertions(+), 64142 deletions(-)
```

### `7d5e683` — Hardening Batch F (HB-F1..HB-F3): 3x plank HP, 0.5x zombie cadence, 5.5%/wave spawn curve, zero-GC exterior tree avoidance & QA Gate HF (4/4 PASS)
- **Commit SHA:** `7d5e68377dd9c2bb7b5b81bea30a061fc8505819`
- **Timestamp:** `2026-12-20T15:44:11-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |    13 +-
 docs/project-state.json                            | 17453 ++++++++++---------
 .../Editor/HardeningBatchFQAVerification.cs        |   570 +
 .../Editor/HardeningBatchFQAVerification.cs.meta   |     2 +
 .../_Project/Editor/MT14ZombieVerification.cs      |     8 +-
 .../Editor/MT23ArchitectureAndPerformanceGuard.cs  |     8 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |     6 +-
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |     6 +-
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |     6 +-
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |     6 +-
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |     6 +-
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |   217 +-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   407 +-
 .../_Project/Scripts/Core/GameTunablesConfig.cs    |    12 +-
 .../Gameplay/MainGameplayMatchController.cs        |    36 +-
 .../_Project/Scripts/Gameplay/NailableObject.cs    |    59 +-
 16 files changed, 10160 insertions(+), 8655 deletions(-)
```

### `72a73c2` — Hardening Batch E (HB-E1..HB-E2): Final UI/fireplace/plank/nail/hand-pass/limp Foley hooks & 139/139 zero-orphan SFX audit (QA Gate HE 4/4 suites PASS)
- **Commit SHA:** `72a73c20c85edcdfac69e046f015931a1e2e4fd7`
- **Timestamp:** `2026-12-20T14:44:24-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            |    20 +-
 .../Editor/HardeningBatchEQAVerification.cs        |   390 +
 .../Editor/HardeningBatchEQAVerification.cs.meta   |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    13 +
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   364 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |    96 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |   120 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |    92 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |   132 +-
 unity/Assets/_Project/Scenes/DevRoom.unity         | 89568 +++++++++----------
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 48554 +++++-----
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |    15 +
 .../Scripts/Gameplay/LobbyFloorTransition.cs       |     2 +
 .../_Project/Scripts/Gameplay/NailableObject.cs    |    54 +-
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |     1 +
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |    74 +
 .../_Project/Scripts/XR/World3DPushButton.cs       |    75 +-
 18 files changed, 70156 insertions(+), 69417 deletions(-)
```

### `7d102aa` — Hardening Batch D (HB-D0..HB-D2): Game Over VIP Radio, 3D VR keyboard, zero-alloc wrist HUD, disconnect cleanup & MR pod sub-tabs (QA Gate HD 8/8 suites PASS)
- **Commit SHA:** `7d102aa89741b086d8c5a93d1985e5087abdbedd`
- **Timestamp:** `2026-12-20T14:27:48-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/previews/audio/Zombie Game Over.wav      |     3 +
 docs/MASTER_GDD.md                                 |     7 +-
 docs/project-state.json                            |    17 +-
 .../_Project/Audio/Music/Zombie Game Over.wav      |     3 +
 .../_Project/Audio/Music/Zombie Game Over.wav.meta |    23 +
 .../Editor/HardeningBatchDQAVerification.cs        |   565 +
 .../Editor/HardeningBatchDQAVerification.cs.meta   |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    37 +-
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   364 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |   198 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |    74 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |   156 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |   156 +-
 unity/Assets/_Project/Scenes/DevRoom.unity         | 84747 ++++++++++---------
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 50142 +++++------
 .../_Project/Scripts/Audio/BGMusicManager.cs       |    62 +-
 .../_Project/Scripts/Audio/ComicAudioManager.cs    |    11 +-
 .../Scripts/Audio/VIPRadioPlaybackAnimator.cs      |   240 +
 .../Scripts/Audio/VIPRadioPlaybackAnimator.cs.meta |     2 +
 .../Scripts/Gameplay/ArcadeLeaderboardManager.cs   |    51 +
 .../Scripts/Gameplay/BonusObjectiveManager.cs      |    49 +-
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      |   823 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |   341 +-
 .../Gameplay/MainGameplayMatchController.cs        |   230 +-
 .../Scripts/Gameplay/ModularBreakableFurniture.cs  |     1 +
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |    32 +-
 .../Gameplay/SessionLaunchGateController.cs        |   136 +-
 .../_Project/Scripts/Gameplay/WaveManager.cs       |    80 +-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |    11 +
 .../Scripts/Gameplay/ZTokenStoreController.cs      |     1 +
 .../Scripts/Networking/DualModeNetworkManager.cs   |    70 +
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      |    24 +-
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |     4 +-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |     4 +
 .../_Project/Scripts/XR/VRLeftHandHealthRingHUD.cs |   251 +-
 35 files changed, 70688 insertions(+), 68229 deletions(-)
```

### `884efa0` — Hardening Batch C (HB-C1..HB-C4): MR Wizard laser/clamp, synced VR rooms, opposite-wall portals, co-op detached planks/Drop Crate/FireExtinguisher, 1x Z-Tokens, URP stereo text shader, Brutee helmet pool & audio hardening (QA Gate HC 7/7 PASS)
- **Commit SHA:** `884efa0429598a6cbb1fe9b2fe82dac0486d3baf`
- **Timestamp:** `2026-12-20T13:45:30-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            |    39 +-
 unity/Assets/DefaultNetworkPrefabs.asset           |    39 +-
 .../_Project/Art/Shaders/Occluded3DText.shader     |    69 +-
 .../_Project/Data/DefaultNetworkPrefabsList.asset  |     5 +
 .../Editor/HardeningBatchCQAVerification.cs        |   671 +
 .../Editor/HardeningBatchCQAVerification.cs.meta   |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    15 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |    91 +-
 .../Prefabs/Furniture/SPECIAL_Drop_Crate.prefab    |     4 +
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   364 +-
 .../Prefabs/Weapons/Weapon_FireExtinguisher.prefab |   500 +
 .../Weapons/Weapon_FireExtinguisher.prefab.meta    |     7 +
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |   118 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |   128 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |   112 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |   166 +-
 unity/Assets/_Project/Scenes/DevRoom.unity         | 76214 +++++++++----------
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 41961 +++++-----
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   159 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |   179 +-
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |    31 +-
 .../_Project/Scripts/Audio/AudioOcclusionProbe.cs  |    64 +-
 .../_Project/Scripts/Audio/ComicAudioManager.cs    |    37 +-
 .../Scripts/Core/StaticRegistryResetter.cs         |     3 +
 .../Scripts/Gameplay/FireExtinguisherTool.cs       |    61 +-
 .../_Project/Scripts/Gameplay/FlammableSurface.cs  |    17 +-
 .../Scripts/Gameplay/FurnitureDropCrate.cs         |   245 +-
 .../Scripts/Gameplay/LoosePartCapManager.cs        |   102 +-
 .../Gameplay/MainGameplayMatchController.cs        |   140 +-
 .../Scripts/Gameplay/ModularBreakableFurniture.cs  |   322 +-
 .../Scripts/Gameplay/SharedZTokenDistributor.cs    |    22 +-
 .../_Project/Scripts/Gameplay/WaveManager.cs       |   144 +-
 .../Scripts/XR/DevRoomVRPointerInteractor.cs       |     2 +
 .../Scripts/XR/MRSpaceSetupWizardController.cs     |   338 +-
 .../Scripts/XR/ProceduralVRRoomGenerator.cs        |    10 +-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |    15 +-
 37 files changed, 62544 insertions(+), 59853 deletions(-)
```

### `4cd3a06` — Complete Playtest Blocker Batch P (HB-P1..HB-P3) and pass QA Gate HP (6/6 suites)
- **Commit SHA:** `4cd3a0640a08feaeab4a2145b9f9b1ef142c1a91`
- **Timestamp:** `2026-12-20T13:11:17-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/previews/audio/brute_limp.wav            |     4 +-
 dashboard/previews/audio/brute_step.wav            |     4 +-
 dashboard/previews/audio/chair_snap.wav            |     4 +-
 dashboard/previews/audio/dresser_drawer_rattle.wav |     4 +-
 dashboard/previews/audio/event_gameover_sting.wav  |     4 +-
 .../previews/audio/foley/brute_limp__take2.wav     |     3 +
 .../previews/audio/foley/brute_step__take2.wav     |     3 +
 .../audio/foley/dresser_drawer_rattle__take1.wav   |     3 +
 .../audio/foley/event_gameover_sting__take1.wav    |     3 -
 .../audio/foley/grip_slip_release__take1.wav       |     3 +
 .../previews/audio/foley/mini_limp__take1.wav      |     3 +
 .../previews/audio/foley/mini_step__take2.wav      |     3 +
 .../audio/foley/radio_static_click__take1.wav      |     3 +
 .../previews/audio/foley/shambler_limp__take1.wav  |     3 +
 .../previews/audio/foley/shambler_step__take2.wav  |     3 +
 dashboard/previews/audio/grip_slip_release.wav     |     4 +-
 dashboard/previews/audio/mini_limp.wav             |     4 +-
 dashboard/previews/audio/mini_step.wav             |     4 +-
 dashboard/previews/audio/radio_static_click.wav    |     4 +-
 dashboard/previews/audio/screamer_step.wav         |     4 +-
 dashboard/previews/audio/shambler_limp.wav         |     4 +-
 dashboard/previews/audio/shambler_step.wav         |     4 +-
 dashboard/previews/audio/table_oak_snap.wav        |     4 +-
 docs/MASTER_GDD.md                                 |    19 +-
 docs/project-state.json                            |   332 +-
 music/Zombie Game Over.wav                         |     3 +
 sounds/assigned/brute_limp__take2__brutelimp.wav   |     3 +
 sounds/assigned/brute_step__take2__brutestep.wav   |     3 +
 ...dresser_drawer_rattle__take1__wardrobeshake.wav |     3 +
 ...ent_gameover_sting__take1__Zombie Game Over.wav |     3 -
 ...ip_release__take1__dragon-studio-pop-402324.mp3 |     3 +
 sounds/assigned/mini_limp__take1__minilimp.wav     |     3 +
 sounds/assigned/mini_step__take2__ministep.wav     |     3 +
 .../radio_static_click__take1__radiostatic.wav     |     3 +
 .../shambler_limp__take1__shamblerlimp.wav         |     3 +
 .../shambler_step__take2__shamblerstep.wav         |     3 +
 .../Audio/SFX/Events/event_gameover_sting.wav      |     4 +-
 .../_Project/Audio/SFX/Furniture/chair_snap.wav    |     4 +-
 .../Audio/SFX/Furniture/dresser_drawer_rattle.wav  |     4 +-
 .../Audio/SFX/Furniture/grip_slip_release.wav      |     4 +-
 .../Audio/SFX/Furniture/table_oak_snap.wav         |     4 +-
 .../_Project/Audio/SFX/Shop/radio_static_click.wav |     4 +-
 .../_Project/Audio/SFX/Zombies/brute_limp.wav      |     4 +-
 .../_Project/Audio/SFX/Zombies/brute_step.wav      |     4 +-
 .../_Project/Audio/SFX/Zombies/mini_limp.wav       |     4 +-
 .../_Project/Audio/SFX/Zombies/mini_step.wav       |     4 +-
 .../_Project/Audio/SFX/Zombies/screamer_step.wav   |     4 +-
 .../_Project/Audio/SFX/Zombies/shambler_limp.wav   |     4 +-
 .../_Project/Audio/SFX/Zombies/shambler_step.wav   |     4 +-
 .../HardeningPlaytestBatchPQAVerification.cs       |   746 +
 .../HardeningPlaytestBatchPQAVerification.cs.meta  |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    17 +
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |   165 +-
 .../Assets/_Project/Editor/XROriginSceneHelper.cs  |     6 +
 .../_Project/Prefabs/Furniture/Plank_Oak.prefab    |   188 +-
 .../_Project/Prefabs/Furniture/Plank_Pine.prefab   |   188 +-
 .../Prefabs/Furniture/Plank_Reinforced.prefab      |   184 +-
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   376 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |   118 +-
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |   356 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |   118 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |   157 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |   157 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |    26 +-
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |    26 +-
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |    26 +-
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |    24 +-
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |    26 +-
 unity/Assets/_Project/Scenes/DevRoom.unity         | 88010 ++++++++++---------
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 44208 +++++-----
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |    63 +-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   342 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |    34 +-
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |   122 +-
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  |     7 +
 .../Scripts/Core/VFXAndEntityPoolManager.cs        |     5 +
 .../Scripts/Gameplay/BarricadeGapAnalyzer.cs       |    50 +-
 .../Gameplay/MainGameplayMatchController.cs        |   391 +-
 .../Scripts/Gameplay/MultiHandPhysicsGrab.cs       |    95 +-
 .../_Project/Scripts/Gameplay/NailableObject.cs    |    90 +-
 .../Scripts/Gameplay/Weapons/VRHolsterableItem.cs  |    48 +-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |   142 +-
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      |    41 +-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |     8 +
 .../_Project/Scripts/XR/RoomPortalManager.cs       |    88 +-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |   171 +-
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |   143 +-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     |   140 +-
 .../_Project/Scripts/XR/VRWeaponGripProfile.cs     |    41 +-
 .../_Project/Scripts/XR/VRWeaponRecoilSpring.cs    |    44 +-
 90 files changed, 70473 insertions(+), 67234 deletions(-)
```

### `820d352` — feat(hardening-b): complete HB-B1..HB-B4 shop buttons/cash, NGO world-pose holster/planks, per-client health/Squirts latch & Lobby2 playlist (QA Gate HB PASS)
- **Commit SHA:** `820d352792387d1d38c8fd2708cc8feb516b94cc`
- **Timestamp:** `2026-12-20T10:08:02-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/previews/audio/Lobby2.mp3                |     3 +
 .../previews/audio/ai/zombie_helpless_wiggle.wav   |     4 +-
 dashboard/previews/audio/crate_drop_thud.wav       |     4 +-
 dashboard/previews/audio/event_gameover_sting.wav  |     4 +-
 .../previews/audio/event_ready_countdown_tick.wav  |     4 +-
 dashboard/previews/audio/flare_sizzle.wav          |     4 +-
 .../audio/foley/event_gameover_sting__take1.wav    |     3 +
 dashboard/previews/audio/furniture_drop_spawn.wav  |     4 +-
 .../previews/audio/mirror_calib_countdown_beep.wav |     4 +-
 dashboard/previews/audio/screamer_presence.wav     |     4 +-
 dashboard/previews/audio/table_thud.wav            |     4 +-
 dashboard/previews/audio/wood_crack.wav            |     4 +-
 .../previews/audio/zombie_helpless_wiggle.wav      |     4 +-
 dashboard/previews/audio/zombie_smoke_poof.wav     |     4 +-
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            |   133 +-
 music/Lobby2.mp3                                   |     3 +
 ...ent_gameover_sting__take1__Zombie Game Over.wav |     3 +
 unity/Assets/DefaultNetworkPrefabs.asset           |    15 +
 unity/Assets/_Project/Audio/Music/Lobby2.mp3       |     3 +
 unity/Assets/_Project/Audio/Music/Lobby2.mp3.meta  |    23 +
 .../Audio/SFX/Events/event_gameover_sting.wav      |     4 +-
 .../SFX/Events/event_ready_countdown_tick.wav      |     4 +-
 .../Audio/SFX/Furniture/crate_drop_thud.wav        |     4 +-
 .../Audio/SFX/Furniture/furniture_drop_spawn.wav   |     4 +-
 .../_Project/Audio/SFX/Furniture/table_thud.wav    |     4 +-
 .../_Project/Audio/SFX/Furniture/wood_crack.wav    |     4 +-
 .../Audio/SFX/UI/mirror_calib_countdown_beep.wav   |     4 +-
 .../_Project/Audio/SFX/Weapons/flare_sizzle.wav    |     4 +-
 .../Audio/SFX/Zombies/screamer_presence.wav        |     4 +-
 .../Audio/SFX/Zombies/zombie_helpless_wiggle.wav   |     4 +-
 .../Audio/SFX/Zombies/zombie_smoke_poof.wav        |     4 +-
 .../_Project/Data/DefaultNetworkPrefabsList.asset  |    15 +
 .../Editor/HardeningBatchBQAVerification.cs        |   758 +
 .../Editor/HardeningBatchBQAVerification.cs.meta   |     2 +
 .../Editor/MT17ShopAndGrabOwnershipVerification.cs |     8 +-
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    24 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |   134 +-
 .../Assets/_Project/Editor/XROriginSceneHelper.cs  |     6 +-
 .../Prefabs/Furniture/FURN_Armchair.prefab         |     2 +
 .../_Project/Prefabs/Furniture/FURN_Bed.prefab     |     2 +
 .../_Project/Prefabs/Furniture/FURN_Chair.prefab   |     2 +
 .../Prefabs/Furniture/FURN_Dining_Table.prefab     |     2 +
 .../_Project/Prefabs/Furniture/FURN_Dresser.prefab |     2 +
 .../Prefabs/Furniture/FURN_Loveseat.prefab         |     2 +
 .../_Project/Prefabs/Furniture/FURN_Shelf.prefab   |     2 +
 .../Prefabs/Furniture/FURN_Side_Table.prefab       |     2 +
 .../_Project/Prefabs/Furniture/Plank_Oak.prefab    |   283 +
 .../Prefabs/Furniture/Plank_Oak.prefab.meta        |     7 +
 .../_Project/Prefabs/Furniture/Plank_Pine.prefab   |   283 +
 .../Prefabs/Furniture/Plank_Pine.prefab.meta       |     7 +
 .../Prefabs/Furniture/Plank_Reinforced.prefab      |   261 +
 .../Prefabs/Furniture/Plank_Reinforced.prefab.meta |     7 +
 .../Prefabs/Furniture/SPECIAL_Drop_Crate.prefab    |     2 +
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   554 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |     6 +-
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |     6 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |     6 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |     6 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |     6 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |     4 +
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |     4 +
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |     4 +
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |     4 +
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |     4 +
 unity/Assets/_Project/Scenes/DevRoom.unity         | 93277 ++++++++++---------
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 39884 ++++----
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   277 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |     6 +-
 .../_Project/Scripts/Audio/BGMusicManager.cs       |   145 +-
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  |    26 +
 .../_Project/Scripts/Gameplay/FlammableSurface.cs  |   168 -
 .../Gameplay/MainGameplayMatchController.cs        |   139 +-
 .../Scripts/Gameplay/MultiHandPhysicsGrab.cs       |   181 +-
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |   528 +-
 .../Scripts/Gameplay/PinataHallucinationManager.cs |    12 +-
 .../_Project/Scripts/Gameplay/PlayerFireStatus.cs  |   188 +
 .../Scripts/Gameplay/PlayerFireStatus.cs.meta      |     2 +
 .../Scripts/Gameplay/PlayerHealthAndRevive.cs      |   186 +-
 .../_Project/Scripts/Gameplay/PopUpShopEconomy.cs  |   143 +-
 .../Scripts/Gameplay/Weapons/VRHolsterableItem.cs  |   146 +-
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      |   311 +-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |     9 +-
 .../_Project/Scripts/XR/VRLeftHandHealthRingHUD.cs |    13 +-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     |    19 +-
 85 files changed, 71037 insertions(+), 67319 deletions(-)
```

