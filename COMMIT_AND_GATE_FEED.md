# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-21T15:51:38-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `8702eec72e1d2187a4bdcde8865b2e2a88dd2296`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
```

## Last 20 Commits (Newest First)

### `8702eec` — feat(audio): MT-91 dual front-panel VIP Radio physical Prev/Next buttons, dial needle & directional tilt
- **Commit SHA:** `8702eec72e1d2187a4bdcde8865b2e2a88dd2296`
- **Timestamp:** `2026-12-21T15:51:34-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |     7 +-
 .../MT46VIPRadioTunerAndLobbyAudioVerification.cs  |    82 +-
 .../MT47ShopAndGameOverVIPRadioVerification.cs     |    44 +-
 ...MRHazardBoxAndVisibleRadioTuneQAVerification.cs |   100 +-
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    12 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 48850 ++++++++++---------
 .../_Project/Scripts/Audio/BGMusicManager.cs       |    11 +-
 .../Scripts/Audio/VIPRadioInteractiveTuner.cs      |   375 +-
 .../Gameplay/InteractiveStationReactiveAnimator.cs |    63 +-
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |     6 +-
 10 files changed, 24925 insertions(+), 24625 deletions(-)
```

### `41a06fc` — feat(art): implement MT-90 Squirts alternating-stride Scurry walk cycle in Blender 5.3 & QA gate
- **Commit SHA:** `41a06fc8c33cebe47084f267b192c0499b006b6f`
- **Timestamp:** `2026-12-21T15:41:50-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/fix_squirts_scurry_walk.py             | 321 +++++++++++++++++
 docs/project-state.json                            |   4 +-
 unity/Assets/_Project/Art/Models/mini_zombie.fbx   |   4 +-
 .../_Project/Art/Models/mini_zombie.fbx.meta       | 390 ++++++++++++++++++++-
 .../MT90SquirtsWalkAnimationQAVerification.cs      | 383 ++++++++++++++++++++
 .../MT90SquirtsWalkAnimationQAVerification.cs.meta |   2 +
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |  16 +
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |  20 ++
 8 files changed, 1134 insertions(+), 6 deletions(-)
```

### `5c5250e` — feat(lobby): implement MT-89 South-door blocking Leaderboard, West-yard Brutee & 5 flat table Z-Tokens
- **Commit SHA:** `5c5250e25e6bb4cbf41233f58ff7570a433579ac`
- **Timestamp:** `2026-12-21T15:34:26-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |     4 +-
 ...MT37CabinLobbyZombiesAndFramesQAVerification.cs |    18 +-
 ...LobbyLeaderboardBruteeAndCoinsQAVerification.cs |   247 +
 ...LeaderboardBruteeAndCoinsQAVerification.cs.meta |     2 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |   103 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 49527 ++++++++++---------
 .../Gameplay/LobbyDoorLeaderboardStation.cs        |   316 +
 .../Gameplay/LobbyDoorLeaderboardStation.cs.meta   |     2 +
 .../Gameplay/LobbyInteractivePanelsController.cs   |     4 +-
 9 files changed, 27625 insertions(+), 22598 deletions(-)
```

### `c4e11c2` — feat(ui): implement MT-88 reusable 3D dark oak plank frame builder across hovering UI boxes
- **Commit SHA:** `c4e11c23124a3c4448ff7cd9a687b9a5c883f927`
- **Timestamp:** `2026-12-21T15:28:50-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   4 +-
 .../Editor/MT88DarkOakPlankFramesQAVerification.cs | 432 +++++++++++++++++++++
 .../MT88DarkOakPlankFramesQAVerification.cs.meta   |   2 +
 .../_Project/Scripts/Core/RuntimeMaterialCache.cs  |  98 +++++
 .../Scripts/Gameplay/GameOverLeaderboardUI.cs      |  18 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  27 +-
 .../Gameplay/SessionLaunchGateController.cs        | 100 ++++-
 .../Scripts/UI/DarkOakPlankFrameBuilder.cs         | 244 ++++++++++++
 .../Scripts/UI/DarkOakPlankFrameBuilder.cs.meta    |   2 +
 9 files changed, 901 insertions(+), 26 deletions(-)
```

### `334b621` — feat(lighting): implement bl-87 anti-washout Screen 0 Title Card keylights & second hanging Title Card over Lobby Mirror
- **Commit SHA:** `334b621817ffde2de9698872fe21e99cc3b61c95`
- **Timestamp:** `2026-12-21T15:21:28-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |     8 +-
 .../Art/Materials/Mat_TitleCard_Illustrated.mat    |     8 +-
 ...PreLobbyThreeKeylightsAndPinesQAVerification.cs |    63 +-
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |    17 +
 unity/Assets/_Project/Scenes/MainGameplay.unity    | 43255 ++++++++++---------
 .../Gameplay/SessionLaunchGateController.cs        |     6 +-
 6 files changed, 21849 insertions(+), 21508 deletions(-)
```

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

