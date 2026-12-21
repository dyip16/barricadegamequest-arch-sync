# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-21T11:44:25-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `502656634ae5af30a7a309687cfcf3b8e6e3aa1f`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M "unity/Assets/XR/Settings/OpenXR Package Settings.asset"
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_ceiling_wood.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_floor_planks.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_stone.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_trim_wood.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_wall_logs.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_wall_logs_dark.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_wrought_iron.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_vfx_flame_outer.mat
 M unity/Assets/_Project/Art/Materials/Mat_CabinPine_Foliage.mat
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Armchair.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Bed.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Chair.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Dining_Table.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Dresser.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Loveseat.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Shelf.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Side_Table.prefab
 M unity/Assets/_Project/Prefabs/Furniture/Plank_Oak.prefab
 M unity/Assets/_Project/Prefabs/Furniture/Plank_Pine.prefab
 M unity/Assets/_Project/Prefabs/Furniture/Plank_Reinforced.prefab
 M unity/Assets/_Project/Prefabs/Furniture/SPECIAL_Drop_Crate.prefab
 M unity/Assets/_Project/Prefabs/NetworkPlayerRig.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Flaregun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_NailGun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Revolver.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Shotgun.prefab
 M unity/Assets/_Project/Prefabs/Zombies/Zombie_Brutee.prefab
 M unity/Assets/_Project/Prefabs/Zombies/Zombie_Pinata.prefab
 M unity/Assets/_Project/Prefabs/Zombies/Zombie_Squirts.prefab
 M unity/Assets/_Project/Prefabs/Zombies/Zombie_Tracksuit.prefab
 M unity/Assets/_Project/Prefabs/Zombies/Zombie_Watercooler.prefab
 M unity/Assets/_Project/Resources/VIPRadioPlaylistConfig.asset
?? "dashboard/previews/audio/Department Store.mp3"
?? "dashboard/previews/audio/Undead Aisles.mp3"
?? dashboard/previews/audio/department_store.mp3
?? dashboard/previews/audio/undead_aisles.mp3
?? "music/Department Store.mp3"
?? "music/Undead Aisles.mp3"
?? unity/Assets/_Project/Art/Fonts.meta
?? unity/Assets/_Project/Art/Materials/Mat_CabinPine_Bark.mat
?? unity/Assets/_Project/Art/Materials/Mat_CabinPine_Bark.mat.meta
?? unity/Assets/_Project/Art/Textures/UI.meta
?? "unity/Assets/_Project/Audio/Music/Department Store.mp3"
?? "unity/Assets/_Project/Audio/Music/Department Store.mp3.meta"
?? "unity/Assets/_Project/Audio/Music/Undead Aisles.mp3"
?? "unity/Assets/_Project/Audio/Music/Undead Aisles.mp3.meta"
?? unity/Assets/_Project/Resources/Fonts.meta
```

## Last 20 Commits (Newest First)

### `5026566` — MT-71 (bl-71): Subtask grid overflow fix and 44/44 fast compressed 1024px GLB previews (Title Card, Pines, Official VR Controllers)
- **Commit SHA:** `502656634ae5af30a7a309687cfcf3b8e6e3aa1f`
- **Timestamp:** `2026-12-21T11:44:20-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/index.html                               |   3 +-
 dashboard/previews/models/asset-FURN-Armchair.glb  |   4 +-
 dashboard/previews/models/asset-FURN-Bed.glb       |   4 +-
 dashboard/previews/models/asset-FURN-Chair.glb     |   4 +-
 .../previews/models/asset-FURN-Dining_Table.glb    |   4 +-
 dashboard/previews/models/asset-FURN-Dresser.glb   |   4 +-
 dashboard/previews/models/asset-FURN-Loveseat.glb  |   4 +-
 dashboard/previews/models/asset-FURN-Shelf.glb     |   4 +-
 .../previews/models/asset-FURN-Side_Table.glb      |   4 +-
 dashboard/previews/models/asset-RANGED-Nailgun.glb |   4 +-
 .../models/asset-SPECIAL-Cabin_Fireplace.glb       |   4 +-
 .../asset-SPECIAL-TitleCard_BoardToDeathMR.glb     |   4 +-
 .../models/asset-UI-Controller_Quest3_Touch.glb    |   3 +
 .../models/asset-UI-Controller_Valve_Index.glb     |   3 +
 dashboard/previews/models/asset-ZOM-BRUTEE.glb     |   4 +-
 dashboard/previews/models/models-manifest.json     | 188 +++++++++++++++------
 dashboard/styles.css                               |   1 +
 docs/project-state.json                            |  80 ++++++++-
 scripts/export_dashboard_glbs.py                   |  41 +++--
 19 files changed, 281 insertions(+), 86 deletions(-)
```

### `535c998` — MT-70 (bl-70): Dashboard Music Manager automatic Scan music/ Directory API and UI sync
- **Commit SHA:** `535c998ce0b92420a7d9287ac8ba108a2f5bbef6`
- **Timestamp:** `2026-12-21T11:42:18-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js            |    92 +
 dashboard/index.html        |     4 +-
 dashboard/styles.css        |    51 +-
 docs/project-state.json     | 18494 +++++++++++++++++++++---------------------
 scripts/start-dashboard.ps1 |   330 +-
 5 files changed, 9818 insertions(+), 9153 deletions(-)
```

### `1e76343` — feat(MT-69): Custom BoardToDeath_Display & BoardToDeath_UI TrueType fonts + comic-outlined Occluded3DText (0 Arial fallbacks)
- **Commit SHA:** `1e7634344590bc7bb787c8b373aebf8bb1bb5110`
- **Timestamp:** `2026-12-21T11:38:29-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/generate_comic_horror_fonts.py         |   363 +
 docs/project-state.json                            |     8 +-
 .../_Project/Art/Fonts/BoardToDeath_Display.ttf    |   Bin 0 -> 12024 bytes
 .../Art/Fonts/BoardToDeath_Display.ttf.meta        |    21 +
 .../Assets/_Project/Art/Fonts/BoardToDeath_UI.ttf  |   Bin 0 -> 11848 bytes
 .../_Project/Art/Fonts/BoardToDeath_UI.ttf.meta    |    21 +
 .../Art/Materials/Mat_Occluded3DText_Display.mat   |    38 +
 .../Materials/Mat_Occluded3DText_Display.mat.meta  |     8 +
 .../Art/Materials/Mat_Occluded3DText_UI.mat        |    38 +
 .../Art/Materials/Mat_Occluded3DText_UI.mat.meta   |     8 +
 .../_Project/Art/Shaders/Occluded3DText.shader     |    35 +-
 .../MT69CustomComicHorrorFontsQAVerification.cs    |   221 +
 ...T69CustomComicHorrorFontsQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    94 +-
 .../Resources/Fonts/BoardToDeath_Display.ttf       |   Bin 0 -> 12024 bytes
 .../Resources/Fonts/BoardToDeath_Display.ttf.meta  |    21 +
 .../_Project/Resources/Fonts/BoardToDeath_UI.ttf   |   Bin 0 -> 11848 bytes
 .../Resources/Fonts/BoardToDeath_UI.ttf.meta       |    21 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 53558 +++++++++----------
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  |    79 +-
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      |     7 +-
 21 files changed, 27717 insertions(+), 26826 deletions(-)
```

### `249d744` — feat(MT-68): Official MIT WebXR Meta Quest 3 Touch Plus & Valve Index Knuckles 3D controller pairs + callout anchors
- **Commit SHA:** `249d74498c72579c4c7e3d270562f0e451c8738b`
- **Timestamp:** `2026-12-21T11:30:23-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/import_official_vr_controllers.py      |   339 +
 .../controllers/LICENSE_WEBXR_INPUT_PROFILES.md    |    31 +
 .../controllers/meta-quest-touch-plus_left.glb     |     3 +
 .../controllers/meta-quest-touch-plus_right.glb    |     3 +
 art/sources/controllers/valve-index_left.glb       |     3 +
 art/sources/controllers/valve-index_right.glb      |     3 +
 docs/project-state.json                            |     8 +-
 .../Materials/Mat_UI_Controller_Quest3Touch.mat    |    74 +
 .../Mat_UI_Controller_Quest3Touch.mat.meta         |     8 +
 .../Art/Materials/Mat_UI_Controller_ValveIndex.mat |    74 +
 .../Mat_UI_Controller_ValveIndex.mat.meta          |     8 +
 .../Art/Models/UI/controller_quest3_touch.fbx      |     4 +-
 .../Art/Models/UI/controller_quest3_touch.fbx.meta |    13 +-
 .../Models/UI/controller_valve_index_knuckles.fbx  |     4 +-
 .../UI/controller_valve_index_knuckles.fbx.meta    |    13 +-
 .../UI/tex_controller_quest3_touch_albedo.png      |     3 +
 .../UI/tex_controller_quest3_touch_albedo.png.meta |   130 +
 .../UI/tex_controller_valve_index_albedo.png       |     3 +
 .../UI/tex_controller_valve_index_albedo.png.meta  |   130 +
 .../MT68OfficialControllerMeshesQAVerification.cs  |   249 +
 ...8OfficialControllerMeshesQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    69 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 54668 +++++++++----------
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |     7 +-
 24 files changed, 28497 insertions(+), 27352 deletions(-)
```

### `a9f9c9c` — feat(MT-67): Die-cut 3D illustrated BOARD TO DEATH hero board (2048px + neon emission) & rope-swinging PART_MR_Badge
- **Commit SHA:** `a9f9c9c496181217e2bf840df733526f670ebfb1`
- **Timestamp:** `2026-12-21T11:24:50-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/blender/titlecard_board_to_death_mr.blend      |     4 +-
 art/scripts/build_illustrated_titlecard_3d.py      |   658 +
 docs/project-state.json                            |   502 +-
 .../Art/Materials/Mat_TitleCard_Illustrated.mat    |    74 +
 .../Materials/Mat_TitleCard_Illustrated.mat.meta   |     8 +
 .../Art/Models/UI/titlecard_board_to_death_mr.fbx  |     4 +-
 .../UI/tex_titlecard_board_to_death_mr.png         |     3 +
 .../UI/tex_titlecard_board_to_death_mr.png.meta    |   130 +
 .../tex_titlecard_board_to_death_mr_emission.png   |     3 +
 ...x_titlecard_board_to_death_mr_emission.png.meta |   130 +
 ...7IllustratedTitleCardAndRopeMRQAVerification.cs |   294 +
 ...stratedTitleCardAndRopeMRQAVerification.cs.meta |     2 +
 .../_Project/Editor/TitleCardPrefabBuilder.cs      |    96 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 47264 ++++++++++---------
 .../Scripts/Gameplay/TitleCardIdleAnimator.cs      |    44 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |    17 +
 16 files changed, 25432 insertions(+), 23801 deletions(-)
```

### `074c21e` — feat(MT-66): Pre-Lobby 3-Keylight isolated sign & Squirts rig (fades off on Lobby reveal/MR setup) + MT-66 GPU QA Gate 4/4 PASS
- **Commit SHA:** `074c21e181789db1c46de6991c080e476e7beeca`
- **Timestamp:** `2026-12-21T11:07:04-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |     8 +-
 ...atricalSpotlightAndCabinRevealQAVerification.cs |    46 +-
 ...PreLobbyThreeKeylightsAndPinesQAVerification.cs |   490 +
 ...bbyThreeKeylightsAndPinesQAVerification.cs.meta |     2 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 48812 +++++++++----------
 .../Gameplay/SessionLaunchGateController.cs        |   199 +
 6 files changed, 25137 insertions(+), 24420 deletions(-)
```

### `41ba45a` — chore(backlog): Upsert bl-66..bl-72 (3-keylight rig, die-cut Title Card, official VR controllers, comic fonts, music scanner, 44-GLB re-export, 13-shot screencaps)
- **Commit SHA:** `41ba45a7b771f31954004a244d2de5e747f4c251`
- **Timestamp:** `2026-12-21T10:25:36-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 78 +++++++++++++++++++++++++++++++++++--------------
 1 file changed, 56 insertions(+), 22 deletions(-)
```

### `0d1d0fb` — MT-68 (bl-68): Re-staged 13-shot 1920x1080 GPU visual proof screencap suite & zero-glitch verification
- **Commit SHA:** `0d1d0fb5d83202335217c2a0b1f3a6c0f3c7820f`
- **Timestamp:** `2026-12-21T10:22:58-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       | 513 ++++++++++++++++-----
 2 files changed, 397 insertions(+), 124 deletions(-)
```

### `e0737bb` — MT-67 (bl-67): Dashboard subtask grid select overflow fix & 1024px JPEG compressed <=450KB GLB 3D previews
- **Commit SHA:** `e0737bb73099191ae280bf1a92191ff99352f017`
- **Timestamp:** `2026-12-21T10:17:34-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../previews/models/asset-CHARM-Golden_Nail.glb    |   4 +-
 .../previews/models/asset-CHARM-Lucky_Dice.glb     |   4 +-
 .../previews/models/asset-CHARM-Mini_Skull.glb     |   4 +-
 .../previews/models/asset-COS-Funny_Glasses.glb    |   4 +-
 .../models/asset-COS-Hazard_Glove_Left.glb         |   4 +-
 dashboard/previews/models/asset-COS-Party_Hat.glb  |   4 +-
 dashboard/previews/models/asset-COS-Pirate_Hat.glb |   4 +-
 .../previews/models/asset-COS-Player_Cat_Ears.glb  |   4 +-
 .../previews/models/asset-COS-Player_Crown.glb     |   4 +-
 .../models/asset-COS-Tactical_Glove_Left.glb       |   4 +-
 .../models/asset-COS-Tactical_Toolbelt.glb         |   4 +-
 .../previews/models/asset-COS-Traffic_Cone.glb     |   4 +-
 dashboard/previews/models/asset-COS-Wristwatch.glb |   4 +-
 .../previews/models/asset-CURR-ZToken_Coin.glb     |   4 +-
 dashboard/previews/models/asset-FURN-Armchair.glb  |   4 +-
 dashboard/previews/models/asset-FURN-Bed.glb       |   4 +-
 dashboard/previews/models/asset-FURN-Chair.glb     |   4 +-
 .../previews/models/asset-FURN-Dining_Table.glb    |   4 +-
 dashboard/previews/models/asset-FURN-Dresser.glb   |   4 +-
 dashboard/previews/models/asset-FURN-Loveseat.glb  |   4 +-
 dashboard/previews/models/asset-FURN-Shelf.glb     |   4 +-
 .../previews/models/asset-FURN-Side_Table.glb      |   4 +-
 .../models/asset-HELD-Fire_Extinguisher.glb        |   4 +-
 .../previews/models/asset-HELD-Flashlight.glb      |   4 +-
 .../previews/models/asset-RANGED-Flaregun.glb      |   4 +-
 dashboard/previews/models/asset-RANGED-Nailgun.glb |   4 +-
 dashboard/previews/models/asset-RANGED-Pistol.glb  |   4 +-
 dashboard/previews/models/asset-RANGED-Shotgun.glb |   4 +-
 .../models/asset-SPECIAL-Cabin_Fireplace.glb       |   4 +-
 .../models/asset-SPECIAL-Cabin_Pine_Tree.glb       |   4 +-
 .../models/asset-SPECIAL-Cabin_Wall_Sconce.glb     |   4 +-
 .../previews/models/asset-SPECIAL-Drop_Crate.glb   |   4 +-
 .../previews/models/asset-SPECIAL-Fusebox.glb      |   4 +-
 .../previews/models/asset-SPECIAL-Popup_Shop.glb   |   4 +-
 .../previews/models/asset-SPECIAL-VIPRadio.glb     |   4 +-
 .../previews/models/asset-SPECIAL-Wall_Mount.glb   |   4 +-
 dashboard/previews/models/asset-ZOM-BRUTEE.glb     |   4 +-
 dashboard/previews/models/asset-ZOM-PINATA.glb     |   4 +-
 dashboard/previews/models/asset-ZOM-SQUIRTS.glb    |   4 +-
 dashboard/previews/models/asset-ZOM-TRACKSUIT.glb  |   4 +-
 .../previews/models/asset-ZOM-WATERCOOLER.glb      |   4 +-
 dashboard/previews/models/models-manifest.json     | 206 ++++++++++-----------
 dashboard/styles.css                               |  20 +-
 docs/project-state.json                            |  10 +-
 scripts/export_dashboard_glbs.py                   |  83 ++++++---
 45 files changed, 267 insertions(+), 216 deletions(-)
```

### `8bcc7fb` — MT-66 (bl-66): 4-tier conical Blender 5.3 cabin pines, Title Card MR badge clearance & front-lit Squirts spotlight
- **Commit SHA:** `8bcc7fb624a466cd4a461b64ebb9c0ff350de5d9`
- **Timestamp:** `2026-12-21T10:15:06-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/build_stylized_cabin_pine.py           |   185 +
 docs/project-state.json                            |     8 +-
 .../Art/Materials/Mat_CabinPine_Foliage.mat        |    68 +
 .../Art/Materials/Mat_CabinPine_Foliage.mat.meta   |     8 +
 .../Assets/_Project/Art/Models/cabin_pine_tree.fbx |     4 +-
 ...ConicalPinesAndTitleCardPolishQAVerification.cs |   410 +
 ...alPinesAndTitleCardPolishQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    62 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 51895 +++++++++----------
 .../Gameplay/SessionLaunchGateController.cs        |    23 +-
 10 files changed, 24955 insertions(+), 27710 deletions(-)
```

### `5979e2c` — MT-65 (bl-65): Non-blocking MR animated slash hazard box, corner FRAGILE badge & visible 3D radio TUNE buttons
- **Commit SHA:** `5979e2cbcb40155be6d3f1377ddb1281f8db65dd`
- **Timestamp:** `2026-12-21T10:03:44-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |     8 +-
 .../MT47ShopAndGameOverVIPRadioVerification.cs     |    24 +-
 ...MRHazardBoxAndVisibleRadioTuneQAVerification.cs |   447 +
 ...ardBoxAndVisibleRadioTuneQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |     3 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 54877 ++++++++++---------
 .../Scripts/Audio/VIPRadioInteractiveTuner.cs      |    58 +-
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  |    29 +
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |    11 +-
 .../Assets/_Project/Scripts/XR/WindowSafetyZone.cs |   269 +-
 .../_Project/Shaders/MRHazardWarningBox.shader     |   138 +
 .../Shaders/MRHazardWarningBox.shader.meta         |     9 +
 unity/ProjectSettings/GraphicsSettings.asset       |     1 +
 13 files changed, 28362 insertions(+), 27514 deletions(-)
```

### `3f405b7` — feat(xr): force glove updateWhenOffscreen, hide idle belt hover spheres & crisp toolbelt outline (bl-64 / MT-64)
- **Commit SHA:** `3f405b7528baf3fe193048797346986fe1f33636`
- **Timestamp:** `2026-12-21T09:54:19-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |     8 +-
 .../Materials/Mat_Cos_player_toolbelt_tactical.mat |     4 +-
 .../Art/Materials/Toolbelt_BrassBuckle.mat         |     4 +-
 .../Art/Materials/Toolbelt_HazardYellow.mat        |     4 +-
 .../_Project/Art/Materials/Toolbelt_Leather.mat    |     4 +-
 .../Art/Materials/Toolbelt_TacticalGrey.mat        |     4 +-
 ...4GloveBoundsAndBeltHoverPolishQAVerification.cs |   302 +
 ...eBoundsAndBeltHoverPolishQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    22 +
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   368 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 44858 ++++++++++---------
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |    35 +
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     |    36 +-
 13 files changed, 23004 insertions(+), 22647 deletions(-)
```

### `48e5e2b` — feat(ui): hide Lobby pods/stations outside Lobby phase & enforce project-wide Occluded3DText (bl-63 / MT-63)
- **Commit SHA:** `48e5e2bdcc8d5cd7841db8cff04ffabd55257124`
- **Timestamp:** `2026-12-21T09:49:42-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   532 +-
 .../Art/Materials/Mat_Occluded3DText_Default.mat   |    35 +
 .../Materials/Mat_Occluded3DText_Default.mat.meta  |     8 +
 .../MT63LobbyHideAndOccludedTextQAVerification.cs  |   294 +
 ...3LobbyHideAndOccludedTextQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    97 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 61965 ++++++++++---------
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  |    88 +-
 .../Gameplay/MainGameplayMatchController.cs        |   160 +-
 .../Gameplay/SessionLaunchGateController.cs        |    16 +
 .../_Project/Scripts/XR/World3DPushButton.cs       |     8 +-
 11 files changed, 31941 insertions(+), 31264 deletions(-)
```

### `20d2400` — chore(backlog): update bl-66 3-keylight Squirts rig & bl-68 Shot 01 verification
- **Commit SHA:** `20d2400dd4df8785294a6982e4ad0a33907cdbae`
- **Timestamp:** `2026-12-21T09:41:13-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 22 +++++++++++-----------
 1 file changed, 11 insertions(+), 11 deletions(-)
```

### `d2b86c4` — chore(backlog): seed bl-63..bl-68 visual audit fix tasks (MT-63..MT-68)
- **Commit SHA:** `d2b86c42d169fe89cd45d37b028287c79e0ce4a4`
- **Timestamp:** `2026-12-21T09:30:49-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 246 ++++++++----------------------------------------
 1 file changed, 39 insertions(+), 207 deletions(-)
```

### `1df4470` — MT-62 (bl-62): Add Upgrade Backlog multi-key sorting toolbar & pure derived-view comparators
- **Commit SHA:** `1df4470167899c227a7a71020b3336e9baf7f466`
- **Timestamp:** `2026-12-21T08:47:04-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js        | 253 +++++++++++++++++++++++++++++++++++++++++-------
 dashboard/index.html    |  29 +++++-
 dashboard/styles.css    |  48 +++++++++
 docs/project-state.json |   8 +-
 4 files changed, 300 insertions(+), 38 deletions(-)
```

### `f0f2462` — feat(dashboard): MT-61 3D hover spinning turntable pop-out & new-tab 3D inspector (viewer3d.html)
- **Commit SHA:** `f0f24622d5b4c72122a881abc9e163615ff61158`
- **Timestamp:** `2026-12-21T08:43:15-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js        | 340 +++++++++++++++++++++++++++++++-
 dashboard/index.html    |  17 ++
 dashboard/styles.css    | 118 +++++++++++
 dashboard/viewer3d.html | 426 ++++++++++++++++++++++++++++++++++++++++
 dashboard/viewer3d.js   | 512 ++++++++++++++++++++++++++++++++++++++++++++++++
 docs/project-state.json |   8 +-
 6 files changed, 1409 insertions(+), 12 deletions(-)
```

### `a406389` — feat(dashboard): MT-60 Blender 5.3 textured GLB exporter, offline Three.js bundle & GLB MIME support
- **Commit SHA:** `a406389e695b5e950f775ab41c320b67d94e3201`
- **Timestamp:** `2026-12-21T08:39:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../previews/models/asset-CHARM-Golden_Nail.glb    |    3 +
 .../previews/models/asset-CHARM-Lucky_Dice.glb     |    3 +
 .../previews/models/asset-CHARM-Mini_Skull.glb     |    3 +
 .../previews/models/asset-COS-Funny_Glasses.glb    |    3 +
 .../models/asset-COS-Hazard_Glove_Left.glb         |    3 +
 dashboard/previews/models/asset-COS-Party_Hat.glb  |    3 +
 dashboard/previews/models/asset-COS-Pirate_Hat.glb |    3 +
 .../previews/models/asset-COS-Player_Cat_Ears.glb  |    3 +
 .../previews/models/asset-COS-Player_Crown.glb     |    3 +
 .../models/asset-COS-Tactical_Glove_Left.glb       |    3 +
 .../models/asset-COS-Tactical_Toolbelt.glb         |    3 +
 .../previews/models/asset-COS-Traffic_Cone.glb     |    3 +
 dashboard/previews/models/asset-COS-Wristwatch.glb |    3 +
 .../previews/models/asset-CURR-ZToken_Coin.glb     |    3 +
 dashboard/previews/models/asset-FURN-Armchair.glb  |    3 +
 dashboard/previews/models/asset-FURN-Bed.glb       |    3 +
 dashboard/previews/models/asset-FURN-Chair.glb     |    3 +
 .../previews/models/asset-FURN-Dining_Table.glb    |    3 +
 dashboard/previews/models/asset-FURN-Dresser.glb   |    3 +
 dashboard/previews/models/asset-FURN-Loveseat.glb  |    3 +
 dashboard/previews/models/asset-FURN-Shelf.glb     |    3 +
 .../previews/models/asset-FURN-Side_Table.glb      |    3 +
 .../models/asset-HELD-Fire_Extinguisher.glb        |    3 +
 .../previews/models/asset-HELD-Flashlight.glb      |    3 +
 .../previews/models/asset-RANGED-Flaregun.glb      |    3 +
 dashboard/previews/models/asset-RANGED-Nailgun.glb |    3 +
 dashboard/previews/models/asset-RANGED-Pistol.glb  |    3 +
 dashboard/previews/models/asset-RANGED-Shotgun.glb |    3 +
 .../models/asset-SPECIAL-Cabin_Fireplace.glb       |    3 +
 .../models/asset-SPECIAL-Cabin_Pine_Tree.glb       |    3 +
 .../models/asset-SPECIAL-Cabin_Wall_Sconce.glb     |    3 +
 .../previews/models/asset-SPECIAL-Drop_Crate.glb   |    3 +
 .../previews/models/asset-SPECIAL-Fusebox.glb      |    3 +
 .../previews/models/asset-SPECIAL-Popup_Shop.glb   |    3 +
 .../asset-SPECIAL-TitleCard_BoardToDeathMR.glb     |    3 +
 .../previews/models/asset-SPECIAL-VIPRadio.glb     |    3 +
 .../previews/models/asset-SPECIAL-Wall_Mount.glb   |    3 +
 dashboard/previews/models/asset-ZOM-BRUTEE.glb     |    3 +
 dashboard/previews/models/asset-ZOM-PINATA.glb     |    3 +
 dashboard/previews/models/asset-ZOM-SQUIRTS.glb    |    3 +
 dashboard/previews/models/asset-ZOM-TRACKSUIT.glb  |    3 +
 .../previews/models/asset-ZOM-WATERCOOLER.glb      |    3 +
 dashboard/previews/models/models-manifest.json     | 2014 +++++++++
 dashboard/vendor/three/BufferGeometryUtils.js      | 1373 ++++++
 dashboard/vendor/three/GLTFLoader.js               | 4727 ++++++++++++++++++++
 dashboard/vendor/three/OrbitControls.js            | 1523 +++++++
 dashboard/vendor/three/three.module.min.js         |    6 +
 docs/project-state.json                            |  194 +-
 scripts/export_dashboard_glbs.py                   |  381 ++
 scripts/start-dashboard.ps1                        |   12 +
 50 files changed, 10281 insertions(+), 75 deletions(-)
```

### `7c3f801` — chore(backlog): seed bl-60..bl-62 (MT-60 GLB exporter, MT-61 3D hover/tab viewer, MT-62 backlog sort)
- **Commit SHA:** `7c3f8010449a8af1cad59f3c43aac59126be33b1`
- **Timestamp:** `2026-12-21T08:35:36-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 32 +++++++++++++++++++++++++++++++-
 1 file changed, 31 insertions(+), 1 deletion(-)
```

### `ddb0f0f` — MT-59 (bl-59): Automated 13-shot 1920x1080 GPU visual proof screencap suite & MANIFEST verification
- **Commit SHA:** `ddb0f0f65007e4b64e5e237e4de2cc5aa9898ca3`
- **Timestamp:** `2026-12-21T08:33:38-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 scripts/capture-qa-screencaps.ps1                  |  50 ++
 .../Editor/MT59VisualProofScreencapRunner.cs       | 676 +++++++++++++++++++++
 .../Editor/MT59VisualProofScreencapRunner.cs.meta  |   2 +
 4 files changed, 733 insertions(+), 3 deletions(-)
```

