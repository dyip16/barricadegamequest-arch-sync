# QA Gates MT-146 & MT-147 Verification Report (`bl-146` & `bl-147`)

- **Tickets:**
  - `bl-146` (`MT-146` — `MRNativeSpaceSetupController` 3-Choice Native Mesh Flow & `PassthroughDepthOccluder` Obstacle Bounding Boxes) — committed at `f92b747`, **`4/4 PASSED`**
  - `bl-147` (`MT-147` — Purge Deprecated `6,469`-Line `MRSpaceSetupWizardController` & `8` Obsolete Manual-Wizard QA Scripts, Rewire `MainGameplay.unity` & All Callers) — **`4/4 PASSED`**
- **Status:** Both `bl-146` and `bl-147` marked `done` in `docs/project-state.json` (UTF-8 without BOM)

## Purged Files (18 total: 9 scripts + 9 `.meta`)
- `unity/Assets/_Project/Scripts/XR/MRSpaceSetupWizardController.cs` (+ `.meta`)
- `unity/Assets/_Project/Editor/Batch4MRMappingAndBoundaryVerification.cs` (+ `.meta`)
- `unity/Assets/_Project/Editor/MT95MRMultiRoomWizardAndSyncQAVerification.cs` (+ `.meta`)
- `unity/Assets/_Project/Editor/MT112MRZeroBlackoutAndPanelModesQAVerification.cs` (+ `.meta`)
- `unity/Assets/_Project/Editor/MT113MRTwoHandedMappingQAVerification.cs` (+ `.meta`)
- `unity/Assets/_Project/Editor/MT114MRWizardNavigationAndHistoryQAVerification.cs` (+ `.meta`)
- `unity/Assets/_Project/Editor/MT115MRPerimeterDirectEditQAVerification.cs` (+ `.meta`)
- `unity/Assets/_Project/Editor/MT116MRSnapTapeAndPortalEditQAVerification.cs` (+ `.meta`)
- `unity/Assets/_Project/Editor/MT121MRWizardOverhaulQAVerification.cs` (+ `.meta`)

## Rewired Scene & Callers
- `unity/Assets/_Project/Scenes/MainGameplay.unity` — Removed `1` missing script on `XRAndPlayspaceRoot`, mounted `MRNativeSpaceSetupController`, wired `SessionLaunchGateController.mrNativeSpaceSetup` (`0` missing scripts).
- Rewired `SessionLaunchGateController.cs`, `MRRoomLayoutNetworkSync.cs`, `DevRoomVRPointerInteractor.cs`, `HeadClipFadeBlocker.cs`, `XRFloorHeightGuard.cs`, `MRRoomBoundaryMeshBuilder.cs`, `LobbyFloatingPodManager.cs`, `WindowSafetyZone.cs`, `EditorMRPlaytestSimulator.cs`, `MainGameplaySceneBuilder.cs`, `HardeningBatchAQAVerification.cs`, `HardeningBatchCQAVerification.cs`, `MT118`, `MT120`, `MT131`, `MT132`, `MT133`, `MT134`, and `MT146`.

## Verbatim QA Gate Output
```text
=== MT147 EXIT=0 ===
[MT-147] PASS | MT147-T1-DeprecatedWizardAnd8QAScriptsDeleted | checked=18 paths, lingering=0 ()
[MT-147] PASS | MT147-T2-ZeroReferencesInUnityAssets | matches=0 ()
[MT-147] PASS | MT147-T3-MainGameplaySceneWiredZeroMissingScripts | missingScripts=0, nativeSetupOn='XRAndPlayspaceRoot', gateWired=True
[MT-145] === QA GATE MT-145 SUMMARY: 4/4 PASSED ===
[MT-146] === QA GATE MT-146 SUMMARY: 4/4 PASSED ===
[MT-134] === QA GATE MT-134 SUMMARY: 3/3 PASSED ===
[MT-147] PASS | MT147-T4-DownstreamNativeMeshQAGatesPass | MT-145 (4/4), MT-146 (4/4), and MT-134 (3/3) all executed cleanly.
[MT-147] === QA GATE MT-147 SUMMARY: 4/4 PASSED ===

=== MT110 EXIT=0 ===
[QA Gate MT-110] PASS | MT110-T1-ZeroConditionalSerializedFields | Scanned 114 runtime scripts -> 0 conditional serialized fields.
[QA Gate MT-110] PASS | MT110-T2-ZeroMissingScriptsAndEmbeddedMeshes | MainGameplay+DevRoom + 30 prefabs clean: missingScripts=0, embeddedMeshes=0, invalidClips=0, brokenConfigObjects=0.
[QA Gate MT-110] PASS | MT110-T3-AndroidStrippingAndLinkXml | stripEngineCode=False, androidManagedStrip=Minimal, oculusQuestDisabled=True, linkXmlValid=True
[QA Gate MT-110] PASS | MT110-T4-QuestAndroidManifestPostProcessorUnitTest | useScene=1, headtracking=1, passthrough=1, supportedDevices=1, keepsUnity6GameActivity=True
[QA Gate MT-110] SUMMARY: 4/4 PASSED (ALL PASS)

=== MT132 EXIT=0 ===
=== [QA Gate MT-132] RESULT: PASS (3/3) ===

=== MT131 EXIT=0 ===
=== [QA Gate MT-131] RESULT: PASS (4/4) ===

=== MT118 EXIT=0 ===
[MT-118] SUMMARY: 4 PASSED, 0 FAILED.
```
