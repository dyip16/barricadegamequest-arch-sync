# QA Gate MT-152 (`bl-152`) — Verification Report

## Summary
Completed **`MT-152` (`bl-152`) — Host Offline Space Setup Lifecycle Hardening (`USE_SCENE` Permission-Before-Enable Gate, `1.5 s` Cached-Scan Warm-Up, `OnApplicationPause(false)` 1-Frame Manager Refresh & Host Lobby Pod `[RE-SCAN SPACE]`)**.

## Architectural & Lifecycle Hardening Changes
1. **`USE_SCENE` Permission-Before-Enable Gate & Guest `AROcclusionManager`-Only Guard (`PassthroughAndDepthBootstrap.cs`):**
   - Exposed `IsScenePermissionGranted` / `SetSimulatedScenePermissionForTests` and `IsRemoteMRGuestClient` / `SetSimulatedIsRemoteJoinerForTests`.
   - Prevented `ARPlaneManager`, `ARBoundingBoxManager`, and `ARMeshManager` from enabling while `com.oculus.permission.USE_SCENE` is unauthorized, auto-enabling them as soon as permission is granted, and keeping all 3 local trackable managers strictly disabled on MR Co-Op Guests (who rely 100% on `HostSharedQuestMeshRoot` + their own live `AROcclusionManager` depth with `0` Guest OS scan prompts).
   - Hardened all `ARMeshManager.meshes` queries via `TryGetLiveARMeshFilters` against pre-`Awake` ARFoundation 6.0.5 `NullReferenceException`.
2. **`1.50 s` Cached-Trackable Warm-Up & `OnApplicationPause(false)` 1-Frame Refresh (`MRNativeSpaceSetupController.cs` & `PassthroughAndDepthBootstrap.cs`):**
   - Added `TrackableWarmupGraceSeconds = 1.50f` (`TickTrackableWarmup`) so `UseQuestMeshAndPlayImmediate()` gives Horizon OS up to `1.50 s` to stream locally cached Space Setup trackables before invoking `RequestSceneCaptureIfEmpty()`, while keeping synchronous non-empty mock scan providers instant.
   - Added `OnApplicationPause(false)` -> `CycleSceneManagersPostCaptureCoroutine()` (disable -> 1-frame yield -> re-enable, clearing `_clippedARMeshCache` without duplicating `MeshCollider`s or destroying `ARAnchor`s, and re-applying portal cutouts + Host-to-Guest rebroadcast).
3. **Host MR Lobby Pod `[RE-SCAN SPACE]` Button (`LobbyFloatingPodManager.cs`):**
   - Added `[RE-SCAN SPACE]` (`GetPodRescanSpaceButton(ulong clientId)`, `TriggerHostRescanSpaceFromPod`) on the Host's MR Lobby Pod (`0` overlap with `[HOST RULES]`, `[EDIT MR]`, `[LAUNCH GAME]`, `PodGrabHandle`, or `lobbyHeroTitleCard`) while keeping `[RE-ALIGN MR]` exclusive to MR Guest pods.

## Automated Headless QA Gate Results
- `MT152OfflineSpaceSetupLifecycleQAVerification.RunQAGateMT152`: **3/3 PASSED** (`EXIT_CODE=0`)
  - `MT152-T1-UseScenePermissionGateAndGuestOcclusionOnlyGuard`: `deniedRetFalse=True, stayedOff=True, autoOnGrant=True, guestTrackablesOff=True, guestOcclusionOn=True, guestZeroCapturePrompts=True`
  - `MT152-T2-Warmup15sDelayedArrivalVsEmptyCaptureTrigger`: `deferred=True, warm04=True, importedAt08NoCapture=True, noCaptureAt08Empty=True, firedAt16Empty=True (calls=1)`
  - `MT152-T3-PostCapture1FrameCycleAnchorsAndHostPodRescan`: `disabledFrame0=True, reenabledFrame1=True, anchorsPreserved=True (3), podButtonsOk=True, hostRescanCapture=True, pauseResumeCycle=True`
- `MT140MetaOpenXR211AndBoundaryQAVerification.RunQAGateMT140`: **5/5 PASSED** (`EXIT_CODE=0`)
- `MT146NativeSpaceSetupAndOccluderBoxesQAVerification.RunQAGateMT146`: **4/4 PASSED** (`EXIT_CODE=0`)
- `MT157MREraserWindowFacesAndDraggablePodsQAVerification.RunQAGateMT157`: **3/3 PASSED** (`EXIT_CODE=0`)
