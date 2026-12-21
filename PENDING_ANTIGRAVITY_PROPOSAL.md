# QA Gate MT-43 Verification Report — Localized Piece-by-Piece Break + Heavy Full Shatter, 1:1 Detached `PART_*` Sync & `LOD1` Guard (`bl-43`)

- **Date:** `2026-12-20 21:50 EST`
- **Ticket:** `bl-43` (`MT-43` — Localized Piece-by-Piece Break + Heavy Full Shatter, 1:1 Detached `PART_*` Mesh/Collider Sync & `LOD1` Guard)
- **Status:** **PASS — `33/33 PASS (0 FAIL)`** (`QA Gate MT-43` `4/4` + `HardeningBatchG` `8/8` + `MT-23` Suite 9 `6/6` + Live 3-Endpoint NGO `MT-17` `15/15`, `0` CS errors/warnings)

---

## 1. Key Architectural Changes
1. **`unity/Assets/_Project/Editor/BreakableFurniturePrefabBuilder.cs`** & Re-Baked **`8/8` `FURN_*.prefab`** (+ `SPECIAL_Drop_Crate.prefab`):
   - Bound shared `Mat_Furniture_MasterAtlas.mat` across all LOD0 `PART_*` and `LOD1_Visual` renderers.
   - Replaced redundant `MeshCollider`s on `PART_*` children with tight fitted `BoxCollider` + `BreakablePart` using canonical `3x` durability (`Pine=6`, `Oak=9`, `Reinforced=12`).
   - Preserved `FURN_Loveseat` `24.0 kg` mass (`MT-17` co-op lift parity) and wired matching multi-part `LOD1_Visual` (`0` colliders) into `LODGroup`.
2. **`unity/Assets/_Project/Scripts/Gameplay/ModularBreakableFurniture.cs`** & **`unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs`**:
   - **`LOD1_Visual` Exact Bitmask Sync:** Cached matching `LOD1_Visual/PART_*` references on init (`0` hot-path lookups/allocs) and syncs visibility 1:1 with `DetachedPartMask` (`SyncLod1VisibilityFromMask`), preventing broken-off legs/drawers/cushions from ever reappearing at `LOD1` distance while keeping `LODGroup` active for Quest 3 GPU savings.
   - **1:1 Detached Piece Identity (`ApplySourcePartMeshVisualIfAvailable` + `SyncDetachedPartVisualClientRpc`):** Copies exact `PART_*` `sharedMesh`, `sharedMaterials`, fitted `BoxCollider` center/size (preserving narrow leg vs wide tabletop/mattress dimensions for `BarricadeGapAnalyzer`), and volume-proportional lightweight mass (`1.2–3.0 kg <= 4.5 kg` for Boneworks single-hand grabbing & zombie clubbing, subtracting detached mass from the parent furniture `Rigidbody`) across both offline and NGO Host/Clients (with a `0.20s` hidden server despawn grace delay so `ClientRpc`s finish delivering reliably).
   - **Localized Break (`1.75 <= v < 3.40 m/s`) vs Heavy Full Shatter (`v >= 3.40 m/s`):** `ApplyHeldItemSmash` pops strictly the struck `BreakablePart` in 1 hit on moderate swings (auto-detaching the final orphan part when `AttachedPartCount` drops to `1`), and shatters all remaining parts on heavy swings (`>= 3.40 m/s`) with `LastSmashBreakAudioDispatchCount == 1`. Preserves `3x` intact durability against zombies and gunfire.
3. **`unity/Assets/_Project/Editor/HardeningBatchGQAVerification.cs`** & **`unity/Assets/_Project/Editor/MT43ModularFurnitureBreakQAVerification.cs`**:
   - Updated `HBG4` to test both localized (`2.20 m/s` -> `1` part detached) and heavy (`3.80 m/s` -> full shatter).
   - Added full `MT-43` verification covering all `8/8` prefabs, `PART_Leg_FL` localized `2.20 m/s` break + `LOD1` sync + NGO `Plank_Oak` visual/collider parity + zombie clubbing + doorframe nailing (`IsAnchoredToStatic == true`), `3.80 m/s` heavy shatter, and orphan auto-detach.

---

## 2. Verbatim Verification Output
### `QA Gate MT-43` (`4/4 PASS`)
```text
MT43_EXIT=0
QA Gate MT-43 Summary: 4/4 PASS (0 FAIL)
[PASS] MT43_01_All8PrefabsMasterMatBoxCollidersBreakablePartLod1: 8/8 PASS | FURN_Chair(p=6/6,m=4.5,h=6,ok=True); FURN_Side_Table(p=7/7,m=7.0,h=9,ok=True); FURN_Armchair(p=5/5,m=13.0,h=6,ok=True); FURN_Shelf(p=7/7,m=16.0,h=9,ok=True); FURN_Dresser(p=6/6,m=16.0,h=12,ok=True); FURN_Dining_Table(p=9/9,m=22.0,h=9,ok=True); FURN_Loveseat(p=7/7,m=24.0,h=9,ok=True); FURN_Bed(p=7/7,m=26.0,h=12,ok=True);
[PASS] MT43_02_DiningTableLocalizedBreak220AndLod1Sync: parts=9->8, lod1LegHidden=True, lod1Active=8/8, mesh1to1=True, mat1to1=True, boxSize=(0.08, 0.07, 0.72), legMass=1.60kg, tableMass=22.0->20.4kg, ngoSync=(meshEq=True,matEq=True,boxDelta=0.0000m)
[PASS] MT43_03_DetachedLegClubsZombieAndNailsToDoorframe: clubZombie=True (HP 100->89), nailedToDoorframe=True (nails=1)
[PASS] MT43_04_HeavyShatter380AndOrphanAutoDetach: heavy3.80ms=True, tableEmpty=True, breakAudioCount=1, totalParts=9/9 (330HP=True), orphanAutoDetach2to0=True
```

### Regression Suites (`29/29 PASS`)
- **`HardeningBatchG` (`HG3`):** `8/8 PASS` (`HBG4`: `localized2.20ms=(6->5,lod1=True)`, `heavy3.80msChair=True`, `tableHeavy3.80ms=True`, `breakAudioCount=1`)
- **`MT-23` Suite 9:** `6/6 PASS` (`MT23_EXIT=0`, `0` material/mesh/graph leaks, `0` `Testing` imports, `0 B` hover GC)
- **Live 3-Endpoint NGO `MT-17`:** `15/15 PASS` (`MT17_EXIT=0`, including `24.0 kg` `FURN_Loveseat` 2-player co-op lift `+0.40 m`)

---

## 3. Honest-Gate & Next Queue Status
- **`bl-24` (`MT-24`)**, **`Phase 6`**, **`Phase 8`**, **`Phase 8 -> p7-2`**: Strictly preserved as `"in_progress"` pending live 15-minute Quest 3 hardware soak.
- **Next Approved Backlog Items (Awaiting Go-Ahead):**
  1. `bl-44` (`MT-44` — Purge Deprecated `FURN-*` Hunyuan Staging/Orphan Assets, Re-Bake Scenes & Full 18-Clip Foley/Decal/Fire Wiring)
  2. `bl-38` (`MT-38` — Cross-Platform VR Screenshot Chord + Final `BoardToDeathMR.apk` & `BoardToDeathMR.exe` Release Rebuild)
