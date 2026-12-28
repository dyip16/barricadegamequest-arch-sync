# MT-225 (bl-225) Completion & QA Gate Verification Report

**Ticket:** `bl-225` — Fast Incremental `LZ4` / Vulkan-Only Quest APK Build Pipeline, `IL2CPP Release + OptimizeSize`, Dead-Package Purge & Dashboard `[Clean Cache]` Toggle
**Date:** `2026-12-27`
**Governance:** Token-Lean Protocol enforced (`0` full reads on `> 800`-line files), `0` APK compile, `0` auto-sideloading, `0` new `MonoBehaviour`s, `E:\Hunyuan3D` untouched.

## Summary of Changes
1. **`QuestProjectConfigurator.cs` & `MT110QuestLevel0SerializationQAVerification.cs`:**
   - Defaulted `BuildQuestApk()` to fast incremental Bee/IL2CPP cache reuse with `BuildOptions.CompressWithLz4` (`ResolveQuestBuildOptions(bool)`).
   - Moved `BuildOptions.CleanBuildCache` behind explicit `BuildQuestApkCleanCache()` and `-cleanBuildCache` CLI opt-in.
   - Added lightweight pre-build `MT-110` serialization check (`RunLightweightPreBuildSerializationCheck`), locked Android Graphics API strictly to Vulkan-only (`autoGraphicsAPIs = false`, `0` `OpenGLES3`), locked `IL2CPP` `ARM64` + `Il2CppCompilerConfiguration.Release` + `Il2CppCodeGeneration.OptimizeSize`, kept active build target on Android, pruned dangling `EditorBuildSettings` config objects (`com.unity.dt.app-ui`), and emitted `[Stage 0/5]..[Stage 5/5]` elapsed timestamps.
2. **`unity/Packages/manifest.json` & `unity/Packages/packages-lock.json`:**
   - Purged 5 unreferenced heavy packages (`com.unity.ai.inference`, `com.unity.ai.assistant`, `com.unity.visualscripting`, `com.unity.collab-proxy`, `com.unity.multiplayer.center`).
3. **`scripts/start-dashboard.ps1`, `dashboard/index.html`, `dashboard/app.js`:**
   - Removed `-nographics` from `POST /api/builds/run` (`Start-BackgroundReleaseBuild`).
   - Added optional unchecked-by-default `[ ] Force Clean Cache Rebuild` (`#chk-build-clean-cache`) checkbox wired to `cleanCache` / `BuildQuestApkCleanCache`.
   - Surfaced extracted stage timing lines (`stageTimings`) in `#build-stage-timings` inside the Dashboard build drawer.
4. **Suite 9 Hygiene (`LobbyMirrorCalibrationStation.cs` & `DevRoomPlayerCosmeticRig.cs`):**
   - Inverted `DevRoomPlayerCosmeticRig` mirror-only visibility dependency via `LobbyMirrorCalibrationStation.OnMirrorOnlyMeshesVisibilityChanged` so production scripts have `0` `BarricadeGameQuest.Testing` imports.

## Verification Results (18/18 PASSED)
- `BarricadeGameQuest.EditorTools.MT225FastIncrementalQuestBuildPipelineQAVerification.RunQAGateMT225` (`-buildTarget Android`): **4/4 PASSED** (`EXIT=0`)
- `BarricadeGameQuest.EditorTools.MT110QuestLevel0SerializationQAVerification.RunQAGateMT110` (`-buildTarget Android`): **4/4 PASSED** (`EXIT=0`)
- `BarricadeGameQuest.EditorTools.MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard` (`-buildTarget Android`): **6/6 PASSED** (`EXIT=0`, `testingImports=0`, `hotPathViolations=0`, `unguardedOVR=0`)
- `scripts/verify-dashboard.ps1 -SmokeHttp`: **4/4 PASSED** (`EXIT=0`)
