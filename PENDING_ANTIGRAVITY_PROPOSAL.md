# MT-226 (bl-226) Direct3D12 QA Gate Verification Report

## Summary
Completed backlog ticket `bl-226` (`MT-226: Quest 3S Playtest Spatial & UI Fixes — 0.67x Z-Token Kiosk & Mirror, Middle-Wall & Giant-Furniture Depth Occlusion, Zero-Duplicate Origin-Reset Crates & Crisp 4-6 ft Pod/Controller Fonts`) with zero auto-APK compilation and zero auto-sideloading.

## Deliverables Verified
- **Bug 1 (`0.67x` Kiosk & Grounded Mirror):**
  - Updated `MRPlayspaceStationPlanner.KioskBaseHalfWidthMeters` (`0.96 -> 0.64 m`), `MirrorBaseHalfWidthMeters` (`0.70 -> 0.47 m`), and `LobbyMirrorCalibrationStation.FloorCircleMirrorOffsetMeters` (`1.22 -> 0.95 m`).
  - Uniformly scaled `ZToken_Unlock_Kiosk` and `Shared_FullBody_Mirror` to `0.67x`, grounded mirror stand feet & bottom beam flush on `floorY` (`0.0000 m` vertical delta), and centered `ZToken_Unlock_Kiosk` at `1.34 m` (`topY = 1.928 m`, clearing `2.13 m` / `7.0 ft` basement ceilings).
- **Bug 2 (Middle-Wall Passthrough Depth Occlusion & Giant Furniture Preservation):**
  - Added `MRInteriorWallData` (`RoomAnchorProfile.interiorWalls`) extracted from interior `WallFace` planes and upgraded `MRRoomBoundaryMeshBuilder` (`BuildFromProfile` and `RebuildWallsAndWallCollidersInPlace`) to emit watertight 6-face closed-slab `RGBA(0,0,0,0)` `MRPassthroughDepthOccluder` geometry (`Queue = 1980`, `ZWrite On`) and solid `BoxCollider`s on all outer perimeter, shared partition, and interior dividing walls with exact `PortalCutoutSpan` cutouts (`0` crate/Leaderboard pixel leaks while preserving `(0,0,0,0)` passthrough alpha).
  - Preserved all tall, long, and wall-abutting `ARBoundingBox` obstacles (rejecting only degenerate room-shell boxes exceeding `75%` of total mapped floor area) as opaque `Queue = 2000` Immovable Heavy Game Crates (`<= 2` static batch renderers).
- **Bug 3 (Zero-Duplicate Origin-Reset Crates & Saved-Profile Sanitizer):**
  - Added `TrackableId` identity keying (`_trackableIdToObstacleIndex`, `runtimeSourceTrackableId`, `sourceTrackableKey`), locked live `ARBoundingBoxManager.trackablesChanged` hot-refresh post-setup and across `SpatialAlignmentManager.IsPostRecenterSettleActive` + `2.5 s` post-realign windows, and added `RoomAnchorProfile.SanitizeDuplicateAndDegenerateObstacles()` on load/save.
- **Bug 4 (Crisp `4-6 ft` Pod & Controller Callout Typography):**
  - Defaulted `Occluded3DText.shader` `_OutlineThickness` and `_DropShadowOffset` to `0.0` with screen-space derivative coverage anti-aliasing (`0` multi-tap UV outline smear when `<= 0.05`).
  - Upgraded Pod, Launch Gate, Kiosk, Mirror, and `META QUEST 3 TOUCH` `TextMesh` labels to `fontSize >= 96` (`96..120`), enforced `FilterMode.Trilinear` with `anisoLevel = 8` (including `Font.textureRebuilt` callback), boosted world glyph cap-heights to `>= 0.0207 m` (`>= 0.82 in`), and batched static Pod/Diagram frame sub-meshes (`73 < 120` active renderers).

## Verbatim Direct3D12 Batch Gate Results (`ExitCode = 0` Across All 4 Gates)
- **`RunQAGateMT226` (`4/4 PASSED`):**
  - `PASS [MT226-T1-Compact067xKioskAndGroundedMirrorProportions]: layout=True, plannerHalfW=(kiosk:0.64m, mirror:0.47m, circleOffset:0.95m), mirrorRatio=(0.670x,0.670x) feetMinY=0.0000m (|delta|=0.0000m <= 0.01m), kioskRatio=(0.670x,0.670x) centerY=1.34m topY=1.928m (< 2.13m 7ft ceiling)`
  - `PASS [MT226-T2-MiddleDividingWallPassthroughAndGiantPeninsulaOcclusion]: built=True, interiorWalls=1 (segs=1), giantPeninsulaKept=True, degenerate90PctRejected=True, crates=3 (batches=2/2), wallLeak=0 (control=329669, rgba0000Px=414720), peninsulaLeak=0 (control=182700, cratePx=414720), rayBlock=(wall:True, peninsula:True)`
  - `PASS [MT226-T3-ZeroCrateDuplicationAcross5MetaOriginResetsAndProfileSanitizer]: 5Resets=(countsConst3:True, finalCrates:3, finalObs:3, maxWorldDrift:0.0000in < 0.05in, worldZeroInvariant:True), sanitizer=(4->2:True, keptCount:2)`
  - `PASS [MT226-T4-FourFootPodAndTouchPlusCalloutFontSharpness]: inspected=13, minFontSize=96 (>=96), trilinear=True, minAniso=8 (>=8), zeroSmearOutline=True, minWorldCapHeight=0.0207m (0.82in >= 0.80in on Tab_Controls/ButtonLabel), strokeTransitions=(pod:2578, diagram:2804), budget=(73/120 rends, 11022/250k tris)`
- **`RunQAGateMT220` (`7/7 PASSED`)**
- **`RunQAGateMT200` (`3/3 PASSED`)**
- **`RunQAGateMT184` (`4/4 PASSED`, `activeRenderers=71<120, staticBatches=9`)**
