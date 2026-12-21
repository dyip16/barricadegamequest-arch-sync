# QA Gate MT-48 (`bl-48`) — Verification Report

- **Ticket:** `bl-48` / `MT-48` — Default Shopping Playlist Strictly to `Shopping.mp3` & Auto-Sync `VIPRadioPlaylistConfig` on Headless APK/PCVR Builds
- **Status:** **PASS (`13/13` checks across 3 headless suites, `0` CS errors, `0` CS warnings, `UTF-8 BOM = False`)**

## Changes Implemented
1. **`docs/project-state.json` & `unity/Assets/_Project/Resources/VIPRadioPlaylistConfig.asset`:**
   - Default `musicManager.shoppingPlaylist` set strictly to `["Shopping.mp3"]` (`ShoppingClipCount == 1`), keeping `lobbyPlaylist` at all 3 Lobby tracks (`Lobby.mp3`, `Lobby2.mp3`, `A Zombie's Heart.mp3`) and preserving the full 6-track selectable catalog in the Dashboard Music Manager UI.
2. **`unity/Assets/_Project/Editor/DashboardTunableWatcher.cs`:**
   - Added `DashboardTunableWatcher.ForceSyncAllFromProjectState()` to unconditionally re-read `docs/project-state.json` + `music/`, flush `VIPRadioPlaylistConfig.asset` via `AssetDatabase.SaveAssets()`, and reload `VIPRadioPlaylistConfig.LoadDefault(forceReload: true)`.
   - Routed `SyncFromMenu()` through `ForceSyncAllFromProjectState()`.
3. **`unity/Assets/_Project/Editor/QuestProjectConfigurator.cs` & `ValveIndexProjectConfigurator.cs`:**
   - Wired `DashboardTunableWatcher.ForceSyncAllFromProjectState()` at the start of both `BuildQuestApk()` and `BuildValveIndexPcvrPackage()` so Dashboard edits saved while Unity Editor is closed are guaranteed baked into headless APK and PCVR builds.
4. **`MT45MusicManagerAndPlaylistVerification.cs` & `MT47ShopAndGameOverVIPRadioVerification.cs`:**
   - Aligned default shopping playlist assertions to `ShoppingClipCount == 1` (`Shopping.mp3` -> `FM Static` -> `Silence` -> `Shopping.mp3`).

## Headless QA Gate Results
- **`QA Gate MT-45`:** `3/3 PASS (0 FAIL)` — `lobby3=True (count=3)`, `shop1=True (count=1)`, `lockedClips=True`, `stops=True`, `radiiMetersOk=True`, `afterRemove=2`, `afterRestore=3`, `utf8Bom=False`.
- **`QA Gate MT-47`:** `4/4 PASS (0 FAIL)` — Shop A `0.42 vol / 0.35m-1.65m / gainAt1.70m=0.0000`, non-owner `1UL` rejected, owner `0UL` cycles `Shopping -> FM Static -> Silence -> Shopping` without affecting Shop B, Game Over locked radio `0.52 vol / 3.50m-28.00m / 0 buttons`, `leakedMats=0`.
- **`MT-23` Suite 9:** `6/6 PASS (0 FAIL)` — `uncleanedLeaks=0`, `testingImports=0`, `hotPathViolations=0`, `unguardedOVR=0`, `hoverGC=0B`.
