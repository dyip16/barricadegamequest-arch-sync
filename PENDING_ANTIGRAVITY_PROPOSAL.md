# QA Gate RELEASE — Phase 8 Standalone Release Packaging & Deployment (`RB-01`, `RB-02`)

- **Gate Status:** **HARD STOP — READY FOR LIVE HEADSET PLAYTESTING & APPROVAL**
- **Timestamp:** `2026-12-20 18:15 -05:00`
- **Private Repo Commit:** `BarricadeGameQuest` `main` @ `ebd630a` (built atop approved `QA Gate HH` @ `eced341`)
- **Engine & Packages:** Unity `6000.3.30f1` (URP `17.3.0`, OpenXR `1.16.1`, `com.unity.xr.meta-openxr@2.1.0`, `com.unity.xr.arfoundation@6.0.5`, `com.unity.xr.hands@1.5.0`, XRI `3.0.7`, Unity NGO `2.2.0`)
- **Dashboard:** `http://localhost:8787/` (`HTTP 200`, `docs/project-state.json` `JSON_VALID=True`, `HAS_BOM=False`)

---

## 1. `RB-01` — Build & OpenXR Validation Fix Summary

### OpenXR Project Validation Fix (Caught During Initial Android Build)
- The first Android APK attempt failed OpenXR Project Validation because `QuestProjectConfigurator.ConfigureForQuest()` still enabled deprecated `OculusQuestFeature` alongside `MetaQuestFeature` (`Oculus Quest Feature for Android platform is deprecated, please enable Meta Quest Feature instead`).
- **Authorized Fix Applied (`1` C# Editor file + serialized OpenXR asset):**
  - `unity/Assets/_Project/Editor/QuestProjectConfigurator.cs`: Explicitly disables deprecated `OculusQuestFeature`, keeps `MetaQuestFeature`, AR Foundation Passthrough (`ARSessionFeature`, `ARCameraFeature`, `AROcclusionFeature`, `ARAnchorFeature`), and `HandTracking` enabled, and calls `EditorApplication.Exit(1)` in batchmode if `BuildPipeline.BuildPlayer` fails.
  - `unity/Assets/XR/Settings/OpenXR Package Settings.asset`: Updated `OculusQuestFeature Android` `m_enabled: 1 -> 0` (leaving `MetaQuestFeature`, Touch Plus/Pro/Oculus Touch profiles, AR Foundation features, and `HandTracking` enabled).
- **Caller Audit:** Verified all callers of `QuestProjectConfigurator.ConfigureForQuest()` (`MainGameplaySceneBuilder.cs:58`, `:434`) remain signature-compatible.

---

## 2. Standalone Release Build Manifest (`RB-01`)

| Target Platform | Artifact Path | Size | Build Timestamp | SHA-256 Hash | Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Meta Quest 3 / 3S (Android ARM64 / IL2CPP / Vulkan / OpenXR)** | `E:\Antigravity Projects\BarricadeGameQuest\builds\BarricadeGameQuest.apk` | **`153.21 MB`** (`160,654,320` bytes) | `2026-12-20 18:09:23 -05:00` | `3C63C1B3DBF1FEC124B2C5AC8772F3292729480A661F44A1871647A5FBAC2BFE` | **`EXIT=0` PASS** (`0` CS errors, `9` Meta XR Audio refs, Vulkan shaders compiled) |
| **Valve Index Windows PCVR (Win64 x86_64 / D3D11 / OpenXR SteamVR)** | `E:\Antigravity Projects\BarricadeGameQuest\builds\PCVR_ValveIndex\BarricadeGameQuest.exe` | **`369.01 MB`** total (`386,932,102` bytes across `218` files; launcher `.exe`: `0.64 MB` / `667,136` bytes) | `2026-12-20 18:12:35 -05:00` (`Assembly-CSharp.dll`; `globalgamemanagers` `18:12:29 -05:00`; engine stub `.exe` `2026-12-18 15:23:56 -05:00`) | `281A43F39D6083EAA0F2C2CB496EE53B62B62123DD20C1F52D7A4591CF615AE1` (`.exe`) | **`EXIT=0` PASS** (`0` CS errors, D3D11 shaders compiled) |

---

## 3. Post-Build Integrity & ADB Deployment Check

- **Always-Included Shaders (`unity/ProjectSettings/GraphicsSettings.asset`):** Verified all 3 custom shaders remain intact after switching build targets (`Android -> Win64`):
  - `3f0b4ecd0b3a73a43a0e08e4e46e5f2c` (`ComicHorrorToon`)
  - `226c37ec199e48948937553543d20367` (`MRPassthroughDepthOccluder`)
  - `f1f884fdec8e6a043aebd398f743c604` (`Occluded3DText`)
  - Confirmed all 3 compiled and serialized in `builds/build_quest_apk.log` (`0` stripped shaders).
- **Scene Build Order (`unity/ProjectSettings/EditorBuildSettings.asset`):** Verified `Assets/_Project/Scenes/MainGameplay.unity` remains at `buildIndex 0` (`enabled: 1`) and `Assets/_Project/Scenes/DevRoom.unity` at `buildIndex 1` (`enabled: 1`).
- **ADB Push-to-All Check (`adb devices` via `C:\Users\dyip1\AppData\Local\Android\Sdk\platform-tools\adb.exe`):**
  - `0 ADB devices currently connected — APK ready for one-command scripts/deploy-quests.ps1 push`

---

## 4. `RB-02` Lockstep Documentation & Live Architect Sync

- Updated `docs/project-state.json` (UTF-8 no BOM, `JSON_VALID=True`, `HAS_BOM=False`, Dashboard `http://localhost:8787/` `HTTP 200`) with `rb-01` (`done`), `rb-02` (`done`), and `rb-03` (`todo` — live headset push & soak test) under Phase 8 `p7-2` plus `bl-24.verificationSummary`.
- Updated `docs/MASTER_GDD.md` (`§9` Release Packaging & `§11` Living Document Change Log) in lockstep.
- Pushed `BarricadeGameQuest` `main` @ `ebd630a` (clean working tree; reverted incidental URP prefilter cache diff on `Mobile_RPAsset.asset`).
- Published verbatim `QA Gate RELEASE` manifest to `docs/gemini-sync/PENDING_ANTIGRAVITY_PROPOSAL.md` and synced `barricadegamequest-arch-sync`.

---

## 5. Next Action (Awaiting User / Architect Go-Ahead)

1. Connect Meta Quest 3 / 3S headset(s) over USB-C or Wireless ADB and run:
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File "e:\Antigravity Projects\BarricadeGameQuest\scripts\deploy-quests.ps1" -Launch
   ```
   (or click **Push Latest APK** on the Dashboard `Quest Push-to-All` tab at `http://localhost:8787/`).
2. Launch `builds/PCVR_ValveIndex/BarricadeGameQuest.exe` with SteamVR active on Valve Index for cross-platform co-op / Full-VR playtesting.
3. Capture live Quest 3 soak telemetry via `scripts/capture-quest-soak-telemetry.ps1` and report any live headset feedback for targeted Phase 8 polish.
