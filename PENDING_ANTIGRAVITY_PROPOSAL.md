# QA Gate `MT-31` (`bl-31`) — Full-VR Multi-Room Interior Lighting, Ceiling Shadow Fix & Generator Wiring

- **Date:** `2026-12-20 19:47 -05:00`
- **Ticket:** `bl-31` / `MT-31` (`status: done`)
- **Honest-Gate Lock Intact:** `bl-24` (`MT-24`), `Phase 6`, `Phase 8`, and `Phase 8 -> p7-2` remain `in_progress`.

## Root Cause & Implementation Summary
1. **`ProceduralVRRoomGenerator.cs` (Primary Pitch-Black Interior Fix):**
   - **Inside-Out Triangle Winding Bug Fixed:** `BatchGeometryBuilder.AddQuad` previously emitted counter-clockwise triangles (`0,2,1` / `0,3,2`) against outward vertex normals, causing `ComicHorrorToon.shader` Pass 1 (`Cull Back`) to back-face cull every interior floor, wall, and ceiling face while Pass 2 (`ComicInkOutline`, `Cull Front`, `ZWrite On`) painted solid `#050508` ink across entire Full-VR rooms. Corrected winding to clockwise front-facing (`0,1,2` / `0,2,3`), verified across `27,744` triangles (`0` inverted).
   - **Ceiling Shadow Fix:** Set combined `Combined_InteriorCeilings` `MeshRenderer` to `ShadowCastingMode.Off` (`receiveShadows = false`) so the ceiling stays opaque looking upward while letting `Directional Light` illuminate sealed rooms and hallways.
   - **Material & Theme Validation:** Added `ResolveValidThemeMaterial(...)` and `GetMaterialMaxColorComponent(...)` guaranteeing all 4 `VRThemeMaterialSet` palettes (`Cabin`, `LivingRoom`, `Warehouse`, `Basement`) assign valid non-black toon/PBR materials (`maxColorComponent >= 0.18f`).
   - **Per-Theme Trilight Interior Bounce & Emissive 3D Ceiling Fixtures (`0` Extra Lights):** Added `ApplyThemeInteriorLighting(VRRoomTheme)` (`RenderSettings.ambientMode = AmbientMode.Trilight`, cleanly restored on `ClearGeneratedRoom()`) and `BuildCeilingLightFixtures(...)` placing theme-matched 3D fixture housings + unlit emissive diffuser meshes centered in every room and hallway (`Combined_CeilingLightFixtures`, `0` Unity `Light` components, keeping dynamic point lights `<= 2`, with zero-GC `MaterialPropertyBlock` dimming via `SetCeilingFixturesDimFactor(...)`).
2. **`BonusObjectiveManager.cs` (Power Outage Dimming & Restore):**
   - Added `RefreshBaselineLighting()` and `ApplyOutageDimBlend(float)` scaling `primaryRoomLight` (`Directional Light`), `RenderSettings.ambientIntensity`, `AmbientMode.Trilight` sky/equator/ground colors, and generated room ceiling light fixtures smoothly on Host & Clients and restoring cleanly on outage end.
3. **`MainGameplaySceneBuilder.cs` & Re-Baked `MainGameplay.unity`:**
   - Wired `RenderSettings.sun = dirLight`, `bonusComp.primaryRoomLight = dirLight`, `headClipBlocker.proceduralRoomGenerator = roomGen`, `vrTeleporter.proceduralRoomGenerator = roomGen`, `acousticsCtrl.vrRoomGenerator = roomGen` (+ `playspaceModeManager`), and all 4 `VRThemeMaterialSet.detailMat` slots; re-baked `MainGameplay.unity`.
4. **`MT31InteriorLightingAndWiringQAVerification.cs`:**
   - Added 10-check headless verification suite testing all 4 themes × `3, 4, 5` rooms (`12` complexes).

## Verification Results (`16/16` PASS — `0` CS Errors, `0` CS Warnings)

### `QA Gate MT-31` (`10/10 PASS`, `MT31_EXIT=0`, `builds/qa_mt31.log`)
- `[PASS] 1_SceneGeneratorAndLightWiring`: `roomGen=True, headClipWired=True, teleporterWired=True, acousticsWired=True, bonusLightWired=True, sunWired=True`
- `[PASS] 2_All4ThemeMaterialSetsValid`: `Cabin(6/6 ok minMaxComp=0.96) Living(6/6 ok minMaxComp=1.00) Warehouse(6/6 ok minMaxComp=1.00) Basement(6/6 ok minMaxComp=1.00)`
- `[PASS] 3_CeilingShadowCastingOffAllConfigs`: `configsTested=12, allOff=True`
- `[PASS] 4_FrontFaceWindingAndNormalsMatch`: `trianglesVerified=27744, inverted=0`
- `[PASS] 5_AllThemeMaterialsNonBlack`: `configsTested=12, minColorFloor>=0.18f`
- `[PASS] 6_PerThemeAmbientTrilight`: `ambientMode=Trilight, intensity=0.88`
- `[PASS] 7_EmissiveCeilingFixturesAnd2LightCap`: `maxActivePointLights=0 (<=2), fixturesPerCell=100%`
- `[PASS] 8_HeadClipInsideAllRoomsAndArchways`: `cellsChecked=75, archwaysChecked=63, outsideCount=0`
- `[PASS] 9_PowerOutageDimAndRestore`: `light 1.15->0.09->1.15, ambInt 1.00->0.12->1.00, skyMax 0.52->0.06->0.52`
- `[PASS] 10_CleanMeshTeardown`: `remainingMeshes=0`

### `MT-23` Suite 9 Architecture & Performance Guard (`6/6 PASS`, `MT23_EXIT=0`, `builds/qa_mt31_mt23.log`)
- `[PASS] MaterialLeakCheck`: `scanned=105 scripts, managedNewMat=9, uncleanedLeaks=0, cacheReuse=True, releaseAll=True`
- `[PASS] OverlayPriorityCheck`: `midStack=True (a=0.71), gameOverDominates=True, lowerPreserved=True, hiddenWhenEmpty=True`
- `[PASS] LimbCrippleSyncCheck`: `1Leg=True, 2LegCrawl=True, 4LimbHop=True, finalState=TorsoHopAllLimbsBroken, finalMask=15`
- `[PASS] SquirtsFaceLatchCheck`: `leap=True, latched=True, 2sDelta=2.0HP, handPullOff=True, shootOff=True`
- `[PASS] UnifiedWeaponHolsterCheck`: `prefabs=5/5, waistZ=True, freeSlot2=True, fire=True(6->5), reload=True, nail5sReturn=True, hoverGC=0B`
- `[PASS] ZeroTestingDependencyCheck`: `prodScripts=94, testingImports=0, hotPathViolations=0, unguardedOVR=0`

## Next Up in Backlog
- Ready for **`bl-32` (`MT-32` — Flush Full-VR/MR Door & Window Barricading + MR Non-Blocking 'FRAGILE' Caution System)** or **`bl-34` (`MT-34`)** / **`bl-36` (`MT-36`)** upon approval.
