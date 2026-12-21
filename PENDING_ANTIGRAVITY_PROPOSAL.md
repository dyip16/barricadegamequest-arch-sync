# QA Gate MT-44 Verification Report — Deprecated Hunyuan Furniture Purge, 18-Clip Foley & Secondary Detached-Part Systems (`bl-44`)

- **Date:** `2026-12-20 22:00 EST`
- **Ticket:** `bl-44` (`MT-44` — Purge Deprecated Hunyuan Furniture Files/Refs + Link All 18 Furniture SFX & Detached-Part Secondary Systems)
- **Status:** **PASS — `13/13 PASS (0 FAIL)`** (`QA Gate MT-44` `4/4` + `HardeningBatchE` `3/3` `139/139` zero-orphan SFX + `MT-23` Suite 9 `6/6`, `0` CS errors/warnings)

---

## 1. Key Deliverables Completed
1. **Strict Deprecated `FURN-*` Hunyuan Purge & Scene/Dashboard Sync:**
   - Removed strictly `50` deprecated `FURN-*` Hunyuan files: `meshes/FURN/FURN-*/`, obsolete `art/references/FURN-*.png` & `dashboard/previews/references/FURN-*.png`, `dashboard/previews/anims/dresser_breakable_DrawerRattle.webm`, and the `8` orphaned legacy `mat_furn_*.mat` + `8` `tex_furn_*_albedo.png` (+ `.meta`) files.
   - Preserved `Mat_Furniture_MasterAtlas.mat`, `Textures/Furniture/tex_furn_master_albedo.png`, `tex_furn_master_normal.png`, and `100%` of non-`FURN` folders (`CHARM`, `COS`, `CURR`, `HELD`, `MELEE`, `RANGED`, `SPECIAL`, `ZOM`) untouched.
   - Updated all `8` `asset-FURN-*` entries in `docs/project-state.json` to `unity/Assets/_Project/Art/Models/furn_*.fbx`, exact LOD0 `actualTris`, fresh `/previews/complete/FURN-*.png`, and Blender 5.3 `PART_*` notes.
   - Fixed pre-existing prefab integrity issues caught by `MT44_01`: removed nested `NailVisualFollower` missing-script reference from `BarricadeNail.prefab` (`BarricadeNailAssetBuilder.cs`; `NailVisualPool.RentNail` attaches it cleanly at runtime) and persisted valid materials on `NetworkPlayerRig.prefab` (`MainGameplaySceneBuilder.cs`).
   - Re-baked `MainGameplay.unity` (`Cabin_Props_And_Bench`) and `DevRoom.unity` (`Room_Main_Furniture`) verifying **`0` missing scripts & `0` missing materials** across both scenes and `100%` of `Assets/_Project/Prefabs/`.
2. **All 18 Furniture Foley SFX (`139/139` Zero-Orphan Parity) & Soft-Upholstery Tagging:**
   - Refined `ModularBreakableFurniture.ResolveFurnitureFoleyClipName` across all `8` furniture archetypes (`chair_clatter`/`chair_snap`, `table_thud`/`table_oak_snap`, `dresser_drawer_rattle`, `shelf_wood_clatter`, `bed_spring_creak`, `couch_cushion_thud`, `plank_reinforced_clank`, `plank_wood_snap`, `wood_crack`).
   - Added `NailableSurfaceAudioKind` (`Wood`, `SoftUpholsteryCushion`, `SoftMattressSpring`) on `NailableObject.cs`: detached `PART_Seat_Cushion` dispatches `couch_cushion_thud`, detached `PART_Mattress_Tufted` dispatches `bed_spring_creak`, and detached `PART_Leg_FL` dispatches `plank_wood_clack`.
3. **Secondary Detached-Part Systems:**
   - **`SurfaceDecalManager.cs`:** Parents decals directly to hit `PART_*` (`BreakablePart` / `ModularBreakableFurniture` / `NailableObject`) and recycles them into `_pooledDecals` via `RecycleDecalsUnder(Transform root)` on detach/destroy (`0` floating mid-air bullet holes).
   - **`WoodDamageCrackVisualizer.cs` & `FlammableSurface.cs`:** `BoxCollider`-fitted `3`-stage MPB cracks + pooled `VFXAndEntityPoolManager` wood splinters (`0` `CreatePrimitive` splinter GC) and bounds-scaled `FlammableSurface` on every detached `PART_*`.
   - **`SharedZTokenDistributor.cs` & `ModularBreakableFurniture.cs`:** Server-guarded once-per-carcass `TryRollFurnitureDrop` (`zTokenCarcassRolls == 1` across multiple localized breaks + heavy shatters).
   - **`LoosePartCapManager`:** Verified tracking all detached `PART_*` pieces under the `45`-part cap (nailed pieces immune).

---

## 2. Verbatim Verification Output
### `QA Gate MT-44` (`4/4 PASS`)
```text
MT44_EXIT=0
QA Gate MT-44 Summary: 4/4 PASS (0 FAIL)
[PASS] MT44_01_PurgeDeprecatedFurnAndSceneIntegrity: meshesFurnGone=True, webmGone=True, legacyMats=0, legacyTex=0, masterIntact=True, nonFurnIntact=True, MainGameplay(scripts=0,mats=0), DevRoom(scripts=0,mats=0), Prefabs(scripts=0,mats=0)
[PASS] MT44_02_FurnitureFoleyAndSoftUpholsteryTagging: staticMap=True, cushion=couch_cushion_thud, mattress=bed_spring_creak, leg=plank_wood_clack
[PASS] MT44_03_SecondaryDetachedSystemsDecalsFireCracksZTokenLooseCap: decalsParented=True, decalsRecycled=True(active=1,pooled=1), flam=True, cracks3Stage=True, zTokenCarcassRolls=1, looseTracked=11
[PASS] MT44_04_QuestBudgetAuditorPass: **Summary:** Total library triangles: `104,744` | Over-budget (>8k tris): `0` | Missing materials: `0`
```

### `HardeningBatchE` (`3/3 PASS` — `139/139` Zero-Orphan SFX) & `MT-23` Suite 9 (`6/6 PASS`)
- `HBE1_UIButtonRolesFloorFoldAndFireplaceLoop`: **PASS**
- `HBE2_PlankNailAndHandPassFoley`: **PASS**
- `HBE3_ZeroOrphanSfxStudioCoverage`: **PASS** (`totalKeys=139, missingClips=0, orphanCount=0`)
- `MT-23` Suite 9: **`6/6 PASS`** (`uncleanedLeaks=0, testingImports=0, hotPathViolations=0, hoverGC=0B`)

---

## 3. Honest-Gate & Next Queue Status
- **`bl-24` (`MT-24`)**, **`Phase 6`**, **`Phase 8`**, **`Phase 8 -> p7-2`**: Strictly preserved as `"in_progress"` pending live 15-minute Quest 3 hardware soak.
- **Modular Blender 5.3 Furniture Rebuild (`MT-39`–`MT-44`) is `100%` COMPLETE.**
- **Final Remaining Backlog Item Ahead of Live Hardware Soak:**
  1. `bl-38` (`MT-38` — Cross-Platform VR Screenshot Chord + Full Regression + Fresh `BoardToDeathMR.apk` & `BoardToDeathMR.exe` Release Rebuild)
