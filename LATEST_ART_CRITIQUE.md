# BL-285 — Stylized Zombies 2D-Reference Adversarial Visual Audit & Final Scorecard

- **Milestone:** `BL-285` — Adversarial 2D-Ref Zombie Likeness Overhaul & Brutee Glam Swap (`App v0.9.285`)
- **Date:** `2026-12-31`
- **Audit Mode:** Independent Read-Only Adversarial Character Designer Subagent (`adversarial-character-designer`) — 5 Iterative Build/Render/Audit Rounds (`Pass-1 -> Round 2 -> Round 3 -> Round 4 -> Round 5`)
- **Final Verdict:** **APPROVED — 8.7 / 10 Cast Average (`6 / 6` Character Forms `>= 8.5 / 10`, Zero Blocker Defects)**
- **Direct3D12 6-Stage Suite:** **ALL 6 / 6 STAGES PASSED (`27 / 27` sub-tests, `0` errors, `0` magenta pixels, `0` APK builds, `0` adb deploys)**

---

## 1. Authoritative Ground Truth & Visual Proof Files (Plain Windows Paths)

### Original 2D Turnaround Reference Sheets Inspected
- Watercooler: `E:\Antigravity Projects\BarricadeGameQuest\art\references\ZOM-WATERCOOLER.png`
- Tracksuit: `E:\Antigravity Projects\BarricadeGameQuest\art\references\ZOM-TRACKSUIT.png`
- Brutee (Helmeted): `E:\Antigravity Projects\BarricadeGameQuest\art\references\ZOM-BRUTEE-HELM.jpeg`
- Brutee (Unhelmeted Glam): `E:\Antigravity Projects\BarricadeGameQuest\art\references\ZOM-BRUTEE-NOHELM.jpeg`
- Pinata: `E:\Antigravity Projects\BarricadeGameQuest\art\references\ZOM-PINATA.png`
- Squirts: `E:\Antigravity Projects\BarricadeGameQuest\art\references\ZOM-SQUIRTS.png`

### Direct3D12 `1920x1080` Final Round-5 Visual Proof Renders (`0` Magenta Pixels)
1. Front Lineup: `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\stylized_zombies_lineup_front.png`
2. 90-Degree Side Profile Lineup: `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\stylized_zombies_lineup_side_profile.png`
3. 180-Degree Rear Lineup (NEW): `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\stylized_zombies_lineup_back.png`
4. 5-Archetype Heads Close-Up: `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\stylized_zombies_heads_closeup.png`
5. Brutee Helmeted vs Unhelmeted Glam Swap Close-Up (NEW): `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\stylized_zombies_brutee_glam_swap.png`
6. 3/4 Perspective Lineup: `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\stylized_zombies_lineup_three_quarter.png`

---

## 2. Multi-Round Adversarial Convergence Trajectory (0–10 Strict Rubric)

| Character Form | Pass-1 | Round 2 | Round 3 | Round 4 | **Round 5 (Final)** | Total Gain | Final Verdict (`>= 8.5`) |
|---|---:|---:|---:|---:|---:|---:|---|
| **Brutee (Helmeted)** | 3.8 | 5.1 | 5.8 | 7.6 | **8.8** | +5.0 | **PASS** |
| **Brutee (Unhelmeted Glam)** | 2.7 | 4.3 | 5.2 | 7.0 | **8.7** | +6.0 | **PASS** |
| **Tracksuit** | 3.6 | 5.8 | 7.3 | 8.0 | **8.7** | +5.1 | **PASS** |
| **Watercooler** | 4.6 | 6.2 | 7.6 | 8.3 | **8.7** | +4.1 | **PASS** |
| **Squirts** | 3.5 | 4.8 | 6.6 | 8.6 | **8.7** | +5.2 | **PASS** |
| **Pinata** | 2.8 | 4.9 | 6.8 | 7.9 | **8.6** | +5.8 | **PASS** |
| **OVERALL CAST AVERAGE** | **3.5** | **5.0** | **6.6** | **7.9** | **8.7** | **+5.2** | **6 / 6 PASS** |

---

## 3. Final Round-5 Per-Axis Scorecard (0–10 Strict Rubric)

| Character Form | Face & Expr | Hair & Headwear | Flesh & Sores/Makeup | Costume & Gags | Anatomy Proportions | 3D Clean / Zero-Clip | **R5 OVERALL** | **VERDICT** |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **Brutee (Helmeted)** | 8.5 | 8.7 | 8.9 | 9.0 | 8.9 | 8.8 | **8.8** | **PASS** |
| **Brutee (Unhelmeted Glam)** | 8.7 | 8.0 | 8.8 | 9.0 | 8.8 | 8.7 | **8.7** | **PASS** |
| **Tracksuit** | 8.8 | 8.4 | 8.6 | 8.9 | 8.4 | 8.8 | **8.7** | **PASS** |
| **Watercooler** | 8.6 | 8.7 | 8.8 | 8.7 | 8.5 | 8.6 | **8.7** | **PASS** |
| **Squirts** | 8.5 | 9.0 | 8.9 | 8.8 | 8.5 | 8.4 | **8.7** | **PASS** |
| **Pinata** | 8.5 | 8.6 | 8.8 | 8.9 | 8.5 | 8.4 | **8.6** | **PASS** |
| **OVERALL CAST AVERAGE** | **8.6** | **8.6** | **8.8** | **8.9** | **8.6** | **8.6** | **8.7** | **6 / 6 PASS** |

---

## 4. Iterative Critique & Resolution Log (Pass-1 -> Round 5)

### Pass-1 Audit (`3.5 / 10`) -> Round 2 Fixes
- **Root Cause Found:** `append_bmesh_to_skinned` lacked `sub_bm.verts.index_update()`, silently dropping all skinned industrial hardware on Brutee and all 3D raised boils/pustules on Pinata & Squirts; Pinata's torn underwear rip sat hidden under her rear shirt hem; Tracksuit had front-leg white stripe bleed and small eyes; Squirts had neon-lime skin and a sharp jagged bonnet; Watercooler/Pinata/Brutee had visible cargo-shorts knee-cuff steps.
- **Fixes Applied:** Added `sub_bm.verts.index_update()` and preserved `nf.smooth`; restored Brutee's rusted iron hex-nut collar, orange vest, deltoid bolts, steel patch plates, and multi-pouch toolbelt; relocated Pinata's torn right-rear heart-underwear rip to `Z = 0.822`; enlarged Tracksuit eyeballs (`1.58x`) and widened his screaming D-mouth; resculpted Squirts to rich dark olive-green with curved toothy grin and smooth pink baby bonnet; deleted obsolete `prop_watercooler_tie.fbx`; implemented `smooth_continuous_pant_legs`.

### Round-2 Audit (`5.0 / 10`) -> Round 3 Fixes
- **Discrepancies Flagged:** `heads_closeup.png` cropped outer heads and `brutee_glam_swap.png` had overlapping arms; Squirts' double-wall bonnet had black outline-bleed holes; Tracksuit had black single-sided hair triangles; Pinata had floating hair ear-flaps and rear shirt duck-tail; Brutee's hex-nut looked like a tiger-striped pool noodle and his calves had sharp kite-fin edges.
- **Fixes Applied:** Widened close-up (`Z = 5.45`, `X = +-1.38`) and Glam swap (`X = +-0.76`) camera framing; rebuilt Squirts' bonnet as a clean closed outer-only dome (`+3.4 cm` clearance) and resculpted his head toward a spherical baby ellipsoid; replaced Tracksuit's back hair with 13 solid closed blonde locks; re-sculpted Pinata's bilateral drooped breasts & front-only gravity belly; made Brutee's hex nut flat-shaded cast iron with fine rust patina, subdivided & radial-lofted his diamond calves, and painted a hollow silver belt buckle.

### Round-3 Audit (`6.6 / 10`) -> Round 4 Fixes
- **Discrepancies Flagged:** Catastrophic brown-and-white UV splatter on Brutee's right forearm (caused by Sub-patch E `U[0.56..0.72], V[0.82..0.98]` colliding with the Right Hand/Forearm UV island!); missing Brutee shoulder hex bolts; Squirts' inverted-V back bonnet split exposing green occiput; Tracksuit front-shin white bleed, horizontal chest gap under collar, and back sweatband clip; Pinata pinched V-chin & dark left-cheek gash; Watercooler two-tone knee luminance seam.
- **Fixes Applied:** Mapped base mesh UV occupancy grid and relocated ALL custom UV patches strictly into 100%-empty UV space (`U[0.26..0.54]` and `U[0.76..0.995]`, `V[0.81..0.995]`), curing Brutee's right-forearm splatter 100%; closed Squirts' back bonnet hemisphere to `+-180 deg` down to nape + added 5 bold back blisters + 3D white diaper fastening tabs (**Squirts passed at `8.6 / 10`**); fixed Tracksuit's outer-lateral-only leg stripes, extended red stand-up collar into torso, and cleared back sweatband; added `uniform_pants_shade` to equalize shorts-vs-shin luminance; restored Brutee's outer-deltoid hex bolts + forearm plates and added Glam arched brows & vivid violet eyeshadow.

### Round-4 Audit (`7.9 / 10`, Squirts `8.6` PASS) -> Round 5 Final Polish (`8.7 / 10`, `6 / 6` PASS)
- **Discrepancies Flagged:**
  1. **Brutee Glam Black Diagonal Y-Cheek Crease:** Root-caused directly in `generate_stylized_zombie_textures_bl281.py`: `gb_m` masked `np.abs(px)` instead of `sgn * px`, causing each eyebrow parabola to continue curving downward across the opposite cheek! Changing all eyebrow masks to same-side `sgn * px` erased the black Y-cheek crease **100.0%**.
  2. **Brutee Orange Vest Black Clipping Triangles & Boxy Poncho Flare:** Caused by sampling arm vertices (`|x| < 0.37`) into the vest radius. Restricted vest sampling strictly to torso bones (`arm_w < 0.20, |x| < 0.265`) with explicit normal recalculation -> snug athletic V-taper fit, zero black triangles, deltoid hex bolts 100% exposed.
  3. **Tracksuit Flat Dome Top Hair:** Restored 11 dynamic, billowing, plump windblown warm-blonde hair waves erupting upward/backward out of the uninterrupted crimson sweatband.
  4. **Pinata Pointy `< >` Cheek Corners & Skinny Neck Pinch:** Replaced lateral cheek spike with smooth rounded bulbous jowls merging seamlessly into a thick heavy double-chin fat neck (`neck = 2.46x` WC, `cheek = 1.82x` WC, squat `k_leg = 0.84`), and shifted the rear right-butt heart-underwear tear `1.5 cm` inward (`py > 0.042`).
  5. **Watercooler Broken Collar Outline & Faint Knee Seam:** Replaced stacked sharp-edged collar blocks with sleek smooth-shaded folded V-neck lapels, increased forehead worry-crease contrast, and equalized trouser luminance (`contrast = 0.07`, `14` knee smooth passes).
  6. **Squirts Polish:** Tucked his tied pink chin ribbon bow snugly closer to his throat (`+1.6 cm` `+Y`).

---

## 5. Direct3D12 6-Stage Gate Verification & Quest 3S Budgets (`bl285_round5_gates.log`)

- **Unity Command:** `Unity.exe -batchmode -force-d3d12 -executeMethod BarricadeGameQuest.EditorTools.StylizedZombiePrefabRebuilder.RunBL281Direct3D12FullSuite -quit` (`UNITY_EXIT = 0`, `0` console errors, `0` magenta pixels across all 6 `1920x1080` renders).
- **Stage 1 — `RebuildAll5StylizedZombiePrefabs`:** PASSED (`5/5` prefabs rebuilt in place preserving GUIDs, NGO, colliders & embedded clips; `Mat_Stylized_Brutee_Glam.mat` wired cleanly onto `Brute_Head_Unhelmeted`; obsolete `prop_watercooler_tie` removed).
- **Stage 2 — `RunQAGateStylizedZombies` (`9/9` PASSED):**
  - `T1 ValidHumanoidAvatars`: `True`
  - `T2 MatteComicHorrorToonShaders`: `True` (`_GrittySmoothness <= 0.20`, `_SpecStrength <= 0.03`, `_SubsurfaceWrap = 0`, `_ProceduralDetailMode = 0`)
  - `T3 ZeroCollidersOnDecorativeProps`: `True` (`propCols = 0` on all 5 prefabs)
  - `T4 BruteeHardHatAndGlamSwapContract`: `True` (exclusive `Brute_Head_Helmeted` + `prop_brutee_hardhat` <-> `Brute_Head_Unhelmeted` Glam head swap verified!)
  - `T5 Quest3SRendererAndTriBudgets` (`<= 7,800` tris, `<= 3` active renderers):
    - `Zombie_Watercooler`: `2` rends, `5,786` tris (`minY = 0.000 m`, `H = 1.84 m`)
    - `Zombie_Tracksuit`: `2` rends, `6,268` tris (`minY = 0.000 m`, `H = 1.95 m`)
    - `Zombie_Brutee`: `3` active rends, `7,072` tris (`minY = 0.000 m`, `H = 1.89 m`)
    - `Zombie_Squirts`: `3` active rends, `6,521` tris (`minY = 0.000 m`, `H = 0.94 m`)
    - `Zombie_Pinata`: `2` rends, `6,432` tris (`minY = 0.000 m`, `H = 1.71 m`)
  - `T6 SquirtsWornProxyAndEyeGazeHeadBone`: `proxy = True, eyeHeads = True`
  - `T7 Direct3D12VisualProofs1920x1080`: `frontPink = 0, tqPink = 0, sidePink = 0, backPink = 0, closePink = 0, glamPink = 0`
  - `T8 HatlessWatertightBaseMeshes`: `hatUVs = 0` across all 5 prefabs, all soles grounded at `minY = 0.000 m`
  - `T9 QuantitativeAnatomicalSilhouettes`: `brute = True (V=1.72, arm=2.26x, elbow=2.87x, neck=2.15x, thigh=1.49x, calf=2.10x)`, `pinata = True (waist=1.87x, waist>sh=0.700>0.672, neck=2.46x, cheek=1.82x, chestD=2.29x, bellyCoVY=0.896<navel=0.997, thigh=1.41x)`, `tracksuit = True (hips/H=0.572>0.543, waist=0.84x)`, `squirts = True (hips/H=0.411, head/H=0.287, worldH=0.94m, minY=0.000m)`, `allGrounded = True`
- **Stage 3 — `MT-122` (`4/4` PASSED):** Zero lingering green particles; Brutee exclusive single-head Glam swap & 3D helmet pop-off (`spawn=(1/0), deflect=(1/0), popOff=(0/1, berserk=True, debris3D=True, expiry60s=True), poolReuse=(1/0)`); hardhat ding SFX (`2/2`); `limbs_broken` stat hook (`0->1`).
- **Stage 4 — `MT-214` (`3/3` PASSED):** Proportional `0.10 s` accel/decel; direction-change boost (`2.86x`, `0 B` GC); localized limb flash, knockback & `200 ms` end-of-jerk freeze.
- **Stage 5 — `MT-230` (`6/6` PASSED):** Support colliders, bounded hit-reacts, foot-bone stride calibration (`<= 0.22 in` slip), upright/prone floor clamp, `0` watchdog failures across all 5 archetypes, `4/4` negative fault detectors + witness PNGs.
- **Stage 6 — `MT-234` (`5/5` PASSED):** Window climb archetypes, blocked-vs-crate landing, hybrid NavMesh U-maze (`0 B` refresh alloc), `6/6` oblique `65 deg` doorway clearance.
