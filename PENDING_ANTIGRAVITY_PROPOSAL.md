# QA Gate MT-149 Verification Report — Quest 3S UI Selection Laser Restoration

**Ticket:** `bl-149` (`MT-149`)  
**Status:** `PASS` (`0` compile errors, `0` warnings)  
**Date:** 2026-12-22

## Root Causes Resolved

1. **Root Cause A — `MRNativeSpaceSetupController` vs `DevRoomVRPointerInteractor` Suppression Deadlock:**
   - Removed `IsMRWizardOwningVisualLaser()` suppression from `DevRoomVRPointerInteractor.cs` so the unified cyan/gold selection laser and reticle remain active across `MRNativeSpaceSetupController` (`ChoiceHub` & `WalkAndAdjust`).
   - Wired `MRNativeSpaceSetupController.PollControllerEditInputs()` to skip world-surface 2-corner stamping whenever `DevRoomVRPointerInteractor.Instance.IsAnyHandHoveringUI == true`, and to use `DevRoomVRPointerInteractor.TryRaycastWorldSurface(...)` otherwise (strictly `1` visible laser per active hand, never `0`, never `2`).
2. **Root Cause B — `CrossPlatformVRInput.GetStabilizedAimRay()` Controller Pose Fallback:**
   - Re-enables disabled OpenXR aim/trigger `InputAction`s automatically in `Update()` and initializes/falls back cleanly to the `TrackedPoseDriver`-driven `transform.position` and `transform.forward` (`HasValidAimPose = true` for active controller transforms) whenever OpenXR `aimPosition`/`aimRotation` is unbound, disabled, zero, NaN, or drifted `> 0.18 m`.
3. **Root Cause C — `m_QueriesHitTriggers: 1`, Self/Belt Colliders & `ARMesh` Bypass:**
   - Upgraded `DevRoomVRPointerInteractor` to zero-GC `Physics.RaycastNonAlloc` + `Physics.SphereCastNonAlloc` scanning all hits: ignores `XROrigin`, `CoLocatedPlayerRig`, `VRWaistToolbeltHolsterSystem`, `VRHandGrabber`, held `MultiHandPhysicsGrab` items, and non-UI trigger colliders, and unconditionally prioritizes the nearest interactable `IWorldPointerHoverable` even through overlapping `ARMesh` or obstacle colliders.
4. **Root Cause D — Blacklist-Only Combat Hiding & Persistent Non-Combat Beam:**
   - Keeps selection laser beams (`widthMultiplier >= 0.006f`, unstripped URP-safe shared material) enabled for empty hands across Launch Gate, `MRNativeSpaceSetupController`, Lobby, ShoppingBreak, GameOver, and DevRoom; hides idle beams only during `WavePhase.ActiveWave` when no 3D menu is open (or when that hand is holding an item).

## Automated QA Gate Results

- **`BarricadeGameQuest.EditorTools.MT149SelectionLaserRestorationQAVerification.RunQAGateMT149` — `PASS (3/3)` (`EXIT_CODE=0`):**
  - `[MT-149 T1] PASS`: Uninitialized `aimPose` fell back to controller transform (`idleLen=6.00m`, `btnRayLen=1.78m`, `clicks=1`, `width=0.0070m`).
  - `[MT-149 T2] PASS`: Active selection laser verified across `Gate=True`, `ChoiceHub=True`, `WalkAdjust=True`, `Lobby=True`, `Shop=True`, `GameOver=True`, `HiddenIdleInActiveWave=True`.
  - `[MT-149 T3] PASS`: Bypassed Toolbelt (`0.05m`) + Trigger (`0.10m`) + ARMesh Wall Slab (`0.60m`) -> clicked button at `1.18m` (`clicks=1`).
- **`BarricadeGameQuest.EditorTools.MT131SingleLaserAndFloatingHandFixQAVerification.RunQAGateMT131` — `PASS (4/4)` (`EXIT_CODE=0`):**
  - `[MT-131 T1] PASS`: Offset `XROrigin` aim transform `dist=0.041m`, `dirDot=1.000`, `staleClampedDist=0.0000m`, `zeroRejected=True`.
  - `[MT-131 T2] PASS`: Launch Gate active right-hand LineRenderers = `1`.
  - `[MT-131 T3] PASS`: Strictly `1` unified selection laser active during `MRNativeSpaceSetupController` (`DevPointer.RightRay.enabled=True`, `total=1`).
  - `[MT-131 T4] PASS`: Local `NetworkPlayerRig` visible duplicate glove/hand renderers = `0`.
- **`BarricadeGameQuest.EditorTools.MT146NativeSpaceSetupAndOccluderBoxesQAVerification.RunQAGateMT146` — `PASS (4/4)` (`EXIT_CODE=0`):**
  - `T1..T4` all passed (`4/4`).

## Modified Files
- `unity/Assets/_Project/Scripts/XR/CrossPlatformVRInput.cs`
- `unity/Assets/_Project/Scripts/XR/DevRoomVRPointerInteractor.cs`
- `unity/Assets/_Project/Scripts/XR/MRNativeSpaceSetupController.cs`
- `unity/Assets/_Project/Editor/MT131SingleLaserAndFloatingHandFixQAVerification.cs`
- `unity/Assets/_Project/Editor/MT149SelectionLaserRestorationQAVerification.cs`
- `docs/project-state.json`
