# BGQ Beta Tester — Headless QA & Visual Proof Findings (`bl-61` Through `bl-72`)

- **Timestamp (UTC):** `2026-12-21T16:19:00Z`
- **Verification Scope:** Headless Unity `6000.3.30f1` Direct3D12 GPU QA Gates (`MT-63`, `MT-64`, `MT-65`, `MT-66`, `MT59VisualProofScreencapRunner` `13/13`) + Headless Chrome WebGL/CDP Dashboard Verification (`MT-61`, `MT-62`, `MT-70`, `MT-71`).

## 1. Automated Gate Results (`bl-61`..`bl-72`)
- **`bl-61` (`MT-61` — `done`):** **PASS** — `viewer3d.html` WebGL Three.js turntable rendered `asset-ZOM-SQUIRTS` (`3,814 / 4,500 tris`, `5` parts, Imperial scale HUD, `42` manifest GLBs).
- **`bl-62` (`MT-62` — `done`):** **PASS** — Upgrade Backlog multi-key sorting toolbar (`id`, `name`, `status`, `priority`, `category`, `effort`, `createdAt` + `Asc`/`Desc`) verified without mutating `docs/project-state.json`.
- **`bl-63` (`MT-63` — `done`):** **4/4 PASS** — All 4 Lobby roots (`CabinLivingRoomLobby`, `LobbyFloatingPodsRoot`, `LobbyFoldableStations`, `lobbyHeroTitleCard`) deactivate across `PrepWave1`, `ActiveWave`, `ShoppingBreak`, and `GameOver` and restore on `ReturnToLobby`; `5/5` serialized and `44/44` runtime `TextMesh` renderers use `BarricadeGameQuest/Occluded3DText` (`0` `GUI/Text Shader`).
- **`bl-64` (`MT-64` — `done`):** **4/4 PASS** — `2/2` `NetworkPlayerRig` glove `SkinnedMeshRenderer`s enforce `updateWhenOffscreen == true` (`6,511` GPU pixels); `HoverZoneRenderers[0..2]` stay hidden when idle or occupied (`0 B` hover GC); `5/5` toolbelt materials have `_OutlineWidth == 0.0018` and `_CreaseInkStrength == 0.03`.
- **`bl-65` (`MT-65` — `done`):** **4/4 Numeric PASS / 2 Visual Bugs Surfaced** — Stereo-safe `BarricadeGameQuest/MRHazardWarningBox` (`0` colliders, Layer 2, `0.020 m` flush plank pass-through) and `EnsureTunerVisualsBuilt()` pass numeric checks, but pixel inspection surfaced 2 visual bugs detailed in Section 2 below.
- **`bl-66` (`MT-66` — `done`):** **4/4 PASS** — `3/3` isolated `BootTitleCardKeylights` (`<= 1.15 m` range) illuminate Screen 0 sign & Squirts in `0.00000` pitch-black Cabin (`98.1%` floor shadow drop), shut off (`0/3`) on Lobby Reveal & MR Space Setup, and `7/7` yard trees use conical 4-tier `cabin_pine_tree.fbx` (`536` tris, `0.339` taper, `0` cube foliage).
- **`bl-67`..`bl-70` (`MT-67`..`MT-70` — `todo`):** Confirmed pending implementation (`0` die-cut title card textures, `0` WebXR Quest 3 Touch Plus FBX models, `0` custom `.ttf` fonts in `Assets/_Project`, and `HTTP 404` on `POST /api/music/scan`).
- **`bl-71` (`MT-71` — `todo`, CSS landed in `e0737bb`):** `#subtask-form` `<select>` controls verified at `0` horizontal overflow (`471 <= 471 px`, `337 <= 337 px`); `40/42` existing GLBs are `<= 396.3 KB` while `asset-SPECIAL-Drop_Crate.glb` (`617.4 KB`), `asset-ZOM-BRUTEE.glb` (`515.6 KB`), and new Pine/Controller GLBs await the 44-GLB re-export.
- **`bl-72` (`MT-72` — `todo`, initial runner in `0d1d0fb`):** `13/13` PNGs pass numeric thresholds, but Shot `12` and Shot `13` have visual staging defects detailed below.

## 2. Visual Defects Requiring Follow-Up Fixes (No Code Bodies)
1. **High — Cabin VIP Radio `TUNE` Button & Ticker Mounted `180°` Backwards Relative to Speaker Grille (`VIPRadioInteractiveTuner.cs`):**
   - `EnsureTunerVisualsBuilt` orients `Btn_VIPRadio_TUNE` and the station ticker facing `+Z` (the radio's rear battery cover) while the Cabin VIP Radio's front speaker grille, knobs, and AM/FM dial face `-Z` toward the player. Standing in front of the speaker grille displays the station text mirrored backwards.
   - *Recommended Fix:* Align the tuner button and ticker normal with the radio mesh's front speaker-grille axis (`-localForward` or auto-detect front face toward Cabin interior) and add a dot-product assertion between speaker-grille normal and button front normal.
2. **High — MR Upper-Corner `FRAGILE — REAL GLASS` Badge Occluded Inside `0.14 m` Window Top Header (`WindowSafetyZone.cs`):**
   - `UpdateCautionBadgeLayout` places `FragileGlassCautionBadge` at `localZ = -0.055 m` and `FragileGlassCautionLabel` (`ZTest LEqual`) at `localZ = -0.059 m` at `badgeY = +0.7025 m`. In real MR rooms built by `MRRoomBoundaryMeshBuilder`, the `0.14 m`-thick wooden top window header extends inward to `-0.070 m`, completely burying the label `1.1 cm` behind the header wood.
   - *Recommended Fix:* Move the corner badge/label inward offset from `-0.055 m` / `-0.059 m` to `-0.092 m` / `-0.096 m` so it sits cleanly proud of `0.14 m` window headers while staying non-blocking (`0` colliders, Layer 2).
3. **Medium — `MT59VisualProofScreencapRunner.cs` Camera Staging in Shots `03`, `05`, `12`, and `13` (Targeted by `bl-72`):**
   - Shot `03` & `05`: `LobbyPod_LocalPlayer` spawned in Shot `02` remains active and blocks the camera view of the Lobby stations.
   - Shot `12`: Camera uses `+shopStation.transform.forward` instead of the player-facing counter side, pointing away from the Pop-Up Shop.
   - Shot `13`: Game Over scoreboard mounts across a window frame jamb so a vertical window mullion slices through the scoreboard text.
