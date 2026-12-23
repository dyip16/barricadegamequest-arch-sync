# QA Gate Report — MT-150 (`bl-150`): Fix Stuck Off-Left Controller Laser & Ground-Tilted Bare-Hand Laser + Fresh Quest APK Build

## Summary of Changes
1. **`unity/Assets/_Project/Scripts/XR/CrossPlatformVRInput.cs`:**
   - Added `IsPhysicalControllerTracked()` checking `InputDevices.GetDeviceAtXRNode(handNode)` (`InputDeviceCharacteristics.Controller` + `CommonUsages.isTracked`).
   - Updated `EvaluateAimPoseAndBareHandPinch()` and `GetStabilizedAimRay()` so physical controllers (`!IsHandTrackingActive || IsPhysicalControllerTracked()`) unconditionally bypass `aimPositionAction`/`aimRotationAction`/`XRHandSubsystem`, force `IsUsingBareHandTracking = false` and `IndexPinchProgress01 = 0f`, and project the exact `1:1` `VRHandGrabber` `transform.position` + `transform.forward` ray.
   - Added `ComputeBareHandShoulderToPinchRay(...)` for live bare-hand tracking so chest-height pinches aim horizontally forward (`shoulderWorld = hmdPos + down*0.16 + flatRight*(±0.15)` -> `pinchMid`) instead of downward into the floor.
2. **`unity/Assets/_Project/Scripts/XR/DevRoomVRPointerInteractor.cs`:**
   - Removed all controller sticky target locking (`0` `pinchLockRemaining`, `0` `StickyPinchMarginMeters` retention, `0` `stabilizedDir` angular damping) on physical controllers (`!isBareHand`), evaluating `new Ray(handTf.position, handTf.forward)` raw `1:1` every frame.
   - Capped bare-hand-only sticky recoil lock to a one-shot `<= 0.14 s` rising-edge timer (`pinchLockConsumed`) that expires unconditionally even if fingers stay pinched.
   - Enforced strictly colinear `LineRenderer` endpoints (`origin + evalDir * beamDist`) with `useWorldSpace = true`.
   - Added `IsCandidateAllowedByActiveModal(Collider)` scoping UI hover/clicks strictly to `MRNativeSpaceSetupController.SetupPanelRoot` / `ControllerHelpPopup` when setup is active, or `SessionLaunchGateController.PanelRootTransform` / `ControllerHelpPopup` when Launch Gate is open (preventing background `Host_Control_Board` hijacks).
   - Tightened `SphereCastMagnetRadiusMeters` to `0.015 m` (`0.6 in`) with a `<= 3.0°` cone check (`MaxSphereCastConeCosine = 0.9986f`).
3. **`unity/Assets/_Project/Editor/MT150ControllerAndHandLaserAimFixQAVerification.cs`:**
   - Authored `BarricadeGameQuest.EditorTools.MT150ControllerAndHandLaserAimFixQAVerification.RunQAGateMT150`.

## Headless QA Gate Verification Results (`0` errors, `0` warnings)
- **`RunQAGateMT150`:** **PASS (3/3)** (`EXIT_CODE=0`)
  - `T1`: Poisoned `-90°` off-left `aimPose` 100% ignored in controller mode (`ctrlDirDot=1.00000`, `beamColinearDot=1.00000`, `useWorldSpace=True`).
  - `T2`: Background `Host_Control_Board` at `(-3.35, 1.5, 3.65)` ignored during Launch Gate (`clicks=0`, `hovered=False`), gate button hovered, and sweep released on exact next frame (`released=True`).
  - `T3`: Chest-height bare-hand Shoulder-to-Pinch `pitch=-7.59°` (within `±10°`), `forwardZ=0.991`, one-shot lock expired (`True`).
- **`RunQAGateMT117`:** **PASS (4/4)** (`EXIT_CODE=0`) — `MetaHandTrackingAim=1`, `HandInteractionProfile=1`, `OculusQuestFeature=0`, 100/100 22 ft pinch clicks, 20/20 `8.0°` recoil clicks, 10/10 swept pokes.
- **`RunQAGateMT131`:** **PASS (4/4)** (`EXIT_CODE=0`) — Camera Offset aim transform, strictly `1` active laser in Launch Gate & `MRNativeSpaceSetupController`, `0` local duplicate glove renderers.
- **`RunQAGateMT149`:** **PASS (3/3)** (`EXIT_CODE=0`) — Fallback controller ray, active laser across Gate/ChoiceHub/WalkAdjust/Lobby/Shop/GameOver (hidden in `ActiveWave`), bypasses Toolbelt + Trigger + ARMesh slab.

## Fresh Quest APK Build
- **`QuestProjectConfigurator.BuildQuestApk`:** **SUCCEEDED** (`BUILD_EXIT_CODE=0`, `OculusQuestFeature == 0`, `stripEngineCode == false`).
- **Artifact on Disk:** `builds/BoardToDeathMR.apk` (`169.13 MB`, `LastWriteTime=2026-12-22 21:33:28`).
