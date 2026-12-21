# QA Gate MT-42 Verification Report — Modular Blender 5.3 Upholstered Seating Rebuild (`bl-42`)

- **Date:** `2026-12-20 21:41 EST`
- **Ticket:** `bl-42` (`MT-42` — Modular Blender 5.3 Upholstered Seating Rebuild: `furn_armchair`, `furn_loveseat` + `LOD1`)
- **Status:** **PASS — `QA Gate MT-42` `4/4 PASS (0 FAIL)`** (`0` C# compiler errors/warnings, `0` FBX import warnings, `8/8` modular `FURN_*` LOD0 + `8/8` `LOD1` FBXs `100%` verified)

---

## 1. Deliverables Produced
1. **`art/scripts/build_modular_upholstered_seating.py`** (Single Source of Truth on top of `art/scripts/blender_carpentry_kit.py` + `Mat_Furniture_MasterAtlas.mat`):
   - **`furn_armchair.fbx` + `LOD1/furn_armchair_LOD1.fbx` + `dashboard/previews/complete/FURN-Armchair.png`**:
     - `5` watertight manifold `PART_*` sub-meshes (`boundary_edges == 0`, `non_manifold_edges == 0`, centered local pivots, `minPivotDist = 0.233 m >= 0.08 m`):
       `PART_TimberBase_Legs`, `PART_Armrest_L`, `PART_Armrest_R`, `PART_Seat_Cushion`, `PART_Back_TuftedCushion`
     - `1,372` LOD0 tris (`<= 1,500` budget) / `652` LOD1 tris (`~48%`)
     - Quadrants: `DarkOak` turned feet/apron/back-shell/arm fascia, `WarmPine` seat support deck, `TuftedFabricRed` rolled 8-seg armrests, crowned piped seat cushion & diamond-tufted backrest, `BrassHardware` upholstery tack buttons
     - `.fbx.meta` GUIDs preserved `100%`: LOD0 `5b84701f9452f6ebda68d08daf444439` / LOD1 `e5139626fa6757340a56167ea5bfb494`
   - **`furn_loveseat.fbx` + `LOD1/furn_loveseat_LOD1.fbx` + `dashboard/previews/complete/FURN-Loveseat.png`**:
     - `7` watertight manifold `PART_*` sub-meshes (`boundary_edges == 0`, `non_manifold_edges == 0`, centered local pivots, `minPivotDist = 0.319 m >= 0.08 m`):
       `PART_TimberBase_Frame`, `PART_Armrest_L`, `PART_Armrest_R`, `PART_Seat_Cushion_L`, `PART_Seat_Cushion_R`, `PART_Back_Cushion_L`, `PART_Back_Cushion_R`
     - `1,384` LOD0 tris (`<= 1,500` budget) / `658` LOD1 tris (`~48%`)
     - Quadrants: `DarkOak` tapered feet/apron/rear frame/arm fascia, `WarmPine` seat deck, `TuftedFabricTeal` rolled 8-seg armrests, twin crowned piped seat cushions & twin tufted backrests, `BrassHardware` fascia tacks
     - Preserves `FURN_Loveseat.prefab` mass at **`24.0 kg`** (`MT-17` 2-player co-op lift parity)
     - `.fbx.meta` GUIDs preserved `100%`: LOD0 `8a5d92206dff48c5882ffcc4f8c7d69a` / LOD1 `dc91345f04b3a7242b4f112142aa1cce`
2. **`unity/Assets/_Project/Editor/MT42ModularUpholsteredSeatingQAVerification.cs`**:
   - Cleared legacy Hunyuan `mat_furn_armchair` / `mat_furn_loveseat` `externalObjects` remaps, bound `Mat_Furniture_MasterAtlas.mat`, verified GUID preservation, `PART_*` counts & names, pivot spacing, `FURN_Loveseat` `24 kg` mass, full `8/8` modular `FURN_*` LOD0 + `8/8` `LOD1` parity, and `QuestBudgetAuditor`.

---

## 2. Verbatim Headless Verification Output (`builds/qa_gate_mt42_summary.txt`)
```text
MT42_EXIT=0
QA Gate MT-42 Summary: 4/4 PASS (0 FAIL)
[PASS] MT42_01_MetaGuidPreservation: furn_armchair.fbx=OK,furn_armchair_LOD1.fbx=OK; furn_loveseat.fbx=OK,furn_loveseat_LOD1.fbx=OK;
[PASS] MT42_02_PartsPivotsBudgetsAndMasterMat: furn_armchair[p0=5/p1=5,names=True,tris=1372/652,minDist=0.233m,nullMat=0,wrongMat=0,thumb=True]; furn_loveseat[p0=7/p1=7,names=True,tris=1384/658,minDist=0.319m,nullMat=0,wrongMat=0,thumb=True]; FURN_Loveseat_mass=24.0kg
[PASS] MT42_03_All8ModularFurnitureAndLod1Parity: 8/8 PASS | furn_chair(6/6p,900/426t,ok=True); furn_side_table(7/7p,708/336t,ok=True); furn_dining_table(9/9p,1288/614t,ok=True); furn_shelf(7/7p,980/466t,ok=True); furn_dresser(6/6p,1044/498t,ok=True); furn_bed(7/7p,1468/698t,ok=True); furn_armchair(5/5p,1372/652t,ok=True); furn_loveseat(7/7p,1384/658t,ok=True);
[PASS] MT42_04_QuestBudgetAuditorPass: **Summary:** Total library triangles: `104,744` | Over-budget (>8k tris): `0` | Missing materials: `0`
```

---

## 3. Honest-Gate & Next Queue Status
- **`bl-24` (`MT-24`)**, **`Phase 6`**, **`Phase 8`**, **`Phase 8 -> p7-2`**: Strictly preserved as `"in_progress"` pending live 15-minute Quest 3 hardware soak.
- **All `8/8` Modular Blender 5.3 Furniture Assets Complete (`MT-39`–`MT-42` `100%` DONE).**
- **Next Approved Backlog Items (Awaiting Go-Ahead):**
  1. `bl-43` (`MT-43` — Localized Piece-by-Piece Break + Heavy Full Shatter, 1:1 Detached `PART_*` Mesh/Collider Sync & `LOD1` Guard)
  2. `bl-44` (`MT-44` — Purge Deprecated `FURN-*` Hunyuan Assets, Re-Bake Scenes & Full 18-Clip Foley/Decal/Fire Wiring)
  3. `bl-38` (`MT-38` — Cross-Platform VR Screenshot Chord + Final `BoardToDeathMR.apk` & `BoardToDeathMR.exe` Release Rebuild)
