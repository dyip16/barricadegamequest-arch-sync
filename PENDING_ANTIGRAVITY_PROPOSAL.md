# QA Gate RELEASE — Phase 8 Standalone Packaging & Live Soak-Gate Binding (`RB-01`..`RB-03`)

- **Date:** `2026-12-20 18:22 -05:00`
- **Status:** **HARD STOP AT `QA Gate RELEASE`** (Honest-Gate Lock Active — `bl-24`, `p7-2`, `Phase 6`, and `Phase 8` held strictly `"in_progress"` pending live Quest 3 hardware soak)
- **Baseline:** Post-Phase-7 (`eced341` / `ebd630a` / `RB-03` re-verified)

---

## 1. Post-Build Verification (`MT-23` Suite 9 — Zero Dirty State / Zero Regressions)
- **Unity Editor Process Pre-Check:** `0` running Unity instances (`NO_UNITY_RUNNING`)
- **Command:** `BarricadeGameQuest.EditorTools.MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard` (`-batchmode -nographics -quit`)
- **Result:** **`6/6 PASS`** (`0` CS errors, `0` CS warnings, `0` dirty Unity files, `Exiting batchmode successfully now!`)
  1. `MaterialLeakCheck`: **PASS** (`scanned=104`, `managedNewMat=9`, `uncleanedLeaks=0`, `cacheReuse=True`, `releaseAll=True`)
  2. `OverlayPriorityCheck`: **PASS** (`midStack=True`, `gameOverDominates=True`, `lowerPreserved=True`, `hiddenWhenEmpty=True`)
  3. `LimbCrippleSyncCheck`: **PASS** (`1Leg=True`, `2LegCrawl=True`, `4LimbHop=True`, `finalMask=15`, `attackCap=HelplessWiggle`)
  4. `SquirtsFaceLatchCheck`: **PASS** (`leap=True`, `latched=True`, `FaceGrabBite=True`, `2sDelta=2.0HP`, `handPullOff=True`, `shootOff=True`)
  5. `UnifiedWeaponHolsterCheck`: **PASS** (`prefabs=5/5`, `waistZ=True`, `passThruSpheres=True`, `freeSlot2=True`, `freeSlot3=True`, `nail5sReturn=True`, `hoverGC=0B`)
  6. `ZeroTestingDependencyCheck`: **PASS** (`prodScripts=93`, `testingImports=0`, `hotPathViolations=0`, `unguardedOVR=0`)
- **Build Target Switch Integrity Check:**
  - `unity/ProjectSettings/GraphicsSettings.asset` `m_AlwaysIncludedShaders`: **3/3 Intact** (`ComicHorrorToon`, `MRPassthroughDepthOccluder`, `Occluded3DText`)
  - `unity/ProjectSettings/EditorBuildSettings.asset`: `Assets/_Project/Scenes/MainGameplay.unity` at `buildIndex 0` (`enabled: 1`)

---

## 2. Compiled Release Artifacts on Disk (Unmodified from `RB-01` — Zero Recompile)

| Target Platform | Artifact Path | Size | Last Write Timestamp | SHA-256 Hash |
| :--- | :--- | :--- | :--- | :--- |
| **Meta Quest 3 / 3S (Android ARM64 Vulkan OpenXR)** | `builds/BarricadeGameQuest.apk` | **`153.21 MB`** (`160,654,320` bytes) | `2026-12-20 18:09:23 -05:00` | `3C63C1B3DBF1FEC124B2C5AC8772F3292729480A661F44A1871647A5FBAC2BFE` |
| **Valve Index PCVR (Windows x86_64 OpenXR)** | `builds/PCVR_ValveIndex/` (`218` files) | **`369.01 MB`** (`386,932,102` bytes) | — | — |
| ↳ Win64 Launcher Stub | `builds/PCVR_ValveIndex/BarricadeGameQuest.exe` | `0.64 MB` (`667,136` bytes) | `2026-12-18 15:23:56 -05:00` | `281A43F39D6083EAA0F2C2CB496EE53B62B62123DD20C1F52D7A4591CF615AE1` |
| ↳ Compiled Game Assembly | `builds/PCVR_ValveIndex/BarricadeGameQuest_Data/Managed/Assembly-CSharp.dll` | — | `2026-12-20 18:12:35 -05:00` | `B117CCF2BDB3404B61E650BC9EF7DE4DE05B61BF698B985AB999E65719611E5A` |

---

## 3. Honest-Gate State & ADB Status
- **`adb devices`:** `0` authorized Quest headsets currently connected.
- **Dashboard & GDD Lockstep (`docs/project-state.json` UTF-8 no BOM + `docs/MASTER_GDD.md`):**
  - `backlog[id="bl-24"]` (`MT-24`): **`"in_progress"`** (`updatedAt: "2026-12-20 18:22"`)
  - `Phase 6`: **`"in_progress"`**
  - `Phase 8`: **`"in_progress"`**
  - `Phase 8 -> p7-2`: **`"in_progress"`** (`rb-01`, `rb-02`, `rb-03` = `"done"`; `rb-soak` = `"todo"`)
  - Verified live via `http://localhost:8787/api/state` (`HAS_BOM=False`).
  - *(Note: Refresh any open Dashboard browser tab at `http://localhost:8787/` before clicking Save so stale client-side state does not overwrite disk.)*

---

## 4. Exact One-Line PowerShell Commands for Live Hardware Deploy & Soak Telemetry

### Pair Wireless ADB (USB-C Connected Once):
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "E:\Antigravity Projects\BarricadeGameQuest\scripts\deploy-quests.ps1" -PairWifi
```

### Wireless / USB ADB Push-to-All & Launch:
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "E:\Antigravity Projects\BarricadeGameQuest\scripts\deploy-quests.ps1" -Launch
```

### 15-Minute Live Quest 3 Soak Telemetry Capture (`>= 72 FPS`, `< 120` DC, `< 2.2 GB` PSS, `0` Logcat Errors):
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "E:\Antigravity Projects\BarricadeGameQuest\scripts\capture-quest-soak-telemetry.ps1" -DurationSeconds 900 -DeployFirst -LaunchApp
```
