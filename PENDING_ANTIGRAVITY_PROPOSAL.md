# QA Gate `MT-32` (`bl-32`) — Flush Full-VR/MR Door & Window Barricading + MR Non-Blocking 'FRAGILE' Caution System

- **Date:** `2026-12-20 19:59 -05:00`
- **Ticket:** `bl-32` / `MT-32` (`status: done`)
- **Honest-Gate Lock Intact:** `bl-24` (`MT-24`), `Phase 6`, `Phase 8`, and `Phase 8 -> p7-2` remain `in_progress`.

## Implementation Summary
1. **`WindowSafetyZone.cs` & `PlayspaceModeManager.cs` (MR-Only Non-Blocking Caution):**
   - Strictly disabled in `PlayspaceMode.FullVR` via `IsFullVRModeActive()`, `Awake()`/`OnEnable()` guards, and `WindowSafetyZone.SyncAllZonesForPlayspaceMode(activeMode)` invoked on every `PlayspaceModeManager.ApplyActiveMode()` transition (`0` active/enabled `WindowSafetyZone` instances in `FullVR`, including scene-baked zones).
   - Updated `BarricadePlaneWorldPosition` to sit flush (`flushBarricadeOffsetMeters = 0.02f`, clamped `<= 0.035m`) with zero `0.40m` (`16 in`) inward air gap.
   - Replaced the blocking `"GLASS! STEP BACK"` overlay with a compact non-blocking (`0` colliders) diegetic `"FRAGILE — REAL GLASS\n(GENTLE TAP)"` caution badge (`RuntimeMaterialCache.SpritesDefault` + `MaterialPropertyBlock` + `Occluded3DText.shader`), soft warning haptic whisper (`0.10..0.28` intensity, `0.055s`), and `gentleTapSwingThreshold = 0.35 m/s` within `mrWindowSafetyOffsetInches` (`16 in` / `0.4064 m`).
2. **`RoomPortalManager.cs` & `MRRoomBoundaryMeshBuilder.cs`:**
   - Removed the floating `-0.40m` `MR_InwardSafetyNailingFrame` stand-off rail builder completely; never attach `WindowSafetyZone` when `ActiveMode == FullVR`; kept Breach Rift / Door splintered nailing frames flush (`inwardProudMeters = 0.02f`).
3. **`ProceduralVRRoomGenerator.cs` & `MainGameplayMatchController.cs` (100% Flush Wave 1 Starter Barricades):**
   - Parented generated Full-VR static portal jamb/header/sill colliders (`JambL`, `JambR`, `TopJamb`, `SillLedge`) directly under each `PortalEntryAnchor` frame and registered `PortalEntryAnchor.AllPortals` immediately so Full-VR starter planks anchor directly onto the actual architectural jambs (`0` duplicate proud frames).
   - Updated `GatherStaticPortalFrameColliders` to measure the exact vertical jamb interior face (ignoring overhanging windowsill ledges) and mounted Wave 1 starter planks flush (`boardInwardOffset = frameInwardFaceOffset + plankHalfThick + (bIdx % 2) * 0.008f`, yielding `0.0225m..0.0305m <= 0.035m` center offset and `0.000m..0.008m` back-face offset) across both `FullVR` and `MixedReality`.
4. **QA & Caller Regression Alignment:**
   - Created `MT32FlushBarricadeAndFragileCautionQAVerification.cs` (6-check suite) and aligned legacy `Batch3LaunchGateAndRoomSchemaVerification.cs` & `HardeningBatchAQAVerification.cs` window assertions with the new flush + `'FRAGILE'` contract.

## Verification Results (`27/27` PASS — `0` CS Errors, `0` CS Warnings)

### `QA Gate MT-32` (`6/6 PASS`, `MT32_EXIT=0`, `builds/qa_mt32.log`)
- `[PASS] 1_ZeroActiveWindowSafetyZonesInFullVR`: `mode=FullVR, activeList=0, enabledComponents=0, evalBlocked=True, gentleTapOff=True`
- `[PASS] 2_FullVRStarterPlanksFlushAndAnchored`: `portals=7 (doors=2, windows=5), boards=30, maxAbsOffset=0.0305m (<=0.04m), zeroDuplicateFrames=True`
- `[PASS] 3_MRStarterPlanksFlushAndZeroFloatingRails`: `mrPortals=3, boards=13, maxAbsOffset=0.0305m (<=0.04m), barricadePlaneOffset=0.020m, floatingRailsAbsent=True`
- `[PASS] 4_MRFragileCautionBadgeAndGentleTap`: `trig15in=True, labelFragile=True, occludedShader=True, nonBlocking=True, gentleTap=0.35, outdoorOff=True, farInOff=True, trigFlush=True`
- `[PASS] 5_MRFlushPlayerNailingAt0_02mUnblocked`: `shotOk=True, anchored=True, distFromJamb=0.020m, cautionStillVisible=True`
- `[PASS] 6_LiveSwitchToFullVRDisablesAllZones`: `activeZones=0, mrZoneEnabled=False, warningActive=False`

### `MT-23` Suite 9 Architecture & Performance Guard (`6/6 PASS`, `MT23_EXIT=0`, `builds/qa_mt32_mt23.log`)
- `MaterialLeakCheck` (`uncleanedLeaks=0`), `OverlayPriorityCheck`, `LimbCrippleSyncCheck`, `SquirtsFaceLatchCheck`, `UnifiedWeaponHolsterCheck` (`hoverGC=0B`), `ZeroTestingDependencyCheck` (`testingImports=0, hotPathViolations=0, unguardedOVR=0`).

### `Batch 3` Regression Suite (`15/15 PASS`, `BATCH3_EXIT=0`, `builds/qa_mt32_batch3.log`)
- Passed `15/15`, Failed `0`.

## Next Up in Backlog
- Ready for **`bl-33` (`MT-33` — Universal 'Barricade Anywhere' Backing & Multi-Room Interior Archway Zombie Breach/Flank AI)**, **`bl-34` (`MT-34`)**, or **`bl-36` (`MT-36`)** upon user command.
