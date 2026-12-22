# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-21T22:10:19-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `dc55cc85ff615313565d55b30664a970da375e51`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
```

## Last 20 Commits (Newest First)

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

### `28ed75e` — chore(backlog): upsert bl-110 Quest 3S level0 crash fix & USE_SCENE manifest + bl-111 clean-cache APK & live boot gate
- **Commit SHA:** `28ed75e83d8553330fc62a39429bf07ec5455f66`
- **Timestamp:** `2026-12-21T21:30:16-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 20 +++++++++++++++-----
 1 file changed, 15 insertions(+), 5 deletions(-)
```

### `c4594b6` — chore(backlog): seed bl-106..bl-110 NGO pool despawn fix, transparent decals, 3-player MR shop spacing, HUD separation & Quest APK
- **Commit SHA:** `c4594b6a3e900dd9a4045ef939338618fd437c46`
- **Timestamp:** `2026-12-21T19:43:19-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 56 ++++++++++++++++++++++++++++++++++++++++++++++---
 1 file changed, 53 insertions(+), 3 deletions(-)
```

### `2829959` — chore(release): MT-105 fresh Quest 3 ARM64 Vulkan APK (166.45 MB) & post-build release guard
- **Commit SHA:** `28299599083c3fd8b05b96bfac7f0afa64b1815c`
- **Timestamp:** `2026-12-21T18:19:22-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 12 +++++++-----
 1 file changed, 7 insertions(+), 5 deletions(-)
```

### `3af2e21` — test(qa): MT-104 15-shot Direct3D12 visual proof re-capture with Brutee stride, open-gap Squirts & dial-clear Radio
- **Commit SHA:** `3af2e21e6fb104662c22eb54a18c1cfa7148b545`
- **Timestamp:** `2026-12-21T18:07:22-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       | 155 ++++++++++++++++++---
 2 files changed, 138 insertions(+), 25 deletions(-)
```

### `706cee9` — fix(anim,audio): MT-103 Brutee Walk A-pose quaternion rig repair & VIP Radio knob/dial clearance
- **Commit SHA:** `706cee92e298cbffdb597811c74b436893579100`
- **Timestamp:** `2026-12-21T18:03:17-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/fix_brute_walk_animation.py            |   280 +
 dashboard/previews/models/asset-ZOM-BRUTEE.glb     |     4 +-
 dashboard/previews/models/models-manifest.json     |     6 +-
 docs/project-state.json                            |     8 +-
 unity/Assets/_Project/Art/Models/brute.fbx         |     4 +-
 ...MRHazardBoxAndVisibleRadioTuneQAVerification.cs |    68 +-
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |     7 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |     6 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 55860 ++++++++++---------
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |     5 +
 .../Scripts/Audio/VIPRadioInteractiveTuner.cs      |    25 +-
 11 files changed, 28351 insertions(+), 27922 deletions(-)
```

### `5d270f6` — fix(typography): MT-102 watertight multi-hole Fredoka 3D glyph tessellation & per-glyph GPU coverage gate
- **Commit SHA:** `5d270f6292a0b0cb19f5d531484656498dbe402c`
- **Timestamp:** `2026-12-21T17:57:15-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/build_fredoka_3d_glyph_atlas.py        | 388 +++++++++++++--------
 docs/project-state.json                            |   8 +-
 .../MT69CustomComicHorrorFontsQAVerification.cs    | 164 ++++++++-
 .../Resources/Fonts/Fredoka3DGlyphContours.json    |   2 +-
 .../_Project/Scripts/UI/Fredoka3DMeshText.cs       | 100 ++++++
 5 files changed, 518 insertions(+), 144 deletions(-)
```

### `9ee152b` — chore(backlog): seed bl-102..bl-105 curved-hole 3D Fredoka fix, Brutee walk & radio dial margin, 15-shot proof & Quest APK
- **Commit SHA:** `9ee152b7e6e4531166629525f8931cc44ba28bda`
- **Timestamp:** `2026-12-21T17:45:51-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 42 +++++++++++++++++++++++++++++++++++++++++-
 1 file changed, 41 insertions(+), 1 deletion(-)
```

### `b3bf9bf` — feat(qa): implement bl-101 expanded 15-shot Direct3D12 GPU visual proof suite
- **Commit SHA:** `b3bf9bfb6efcbe3562d6e9c99bfa8e5e7c2a5dcf`
- **Timestamp:** `2026-12-21T17:26:22-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   5 +-
 scripts/capture-qa-screencaps.ps1                  |  10 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       | 400 +++++++++++++++++++--
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |   6 +-
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |  10 +-
 5 files changed, 390 insertions(+), 41 deletions(-)
```

### `cf84d89` — feat(audio,art): implement bl-100 knob-clear VIP Radio buttons & 100% <=450 KB dashboard GLBs
- **Commit SHA:** `cf84d89680b5e189e3e9e053d7501bf51f96767e`
- **Timestamp:** `2026-12-21T17:17:52-05:00`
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
 .../previews/models/asset-COS-Player_Crown.glb     |   2 +-
 .../models/asset-COS-Tactical_Glove_Left.glb       |   2 +-
 .../models/asset-COS-Tactical_Toolbelt.glb         |   2 +-
 .../previews/models/asset-COS-Traffic_Cone.glb     |   4 +-
 dashboard/previews/models/asset-COS-Wristwatch.glb |   4 +-
 .../previews/models/asset-CURR-ZToken_Coin.glb     |   2 +-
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
 .../previews/models/asset-RANGED-Flaregun.glb      |   2 +-
 dashboard/previews/models/asset-RANGED-Nailgun.glb |   4 +-
 dashboard/previews/models/asset-RANGED-Pistol.glb  |   4 +-
 dashboard/previews/models/asset-RANGED-Shotgun.glb |   4 +-
 .../models/asset-SPECIAL-Cabin_Fireplace.glb       |   4 +-
 .../models/asset-SPECIAL-Cabin_Wall_Sconce.glb     |   4 +-
 .../previews/models/asset-SPECIAL-Drop_Crate.glb   |   4 +-
 .../previews/models/asset-SPECIAL-Fusebox.glb      |   2 +-
 .../previews/models/asset-SPECIAL-Popup_Shop.glb   |   4 +-
 .../asset-SPECIAL-TitleCard_BoardToDeathMR.glb     |   4 +-
 .../previews/models/asset-SPECIAL-VIPRadio.glb     |   4 +-
 .../previews/models/asset-SPECIAL-Wall_Mount.glb   |   4 +-
 .../models/asset-UI-Controller_Quest3_Touch.glb    |   4 +-
 .../models/asset-UI-Controller_Valve_Index.glb     |   4 +-
 dashboard/previews/models/asset-ZOM-BRUTEE.glb     |   4 +-
 dashboard/previews/models/asset-ZOM-PINATA.glb     |   2 +-
 dashboard/previews/models/asset-ZOM-SQUIRTS.glb    |   4 +-
 dashboard/previews/models/asset-ZOM-TRACKSUIT.glb  |   4 +-
 .../previews/models/asset-ZOM-WATERCOOLER.glb      |   4 +-
 dashboard/previews/models/models-manifest.json     | 146 ++++++++++----------
 docs/project-state.json                            |   5 +-
 scripts/export_dashboard_glbs.py                   | 148 +++++++++++++++------
 ...MRHazardBoxAndVisibleRadioTuneQAVerification.cs |  12 +-
 .../Scripts/Audio/VIPRadioInteractiveTuner.cs      |  30 +++--
 48 files changed, 290 insertions(+), 209 deletions(-)
```

### `43025f3` — feat(ui): implement bl-99 Game Over ribbon contrast/badges & Pop-Up Shop mini-radio/seam polish
- **Commit SHA:** `43025f312a651358c616332bec3c3873890692c2`
- **Timestamp:** `2026-12-21T17:10:39-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   5 +-
 ...MT58GameOverBoardWallClearanceQAVerification.cs |  40 ++++++-
 .../Scripts/Audio/VIPRadioInteractiveTuner.cs      |  91 ++++++++++++++-
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      | 128 ++++++++++++++++-----
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |  52 ++++++---
 5 files changed, 267 insertions(+), 49 deletions(-)
```

### `65777c5` — fix(ui): MT-98 Fredoka3DMeshText left-handed front-cap winding, clean hole triangulation & GPU pixel proof
- **Commit SHA:** `65777c5290c5a063db6d834271e8b54da1aa86e4`
- **Timestamp:** `2026-12-21T17:00:53-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/build_fredoka_3d_glyph_atlas.py        |  44 ++++++---
 docs/project-state.json                            |   5 +-
 .../MT69CustomComicHorrorFontsQAVerification.cs    | 110 ++++++++++++++++++++-
 .../Resources/Fonts/Fredoka3DGlyphContours.json    |   2 +-
 .../_Project/Scripts/UI/Fredoka3DMeshText.cs       |  78 ++++++++++-----
 5 files changed, 196 insertions(+), 43 deletions(-)
```

### `845efb1` — chore(backlog): seed bl-98..bl-101 Fredoka 3D winding fix, UI/radio/GLB polish & 15-shot GPU visual proof suite
- **Commit SHA:** `845efb1f75dad8ff7975f8e6b926b091e6c0e515`
- **Timestamp:** `2026-12-21T16:55:47-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 42 +++++++++++++++++++++++++++++++++++++++++-
 1 file changed, 41 insertions(+), 1 deletion(-)
```

### `05e8cb6` — feat(ai): MT-97 MR multi-room & hallway waypoint routing, same-room Pop-Up Shop & hallway-clear furniture
- **Commit SHA:** `05e8cb6bfe4e453d73adcd3b0ed555802809d4eb`
- **Timestamp:** `2026-12-21T16:54:44-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   5 +-
 ...97MRMultiRoomHallwayNavigationQAVerification.cs | 308 +++++++++++++++++++++
 ...ultiRoomHallwayNavigationQAVerification.cs.meta |   2 +
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |  12 +-
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |  23 +-
 .../Scripts/Gameplay/VirtualFurnitureSpawner.cs    |  53 ++--
 .../Scripts/XR/MRPlayspaceStationPlanner.cs        | 205 +++++++++++++-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        | 223 ++++++++++++++-
 .../_Project/Scripts/XR/PlayspaceModeManager.cs    |   1 +
 .../Scripts/XR/ProceduralVRRoomGenerator.cs        |  76 ++++-
 10 files changed, 859 insertions(+), 49 deletions(-)
```

### `0880e40` — feat(xr): MT-96 multi-room & hallway real-wall passthrough depth occlusion & dual-wall doorway cutouts
- **Commit SHA:** `0880e40254f9b5fdcb884b293d33eb63dd415fa7`
- **Timestamp:** `2026-12-21T16:48:28-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   5 +-
 .../MT96MRMultiRoomWallOcclusionQAVerification.cs  | 286 +++++++++++
 ...6MRMultiRoomWallOcclusionQAVerification.cs.meta |   2 +
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        | 521 ++++++++++++++++-----
 4 files changed, 705 insertions(+), 109 deletions(-)
```

### `59764aa` — feat(xr): MT-95 multi-room & hallway MR schema, wizard mapping & NGO layout sync
- **Commit SHA:** `59764aab08a101716e3e46be4bd15a46a115bdb6`
- **Timestamp:** `2026-12-21T16:44:15-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   5 +-
 .../MT95MRMultiRoomWizardAndSyncQAVerification.cs  | 406 +++++++++++++++
 ...5MRMultiRoomWizardAndSyncQAVerification.cs.meta |   2 +
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  | 178 ++++++-
 .../Scripts/XR/MRSpaceSetupWizardController.cs     | 556 ++++++++++++++++++---
 .../_Project/Scripts/XR/RoomPortalManager.cs       |  48 +-
 .../_Project/Scripts/XR/RoomProfilePersistence.cs  | 154 ++++++
 7 files changed, 1252 insertions(+), 97 deletions(-)
```

