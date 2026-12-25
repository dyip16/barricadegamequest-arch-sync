# QA Gate MT-157 (`bl-157`) — Verification Report

## Summary
Completed **`MT-157` (`bl-157`) — MR Setup Quick-Delete Eraser Tool, Closed 6-Face Double-Sided Window Stamps, Draggable `P1..P4` Lobby Pods & Host-Pod Title Card**.

## Architectural & UX Changes
1. **MR Setup Quick-Delete / Eraser Tool (`MRNativeSpaceSetupController.cs`):**
   - Added `MRNativeStampToolKind.Eraser = 9` plus `[ERASER / DELETE]` (`Btn_EraserTool`) and `[DELETE HOVERED]` (`Btn_DeleteHovered`) palette actions on `Walk & Adjust Space`.
   - Implemented OBB ray picking (`TryFindStampedItemAtRay`), bright-red outline/frame hover highlighting with 3D `"CLICK TRIGGER TO DELETE"` prompt (`UpdateHoveredItemFromRay`), and targeted single-item deletion (`TryDeleteStampedItemAtRay`, `DeleteStampedItemById`) that immediately refreshes `RoomPortalManager` portals, `PassthroughAndDepthBootstrap` `ARMesh` portal cutouts, and `MRRoomLayoutNetworkSync` layout broadcast.
2. **Closed 6-Face Outward-Normal Window Stamps & Double-Sided Inner Panes (`PortalArchitecturalFrameBuilder.cs` & `MRNativeSpaceSetupController.cs`):**
   - Added `CreateClosedSixFaceBoxMesh` (`24` vertices, `12` outward-winding triangles covering `+X, -X, +Y, -Y, +Z, -Z`), `CreateDoubleSidedApertureQuadMesh` (`8` vertices, `4` front+back `-Z/+Z` triangles), and `BuildClosedWindowStampPreview`, eliminating missing faces on stamped MR windows from all indoor, exterior, and oblique angles.
3. **Draggable `P1..P4` Lobby Pods & Host-Pod `Board to Death MR` Hero Title Card (`LobbyFloatingPodManager.cs`):**
   - Attached ergonomic bottom `PodGrabHandle` colliders to every active player pod (`Slots 0..3`), supporting live controller Grip/Trigger and bare-hand Pinch 3D dragging (`DragPodViaGrabHandle`, `MovePodToWorldPose`) clamped inside safe room bounds and `[0.72 m .. 1.48 m]` height, auto-facing the dragging player's head XZ, and persisting across pod UI refreshes until room profile reset.
   - Positioned `lobbyHeroTitleCard` directly centered `0.64 m` (`2.1 ft`) above Host Pod (`Slot 0`) at `0.62x` scale in both Mixed Reality and Full-VR Lobby (`SyncHostPodTitleCardPose`), tracking Host Pod moves live.

## Automated Headless QA Gate Results
- `MT157MREraserWindowFacesAndDraggablePodsQAVerification.RunQAGateMT157`: **3/3 PASSED** (`EXIT_CODE=0`)
  - `MT157-T1-EraserRayTargetedDeletionPreservesNeighbors`: `buttons=True, stamped=True/True/True, eraser=True, hoverChair2=True (obs_0), deleted=obs_0, win1=True, win3=True, obsLeft=0, activePortals=2`
  - `MT157-T2-WindowStampClosed6FacesAndDoubleSidedPane`: `preview6Faces=True [+X=16,-X=16,+Y=16,-Y=16,+Z=16,-Z=16], doubleSidedPane=True (front=4, back=4), archFrame6Faces=True [+X=22,-X=22,+Y=22,-Y=22,+Z=22,-Z=22]`
  - `MT157-T3-DraggableFourPodsPersistenceAndHostTitleCardTracking`: `handles4=True, dragged4=True, persistedAcrossRefresh=True, titleMove1=(active=True, xzErr=0.000m, dY=0.640m), titleMove2=(xzErr=0.000m, dY=0.640m)`
- `MT146NativeSpaceSetupAndOccluderBoxesQAVerification.RunQAGateMT146`: **4/4 PASSED** (`EXIT_CODE=0`)
- `MT147DeprecatedMRWizardPurgeQAVerification.RunQAGateMT147`: **4/4 PASSED** (`EXIT_CODE=0`, including `MT-145` 4/4 and `MT-134` 3/3)
