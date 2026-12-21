# QA Gate MT-45 — Import 'A Zombie's Heart.mp3', Dashboard Music Manager UI & `VIPRadioPlaylistConfig` Sync (`bl-45`)

**Status:** PASS — Ready for Architect / User Approval before `bl-46` (`MT-46`)  
**Timestamp:** `2026-12-20 22:39 -05:00`  
**Honest-Gate Preservation:** `bl-24` (`MT-24`), `p7-2`, `Phase 6`, and `Phase 8` remain strictly `"in_progress"` pending physical Quest 3 15-minute live hardware soak.

---

## 1. 4-Point Scope Check & Single Source of Truth
- **Single Source of Truth:** `docs/project-state.json` (`musicManager` top-level block + `asset-MUSIC-ZombiesHeart`) synced by Editor-only `DashboardTunableWatcher.PollNowIfChanged()` into `unity/Assets/_Project/Resources/VIPRadioPlaylistConfig.asset` (`VIPRadioPlaylistConfig` `ScriptableObject`, namespace `BarricadeGameQuest.Audio`).
- **Upstream Callers:** Dashboard **🎵 Music Manager** tab (`dashboard/index.html`, `dashboard/app.js`, `dashboard/styles.css`) persisting through existing `POST /api/state` (`http://localhost:8787/`, zero server restarts); Unity `[InitializeOnLoad]` `EditorApplication.update` & `DashboardTunableWatcher.PollNowIfChanged()` / `SyncFromMenu()`.
- **Downstream Consumers:** `VIPRadioPlaylistConfig.LoadDefault()` (`Resources/VIPRadioPlaylistConfig.asset`) for standalone Quest 3 & Valve Index builds (`MT-46` / `MT-47` VIP Radio tuning & spatial rolloff) + Dashboard **Assets & Unlocks** and **Music Manager** audio players.
- **Namespace & Boundary Check:** `VIPRadioPlaylistConfig.cs` lives cleanly in `BarricadeGameQuest.Audio` (`0` `BarricadeGameQuest.Testing` or `UnityEditor` imports, `0` runtime disk I/O); `DashboardTunableWatcher.cs` and `MT45MusicManagerAndPlaylistVerification.cs` remain strictly `#if UNITY_EDITOR` under `BarricadeGameQuest.EditorTools`.

---

## 2. Files Added / Modified
- **Imported / Staged Audio Assets:**
  - `music/A Zombie's Heart.mp3` -> `unity/Assets/_Project/Audio/Music/A Zombie's Heart.mp3` (with `AudioImporter` settings matched to `Lobby.mp3`)
  - `dashboard/previews/audio/A Zombie's Heart.mp3`, `dashboard/previews/audio/a_zombies_heart.mp3`, and `dashboard/previews/audio/zombie_game_over.wav` (all 6 `music/` tracks verified `HTTP 200` on live `http://localhost:8787/`)
- **Unity Runtime & Editor Scripts / Assets:**
  - `unity/Assets/_Project/Scripts/Audio/VIPRadioPlaylistConfig.cs` *(NEW)*
  - `unity/Assets/_Project/Resources/VIPRadioPlaylistConfig.asset` *(NEW — generated & synced by `DashboardTunableWatcher`)*
  - `unity/Assets/_Project/Editor/DashboardTunableWatcher.cs` *(extended with `music/` auto-import, preview mirroring, and 1:1 `musicManager` -> `VIPRadioPlaylistConfig.asset` sync with `ft -> meters` conversion)*
  - `unity/Assets/_Project/Editor/MT45MusicManagerAndPlaylistVerification.cs` *(NEW — headless `QA Gate MT-45` suite)*
- **Dashboard UI & Docs:**
  - `dashboard/index.html`, `dashboard/app.js`, `dashboard/styles.css` *(added interactive **🎵 Music Manager** tab with inline preview, Lobby/Shop add/remove/reorder, FM Static/Silence dial stop toggles, Imperial `ft` spatial controls with live meter readouts, locked Game Over / Final-30s display, register new `music/` file form, and `? Guide` help)*
  - `scripts/start-dashboard.ps1` *(added `Uri.UnescapeDataString` for future restarts without restarting the live server)*
  - `docs/project-state.json` *(UTF-8 **without BOM**; upserted `asset-MUSIC-ZombiesHeart`, added top-level `musicManager` block, marked `bl-45` `"done"`)*
  - `docs/MASTER_GDD.md` *(logged `MT-45` in Section 11 Living Document Change Log)*

---

## 3. Automated Verification Results (`QA Gate MT-45` + `MT-23` + Dashboard HTTP)
- **Headless Unity `QA Gate MT-45` (`MT45MusicManagerAndPlaylistVerification.RunQAGateMT45`): `3/3 PASS (0 FAIL)`**
  - `[PASS] MT45-T1-ZombiesHeartImport`: `clipValid=True (length=123.10s), importerMatchesLobby=True`
  - `[PASS] MT45-T2-ConfigAndRadii`: `lobby3=True (count=3), shop4=True (count=4), lockedClips=True, stops=True, radiiMetersOk=True (lobby=2.19-16.00m, shop=0.34-1.65m, gameOver=3.51-28.04m)`
  - `[PASS] MT45-T3-Live1To1RoundTrip`: `afterRemove=2 (expected 2), afterRestore=3 (expected 3), utf8Bom=False`
- **Headless Unity `MT-23` Suite 9 (`MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard`): `6/6 PASS (0 FAIL)`**
  - `prodScripts=96`, `uncleanedLeaks=0`, `testingImports=0`, `hotPathViolations=0`, `unguardedOVR=0`, `hoverGC=0B`
- **Live Dashboard HTTP & JSON Integrity (`http://localhost:8787/` — zero server restart):**
  - `GET /`: `HTTP 200`, all 8 Music Manager UI checks `True` (`nav`, `tab-music-manager`, Lobby/Shop playlists, dial toggles, locked Game Over, register form)
  - `GET /app.js`: `HTTP 200`, `renderMusicManager` present
  - `GET /previews/audio/*`: `6/6` tracks `HTTP 200` (`Lobby.mp3`, `Lobby2.mp3`, `a_zombies_heart.mp3`, `Shopping.mp3`, `RoundEnd.mp3`, `zombie_game_over.wav`)
  - `docs/project-state.json`: `UTF-8 BOM = False`, valid JSON (`catalog=6`, `lobby=3`, `shop=4`)

---

## 4. Next Up (Pending Approval)
- **`bl-46` (`MT-46`):** Interactive On-Radio `'TUNE'` Button (`Songs -> FM Static -> Silence`) & Louder Wide-Radius Main Lobby VIP Radio (`Audio & Gameplay AI`).
