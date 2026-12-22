# QA Gate MT-140 — COMPLETE (`PASS` 5/5) + Regression MT-134 (`PASS` 5/5)

- **Ticket:** `bl-140` (`MT-140`) — Meta OpenXR `2.1.1` Stability Patch, Multi-Room Guardian Suppression (`BoundaryVisibilityFeature`), `USE_SCENE`/`USE_ANCHOR_API` Permissions & Strictly Local Window-Clipped `ARMesh` Physics
- **Date:** 2026-12-22
- **Status:** `done`

## Summary of Changes
1. **`unity/Packages/manifest.json` & `unity/Packages/packages-lock.json`**:
   - Bumped `com.unity.xr.meta-openxr` from `2.1.0` to `2.1.1` (preserving `com.unity.xr.arfoundation` at `6.0.5`).
2. **`unity/Assets/XR/Settings/OpenXR Package Settings.asset` & `unity/Assets/_Project/Editor/QuestProjectConfigurator.cs`**:
   - Enabled `BoundaryVisibilityFeature` on Android (`m_enabled: 1`).
   - Kept `OculusQuestFeature` on Android strictly `m_enabled: 0`.
3. **`unity/Assets/_Project/Editor/QuestAndroidManifestPostProcessor.cs`**:
   - Added `UseAnchorApiPermission` (`com.oculus.permission.USE_ANCHOR_API`) and idempotent `<uses-permission>` injection alongside `com.oculus.permission.USE_SCENE`, preserving `UnityPlayerGameActivity` and `@style/BaseUnityGameActivityTheme`.
4. **`unity/Assets/_Project/Scripts/XR/PassthroughAndDepthBootstrap.cs`**:
   - Added reflection-based `RequestGuardianBoundaryVisibility(bool suppress)` targeting `BoundaryVisibilityFeature.TryRequestBoundaryVisibility(XrBoundaryVisibility.VisibilitySuppressed / VisibilityNotSuppressed)` across MR Passthrough (`true`), Boot Black Void (`false`), and Full-VR (`false`).
   - Wired local-only invisible `ARMeshManager` discovery (`meshPrefab = null`) inside `EnsureSceneTrackableManagers` and `ConfigureDepthAndSceneSession`.
   - Added `ClipMeshOutsidePortalCutouts` and `ApplyPortalCutoutsToLocalARMesh` (`DefaultPortalCutoutMarginMeters = 0.1016f` / `4.0 in`) so local non-convex static `MeshCollider` chunks strip triangles inside open MR window/door cutouts while leaving unbarricaded MR window cutouts 100% open (`Gap A`).
5. **`unity/Assets/_Project/Editor/MT140MetaOpenXR211AndBoundaryQAVerification.cs`**:
   - Added automated 5-check QA Gate `RunQAGateMT140`.

## Verbatim QA Gate Results
```text
MT140_EXIT=0
[MT-140] PASS | MT140-T1-MetaOpenXR211Package | metaOpenXR211=True, arFoundation605=True, manifestExists=True
[MT-140] PASS | MT140-T2-AndroidBoundaryVisibilityFlag | BoundaryVisibility=True, OculusQuest=False, ARAnchor=True, ARMesh=True
[MT-140] PASS | MT140-T3-ManifestPermissionsInjected | USE_SCENE=1, USE_ANCHOR_API=1, keepsUnityPlayerGameActivity=True
[MT-140] PASS | MT140-T4-MRToVRBoundarySuppressionTransitions | suppressedInMR=True, clearedInVoid=True, restoredInVR=True
[MT-140] PASS | MT140-T5-WindowClippedARMeshLeavesWindowOpen | srcTris=384, keptTris=312, removedTris=72, openWindowBlocked=False, solidWallHit=True
[MT-140] SUMMARY: 5/5 checks PASSED.

MT134_EXIT=0
[MT-134] PASS | MT134-T1-AndroidARFeatureFlags | ARPlane=True, ARBoundingBox=True, ARMesh=True, ARRaycast=True, OculusQuest=False, HandAim=True, HandInteraction=True
[MT-134] PASS | MT134-T2-OneClickRoomScanImportAndUndo | bootCapture=True, noSceneCaptureInEditor=True, button=True, preloaded=True, imported=True, corners=4, portals=3 (W2/D1), wallH=2.743, closed=True, obstacles=2, undo=True, redo=True
[MT-134] PASS | MT134-T3-LaserStopsOnObstacleWithAmberOutline | couchHit=True (1.86 m < floor 2.97 m), blocked=True, laserLen=1.86, contour=True, wire=True, badge=True, colliderFree=True, tableHit=True, step2Blocked=True
[MT-134] PASS | MT134-T4-SafePerimeterCornerRouting | corners=1, placed=(0.313,-0.726), outsideCouch=4.00 in, centerPush=4.00 in
[MT-134] PASS | MT134-T5-SimulatorMockFurniture | provider=True, sizes=True, visuals=True
[MT-134] SUMMARY: 5/5 checks PASSED.
```
