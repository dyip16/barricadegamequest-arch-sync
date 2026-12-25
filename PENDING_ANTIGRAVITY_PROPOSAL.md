# Final Pair (`bl-171` & `bl-172`) — Pure Passthrough MR Pivot & Zero-VR Dashboard `v1.5.0` QA Gate Report

- **Timestamp:** `2026-12-25 03:16 EST`
- **Repository Commits:**
  - `bl-171` (`MT-171`): `60cc4d2`
  - `bl-172` (`MT-172`): `bf9b891`
- **Backlog Status (`docs/project-state.json` — UTF-8 without BOM, `\n` LF):** `138` total items (`137` `done`, `1` `in_progress` [`bl-24`], `0` `todo`)

---

## 1. `bl-171` (`MT-171`) — Zero-VR Dashboard Catalogs, Valve Index Asset Purge & `RunQAGateMT171` (`60cc4d2`)

- **Retired Valve Index Art & GLB Previews Purged:**
  - Deleted `unity/Assets/_Project/Art/Models/UI/controller_valve_index_knuckles.fbx` (+ `.meta`)
  - Deleted `unity/Assets/_Project/Art/Textures/UI/tex_controller_valve_index_albedo.png` (+ `.meta`)
  - Deleted `unity/Assets/_Project/Art/Materials/Mat_UI_Controller_ValveIndex.mat` (+ `.meta`)
  - Deleted `dashboard/previews/models/asset-UI-Controller_Valve_Index.glb` and removed `asset-UI-Controller_Valve_Index` from `dashboard/previews/models/models-manifest.json`
- **Dashboard Catalog Scrub (`docs/project-state.json`, UTF-8 without BOM):**
  - Removed `asset-UI-Controller_Valve_Index` from `assets`; marked `asset-SPECIAL-Cabin_Fireplace`, `asset-SPECIAL-Cabin_Wall_Sconce`, and `sfxStudio.entries.cabin_fireplace_crackle_loop` as `"status": "retired_pure_mr"`; updated `asset-SPECIAL-Cabin_Pine_Tree` notes for `MT-158` stencil vistas; updated Piñata haze to `"MR-safe purple/green hallucination haze"`; scrubbed all `phases` Roadmap strings of legacy non-MR terms.
- **Verification Gates (`EXIT_CODE=0`):**
  - `MT171DashboardPureMRCleanupQAVerification.RunQAGateMT171`: `4/4 PASS` (`0` matches for `\b(VR|Full-VR|PCVR|SteamVR|Valve\s*Index|Knuckles)\b` across `dashboard/index.html`, `dashboard/app.js`, `dashboard/styles.css`, `scripts/start-dashboard.ps1`, `docs/chaos-catalog.json`, and all non-`backlog` sections of `docs/project-state.json`)
  - `DashboardTunableWatcher.RunQAGateMT130`: `4/4 PASS`
  - `MT144ChaosAuditStudioDashboardQAVerification.RunQAGateMT144`: `4/4 PASS`
  - `MT159HeadsetVersionAndNamedWifiQAVerification.RunQAGateMT159`: `4/4 PASS`

---

## 2. `bl-172` (`MT-172`) — `docs/MASTER_GDD.md` Pure-MR Overhaul, 15-Shot Direct3D12 Visual Proofs & Clean-Cache Quest MR APK (`bf9b891`)

- **`docs/MASTER_GDD.md` Pure Passthrough MR & Dashboard `v1.5.0` Overhaul:**
  - Documented `App v0.9.130` & `Dashboard v1.5.0`, Incompatible-Device Boot Lockout (`"Your device is not compatible with this game as it requires full pass-through MR"`), Mandatory Horizon OS Meta Space Setup (`MT-160`), `roomOriginRoot` OpenXR Origin-Reset Lock (`MT-161`), real grabbable `ActiveLocalBelt` tools + `.SetActive(false)` match-start Lobby teardown (`MT-162`), Host Pod `3.6 ft` in-front + wall-nestled stations + `360°` closed 6-face rear cabinets (`MT-163`), `4`-style `2048x2048` world-UV portal frames (`CabinTimber`, `CraftsmanLiving`, `IndustrialSteel`, `CellarStone`) + `DryPassthrough` acoustics (`MT-164`, `MT-165`), `0%`-dimmed real-room MR Lobby + physical `1:1` walking (`MT-166`), single-scene `MainGameplay.unity` APK + Editor-only `DevRoom.unity` (`MT-167`), and Zero-VR Chaos Audit Studio / Dashboard `v1.5.0` (`MT-159`, `MT-168`..`MT-171`).
- **15-Shot `1920x1080` Direct3D12 GPU Visual Proofs (`builds/QA_Screencaps/` — NO `-nographics`):**
  - `15/15 PASS` on `Direct3D12 (NVIDIA GeForce RTX 3060)` (`139.0 KB` to `1,531.6 KB`, `0` magenta pixels across all 15 shots).
- **Full Pure-MR Regression & Budget Audit (`EXIT_CODE=0`):**
  - `MT172PureMRFullRegressionQAVerification.RunQAGateMT172`: `4/4 PASS` (pre-build & post-build)
  - `MT110QuestLevel0SerializationQAVerification.RunQAGateMT110`: `4/4 PASS` (pre-build & post-build)
  - `QuestBudgetAuditor.RunQuestBudgetAudit`: `PASS` (`81` FBX models, `104,005` total triangles, `0` over-budget, `0` missing materials)
  - Active `MT-117`..`MT-171` regression gates + Direct3D12 `ChaosAuditRunner.RunQAGateMT139` (`5/5 PASS`, `8/8` hero PNGs, `0` findings) + re-targeted `MT-21` (`14/14`), `MT-31`, `MT-56` (`5/5`): `ALL PASS (EXIT_CODE=0)`
- **Clean-Cache Single-Scene ARM64 Vulkan APK & Wireless ADB Status:**
  - Artifact: `builds/BoardToDeathMR.apk` (`com.dyip16.boardtodeathmr`, `App v0.9.130`)
  - Size: `124.44 MB` (`130,485,193` bytes)
  - Timestamp: `2026-12-25 03:11:42 -05:00`
  - SHA-256: `ECF448E68EB7322F1F1B6C10C4E91868A6BAFD0AEF92B5F2B870A3A055B1A2D2`
  - Guardrails: `MainGameplay.unity` sole enabled scene (`DevRoom.unity` `enabled: 0`), `OculusQuestFeature Android == 0`, `13/13` Meta/AR/Hand/Boundary Android features enabled, `PlayerSettings.stripEngineCode == false`.
  - Wireless ADB Check: `192.168.1.214:5555` (`Quest 3S #1 (Host)`) and `192.168.1.216:5555` (`Quest 3S #2 (Joiner)`) were offline/asleep (`0` attached ADB devices at build completion); `bl-24` (`MT-24`) updated with full release-candidate telemetry and preserved `"status": "in_progress"` for the physical 2-headset 15-minute soak test.
