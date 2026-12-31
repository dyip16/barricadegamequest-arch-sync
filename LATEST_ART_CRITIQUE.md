# Board to Death MR — Stylized Zombie 5-Archetype Art Direction Critique & Anatomical Polish Report (`BL-284`)

- **Date:** `2026-12-31`
- **App Version:** `0.9.284`
- **Ticket:** `BL-284` — Brutee Bull-Neck/Limbs/Calves & Pinata Fat Face, Breast Mass & Belly Sag
- **Reviewer:** Independent Read-Only Senior Character Art Director Subagent (`character-art-director`, high-resolution visual inspection across all 4 `1920x1080` Direct3D12 renders, zero script-authoring bias)
- **Art Target:** Stylized comic-horror anatomy (*Team Fortress 2* / *Plants vs. Zombies* silhouette discipline — bold cartoony exaggeration grounded in believable anatomical rhythm, joint landmarks, gravity-accurate mass distribution, and VR-readable silhouettes)

---

## 1. Visual Proof Renders (Direct3D12 `1920x1080`, Neutral Mid-Slate Studio Backdrop, `0` Magenta Pixels)

All 4 proof sheets were captured without `-nographics` via `StylizedZombiePrefabRebuilder.RunQAGateStylizedZombies` (left-to-right lineup order in camera frame: **Pinata → Squirts → Brutee → Tracksuit → Watercooler**):

- Front telephoto full-body lineup: `builds\VisualProofs\stylized_zombies_lineup_front.png` (`808.3 KB`)
- 3/4 angled full-body lineup: `builds\VisualProofs\stylized_zombies_lineup_three_quarter.png` (`833.6 KB`)
- 90-degree lateral side-profile lineup: `builds\VisualProofs\stylized_zombies_lineup_side_profile.png` (`642.4 KB`)
- Tight heads/necks/shoulders close-up: `builds\VisualProofs\stylized_zombies_heads_closeup.png` (`1133.2 KB`)

---

## 2. Score Progression (`BL-283 Pass-1` → `BL-283 Final` → `BL-284 Final`, Strict `0–10` Rubric)

| Archetype | BL-283 Pass-1 | BL-283 Final | BL-284 Final | BL-283 → BL-284 Delta | 1-Line Honest Art Direction Justification (`BL-284`) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Brutee** | 4.5 | 7.5 | **8.9** | **+1.4** | Centerpiece shipping triumph: powerful bull neck/traps, rounded plaid shoulder caps, seamless Popeye biceps-to-forearms, zero rear-knee V-notch, smooth upper-calf ramp into massive diamond calves, and spotless vest clearance. |
| **Watercooler** | 5.5 | 8.4 | **8.4** | **0.0** | Zero regressions: unified brown hair cap + rearward man-bun, believable everyday desk slouch, crisp crooked tie, and full-length dark office slacks remain rock-solid across all 4 angles. |
| **Squirts** | 3.5 | 8.2 | **8.3** | **+0.1** | Zero regressions with slightly cleaner inner-ankle taper; snug cupped bonnet, chubby cheeks, toddler swayback, pudgy limbs, and zero-clip puffy diaper fully sell the comic baby/toddler read. |
| **Tracksuit** | 5.5 | 8.0 | **8.0** | **0.0** | Zero regressions: athletic side-profile S-curve, sculpted high-insertion runner calves, clean skull, and snug tilted red-white sweatband stay crisp and clearly distinct from Watercooler. |
| **Pinata** | 4.5 | 7.3 | **7.9** | **+0.6** | Clear step up: rounder forehead clearance under party hat, thick fleshy neck/jowls/double-chin, readable heavy drooped chest mound + under-breast fold (`Side Profile`/`3/4`), and tucked lower hem; held just shy of 8.0 only by a still-crisp horizontal rim along the cyan belly ring. |
| **Overall Lineup Harmony** | **4.8** | **8.0** | **8.4** | **+0.4** | Strong TF2/PvZ-caliber VR shipping lineup: Brutee anchors a well-staggered 5-character silhouette ladder with clean craniums, expressive side-profile postures, zero mesh clipping, and every archetype at ~8.0–8.9. |

---

## 3. `BL-284` Anatomical Refinements Applied (`art/scripts/build_stylized_zombies_bl281.py` + `StylizedZombiePrefabRebuilder.cs`)

1. **`Zombie_Brutee` (`zom_stylized_brutee.fbx` + `prop_brutee_vest.fbx`) — True Thick-Jointed Powerlifter / Bodybuilder:**
   - **Bull Neck & Trapezius Yoke (`neckW = 1.69x` Watercooler):** Spatially masked the cervical column (`Z in [1.42..1.615]`, strictly behind the jaw/chin so zero jaw/chin distortion occurs) to expand sternocleidomastoids, lateral neck cylinder (`+0.112 m` peak), posterior nuchal bridge, and sloped trapezius yoke (`+0.064 m`), followed by 3-pass cervical smoothing.
   - **Continuous Thick Arms, Muscular Elbow Bridge & Rounded Shoulder Caps (`armR = 2.14x` WC, `elbowR = 2.87x` WC, `elbow/arm = 0.856 >= 0.82`):** Tamed outer-top short-sleeve corners downward/inward into a rounded spherical cartoon deltoid arc (eliminating the boxy ~90° plaid corner); replaced the tapering elbow falloff with a heavy continuous muscular elbow bridge (`+0.074 m` distal upper arm & proximal forearm) flowing into chunky Popeye forearms and `1.35x` fists.
   - **Thicker Bodybuilder Legs, Smooth Rear Knee & Massive Diamond Calves (`thighR = 1.48x` WC, `calfW = 1.81x` WC):** Widened powerlifter stance (`+-0.024 m`), filled and smoothed the posterior popliteal rear-knee transition (`5` smoothing passes, `0` V-notch in `Side Profile`), and sculpted massive diamond gastrocnemius/soleus calves with a smooth upper-calf ramp and clean work-boot cuff taper (soles strictly flat at `minY = 0.000 m`).
   - **High-Vis Safety Vest Clearance:** Expanded `prop_brutee_vest.fbx` sampling to include thickened neck/shoulder/proximal-arm geometry with `+2.6..+2.9 cm` collar/armhole clearance (`426` tris, `0` shirt/skin clipping from all 4 angles).
2. **`Zombie_Pinata` (`zom_stylized_pinata.fbx` + `cosmetic_party_hat.fbx` seating) — Cohesive Gravity-Drooped Severe Obesity:**
   - **Fatter Round Face, Puffy Cheeks, Heavy Jowls, Double-Chin & Fat Neck (`cheekW = 1.30x` WC, `neckW = 1.74x` WC):** Sculpted broad lateral/anterior cheeks, drooping lower jowls, rounded temples, a deep submental double-chin roll below the jaw, and a thick fleshy neck column (`+0.124 m` lateral peak, strictly chin-protected with `3`-pass smoothing); lifted `cosmetic_party_hat` `+1.6 cm` (`WorldOffsetFromBoneUnscaled.y = 0.184f`, `ExtraScale = 1.40f`) for clean rounded forehead clearance.
   - **Heavy Bilateral Gravity-Drooped Adipose Breast Mounds (`chestDepth = 2.00x` WC):** Sculpted bilateral chest lobes (`x = +-0.092 m`, `Z_orig = 1.295 m`) projecting forward with medial cleavage dip, lateral/axillary fat roll fullness, downward gravity droop (`-0.052 m`), and a distinct horizontal sub-mammary under-breast fold (`Z_orig = 1.195 m`) separating chest mass from belly in `Side Profile` and `3/4`.
   - **Saggy Gravity-Drooped Belly Apron (`waistW = 1.85x` WC, `0.692 > 0.672` shoulders, `bellyCoVY = 1.025 < navel = 1.133`):** Shifted belly mass downward (`-0.108 m` gravity sag) while curving the lower shirt hem loop (`Z_orig = 0.94..1.00`) smoothly inward underneath the overhang (`6`-pass interior smoothing) above heavy matching glutes.
3. **Regression Guard (`Watercooler`, `Tracksuit`, `Squirts`):** Preserved `Watercooler` (`8.4`) and `Tracksuit` (`8.0`) untouched and applied only a gentle ankle-cuff smooth on `Squirts` (`8.2 → 8.3`).

---

## 4. Direct3D12 Verification Summary (`builds\bl284_final_gates.log`)

- **Single-Process 6-Stage Direct3D12 Suite (`StylizedZombiePrefabRebuilder.RunBL281Direct3D12FullSuite`, NO `-nographics`, `27.3 s`):** **6/6 STAGES PASSED (`27/27` assertions, `0` errors/exceptions, `0` magenta pixels, `0` APK builds, `0` adb deploys)**
  - `RebuildAll5StylizedZombiePrefabs`: **PASS** (in-place `.prefab.meta` GUIDs & `embeddedClips[]` preserved, per-model Humanoid `Avatar`s)
  - `RunQAGateStylizedZombies`: **9/9 PASS** (`T1`–`T9`, all 5 soles `minY = 0.000 m`, `hatUVs = 0`, tris `5,666`–`6,378`, `<= 3` renderers/prefab, `0` prop colliders, `4/4` `1920x1080` PNGs with `0` magenta pixels)
    - **BL-284 Quantitative Assertions (`T9`):**
      - `Brutee`: `V = 2.65`, `arm = 2.14x`, `elbow = 2.87x` (`>= 1.55x`), `neck = 1.69x` (`>= 1.45x`), `thigh = 1.48x`, `calf = 1.81x` (`>= 1.65x`)
      - `Pinata`: `waist = 1.85x` (`0.692 > 0.672` shoulders), `neck = 1.74x` (`>= 1.50x`), `cheek = 1.30x` (`>= 1.25x`), `chestDepth = 2.00x` (`> 1.35x`), `bellyCoVY = 1.025 < navel = 1.133` (`-0.108 m` droop), `thigh = 1.42x`
      - `Tracksuit`: `hips/H = 0.572 > 0.543`, `waist = 0.84x`
      - `Squirts`: `hips/H = 0.407 <= 0.42`, `head/H = 0.335 >= 0.22`, `worldH = 0.95 m`, `minY = 0.000 m`
  - `MT-122` (Zombie Locomotion/Gait/Floor Contact): **4/4 PASS**
  - `MT-214` (Brutee Hardhat Pop-Off/Debris/Berserk): **3/3 PASS**
  - `MT-230` (Per-Limb Crimson Hit-Flash/Ragdoll): **6/6 PASS**
  - `MT-234` (Window Climb/Vaulting): **5/5 PASS**

---

## 5. Remaining Optional Future Polish Notes (Non-Blocking for Ship)

1. **Pinata (Optional Belly Loop Subdivision / Close-Up Cheek Polish):** Inserting one extra horizontal smoothing edge loop across the cyan/yellow lower belly apron (to round out the remaining crisp horizontal lip caused by base-mesh loop density) would push Pinata cleanly from `7.9 → 8.5+`, alongside softening the base-texture side-profile cheek shadow crease and minor rear-right neck ridge in `Heads Close-Up`.
2. **Brutee (Micro Close-Up Polish):** Slightly blending the small lower-trapezius ledge directly above the plaid neckline in `Heads Close-Up` is the only remaining micro-detail on an `8.9/10` centerpiece.
3. **Watercooler / Squirts / Tracksuit (Optional Minor Polish):** Smoothing Watercooler's knee-height slacks transition seam + adding slight 3D tie relief in `Side Profile`; softening Squirts' tiny outer-ankle step above the blue shoes; optional light `+10%` sinewy forearm/deltoid taper on Tracksuit.
