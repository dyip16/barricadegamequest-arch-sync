# QA Gate MT-55 — Flat Loose Floor Starter Planks & Sill-Free 4-Sided Window Outline Framing (`bl-55`)

- **Status:** **PASS (`16/16` Checks Passed, `0` Failed, `0` CS Errors/Warnings)**
- **Backlog Item:** `bl-55` (`MT-55`) — marked `"done"` in `docs/project-state.json` (`UTF-8 BOM = False`)
- **Files Modified / Created:**
  - `unity/Assets/_Project/Scripts/XR/PortalArchitecturalFrameBuilder.cs`
  - `unity/Assets/_Project/Scripts/XR/ProceduralVRRoomGenerator.cs`
  - `unity/Assets/_Project/Scripts/Gameplay/MainGameplayMatchController.cs`
  - `unity/Assets/_Project/Editor/MT55FlatPlanksAndSillFreeWindowsQAVerification.cs` *(NEW)*
  - `docs/project-state.json`

## Key Changes
1. **Flat Loose Floor Starter Planks (`MainGameplayMatchController.SpawnStarterPlank`):**
   - Kept `Plank_*.prefab` local axes untouched (preserving all window barricading & nailing math).
   - Rotated loose floor planks onto their broad face (`Quaternion.Euler(90f, yawDeg, 0f)`) at `y = floorY + halfThicknessZ + 0.012f` (`~0.035–0.040m` above floor) at spaced non-overlapping Room 0 floor slots with zero initial penetration and zero velocity.
2. **Sill-Free Flush 4-Sided Window Outline Framing (`PortalArchitecturalFrameBuilder.cs` & `ProceduralVRRoomGenerator.cs`):**
   - Deleted all protruding `SillLedge_*`, `WindowSill_Ledge`, and `WindowSill_Apron` ledges across all 6 `WindowStyleKind` values and all 4 procedural Full-VR themes.
   - Replaced the bottom edge of every window with flush perimeter outline framing (`WindowOutlineBottom` / `WindowOutlineBottom_*`) matching `TopJamb` and `SideJamb` wall-plane depth (`0.0000m` inward protrusion past trim plane), keeping `ShadowCastingMode.On` on `Combined_Trim` and `Combined_SillsAndCrowns`.
3. **Zero Physics Drift on Wave 1 Starter Boards (`MainGameplayMatchController.SpawnWave1RushedStarterBarricades`):**
   - Registered `Physics.IgnoreCollision` between each Wave 1 starter board and all static colliders in `_portalFrameCollidersBuffer` (left, right, top, and bottom outline trim), eliminating depenetration drift on low window boards.

## Verification Gate Results (`16/16 PASS`)
1. **`RunQAGateMT55` (`4/4 PASS`):**
   - `MT55_1_PortalArchitecturalFrameBuilderSillFreeAllStyles`: `6/6` styles, `0` sill objects, `maxInwardProtrusionPastTrim = 0.0000m` (`<= 0.04m`).
   - `MT55_2_LooseStarterPlanksFlatOnFloorAfter120Steps`: `16/16` loose planks across all 4 themes after `120` physics steps: `worstSizeY = 0.0550m` (`<= 0.11m`), `worstCenterY = 0.0275m` (`<= 0.07m`), `worstAngleErr = 0.00°` (`<= 8°`).
   - `MT55_3_ZeroWindowSillsAndFlush4SidedOutlineAll4Themes`: `20/20` windows have `WindowOutlineBottom_*`, `0` sill objects, `worstExcessInward = 0.0000m`, `trimShadowsOn = True`.
   - `MT55_4_StarterWindowAndDoorBoardsFlushAfter120Steps`: `95/95` boards across all 4 themes anchored with `worstDrift = 32.00mm` (`<= 35.0mm`) after `120` physics steps (`LivingRoom 30.5mm`, `Cabin 30.5mm`, `Warehouse 32.0mm`, `Basement 31.5mm`).
2. **`MT32FlushBarricadeAndFragileCautionQAVerification.RunQAGateMT32` (`6/6 PASS`)**
3. **`MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard` (`6/6 PASS`, `0` material leaks, `0 B` hover GC, `0` Testing imports, `0` hot-path violations)**

## Next Queued Task
- `bl-56` (`MT-56`): Randomized 4–6 Staged Starter Furniture Across Multi-Room Cells.
