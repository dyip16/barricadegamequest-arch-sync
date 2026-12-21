# QA Gate MT-38 — Cross-Platform VR Screenshot Chord & Fresh Release Package Rebuild

- **Timestamp:** `2026-12-20 22:30 -05:00`
- **Backlog Item:** `bl-38` (`MT-38`) — Marked **`done`** (UTF-8 no BOM)
- **Honest-Gate Status:** `bl-24` (`MT-24`), `Phase 8 -> p7-2`, `Phase 6`, and `Phase 8` remain strictly **`in_progress`** until a physical Meta Quest 3 headset connects over ADB and passes the 15-minute live hardware soak via `scripts/capture-quest-soak-telemetry.ps1`.

---

## 1. Summary of Changes Implemented (`MT-38`)
1. **OpenXR Menu Button Support (`CrossPlatformVRInput.cs`):**
   - Exposed `menuButtonAction` (`<XRController>{LeftHand|RightHand}/menu` + `/menuButton`) with zero-alloc `UnityEngine.XR.CommonUsages.menuButton` fallback alongside `secondaryButton` (`B`/`Y`) and `triggerValue`.
2. **Zero-GC Cross-Platform Screenshot Controller (`VRScreenshotCaptureController.cs`):**
   - Created `BarricadeGameQuest.XR.VRScreenshotCaptureController` (zero `Testing` imports, zero unmanaged materials, zero `File.*` calls inside `Update()`, registered in `StaticRegistryResetter.cs`).
   - Wired onto `XR Origin` via `XROriginSceneHelper.CreateOrReplaceXROrigin(...)` and re-baked into both `MainGameplay.unity` and `DevRoom.unity`.
   - Captures a timestamped mono-safe URP PNG (`1600×900`) whenever the player holds `Menu` (or non-conflicting `Left Secondary B/Y` fallback when SteamVR / Quest OS reserves System/Menu) + pulls either `Trigger >= 0.85` for `0.15s`, or presses desktop `F12`, gated by a shared `1.0s` cooldown (`0 B` GC when idle).
   - Resolves output directory to `builds/Screenshots/BoardToDeathMR_yyyyMMdd_HHmmss.png` on PCVR/Editor and `Application.persistentDataPath/Screenshots/` on Android/Quest 3, writing asynchronously off the main thread in Play Mode.
   - Plays canonical shutter click SFX (`mirror_calib_shutter_snap`, preserving `139/139` zero-orphan SFX parity) and a brief dual-hand haptic pulse via `VRHapticsManager`.
3. **Lobby Pod Controls & Controller Diagram Documentation (`LobbyFloatingPodManager.cs`):**
   - Listed the VR & F12 screenshot chord on both the Pod `CONTROLS` sub-tab (`SubTabInfo`) and the Headset Controller Diagram footer (`DiagramScreenshotHint`), verified `0` text margin overflow in `MT-35`.
4. **Permanent Android OpenXR Guard Fix (`MainGameplaySceneBuilder.cs`):**
   - Updated `MainGameplaySceneBuilder.cs` to explicitly disable deprecated Android `OculusQuestFeature` (`feat.enabled = false`), matching `QuestProjectConfigurator.cs` so re-baking `MainGameplay.unity` never re-enables it.

---

## 2. Verification Gate Matrix (`50/50` Assertions + `82/82` FBXs PASS, `0` FAIL)

| Suite / Gate | Exit | Result | Key Verified Metrics |
| :--- | :---: | :---: | :--- |
| **`QA Gate MT-38`** (`MT38VRScreenshotAndReleaseQAVerification`) | `0` | **5/5 PASS** | `mainWired=True`, `devWired=True`, `menuActionsBound=True`, `podControls=True`, `diagramHint=True`; Menu+Trigger (`133,479 B` PNG, `haptics=2`), Left Secondary B/Y+Trigger (`133,479 B` PNG), Desktop `F12` (`133,479 B` PNG), `1.0s` cooldown blocks double-capture; **`gcDelta=0B`** across `120` idle/partial ticks; `mainIndex0=True`, all 3 Always-Included shaders intact, `oculusQuestDisabled=True`. |
| **`MT-23` Suite 9** (Pre-Build & Post-Build) | `0` | **6/6 PASS** | `scanned=106`, `uncleanedLeaks=0`, `prodScripts=95`, `testingImports=0`, `hotPathViolations=0`, `unguardedOVR=0`, `hoverGC=0B`. |
| **`QuestBudgetAuditor`** | `0` | **82/82 PASS** | `104,744` total library triangles, `0` over-budget (`>8k` tris), `0` missing materials. |
| **`MT-31`** (Full-VR Interior Lighting & Wiring) | `0` | **10/10 PASS** | Zero regressions across all 4 room themes. |
| **`MT-32`** (Flush Barricading & MR Fragile Caution) | `0` | **6/6 PASS** | Zero regressions. |
| **`MT-33`** (Universal Barricade & Interior Archway AI) | `0` | **5/5 PASS** | Zero regressions. |
| **`MT-34`** (Theatrical Pre-Lobby Spotlight & Cabin Reveal) | `0` | **4/4 PASS** | Zero regressions. |
| **`MT-35`** (Single-Pod Lobby UI & Readability) | `0` | **5/5 PASS** | Zero text margin overflows & zero overlapping colliders with new screenshot chord hints. |
| **`MT-36`** (Tactical Glove Isolated-Finger Weights) | `0` | **5/5 PASS** | Zero regressions. |
| **`MT-37`** (Exterior Lobby Zombies & 3D Timber Frames) | `0` | **4/4 PASS** | Zero regressions. |

---

## 3. Fresh Release Package Manifest (Post-`MT-44` & `MT-38`)

### Meta Quest 3 / 3S ARM64 Vulkan APK (`com.dyip16.boardtodeathmr`)
- **Output Path:** `builds/BoardToDeathMR.apk`
- **File Size:** `154.20 MB` (`161,695,608 bytes`)
- **Last Write:** `2026-12-20 22:24:30 -05:00`
- **SHA-256:** `3CEC7891858D0E2C8B0D30398EF04FF61130BB074D2461EEE9D47C244C26239C`
- **Android OpenXR Guard:** `OculusQuestFeature` disabled (`m_enabled: 0`); `MetaQuestFeature`, AR Foundation Passthrough, and `HandTracking` enabled; Always-Included Shaders (`ComicHorrorToon`, `MRPassthroughDepthOccluder`, `Occluded3DText`) & `MainGameplay.unity` (`buildIndex 0`) intact.

### Valve Index Windows x86_64 PCVR OpenXR Package
- **Output Path:** `builds/PCVR_ValveIndex/BoardToDeathMR.exe`
- **Total Package Size:** `372.64 MB` across `219` files
- **Launcher `.exe`:** `0.64 MB` (`667,136 bytes`) | SHA-256: `281A43F39D6083EAA0F2C2CB496EE53B62B62123DD20C1F52D7A4591CF615AE1`
- **Compiled `Assembly-CSharp.dll`:** `2026-12-20 22:27:17 -05:00` | SHA-256: `B7F67CD542FDA0D5ADEF998D88EB14A7AE4BDB147DDF4A280F596FE1EDAFDA80`

---

## 4. ADB Deploy & Live Hardware Soak Commands (`bl-24`)
`adb devices` currently reports `0` connected Quest headsets. Once a Meta Quest 3 / 3S is connected over USB or wireless ADB, run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "e:\Antigravity Projects\BarricadeGameQuest\scripts\deploy-quests.ps1" -UninstallLegacyPlaceholder -Launch
powershell -NoProfile -ExecutionPolicy Bypass -File "e:\Antigravity Projects\BarricadeGameQuest\scripts\capture-quest-soak-telemetry.ps1" -DurationMinutes 15
```

**Status:** Pausing at **`QA Gate MT-38`** for user approval & live headset playtesting.
