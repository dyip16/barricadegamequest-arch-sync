# QA Gate RELEASE — Phase 8 Standalone Release Packaging & Live Soak-Gate Binding (`RB-01`, `RB-02`, `RB-03`)

- **Gate Status:** **HARD STOP — READY FOR LIVE HEADSET PLAYTESTING & SOAK TELEMETRY**
- **Timestamp:** `2026-12-20 18:17 -05:00`
- **Private Repo Commit:** `BarricadeGameQuest` `main` @ `0872dc3` (packaging commit `ebd630a` built atop approved `QA Gate HH` @ `eced341`)
- **Engine & Packages:** Unity `6000.3.30f1` (URP `17.3.0`, OpenXR `1.16.1`, `com.unity.xr.meta-openxr@2.1.0`, `com.unity.xr.arfoundation@6.0.5`, `com.unity.xr.hands@1.5.0`, XRI `3.0.7`, Unity NGO `2.2.0`)
- **Dashboard:** `http://localhost:8787/` (`HTTP 200`, `docs/project-state.json` `JSON_VALID=True`, `HAS_BOM=False`)

---

## 1. Post-Build `MT-23` Architecture & Performance Guard (`RB-03` Step 1)

Executed headless (`-batchmode -nographics -quit`) **after** the `Android` and `Win64` target switches and release builds (zero dirty Unity files created):
- **Exit Code:** `0` | **CS Errors:** `0` | **Project Warnings:** `0`
- **Suite 9 Result:** **`100% PASS (6/6 PASS)`** (`2026-12-20 18:16:11`):
  1. `MaterialLeakCheck`: `scanned=104 scripts, managedNewMat=9, uncleanedLeaks=0, cacheReuse=True, releaseAll=True`
  2. `OverlayPriorityCheck`: `midStack=True (a=0.71), gameOverDominates=True, lowerPreserved=True, hiddenWhenEmpty=True`
  3. `LimbCrippleSyncCheck`: `1Leg=True, 2LegCrawl=True, 4LimbHop=True, finalState=TorsoHopAllLimbsBroken, finalMask=15, attackCap=HelplessWiggle`
  4. `SquirtsFaceLatchCheck`: `leap=True, latched=True, FaceGrabBite=True, 2sDelta=2.0HP, handPullOff=True, shootOff=True`
  5. `UnifiedWeaponHolsterCheck`: `prefabs=5/5, waistZ=True, passThruSpheres=True, grab=True, freeSlot2=True, draw=True, fire=True(6->5), reload=True, freeSlot3=True, nail5sReturn=True, hoverGC=0B`
  6. `ZeroTestingDependencyCheck`: `prodScripts=93, testingImports=0, hotPathViolations=0, unguardedOVR=0`
- **Settings Integrity:** `GraphicsSettings.asset` `m_AlwaysIncludedShaders` (`ComicHorrorToon`, `MRPassthroughDepthOccluder`, `Occluded3DText`) and `EditorBuildSettings.asset` (`MainGameplay.unity` at `buildIndex 0`) verified intact.

---

## 2. Verified On-Disk Standalone Release Artifacts (`RB-01` — Not Rebuilt in `RB-03`)

| Target Platform | Artifact Path | Size | Last-Write Timestamp | SHA-256 Hash |
| :--- | :--- | :--- | :--- | :--- |
| **Meta Quest 3 / 3S (ARM64 / IL2CPP / Vulkan / OpenXR)** | `E:\Antigravity Projects\BarricadeGameQuest\builds\BarricadeGameQuest.apk` | **`153.21 MB`** (`160,654,320` bytes) | `2026-12-20 18:09:23 -05:00` | `3C63C1B3DBF1FEC124B2C5AC8772F3292729480A661F44A1871647A5FBAC2BFE` |
| **Valve Index Windows PCVR (Win64 x86_64 / D3D11 / OpenXR SteamVR)** | `E:\Antigravity Projects\BarricadeGameQuest\builds\PCVR_ValveIndex\BarricadeGameQuest.exe` | **`369.01 MB`** total (`386,932,102` bytes across `218` files; launcher `.exe`: `0.64 MB` / `667,136` bytes) | `Assembly-CSharp.dll`: `2026-12-20 18:12:35 -05:00` (`.exe` engine stub: `2026-12-18 15:23:56 -05:00`) | `.exe`: `281A43F39D6083EAA0F2C2CB496EE53B62B62123DD20C1F52D7A4591CF615AE1`<br>`Assembly-CSharp.dll`: `B117CCF2BDB3404B61E650BC9EF7DE4DE05B61BF698B985AB999E65719611E5A` |

---

## 3. Strict Honest-Gate Binding (`docs/project-state.json` & `docs/MASTER_GDD.md`)

- **ADB Status:** `adb devices` = `0` currently connected Quest 3 / 3S headsets.
- **Honest-Gate Lock Verified:** Because no physical Quest 3 headset was attached for a real `15`-minute hardware soak, all four live-soak-gated tracker items remain strictly **`"in_progress"`**:
  - `backlog[id="bl-24"]` (`MT-24`): `"in_progress"` (bound to fresh `153.21 MB` APK, `369.01 MB` PCVR, SHA-256 hashes & post-build `MT-23` `6/6 PASS`)
  - `Phase 8 -> p7-2`: `"in_progress"` (`rb-01`, `rb-02`, `rb-03` = `"done"`; `rb-soak` = `"todo"`)
  - `Phase 6`: `"in_progress"`
  - `Phase 8`: `"in_progress"`
- **Unlock Criteria to Close `bl-24`, `p7-2`, `Phase 6`, and `Phase 8`:** Real `15`-minute live Quest 3 soak via `scripts/capture-quest-soak-telemetry.ps1` verifying `>= 72 FPS`, `< 120` draw calls, `< 2.2 GB` PSS RAM, and `0` `adb logcat` errors / URP shadow warnings.

---

## 4. Exact One-Line PowerShell Commands for Live Headset Deployment & Soak

- **Wireless ADB Push-to-All & Launch (`scripts/deploy-quests.ps1`):**
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File "E:\Antigravity Projects\BarricadeGameQuest\scripts\deploy-quests.ps1" -Launch
  ```
- **Deploy + Launch + 15-Minute Live Quest 3 Soak Telemetry Capture (`scripts/capture-quest-soak-telemetry.ps1`):**
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File "E:\Antigravity Projects\BarricadeGameQuest\scripts\capture-quest-soak-telemetry.ps1" -DurationSeconds 900 -DeployFirst -LaunchApp
  ```
