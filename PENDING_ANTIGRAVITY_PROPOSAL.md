# QA Gate MT-153 (`bl-153`) & 8-Ticket Batch (`bl-151`..`bl-158`) — Final Verification Report

## Summary
Completed **`MT-153` (`bl-153`) — Continuous Offline `ARAnchor` Sleep/Wake & Recenter Auto-Snap, 2-Point `Y = 0` Rug/Step Floor Leveling, `1.8 s` Guest Shared-Mesh Lock-In Shimmer & Ephemeral Guest RAM Wipe**, concluding the entire 8-ticket sequential batch (`bl-151` -> `bl-154` -> `bl-155` -> `bl-156` -> `bl-157` -> `bl-158` -> `bl-152` -> `bl-153`).

## `MT-153` Architectural & Co-Location Hardening Changes
1. **Continuous Local `ARAnchor` Sleep/Wake & Meta-Button Recenter Auto-Snap (`SpatialAlignmentManager.cs`):**
   - Detached `LocalOfflineRoomAnchors` from `roomOriginRoot` so perturbations to `XROrigin` or `roomOriginRoot` are never masked, and captured baseline relative anchor poses (`CaptureAnchorAlignmentLock`) upon calibration/anchor lock.
   - Subscribed to `arAnchorManager.trackablesChanged`, `OnApplicationPause(false)`, and a `0.25 s` zero-alloc `LateUpdate()` watchdog (`EvaluateAndSnapAnchorDriftNow()`): whenever drift exceeds `0.009 m` (`0.35 in`) or `0.40°` yaw, alignment snaps back automatically (`AutoSnapRecoveryCount++`) without re-calibrating.
2. **2-Point Controller-Tip `Y = 0` Floor-Height Sanity Check & Rug/Step Leveling (`SpatialAlignmentManager.cs`):**
   - Rejects Point B taps with `tapMismatchY > 0.254 m` (`10.0 in`) while preserving `HasPointA == true` with prompt `"HEIGHT MISMATCH (>10 IN) — TOUCH RIGHT CONTROLLER RINGS TOGETHER AT POINT B"`.
   - Suppresses normal touch noise (`|rawDeltaY| <= 0.0152 m` / `0.60 in` -> `AppliedFloorHeightOffsetMeters = 0f`) and applies clamped vertical floor leveling (`0.60 in < |rawDeltaY| <= 10.0 in`) for rugs/sunken steps.
3. **`1.80 s` Guest Shared-Mesh Lock-In Shimmer & Ephemeral Guest RAM Wipe (`MRRoomLayoutNetworkSync.cs` & `PassthroughAndDepthBootstrap.cs`):**
   - Added `SharedMeshLockShimmerDurationSeconds = 1.80f` (`TickCalibrationAndShimmerTimers`) pulsing `SetNativeMeshWireframePreviewVisible(true, HostSharedQuestMeshRoot)` on calibrating Guests when 2-point calibration locks and auto-clearing after `1.80 s`.
   - Added `WipeEphemeralGuestSpatialData()` on Guest `OnNetworkDespawn()`, disconnect, and `OnDestroy()`, destroying `HostSharedQuestMeshRoot` procedural meshes and zeroing RAM buffers with `0` Guest `RoomProfilePersistence` disk writes while keeping Guest `AROcclusionManager` enabled.

## `MT-153` Automated Headless QA Gate Results
- `MT153AnchorResnapFloorLevelAndShimmerQAVerification.RunQAGateMT153`: **3/3 PASSED** (`EXIT_CODE=0`)
  - `MT153-T1-SleepWakeAndRecenterAnchorAutoSnap`: `locked=True, snapped=True, recoveries=1, xrErr=(0.0000m, 0.000deg), roomErr=(0.0000m, 0.000deg)`
  - `MT153-T2-TwoPointFloorLevelingNoiseAndSloppyMismatchGuard`: `rug15InOk=True (applied=0.0381m), noise03InZero=True (applied=0.0000m), sloppy14InRejected=True, keptPointA=True`
  - `MT153-T3-GuestSharedMeshShimmer18sAndEphemeralRamWipeZeroDisk`: `meshReady=True (tris=706), calibrated=True, shimmerAt02s=True, clearedAt20s=True, ramWiped=True, zeroDiskSaves=True, guestDepthOcclusionOn=True`
- `MT141MultiRoomAnchorAndBeaconQAVerification.RunQAGateMT141`: **4/4 PASSED** (`EXIT_CODE=0`)
- `MT142CalibrationGaugeAndPodRealignQAVerification.RunQAGateMT142`: **4/4 PASSED** (`EXIT_CODE=0`)
- `MT145MultiRoomNativeMeshAndSharedSyncQAVerification.RunQAGateMT145`: **4/4 PASSED** (`EXIT_CODE=0`)

## Full 8-Ticket Batch Completion Status (`8/8 DONE`)
1. `bl-151` (`MT-151`) — `b891da5` (`3/3 PASS`)
2. `bl-154` (`MT-154`) — `447b0cb` (`MT-154` `3/3`, `MT-128` `4/4`, `MT-131` `4/4`, `MT-150` `3/3 PASS`)
3. `bl-155` (`MT-155`) — `ad1f26f` (`MT-155` `4/4`, `MT-107` `4/4 PASS`)
4. `bl-156` (`MT-156`) — `766e1f4` (`MT-156` `3/3 PASS`)
5. `bl-157` (`MT-157`) — `fd6f448` (`MT-157` `3/3`, `MT-146` `4/4`, `MT-147` `4/4 PASS`)
6. `bl-158` (`MT-158`) — `c234556` (Direct3D12 `MT-158` `3/3`, `QuestBudgetAuditor` `PASS`)
7. `bl-152` (`MT-152`) — `1dbb4b4` (`MT-152` `3/3`, `MT-140` `5/5`, `MT-146` `4/4`, `MT-157` `3/3 PASS`)
8. `bl-153` (`MT-153`) — `MT-153` `3/3`, `MT-141` `4/4`, `MT-142` `4/4`, `MT-145` `4/4 PASS`
