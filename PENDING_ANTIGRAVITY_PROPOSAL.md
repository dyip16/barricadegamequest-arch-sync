# QA Gate MT-63 (`bl-63`) — Verification Report

- **Timestamp:** `2026-12-21 09:49 EST`
- **Status:** **PASS (`15/15` checks across `MT-63`, `MT-35`, and `MT-23` Suite 9; `0` CS errors/warnings; `0` material leaks)**

## Changes Delivered
1. **Phase-Gated Lobby Root Hiding (`MainGameplayMatchController.cs`, `SessionLaunchGateController.cs`, `MainGameplaySceneBuilder.cs`):**
   - Added explicit serialized/auto-resolved references on `MainGameplayMatchController` for `lobbyFloatingPodsRoot`, `lobbyFoldableStationsRoot`, and `lobbyHeroTitleCard` alongside `cabinLobbyShellRoot`, wired in `MainGameplaySceneBuilder.cs`.
   - Added `SetLobbyRootsVisibilityForPhase(bool inLobby, bool isFullVR)` in `SyncEnvironmentForCurrentState` (and `HandleGameOver`): whenever `WavePhase != WavePhase.Lobby` (`PrepWave1`, `ActiveWave`, `ShoppingBreak`, `GameOver`), `CabinLivingRoomLobby`, `LobbyFloatingPodsRoot`, `LobbyFoldableStations`, and `lobbyHeroTitleCard` (plus MR hero title card & `LobbyFloatingPodManager.SetLobbyStationsVisible(false)`) immediately deactivate (`activeInHierarchy == false`), and restore cleanly on `ReturnToLobby` (preserving pre-lobby Launch Gate blackout while `!IsGateCompleted`).
2. **Project-Wide `Occluded3DText` Depth-Tested Labels (`RuntimeMaterialCache.cs`, `World3DPushButton.cs`, `MainGameplaySceneBuilder.cs`):**
   - Enhanced `RuntimeMaterialCache.GetOccludedTextMaterial(Font)` to cache per-`Font` `BarricadeGameQuest/Occluded3DText` (`ZTest LEqual`) materials with `_Color = Color.white` (cleaned in `ReleaseAll()`) and added `RuntimeMaterialCache.ApplyOccludedTextMaterial(TextMesh)`.
   - Created persistent serialized shared material asset `unity/Assets/_Project/Art/Materials/Mat_Occluded3DText_Default.mat` and bound it across all serialized `TextMesh`es in `MainGameplay.unity` (`StaticLabelText`, `HeaderPlaque_Text`, and scene-wide sweep).

## Headless Verification Gates
- `MainGameplaySceneBuilder.BuildMainGameplayScene`: **PASS** (`ExitCode=0`)
- `MT63LobbyHideAndOccludedTextQAVerification.RunQAGateMT63`: **4/4 PASS** (`5/5` serialized scene `TextMesh`es occluded, `44/44` runtime `TextMesh`es occluded, `0` `GUI/Text Shader`, all 4 Lobby roots hidden in `PrepWave1`/`ActiveWave`/`ShoppingBreak`/`GameOver` and restored on `Lobby`)
- `MT35SinglePodLobbyUIDeduplicationQAVerification.RunQAGateMT35`: **5/5 PASS** (`56` texts checked, `0` overflows, `0` overlapping colliders)
- `MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard`: **6/6 PASS** (`uncleanedLeaks=0`, `testingImports=0`, `hotPathViolations=0`, `hoverGC=0B`)
