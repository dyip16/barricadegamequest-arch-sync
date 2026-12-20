# QA Gate TC-RB05 — Board to Death MR 3D Title Card, Pitch-Black Launch Gate Void & Layers 1–2 Rebrand (`RB-04`, `TC-01`, `TC-02`, `RB-05`)

- **Date:** `2026-12-20 18:48 -05:00`
- **Status:** **HARD STOP AT `QA Gate TC-RB05`** (`bl-24`, `p7-2`, `Phase 6`, and `Phase 8` held strictly `"in_progress"` under Honest-Gate rule pending live Quest 3 hardware soak; `p8-3c` ready for optional manual Layer 3 GitHub/folder rename cutover)

---

## 1. Automated Verification Results (`28/28 PASS` + `82/82` FBX Budget Audit PASS)

1. **`TitleCardAndRebrandQAVerification.RunQAGateTCRB05()` — `7/7 PASS`:**
   - **Title Card FBX & Prefab (`TC-01`):** `titlecard_board_to_death_mr.fbx` + `SPECIAL_TitleCard_BoardToDeathMR.prefab` = **`4,002` tris** (`<= 4,500`), `PART_MR_Badge` sub-pivot at `localPos=(0.46, -0.34, -0.04)` / `worldPos=(0.46, -0.34, -0.04)` (natively facing `-Z` toward viewer), **`0` Unity Lights**, zero-GC `TitleCardIdleAnimator` wired (`±3.5°` pendulum sway + MPB neon pulse), **`QuestBudgetAuditor` `82/82 PASS`** (`OverBudget=0`, `MissingMats=0`).
   - **DevRoom Exhibit:** `DevRoom.unity` contains `Exhibit_asset-SPECIAL-TitleCard_BoardToDeathMR`.
   - **MainGameplay Hero Mount:** `MainGameplay.unity` wired (`titleCardPrefab` assigned, `Lobby_Hero_TitleCard_BoardToDeathMR` parented under `Host_Control_Board` inside `LobbyFoldableStations` so `LobbyFloorTransition` folds it automatically on Wave 1).
   - **Screen 0 Pitch-Black Boot Void (`TC-02`):** `Main Camera.clearFlags == SolidColor`, `backgroundColor == RGBA(0,0,0,1)`, `RenderSettings.skybox == null`, `ARCameraManager.enabled == false`, `CabinLivingRoomLobby.activeSelf == false`, local `VRWaistToolbelt.activeSelf == false`, `BootTitleCardVisible == true`.
   - **Screen 6 MR Mapping Handoff:** `AwaitingMRSpaceSetup` hides Boot Title Card (`BootTitleCardVisible == false`) and enables URP alpha-safe Quest Passthrough (`backgroundColor.a == 0.00`, `IsCameraAlphaPassthroughSafe == true`, `ARCameraManager.enabled == true`).
   - **Screen 7 Full-VR Completion:** `CompleteGateImmediateForAutomatedTests(FullVR)` restores `RenderSettings.skybox` (`mat_evening_sunset_skybox.mat`) + `CameraClearFlags.Skybox`, activates `CabinLivingRoomLobby` & `VRWaistToolbelt`, hides Boot Title Card, and activates `Lobby_Hero_TitleCard_BoardToDeathMR` above `Host_Control_Board`.
   - **Layer 1 Rebrand Packaging:** `PlayerSettings.productName == "Board to Death MR"`, Android `applicationIdentifier == "com.dyip16.boardtodeathmr"` (preserving `namespace BarricadeGameQuest.*`, custom shaders, and `LanDiscoveryService` UDP magic bytes).
2. **`MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard()` — `6/6 PASS`:**
   - `MaterialLeakCheck`: `scanned=105`, `managedNewMat=9`, `uncleanedLeaks=0`
   - `ZeroTestingDependencyCheck`: `prodScripts=94`, `testingImports=0`, `hotPathViolations=0`, `unguardedOVR=0`
   - `UnifiedWeaponHolsterCheck`: `hoverGC=0B`
   - `0` CS errors, `0` CS warnings.
3. **`Batch3LaunchGateAndRoomSchemaVerification.VerifyBatch3LaunchGateAndRoomSchema()` — `15/15 PASS`** (`0` regressions).
4. **Post-Build Integrity:**
   - `GraphicsSettings.asset` `m_AlwaysIncludedShaders`: **3/3 Intact** (`ComicHorrorToon`, `MRPassthroughDepthOccluder`, `Occluded3DText`).
   - `EditorBuildSettings.asset`: `Assets/_Project/Scenes/MainGameplay.unity` at `buildIndex 0`.

---

## 2. Fresh Rebranded Standalone Release Artifacts (`Board to Death MR`)

| Target Platform | Artifact Path | Size | Last Write Timestamp | SHA-256 Hash |
| :--- | :--- | :--- | :--- | :--- |
| **Meta Quest 3 / 3S (ARM64 Vulkan APK)** | `builds/BoardToDeathMR.apk` (`com.dyip16.boardtodeathmr`) | **`153.32 MB`** (`160,765,588` bytes) | `2026-12-20 18:46:11 -05:00` | `B2F276DB071449EDBA13A9E51652D6115EA2F0CBF0F1CDAE3E484E842F43010B` |
| **Valve Index PCVR (Win64 OpenXR)** | `builds/PCVR_ValveIndex/` (`219` files) | **`370.15 MB`** (`388,125,871` bytes) | — | — |
| ↳ Win64 Launcher | `builds/PCVR_ValveIndex/BoardToDeathMR.exe` | `0.64 MB` (`667,136` bytes) | `2026-12-20 18:47:42 -05:00` | `281A43F39D6083EAA0F2C2CB496EE53B62B62123DD20C1F52D7A4591CF615AE1` |
| ↳ Game Assembly | `builds/PCVR_ValveIndex/BoardToDeathMR_Data/Managed/Assembly-CSharp.dll` | — | `2026-12-20 18:47:43 -05:00` | `39CFC23028B750A7152B7F48D7DBEDACFA0AB9B7D30ACCD63F518EAE3EC5DBFA` |

---

## 3. One-Line Live Hardware Deploy & Soak Commands (`adb devices = 0` at gate time)

```powershell
# Deploy fresh BoardToDeathMR.apk, remove legacy com.barricadegamequest.mr placeholder & launch:
powershell -NoProfile -ExecutionPolicy Bypass -File "E:\Antigravity Projects\BarricadeGameQuest\scripts\deploy-quests.ps1" -UninstallLegacyPlaceholder -Launch

# Run 15-minute live Quest 3 soak telemetry capture (>=72 FPS, <120 DC, <2.2 GB PSS, 0 logcat errors):
powershell -NoProfile -ExecutionPolicy Bypass -File "E:\Antigravity Projects\BarricadeGameQuest\scripts\capture-quest-soak-telemetry.ps1" -DurationSeconds 900 -DeployFirst -LaunchApp
```

---

## 4. Layer 3 (`p8-3c`) Optional Manual GitHub & Local Folder Cutover Checklist
When ready to rename the GitHub repos & local folder cleanly (zero C# namespace churn required):
1. Rename private repo on GitHub: `dyip16/BarricadeGameQuest` -> `dyip16/BoardToDeathMR` (`gh repo rename BoardToDeathMR --repo dyip16/BarricadeGameQuest`).
2. Rename public arch-sync mirror on GitHub: `dyip16/barricadegamequest-arch-sync` -> `dyip16/boardtodeathmr-arch-sync` (`gh repo rename boardtodeathmr-arch-sync --repo dyip16/barricadegamequest-arch-sync`).
3. Update main repo remote & sync mirror remote in 2 commands:
   - `git remote set-url origin https://github.com/dyip16/BoardToDeathMR.git`
   - `powershell -NoProfile -ExecutionPolicy Bypass -File scripts/sync-gemini-spec.ps1 -MirrorRemoteUrl "https://github.com/dyip16/boardtodeathmr-arch-sync.git"`
4. Close Unity / Dashboard, rename `E:\Antigravity Projects\BarricadeGameQuest` -> `E:\Antigravity Projects\BoardToDeathMR` (optional), and re-open in Unity Hub & Dashboard.
