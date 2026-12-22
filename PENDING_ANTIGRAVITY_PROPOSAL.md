# QA Gate MT-141 Verification Report (`bl-141`)

- **Ticket:** `bl-141` (`MT-141`) — Multi-Room Wide-Baseline (`>= 6–10 ft`) Calibration Core, Per-Room Local `ARAnchor` Lock & Synchronized Host/Joiner Controller-Tip Ring Beacon
- **Date:** 2026-12-22
- **Scope:** 2 runtime files (`SpatialAlignmentManager.cs`, `MRRoomLayoutNetworkSync.cs`) + 1 QA script (`MT141MultiRoomAnchorAndBeaconQAVerification.cs`). Zero edits to `SessionLaunchGateController.cs` or `LobbyFloatingPodManager.cs`; all existing public signatures preserved.

## Changes Verified
1. **`SpatialAlignmentManager.cs`:**
   - Updated `OfflineTwoPointPromptStepA` (`STEP 1/2 (SET ZERO)`) and `OfflineTwoPointPromptStepB` (`STEP 2/2 (SET NORTH): Walk 6 to 10 ft away...`).
   - Enforced `>= 4.0 ft` (`1.2192 m`) minimum baseline in `CompleteOfflinePointB` (preserving Point A on short-baseline rejection; optional `allowShortBaselineForLegacyTest = false`).
   - Added `ComputeLiveBaselineFeet`, `LastBaselineDistanceFeet`, `EstimatedDriftInchesAt30Ft`, `EstimateDriftInchesAt30Ft`, `HasPointA`, and `CancelOfflineTwoPointCalibration`.
   - Added `100%` offline local device per-room `ARAnchor` binding (`BindLocalRoomAnchorsForProfile`, `BindLocalRoomAnchorsForActiveProfile`, `ClearLocalRoomAnchors`, `ActiveLocalRoomAnchorCount`) for Cell 0 and every mapped cell in `RoomAnchorProfile.additionalCells` (`0` colliders, `0` renderers, `Layer 2`).
2. **`MRRoomLayoutNetworkSync.cs`:**
   - Added `NotifyCalibrationWalkthroughStateServerRpc(byte stepState, ulong calibratingClientId)` and `BroadcastCalibrationWalkthroughStateClientRpc(byte stepState, ulong calibratingClientId)` (`0 = Inactive`, `1 = Step1SetZero`, `2 = Step2SetNorth`, `3 = LockedFlash`).
   - Added pooled collider-free (`0` colliders, `Layer 2`, zero `new Material()` in `Update`) glowing 3D Right Controller-tip target ring + floating world-space status tag synced across Host and calibrating Joiner, with automatic cleanup on disconnect/destroy.
   - Wired `BindLocalRoomAnchorsForProfile` on Host broadcast and Client MR layout apply.

## Headless Unity Verification (`RunQAGateMT141`)
- **Command:** `BarricadeGameQuest.EditorTools.MT141MultiRoomAnchorAndBeaconQAVerification.RunQAGateMT141` (`-batchmode -nographics -quit`)
- **Exit Code:** `0` (`0` compile errors, `0` compile warnings)
- **Result:** **4/4 PASSED**
  - `[PASS] MT141-T1-ShortBaselineRejectedPreservingPointA (liveFeet=3.00, rejectedShort=True, keptPointA=True, notAligned=True)`
  - `[PASS] MT141-T2-WideBaseline85FtLockAndDriftUnder18In (baselineFt=8.50, estDrift30FtIn=1.59, room2ErrIn=0.0001)`
  - `[PASS] MT141-T3-PerRoomOfflineLocalARAnchors (anchorCount=3, allClean=True, room2CentroidOk=True)`
  - `[PASS] MT141-T4-HostAndJoinerControllerTipBeaconLockstep (step1=True, clean=True, step2=True, step3=True, cleared=True, rpcs=True)`
