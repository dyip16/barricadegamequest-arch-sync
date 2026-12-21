# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-21T15:16:23-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `d7a4f25fa9c265d35ce87262cac0ab88bbe691c3`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
```

## Last 20 Commits (Newest First)

### `d7a4f25` — feat(ui): implement bl-86 SIL OFL Fredoka Bold/SemiBold fonts & Fredoka3DMeshText extruded 3D mesh typography
- **Commit SHA:** `d7a4f25fa9c265d35ce87262cac0ab88bbe691c3`
- **Timestamp:** `2026-12-21T15:16:18-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/build_fredoka_3d_glyph_atlas.py        | 536 +++++++++++++++++++++
 art/sources/fonts/Fredoka_Variable.ttf             | Bin 0 -> 159184 bytes
 art/sources/fonts/OFL_FREDOKA.txt                  |  93 ++++
 docs/project-state.json                            |   8 +-
 .../_Project/Art/Fonts/BoardToDeath_Display.ttf    | Bin 12024 -> 52220 bytes
 .../Assets/_Project/Art/Fonts/BoardToDeath_UI.ttf  | Bin 11848 -> 52332 bytes
 .../_Project/Art/Shaders/Fredoka3DText.shader      |  76 +++
 .../_Project/Art/Shaders/Fredoka3DText.shader.meta |   9 +
 .../MT69CustomComicHorrorFontsQAVerification.cs    |  56 ++-
 .../Resources/Fonts/BoardToDeath_Display.ttf       | Bin 12024 -> 52220 bytes
 .../_Project/Resources/Fonts/BoardToDeath_UI.ttf   | Bin 11848 -> 52332 bytes
 .../Resources/Fonts/Fredoka3DGlyphContours.json    |   1 +
 .../Fonts/Fredoka3DGlyphContours.json.meta         |   7 +
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  |  25 +
 unity/Assets/_Project/Scripts/UI.meta              |   8 +
 .../_Project/Scripts/UI/Fredoka3DMeshText.cs       | 480 ++++++++++++++++++
 .../_Project/Scripts/UI/Fredoka3DMeshText.cs.meta  |   2 +
 17 files changed, 1297 insertions(+), 4 deletions(-)
```

### `e452539` — feat(network): implement bl-85 persistent playerGuid identity, cross-session Z-Token handshake & mid-match reconnect ledger
- **Commit SHA:** `e452539dc2945fefac739ec32c57f1a62e9ca19d`
- **Timestamp:** `2026-12-21T15:12:29-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 ...sistentPlayerIdentityAndWalletQAVerification.cs | 208 +++++++++++++++++++++
 ...ntPlayerIdentityAndWalletQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/PlayerProfilePersistence.cs   |  97 +++++++++-
 .../_Project/Scripts/Gameplay/PopUpShopEconomy.cs  | 203 +++++++++++++++++++-
 .../Scripts/Gameplay/SharedZTokenDistributor.cs    |  27 ++-
 .../Scripts/Networking/DualModeNetworkManager.cs   |   3 +-
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      | 161 +++++++++++++++-
 8 files changed, 690 insertions(+), 19 deletions(-)
```

### `5878a56` — chore(backlog): seed bl-85..bl-94 persistent Z-token identity, Fredoka 3D text, dark oak frames, lobby/radio polish & Game Over highlights
- **Commit SHA:** `5878a567a5c09c1215c033f5dfc01882ca9fcf90`
- **Timestamp:** `2026-12-21T15:04:48-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 102 +++++++++++++++++++++++++++++++++++++++++++++++-
 1 file changed, 101 insertions(+), 1 deletion(-)
```

### `77510f6` — qa(visual): implement MT-84 re-staged 13-shot 1920x1080 GPU visual proof suite & clean git verification
- **Commit SHA:** `77510f69c5c52f8bfca4809867eaa2a9f33f36de`
- **Timestamp:** `2026-12-21T14:28:54-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       | 217 ++++++++++++++++++---
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |   8 +-
 3 files changed, 200 insertions(+), 29 deletions(-)
```

### `6d4fbdc` — feat(shop): implement MT-83 diegetic 1-item 3D carousel Pop-Up Market & tabletop purchase drop
- **Commit SHA:** `6d4fbdcd9cc9fb896245f5084524be28d237f8cc`
- **Timestamp:** `2026-12-21T14:23:43-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |     4 +-
 .../Editor/MT17ShopAndGrabOwnershipVerification.cs |   203 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |     1 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 45413 ++++++++++---------
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |   789 +-
 .../Scripts/Testing/DevRoomUsableShopStation.cs    |   134 +-
 6 files changed, 23737 insertions(+), 22807 deletions(-)
```

### `8549717` — feat(multiplayer): enforce unanimous Pop-Up Shop Ready-Vote quorum with live tally & unvote (MT-82 / bl-82)
- **Commit SHA:** `8549717594c41a96bb1393e2de71e604a37b51d4`
- **Timestamp:** `2026-12-21T14:15:02-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 .../MT16NetworkedWaveAndCombatVerification.cs      |  36 +++-
 .../Editor/MT17ShopAndGrabOwnershipVerification.cs |  46 +++++
 .../Scripts/Core/VFXAndEntityPoolManager.cs        |   2 +-
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |  68 ++++++--
 .../_Project/Scripts/Gameplay/WaveManager.cs       | 190 ++++++++++++++++++++-
 6 files changed, 320 insertions(+), 30 deletions(-)
```

### `4e77745` — fix(ui): separate Game Over helper-text row Y-band and ground floor VIP radio feet (MT-81 / bl-81)
- **Commit SHA:** `4e7774593dc93bf840354609fe5f849649648892`
- **Timestamp:** `2026-12-21T14:03:43-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 ...MT58GameOverBoardWallClearanceQAVerification.cs | 151 ++++++++++++++++++++-
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      |  42 +++++-
 3 files changed, 192 insertions(+), 9 deletions(-)
```

### `bb45625` — feat(xr-ui): add dark comic-ink outline and drop-shadow contrast to MR FRAGILE portal text (MT-80 / bl-80)
- **Commit SHA:** `bb4562567c58df98af3b4e57693dcedd7805949f`
- **Timestamp:** `2026-12-21T14:01:23-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  8 +-
 .../_Project/Art/Shaders/Occluded3DText.shader     |  8 +-
 .../MT73MRHolographicHazardTunnelQAVerification.cs | 85 ++++++++++++++++++++++
 .../Assets/_Project/Scripts/XR/WindowSafetyZone.cs | 25 ++++---
 4 files changed, 109 insertions(+), 17 deletions(-)
```

### `3bbb3fd` — fix(audio): enforce URL-safe-only dashboard preview sync and remove duplicate MP3s (MT-79 / bl-79)
- **Commit SHA:** `3bbb3fd55d63ecbab61f43445a2c16e38f481f3c`
- **Timestamp:** `2026-12-21T13:59:05-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/previews/audio/A Zombie's Heart.mp3      |  3 -
 dashboard/previews/audio/Zombie Game Over.wav      |  3 -
 docs/project-state.json                            |  8 ++-
 scripts/start-dashboard.ps1                        | 12 ++++
 .../_Project/Editor/DashboardTunableWatcher.cs     | 75 +++++++++++++++++++---
 5 files changed, 84 insertions(+), 17 deletions(-)
```

### `7ebeb88` — chore(backlog): seed bl-79..bl-84 3D carousel pop-up shop, unanimous ready vote & visual polish
- **Commit SHA:** `7ebeb88eb32624188910b1dbb7be67945c62995f`
- **Timestamp:** `2026-12-21T13:57:11-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 62 ++++++++++++++++++++++++++++++++++++++++++++++++-
 1 file changed, 61 insertions(+), 1 deletion(-)
```

### `ebcd764` — feat(qa): MT-78 same-cell Pop-Up Shop counter visibility & spotless 13-shot GPU screencaps
- **Commit SHA:** `ebcd764db833567748b509eb98e9ef8335e0042a`
- **Timestamp:** `2026-12-21T13:32:12-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       | 209 ++++++++++++++++-----
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  | 165 ++++++++++++----
 3 files changed, 294 insertions(+), 84 deletions(-)
```

### `c2c7429` — feat(ui): MT-77 windowless solid-wall Game Over mount & viewing corridor furniture clearance
- **Commit SHA:** `c2c74297a84337511883b0fc01e944755f75ae40`
- **Timestamp:** `2026-12-21T13:27:16-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 ...MT58GameOverBoardWallClearanceQAVerification.cs | 205 +++++++++++-
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      | 372 +++++++++++++++++++--
 3 files changed, 543 insertions(+), 38 deletions(-)
```

### `ad44ee0` — feat(xr): MT-76 borderless zero-alpha MR WarningQuadRenderer backing
- **Commit SHA:** `ad44ee057ffc4150baf6e7a57251bd9a499bd5fe`
- **Timestamp:** `2026-12-21T13:22:29-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  4 +--
 .../MT73MRHolographicHazardTunnelQAVerification.cs | 33 ++++++++++++++++++
 .../Assets/_Project/Scripts/XR/WindowSafetyZone.cs | 39 +++++++++++++---------
 3 files changed, 58 insertions(+), 18 deletions(-)
```

### `379b793` — feat(mt-75): VIP Radio 180-deg front-grille orientation & physical spring-loaded 3D TUNE plunger
- **Commit SHA:** `379b793a55cf8fef3ec8c3b2d732a2c7f8a23e08`
- **Timestamp:** `2026-12-21T13:18:59-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |     4 +-
 ...MRHazardBoxAndVisibleRadioTuneQAVerification.cs |    65 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |     4 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 70330 +++++++++----------
 .../Scripts/Audio/VIPRadioInteractiveTuner.cs      |    58 +-
 .../_Project/Scripts/XR/World3DPushButton.cs       |   212 +-
 6 files changed, 35483 insertions(+), 35190 deletions(-)
```

### `48e17e3` — chore(mt-74): commit MT-66..MT-70 music/material assets & clean incidental Unity YAML churn
- **Commit SHA:** `48e17e3582377e6bd19b7ea9a20c862e571dd6e1`
- **Timestamp:** `2026-12-21T13:15:13-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/previews/audio/department_store.mp3      |   3 +
 dashboard/previews/audio/undead_aisles.mp3         |   3 +
 docs/project-state.json                            |   4 +-
 music/Department Store.mp3                         |   3 +
 music/Undead Aisles.mp3                            |   3 +
 unity/Assets/_Project/Art/Fonts.meta               |   8 +
 .../_Project/Art/Materials/Mat_CabinPine_Bark.mat  |  68 ++++
 .../Art/Materials/Mat_CabinPine_Bark.mat.meta      |   8 +
 .../Art/Materials/Mat_CabinPine_Foliage.mat        |   6 +
 unity/Assets/_Project/Art/Textures/UI.meta         |   8 +
 .../_Project/Audio/Music/Department Store.mp3      |   3 +
 .../_Project/Audio/Music/Department Store.mp3.meta |  23 ++
 .../Assets/_Project/Audio/Music/Undead Aisles.mp3  |   3 +
 .../_Project/Audio/Music/Undead Aisles.mp3.meta    |  23 ++
 .../_Project/Prefabs/NetworkPlayerRig.prefab       | 364 ++++++++++-----------
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |  30 +-
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  18 +-
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  30 +-
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |  18 +-
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  18 +-
 unity/Assets/_Project/Resources/Fonts.meta         |   8 +
 .../Resources/VIPRadioPlaylistConfig.asset         |   6 +
 22 files changed, 455 insertions(+), 203 deletions(-)
```

### `a7a78d5` — chore(backlog): seed bl-74..bl-78 pre-release hygiene, physical radio plunger & visual polish
- **Commit SHA:** `a7a78d5238f94c01fa61f714f2cd56b876e8d23e`
- **Timestamp:** `2026-12-21T13:13:19-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 52 ++++++++++++++++++++++++++++++++++++++++++++++++-
 1 file changed, 51 insertions(+), 1 deletion(-)
```

### `df18963` — feat(mt-73): holographic 3D MR window hazard tunnel shader & centered FRAGILE / BE CAREFUL front portal
- **Commit SHA:** `df18963ff7e6870a584d5f360bb89fd2c35db469`
- **Timestamp:** `2026-12-21T12:11:40-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 ...lushBarricadeAndFragileCautionQAVerification.cs |   3 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       |  17 +-
 ...MRHazardBoxAndVisibleRadioTuneQAVerification.cs |  15 +-
 .../MT73MRHolographicHazardTunnelQAVerification.cs | 462 +++++++++++++++++++++
 ...MRHolographicHazardTunnelQAVerification.cs.meta |   2 +
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  |   2 +-
 .../Assets/_Project/Scripts/XR/WindowSafetyZone.cs | 273 ++++++++----
 .../_Project/Shaders/MRHazardWarningBox.shader     | 201 ++++++---
 9 files changed, 842 insertions(+), 137 deletions(-)
```

### `8e8cee7` — chore(backlog): add bl-73 holographic MR window hazard tunnel box & centered FRAGILE portal
- **Commit SHA:** `8e8cee7e326343820537f3761c311d5b00f0304b`
- **Timestamp:** `2026-12-21T11:49:36-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 18650 +++++++++++++++++++++++-----------------------
 1 file changed, 9229 insertions(+), 9421 deletions(-)
```

### `60007f1` — MT-72 (bl-72): Re-staged 13-shot 1920x1080 GPU visual proof screencap suite and proud MR FRAGILE badge
- **Commit SHA:** `60007f15de3b13efe688773a553297cd00293c9c`
- **Timestamp:** `2026-12-21T11:48:04-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   8 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       | 135 +++++++++++++++++----
 .../Assets/_Project/Scripts/XR/WindowSafetyZone.cs |   7 +-
 3 files changed, 119 insertions(+), 31 deletions(-)
```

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

