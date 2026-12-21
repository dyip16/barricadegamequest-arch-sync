# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-20T22:50:57-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `d3e21a20c58238952f2bd1423d6b7a3acbf5e968`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
```

## Last 20 Commits (Newest First)

### `d3e21a2` — MT-46 (bl-46): Add interactive on-radio TUNE button and louder wide-radius Main Lobby VIP Radio
- **Commit SHA:** `d3e21a20c58238952f2bd1423d6b7a3acbf5e968`
- **Timestamp:** `2026-12-20T22:50:48-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            |     6 +-
 .../Editor/HardeningBatchBQAVerification.cs        |    39 +-
 .../MT19SpatialAudioAndOcclusionVerification.cs    |     2 +-
 .../MT46VIPRadioTunerAndLobbyAudioVerification.cs  |   349 +
 ...6VIPRadioTunerAndLobbyAudioVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    45 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 41561 ++++++++++---------
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |     2 +-
 .../_Project/Scripts/Audio/AudioOcclusionProbe.cs  |    78 +-
 .../_Project/Scripts/Audio/BGMusicManager.cs       |   356 +-
 .../Scripts/Audio/VIPRadioInteractiveTuner.cs      |   619 +
 .../Scripts/Audio/VIPRadioInteractiveTuner.cs.meta |     2 +
 .../Gameplay/InteractiveStationReactiveAnimator.cs |    14 +
 .../_Project/Scripts/Gameplay/WaveManager.cs       |    19 +
 15 files changed, 22292 insertions(+), 20803 deletions(-)
```

### `aff5856` — MT-45 (bl-45): Import A Zombie's Heart.mp3, build Dashboard Music Manager UI, and sync VIPRadioPlaylistConfig
- **Commit SHA:** `aff5856e93d391dc978032e43aa2fa2e8be3f918`
- **Timestamp:** `2026-12-20T22:40:02-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 438 +++++++++++++++
 dashboard/index.html                               | 215 +++++++
 dashboard/previews/audio/A Zombie's Heart.mp3      |   3 +
 dashboard/previews/audio/a_zombies_heart.mp3       |   3 +
 dashboard/previews/audio/zombie_game_over.wav      |   3 +
 dashboard/styles.css                               | 128 +++++
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            | 117 +++-
 music/A Zombie's Heart.mp3                         |   3 +
 scripts/start-dashboard.ps1                        |   3 +-
 .../_Project/Audio/Music/A Zombie's Heart.mp3      |   3 +
 .../_Project/Audio/Music/A Zombie's Heart.mp3.meta |  23 +
 .../_Project/Editor/DashboardTunableWatcher.cs     | 624 ++++++++++++++++++++-
 .../MT45MusicManagerAndPlaylistVerification.cs     | 214 +++++++
 ...MT45MusicManagerAndPlaylistVerification.cs.meta |   2 +
 .../Resources/VIPRadioPlaylistConfig.asset         |  60 ++
 .../Resources/VIPRadioPlaylistConfig.asset.meta    |   8 +
 .../Scripts/Audio/VIPRadioPlaylistConfig.cs        | 119 ++++
 .../Scripts/Audio/VIPRadioPlaylistConfig.cs.meta   |   2 +
 19 files changed, 1946 insertions(+), 23 deletions(-)
```

### `abc3496` — Seed-BL45-47: Insert VIP Radio playlist, Dashboard Music Manager & spatial radio backlog tasks (bl-45..bl-47) ahead of bl-38
- **Commit SHA:** `abc349665e9cddbaa60fb9bdb4f8aa5084f05427`
- **Timestamp:** `2026-12-20T22:31:43-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 32 +++++++++++++++++++++++++++++++-
 1 file changed, 31 insertions(+), 1 deletion(-)
```

### `3d4b10a` — MT-38: Cross-platform VR screenshot chord (Menu/Left Secondary+Trigger & F12), full regression & fresh Quest 3/PCVR release builds
- **Commit SHA:** `3d4b10a9f56bd39a01880cbf0b48ab4acb012396`
- **Timestamp:** `2026-12-20T22:30:10-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            |   638 +-
 .../MT38VRScreenshotAndReleaseQAVerification.cs    |   354 +
 ...T38VRScreenshotAndReleaseQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |     8 +-
 .../Assets/_Project/Editor/XROriginSceneHelper.cs  |     7 +-
 unity/Assets/_Project/Scenes/DevRoom.unity         | 94508 ++++++++++---------
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 50134 +++++-----
 .../Scripts/Core/StaticRegistryResetter.cs         |     1 +
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |     9 +-
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    |    22 +-
 .../Scripts/XR/VRScreenshotCaptureController.cs    |   427 +
 .../XR/VRScreenshotCaptureController.cs.meta       |     2 +
 13 files changed, 73494 insertions(+), 72619 deletions(-)
```

### `2d00780` — MT-44: Purge deprecated FURN Hunyuan assets, re-bake scenes & wire 18 Foley + secondary systems (13/13 PASS)
- **Commit SHA:** `2d00780fc7035e0e4bb5ae2e612869e012466ec8`
- **Timestamp:** `2026-12-20T22:00:26-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/references/FURN-Armchair.png                   |     3 -
 art/references/FURN-Bed.png                        |     3 -
 art/references/FURN-Chair.png                      |     3 -
 art/references/FURN-Dining_Table.png               |     3 -
 art/references/FURN-Dresser.png                    |     3 -
 art/references/FURN-Loveseat.png                   |     3 -
 art/references/FURN-Shelf.png                      |     3 -
 art/references/FURN-Side_Table.png                 |     3 -
 .../anims/dresser_breakable_DrawerRattle.webm      |   Bin 26202 -> 0 bytes
 dashboard/previews/references/FURN-Armchair.png    |     3 -
 dashboard/previews/references/FURN-Bed.png         |     3 -
 dashboard/previews/references/FURN-Chair.png       |     3 -
 .../previews/references/FURN-Dining_Table.png      |     3 -
 dashboard/previews/references/FURN-Dresser.png     |     3 -
 dashboard/previews/references/FURN-Loveseat.png    |     3 -
 dashboard/previews/references/FURN-Shelf.png       |     3 -
 dashboard/previews/references/FURN-Side_Table.png  |     3 -
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            |   119 +-
 .../_Project/Art/Materials/mat_furn_armchair.mat   |    60 -
 .../Art/Materials/mat_furn_armchair.mat.meta       |     8 -
 .../Assets/_Project/Art/Materials/mat_furn_bed.mat |    60 -
 .../_Project/Art/Materials/mat_furn_bed.mat.meta   |     8 -
 .../_Project/Art/Materials/mat_furn_chair.mat      |    60 -
 .../_Project/Art/Materials/mat_furn_chair.mat.meta |     8 -
 .../Art/Materials/mat_furn_dining_table.mat        |    60 -
 .../Art/Materials/mat_furn_dining_table.mat.meta   |     8 -
 .../_Project/Art/Materials/mat_furn_dresser.mat    |    60 -
 .../Art/Materials/mat_furn_dresser.mat.meta        |     8 -
 .../_Project/Art/Materials/mat_furn_loveseat.mat   |    60 -
 .../Art/Materials/mat_furn_loveseat.mat.meta       |     8 -
 .../_Project/Art/Materials/mat_furn_shelf.mat      |    60 -
 .../_Project/Art/Materials/mat_furn_shelf.mat.meta |     8 -
 .../_Project/Art/Materials/mat_furn_side_table.mat |    60 -
 .../Art/Materials/mat_furn_side_table.mat.meta     |     8 -
 .../Art/Textures/tex_furn_armchair_albedo.png      |     3 -
 .../Art/Textures/tex_furn_armchair_albedo.png.meta |    72 -
 .../_Project/Art/Textures/tex_furn_bed_albedo.png  |     3 -
 .../Art/Textures/tex_furn_bed_albedo.png.meta      |    72 -
 .../Art/Textures/tex_furn_chair_albedo.png         |     3 -
 .../Art/Textures/tex_furn_chair_albedo.png.meta    |    72 -
 .../Art/Textures/tex_furn_dining_table_albedo.png  |     3 -
 .../Textures/tex_furn_dining_table_albedo.png.meta |    72 -
 .../Art/Textures/tex_furn_dresser_albedo.png       |     3 -
 .../Art/Textures/tex_furn_dresser_albedo.png.meta  |    72 -
 .../Art/Textures/tex_furn_loveseat_albedo.png      |     3 -
 .../Art/Textures/tex_furn_loveseat_albedo.png.meta |    72 -
 .../Art/Textures/tex_furn_shelf_albedo.png         |     3 -
 .../Art/Textures/tex_furn_shelf_albedo.png.meta    |    72 -
 .../Art/Textures/tex_furn_side_table_albedo.png    |     3 -
 .../Textures/tex_furn_side_table_albedo.png.meta   |    72 -
 .../_Project/Editor/BarricadeNailAssetBuilder.cs   |     4 +-
 ...MT44CleanupAndSecondarySystemsQAVerification.cs |   380 +
 ...leanupAndSecondarySystemsQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    31 +
 unity/Assets/_Project/Prefabs/BarricadeNail.prefab |    19 -
 .../Prefabs/Furniture/FURN_Armchair.prefab         |     1 +
 .../_Project/Prefabs/Furniture/FURN_Bed.prefab     |     1 +
 .../_Project/Prefabs/Furniture/FURN_Chair.prefab   |     1 +
 .../Prefabs/Furniture/FURN_Dining_Table.prefab     |     1 +
 .../_Project/Prefabs/Furniture/FURN_Dresser.prefab |     1 +
 .../Prefabs/Furniture/FURN_Loveseat.prefab         |     1 +
 .../_Project/Prefabs/Furniture/FURN_Shelf.prefab   |     1 +
 .../Prefabs/Furniture/FURN_Side_Table.prefab       |     1 +
 .../_Project/Prefabs/Furniture/Plank_Oak.prefab    |     1 +
 .../_Project/Prefabs/Furniture/Plank_Pine.prefab   |     1 +
 .../Prefabs/Furniture/Plank_Reinforced.prefab      |     1 +
 .../Prefabs/Furniture/SPECIAL_Drop_Crate.prefab    |     1 +
 .../_Project/Prefabs/NetworkPlayerRig.prefab       |   682 +-
 unity/Assets/_Project/Scenes/DevRoom.unity         | 88978 ++++++++++---------
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 59540 ++++++-------
 .../Scripts/Gameplay/ModularBreakableFurniture.cs  |    63 +-
 .../_Project/Scripts/Gameplay/NailableObject.cs    |    69 +-
 .../Scripts/Gameplay/SharedZTokenDistributor.cs    |    11 +
 .../Scripts/Gameplay/SurfaceDecalManager.cs        |   106 +-
 .../Scripts/Gameplay/WoodDamageCrackVisualizer.cs  |    59 +-
 76 files changed, 75325 insertions(+), 75943 deletions(-)
```

### `e9162af` — MT-43: Localized piece-by-piece break + heavy shatter, 1:1 PART_* sync & LOD1 guard (33/33 PASS)
- **Commit SHA:** `e9162afc063850e12a68be2bf5378ecf993121c0`
- **Timestamp:** `2026-12-20T21:50:32-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |   6 +-
 .../Editor/BreakableFurniturePrefabBuilder.cs      | 102 +++--
 .../Editor/HardeningBatchGQAVerification.cs        |  44 +-
 .../MT43ModularFurnitureBreakQAVerification.cs     | 449 +++++++++++++++++++
 ...MT43ModularFurnitureBreakQAVerification.cs.meta |   2 +
 .../Prefabs/Furniture/FURN_Armchair.prefab         | 292 +++++++++----
 .../_Project/Prefabs/Furniture/FURN_Bed.prefab     | 370 ++++++++++++----
 .../_Project/Prefabs/Furniture/FURN_Chair.prefab   | 312 ++++++++++----
 .../Prefabs/Furniture/FURN_Dining_Table.prefab     | 480 +++++++++++++++++----
 .../_Project/Prefabs/Furniture/FURN_Dresser.prefab | 338 +++++++++++----
 .../Prefabs/Furniture/FURN_Loveseat.prefab         | 400 +++++++++++++----
 .../_Project/Prefabs/Furniture/FURN_Shelf.prefab   | 368 ++++++++++++----
 .../Prefabs/Furniture/FURN_Side_Table.prefab       | 414 ++++++++++++++----
 .../Prefabs/Furniture/SPECIAL_Drop_Crate.prefab    | 116 +++--
 .../Scripts/Gameplay/ModularBreakableFurniture.cs  | 361 ++++++++++++++--
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |  12 +-
 17 files changed, 3304 insertions(+), 763 deletions(-)
```

### `0c465a0` — MT-42: Modular Blender 5.3 upholstered seating rebuild (armchair, loveseat + LOD1, 8/8 FURN sweep PASS)
- **Commit SHA:** `0c465a073cbbf740cc87ce4a333a4c141130e97c`
- **Timestamp:** `2026-12-20T21:41:58-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/build_modular_upholstered_seating.py   | 460 +++++++++++++++++++++
 dashboard/previews/complete/FURN-Armchair.png      |   4 +-
 dashboard/previews/complete/FURN-Loveseat.png      |   4 +-
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |  18 +-
 .../Art/Models/LOD1/furn_armchair_LOD1.fbx         |   4 +-
 .../Art/Models/LOD1/furn_armchair_LOD1.fbx.meta    |   7 +-
 .../Art/Models/LOD1/furn_loveseat_LOD1.fbx         |   4 +-
 .../Art/Models/LOD1/furn_loveseat_LOD1.fbx.meta    |   7 +-
 unity/Assets/_Project/Art/Models/furn_armchair.fbx |   4 +-
 .../_Project/Art/Models/furn_armchair.fbx.meta     |  11 +-
 unity/Assets/_Project/Art/Models/furn_loveseat.fbx |   4 +-
 .../_Project/Art/Models/furn_loveseat.fbx.meta     |  11 +-
 .../MT42ModularUpholsteredSeatingQAVerification.cs | 352 ++++++++++++++++
 ...ModularUpholsteredSeatingQAVerification.cs.meta |   2 +
 15 files changed, 865 insertions(+), 28 deletions(-)
```

### `9fdc73a` — MT-41 (bl-41): Modular Blender 5.3 furn_shelf, furn_dresser & furn_bed + LOD1
- **Commit SHA:** `9fdc73a353e397698643e991b151f6c003bd37bb`
- **Timestamp:** `2026-12-20T21:36:15-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/build_modular_storage_and_bed.py       | 422 +++++++++++++++++++++
 dashboard/previews/complete/FURN-Bed.png           |   4 +-
 dashboard/previews/complete/FURN-Dresser.png       |   4 +-
 dashboard/previews/complete/FURN-Shelf.png         |   4 +-
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |   6 +-
 .../_Project/Art/Models/LOD1/furn_bed_LOD1.fbx     |   4 +-
 .../Art/Models/LOD1/furn_bed_LOD1.fbx.meta         |   7 +-
 .../_Project/Art/Models/LOD1/furn_dresser_LOD1.fbx |   4 +-
 .../Art/Models/LOD1/furn_dresser_LOD1.fbx.meta     |   7 +-
 .../_Project/Art/Models/LOD1/furn_shelf_LOD1.fbx   |   4 +-
 .../Art/Models/LOD1/furn_shelf_LOD1.fbx.meta       |   7 +-
 unity/Assets/_Project/Art/Models/furn_bed.fbx      |   4 +-
 unity/Assets/_Project/Art/Models/furn_bed.fbx.meta |  11 +-
 unity/Assets/_Project/Art/Models/furn_dresser.fbx  |   4 +-
 .../_Project/Art/Models/furn_dresser.fbx.meta      |  11 +-
 unity/Assets/_Project/Art/Models/furn_shelf.fbx    |   4 +-
 .../Assets/_Project/Art/Models/furn_shelf.fbx.meta |  11 +-
 .../MT41ModularStorageAndBedQAVerification.cs      | 300 +++++++++++++++
 .../MT41ModularStorageAndBedQAVerification.cs.meta |   2 +
 20 files changed, 789 insertions(+), 32 deletions(-)
```

### `2f74d94` — MT-40 (bl-40): Modular Blender 5.3 furn_chair, furn_side_table & furn_dining_table + LOD1
- **Commit SHA:** `2f74d940cf8f404de2ddbd2711f2a54b0eba33a3`
- **Timestamp:** `2026-12-20T21:31:24-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/blender_carpentry_kit.py               |   9 +-
 art/scripts/build_modular_tables_and_chair.py      | 426 +++++++++++++++++++++
 dashboard/previews/complete/FURN-Chair.png         |   4 +-
 dashboard/previews/complete/FURN-Dining_Table.png  |   4 +-
 dashboard/previews/complete/FURN-Side_Table.png    |   4 +-
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |   6 +-
 .../_Project/Art/Models/LOD1/furn_chair_LOD1.fbx   |   4 +-
 .../Art/Models/LOD1/furn_chair_LOD1.fbx.meta       |   7 +-
 .../Art/Models/LOD1/furn_dining_table_LOD1.fbx     |   4 +-
 .../Models/LOD1/furn_dining_table_LOD1.fbx.meta    |   7 +-
 .../Art/Models/LOD1/furn_side_table_LOD1.fbx       |   4 +-
 .../Art/Models/LOD1/furn_side_table_LOD1.fbx.meta  |   7 +-
 unity/Assets/_Project/Art/Models/furn_chair.fbx    |   4 +-
 .../Assets/_Project/Art/Models/furn_chair.fbx.meta |  11 +-
 .../_Project/Art/Models/furn_dining_table.fbx      |   4 +-
 .../_Project/Art/Models/furn_dining_table.fbx.meta |  11 +-
 .../Assets/_Project/Art/Models/furn_side_table.fbx |   4 +-
 .../_Project/Art/Models/furn_side_table.fbx.meta   |  11 +-
 .../MT40ModularTablesAndChairQAVerification.cs     | 301 +++++++++++++++
 ...MT40ModularTablesAndChairQAVerification.cs.meta |   2 +
 21 files changed, 800 insertions(+), 35 deletions(-)
```

### `39ea0ab` — MT-39 (bl-39): Shared Blender 5.3 carpentry kit & Cycles 2048px Master Furniture Atlas
- **Commit SHA:** `39ea0abca0f69121ba29bb3384ed162819699bfb`
- **Timestamp:** `2026-12-20T21:23:17-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/bake_furniture_master_atlas.py         |  704 +++++++++++
 art/scripts/blender_carpentry_kit.py               | 1258 ++++++++++++++++++++
 docs/MASTER_GDD.md                                 |    1 +
 docs/project-state.json                            |    6 +-
 .../Art/Materials/Mat_Furniture_MasterAtlas.mat    |   68 ++
 .../Materials/Mat_Furniture_MasterAtlas.mat.meta   |    8 +
 unity/Assets/_Project/Art/Textures/Furniture.meta  |    8 +
 .../Textures/Furniture/tex_furn_master_albedo.png  |    3 +
 .../Furniture/tex_furn_master_albedo.png.meta      |  130 ++
 .../Textures/Furniture/tex_furn_master_normal.png  |    3 +
 .../Furniture/tex_furn_master_normal.png.meta      |  130 ++
 .../MT39FurnitureMasterAtlasQAVerification.cs      |  383 ++++++
 .../MT39FurnitureMasterAtlasQAVerification.cs.meta |    2 +
 13 files changed, 2702 insertions(+), 2 deletions(-)
```

### `2fb2c4b` — MT-37 (bl-37): Unstick exterior lobby zombies from pine trees & add 3D carved timber station frames
- **Commit SHA:** `2fb2c4b15d0861263cf62818b31ae9d2dd1e8299`
- **Timestamp:** `2026-12-20T21:08:56-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            |     6 +-
 .../Art/Materials/Cabin/mat_cabin_wrought_iron.mat |    68 +
 .../Cabin/mat_cabin_wrought_iron.mat.meta          |     8 +
 ...MT37CabinLobbyZombiesAndFramesQAVerification.cs |   508 +
 ...abinLobbyZombiesAndFramesQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |   306 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 59387 ++++++++++---------
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |   129 +-
 9 files changed, 33797 insertions(+), 26618 deletions(-)
```

### `1f3d0ca` — MT-36 (bl-36): Isolate tactical glove finger weights in Blender 5.3 + QA Gate MT-36
- **Commit SHA:** `1f3d0caeabe9f8c391fabe694a14d982bc2bd11e`
- **Timestamp:** `2026-12-20T20:58:17-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/blender/player_gloves_tactical_left.blend      |   4 +-
 art/blender/player_gloves_tactical_right.blend     |   4 +-
 art/scripts/fix_tactical_glove_finger_weights.py   | 656 +++++++++++++++++++++
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |   8 +-
 .../Art/Models/player_gloves_tactical_left.fbx     |   4 +-
 .../Art/Models/player_gloves_tactical_right.fbx    |   4 +-
 .../Editor/GloveSkinningIsolationQAVerification.cs | 383 ++++++++++++
 .../GloveSkinningIsolationQAVerification.cs.meta   |   2 +
 9 files changed, 1055 insertions(+), 11 deletions(-)
```

### `e784f44` — feat(ui): MT-35 single-pod lobby UI deduplication, single active headset controller card & high-contrast framed readability
- **Commit SHA:** `e784f4464e9ba039583d5b5796c987b97522d3d7`
- **Timestamp:** `2026-12-20T20:45:10-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            |     6 +-
 .../Editor/MT21LobbyFireDevRoomVerification.cs     |     6 +-
 ...5SinglePodLobbyUIDeduplicationQAVerification.cs |   335 +
 ...lePodLobbyUIDeduplicationQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    22 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 51514 +++++++++----------
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |   275 +-
 .../Gameplay/LobbyInteractivePanelsController.cs   |   457 +-
 9 files changed, 25964 insertions(+), 26654 deletions(-)
```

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

