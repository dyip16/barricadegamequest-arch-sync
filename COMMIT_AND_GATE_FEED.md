# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-21T10:17:41-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `e0737bb73099191ae280bf1a92191ff99352f017`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M "unity/Assets/XR/Settings/OpenXR Package Settings.asset"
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
?? unity/Assets/_Project/Art/Materials/Mat_CabinPine_Bark.mat
?? unity/Assets/_Project/Art/Materials/Mat_CabinPine_Bark.mat.meta
?? "unity/Assets/_Project/Audio/Music/Department Store.mp3"
?? "unity/Assets/_Project/Audio/Music/Department Store.mp3.meta"
?? "unity/Assets/_Project/Audio/Music/Undead Aisles.mp3"
?? "unity/Assets/_Project/Audio/Music/Undead Aisles.mp3.meta"
```

## Last 20 Commits (Newest First)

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

### `995b5ad` — MT-58 (bl-58): Game Over scoreboard proud wall-mount clearance (0.095m + collider clamp) & QA gate
- **Commit SHA:** `995b5ad2d528a2c40900ddc0934980f83830c218`
- **Timestamp:** `2026-12-21T08:26:12-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 .../Editor/HardeningBatchHQAVerification.cs        |   6 +-
 ...MT58GameOverBoardWallClearanceQAVerification.cs | 392 +++++++++++++++++++++
 ...ameOverBoardWallClearanceQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      |  89 ++++-
 5 files changed, 486 insertions(+), 11 deletions(-)
```

### `8545086` — MT-57 (bl-57): Pre-lobby theatrical spotlight blackout, Forward+ 3-arg cast shadows & GPU QA gate
- **Commit SHA:** `854508634c05975d03ff79d4b17d901a2a76c493`
- **Timestamp:** `2026-12-21T08:19:03-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 unity/Assets/Settings/Mobile_RPAsset.asset         |   4 +-
 ...atricalSpotlightAndCabinRevealQAVerification.cs |   6 +-
 .../Editor/MT51ProceduralShadowsQAVerification.cs  |  23 +-
 ...obbySpotlightShadowAndBlackoutQAVerification.cs | 326 +++++++++++++++++++++
 ...potlightShadowAndBlackoutQAVerification.cs.meta |   2 +
 .../Gameplay/SessionLaunchGateController.cs        | 101 ++++++-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |  72 +++--
 8 files changed, 496 insertions(+), 46 deletions(-)
```

### `7d83e45` — MT-56 (bl-56): Deterministic seeded 4-6 staged starter furniture across multi-room Full-VR & NGO server authority
- **Commit SHA:** `7d83e45ba36a0ffe1c47da0eab1cc4407b535e73`
- **Timestamp:** `2026-12-21T08:09:02-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  12 +-
 .../MT56StarterFurnitureStagingQAVerification.cs   | 366 +++++++++
 ...56StarterFurnitureStagingQAVerification.cs.meta |   2 +
 .../Gameplay/MainGameplayMatchController.cs        |  33 +-
 .../Scripts/Gameplay/VirtualFurnitureSpawner.cs    | 886 ++++++++++++++++++++-
 5 files changed, 1255 insertions(+), 44 deletions(-)
```

### `5e595ce` — MT-55 (bl-55): Flat loose floor starter planks, sill-free 4-sided window outlines & zero starter board drift
- **Commit SHA:** `5e595ce1b9a3764e4860c74303678514dfb102b6`
- **Timestamp:** `2026-12-21T08:01:22-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 ...55FlatPlanksAndSillFreeWindowsQAVerification.cs | 387 +++++++++++++++++++++
 ...tPlanksAndSillFreeWindowsQAVerification.cs.meta |   2 +
 .../Gameplay/MainGameplayMatchController.cs        |  65 +++-
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  |  27 +-
 .../Scripts/XR/ProceduralVRRoomGenerator.cs        |  23 +-
 6 files changed, 469 insertions(+), 43 deletions(-)
```

### `b707a06` — MT-54 (bl-54): Outer-hip sagittal-tangent waist holster alignment (barrels down, handles rearward, zero stomach poke)
- **Commit SHA:** `b707a061a6ad1e1cde12d2a87596aa72d9189bae`
- **Timestamp:** `2026-12-21T07:55:42-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |     9 +-
 .../MT54HolsterBackAlignmentQAVerification.cs      |   392 +
 .../MT54HolsterBackAlignmentQAVerification.cs.meta |     2 +
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |     2 +
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   680 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |    92 +-
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |     2 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |   100 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |   134 +-
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |   216 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 45458 +++++++++----------
 .../Scripts/Gameplay/Weapons/VRHolsterableItem.cs  |    42 +-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     |    51 +-
 13 files changed, 23813 insertions(+), 23367 deletions(-)
```

### `3996c1d` — feat(xr,weapons): MT-53 starter Nail Gun handle grip calibration and 5-finger glove wrap alignment
- **Commit SHA:** `3996c1d89030d4a0112ddc90f0bbde98da08fa08`
- **Timestamp:** `2026-12-21T07:48:23-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   6 +-
 .../_Project/Data/Weapons/WeaponDef_NailGun.asset  |   2 +-
 .../MT53NailGunGripAlignmentQAVerification.cs      | 263 +++++++++++++++++++++
 .../MT53NailGunGripAlignmentQAVerification.cs.meta |   2 +
 .../Editor/WeaponDefinitionAssetGenerator.cs       |  14 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |   2 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab | 122 +++++-----
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |  50 ++--
 8 files changed, 368 insertions(+), 93 deletions(-)
```

### `5e6c8a1` — feat(gameplay,art): MT-52 flush barricade nail collar pivot, outer-face snapping, and 3-hit hammer progression
- **Commit SHA:** `5e6c8a141fe55882a4cb9424c6b01f2c55d1ee7b`
- **Timestamp:** `2026-12-21T07:42:37-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   6 +-
 .../_Project/Editor/BarricadeNailAssetBuilder.cs   |  14 +-
 .../MT52FlushBarricadeNailsQAVerification.cs       | 267 +++++++++++++++++++++
 .../MT52FlushBarricadeNailsQAVerification.cs.meta  |   2 +
 unity/Assets/_Project/Prefabs/BarricadeNail.prefab |   6 +-
 .../Gameplay/MainGameplayMatchController.cs        |   4 +-
 .../_Project/Scripts/Gameplay/NailVisualPool.cs    |  13 +-
 .../_Project/Scripts/Gameplay/NailableObject.cs    | 137 ++++++++---
 8 files changed, 399 insertions(+), 50 deletions(-)
```

### `658b739` — feat(rendering,lighting): MT-51 procedural multi-room real-time cast shadows and GPU shadow QA gate
- **Commit SHA:** `658b7397b27c7527c08b122a973224972c495b63`
- **Timestamp:** `2026-12-21T07:35:58-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |     6 +-
 unity/Assets/Settings/Mobile_RPAsset.asset         |     2 +-
 unity/Assets/Settings/PC_RPAsset.asset             |     2 +-
 .../Editor/MT51ProceduralShadowsQAVerification.cs  |   372 +
 .../MT51ProceduralShadowsQAVerification.cs.meta    |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    14 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 51854 +++++++++----------
 .../Scripts/XR/ProceduralVRRoomGenerator.cs        |    20 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |    23 +-
 9 files changed, 26342 insertions(+), 25953 deletions(-)
```

