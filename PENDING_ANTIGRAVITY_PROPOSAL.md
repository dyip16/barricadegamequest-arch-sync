# QA Gate MT-52 (`bl-52`) — Verification Report

- **Ticket:** `bl-52` / `MT-52` — Flush Driven Barricade Nail Seating (Under-Head Collar Pivot & Zero-Protrusion Seating Across Starter Planks, Nail Gun & Final Hammer Strike)
- **Status:** **PASS (`33/33` across 4 suites: `MT-52` `4/4` + `MT-13` `17/17` + `MT-32` `6/6` + `MT-23` Suite 9 `6/6`, `0` CS errors, `0` CS warnings, `UTF-8 BOM = False`)**

## Changes Implemented
1. **Under-Head Collar Pivot & `+Z` Drive Axis (`BarricadeNailAssetBuilder.cs` & `BarricadeNail.prefab`):**
   - Rebuilt `BarricadeNail.prefab` in place (preserving `.prefab.meta` GUID `07d5bd34e368eab469c00b30eb7e4f76`) with `Mesh_BarricadeNail` at `localPosition = (0, 0, 0.0068f)` and `localRotation = Quaternion.Euler(-90f, 0f, 0f)` so the nail shaft extends strictly along `+Z` (`rootZ = [-2.20 mm, +151.80 mm]`) with only a thin `2.2 mm` head cap on `-Z`.
2. **Meter-Exact Flush Seating & Angled Toenail Countersink (`NailVisualPool.cs` & `NailableObject.cs`):**
   - Updated `NailVisualPool.RentNail` to scale along `Z` (`shaftLength / CanonicalShaftLengthMeters`), and updated `NailVisualFollower.SyncTransformImmediate` to orient via `Quaternion.LookRotation(worldDrive, upRef)`, compute `remainingProtrusion = Mathf.Max(0f, safeShaft - clampedDepth)`, and apply `FlushCountersinkMeters (1.2 mm)` plus trigonometric angled-rim countersink when flush so even angled toenails up to `68°` seat cleanly without floating lips.
3. **Outer Entry-Face Snapping & Progressive 3-Hit Hammer Stepping (`NailableObject.cs` & `MainGameplayMatchController.cs`):**
   - Added zero-GC `SnapPointToOuterEntryFace` (`Collider.Raycast` against `_selfColliders`) so Wave 1 starter planks, Nail Gun shots, and Hammer strikes always anchor on the plank's actual outer wood surface plane (zero contact hover offset).
   - Unified default `shaftLength` with `NailVisualPool.CanonicalShaftLengthMeters` (`0.145f`).
   - Separated 1-shot immediate flush driving (`TryShootNailAtPoint` & `DriveStarterNailIntoBackingAuthoritative`: `depth = shaftLength`) from progressive 3-hit Hammer driving (`TryHammerAtPoint`: `hitsPerNail = 3` -> `1/3 -> 2/3 -> 3/3 = shaftLength`).
4. **Vertex-Accurate Flush Nail QA Gate (`MT52FlushBarricadeNailsQAVerification.cs`):**
   - Added `RunQAGateMT52` transforming every rendered `Mesh_BarricadeNail` vertex into world space and measuring signed height above the plank's outer wood face plane.

## Headless QA Gate Results
- **`QA Gate MT-52` (`4/4 PASS`):**
  - Prefab GUID & Pivot: `guidPreserved = True`, `rootZ = [-2.20mm, 151.80mm]`
  - Nail Gun 1-Shot (straight + 24° angled toenail): `maxProtrusion = 1.00mm (<= 3.50mm)`, `minHeadTop = 0.17mm (>= -0.50mm)`
  - Hammer 3-Hit Progressive: `hit1 = 98.9mm (>= 40mm)`, `hit2 = 50.5mm (>= 20mm)`, `hit3 = 1.00mm (<= 3.50mm, >= -0.50mm)`
  - Wave 1 Starter Barricades (`16` boards / `32` nails): `worstProtrusion = 1.00mm (<= 3.50mm)`, `lowestHeadTop = 1.00mm (>= -0.50mm)`
- **`MT-13` (`17/17 PASS`):** `0` new Materials across 100 fired nails, `maxAngleErr = 0.000 deg`, `0 B` hot-loop GC.
- **`MT-32` (`6/6 PASS`):** Full-VR & MR starter planks flush (`maxAbsOffset = 0.0305m`), zero floating rails.
- **`MT-23` Suite 9 (`6/6 PASS`):** `uncleanedLeaks = 0`, `testingImports = 0`, `hotPathViolations = 0`, `unguardedOVR = 0`.
