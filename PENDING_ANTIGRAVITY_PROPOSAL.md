# QA Gate MT-175 & Post-MT-172 Visual Polish Batch Completion Report (`v0.9.131`)

- **Timestamp (Local):** `2026-12-25 07:19 EST`
- **App Version:** `0.9.131` (`PlayerSettings.bundleVersion == 0.9.131`)
- **Dashboard Version:** `1.5.0`
- **Completed Ticket:** `bl-175` (`MT-175` — Offline ASTC `6x6` Hero Weapon/Plank/Frame Normal+Roughness Auto-Bake, Gaze-Gated `36 Hz` Lobby Planar Mirror & `v0.9.131` APK Gate) -> **`done`**
- **Backlog Totals:** `141` total (`140` `done`, `1` `in_progress` [`bl-24` Honest-Gate LOCK], `0` `todo`)

## 1. `QA Gate MT-175` Direct3D12 Verification Results (`4/4 PASS`)

1. **`MT175-T1-Hero17Astc6x6NormalAndGrungeMapsUnder14MB` — PASS**
   - `HeroPBRDetailMapBaker.BakeAllHeroDetailMaps()` generated `34` deterministic `512x512` PNG detail maps (`17` `*_HeroNormal.png` + `17` `*_HeroGrunge.png`) under `Assets/_Project/Art/Textures/GeneratedDetailMaps/`.
   - All `17/17` close-up hero materials (`6` held weapons, `3` barricade plank tiers, `8` `MRPortalFrameMaterialCatalog` architectural trim/accent materials) bind `_BumpMap` (`_BumpScale = 0.55`, `TextureImporterType.NormalMap`, mipmaps enabled, Android `ASTC_6x6`) and `_GrungeMap` (`_GrittySmoothness = 0.28`, `_SpecStrength = 0.06`, `sRGBTexture = false`, mipmaps enabled, Android `ASTC_6x6`).
   - Disk footprint: `11.56 MB` (`< 14.00 MB`); compressed ASTC `6x6` VRAM footprint: `5.14 MB` (`< 14.00 MB`).
2. **`MT175-T2-GazeGated36HzLobbyPlanarMirrorAndZeroCostTeardown` — PASS**
   - `LobbyMirrorCalibrationStation` (`1` `MonoBehaviour`, `0` single-sided Quads) manages a disabled-by-default child `Camera` (`LobbyMirrorPlanarCamera`, `enabled == false`, `allowXRRendering == false`) rendering into a pooled `512x768` `RenderTexture` (`depth = 16`, `antiAliasing = 1`, dark slate `SolidColor` backing) via `CalculateObliqueMatrix`.
   - Verified non-uniform reflected pixel readback (`stdDev = 0.2077 > 0.04`), behind-mirror geometry clipped (`0.0%`), odd-frame `36 Hz` throttle skip, and `0` renders + immediate `RenderTexture` release on look-away (`dot < 0.35`), stepping beyond `11.5 ft` (`3.50 m`), or Wave-start `.SetActive(false)` teardown.
3. **`MT175-T3-AppVersion09131And15ShotDirect3D12VisualProofs` — PASS**
   - `project.appVersion` & `PlayerSettings.bundleVersion` synced to `0.9.131`; `docs/project-state.json` verified UTF-8 without BOM (`\n` LF).
   - `15/15` refreshed `1920x1080` Direct3D12 Pure-MR PNGs in `builds/QA_Screencaps/` passed (`0` magenta pixels).
4. **`MT175-T4-QuestBudgetOpenXrPinsAndBoardToDeathMrApk` — PASS**
   - Single-scene `MainGameplay.unity` (`DevRoom.unity` disabled), `OculusQuestFeature Android == 0`, all `13` required Meta/AR/Hand/Boundary Android OpenXR features `== 1`, `PlayerSettings.stripEngineCode == false`.
   - `MainGameplay.unity` active scene budget: `111` active renderers (`< 120`), `13,932` active triangles (`< 250,000`); `QuestBudgetAuditor`: `0` over-budget models, `0` missing materials.

## 2. Regression Gates Passed (`EXIT_CODE = 0`)

- `RunQAGateMT173` (`4/4 PASS`, Direct3D12)
- `RunQAGateMT174` (`4/4 PASS`, Direct3D12)
- `QuestBudgetAuditor.RunQuestBudgetAudit` (`0` over-budget FBXs, `0` missing materials)
- `RunQAGateMT110` (`4/4 PASS`)
- `RunQAGateMT124` (`4/4 PASS`)
- `RunQAGateMT163` (`3/3 PASS`, `0` single-sided Quads, `11/11` closed 6-face rear cabinets)
- `RunQAGateMT171` (`4/4 PASS`, Zero-VR Dashboard audit)
- `RunQAGateMT172` (`4/4 PASS`, Pure-MR GDD & 15-shot GPU proof audit)

## 3. Clean-Cache `v0.9.131` APK Artifact & `bl-24` Honest-Gate Status

- **Artifact:** `builds/BoardToDeathMR.apk` (`com.dyip16.boardtodeathmr`, `v0.9.131`, ARM64 IL2CPP Vulkan, `BuildOptions.CleanBuildCache`)
- **Byte Size:** `124,009,383` bytes (`118.26 MB`)
- **SHA-256:** `43bdbf28abaf14cf6bec97c072e3706de19f3660fecdd0080452f10764af2140`
- **Wireless ADB Check (`192.168.1.214:5555`, `192.168.1.216:5555`):** Both physical Meta Quest 3S headsets were asleep/offline (`10060` timeout), so `bl-24` remains `"in_progress"` under Honest-Gate LOCK ready for live `Push-to-All` deployment and 15-minute co-located Passthrough MR soak testing.
