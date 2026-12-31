# Board to Death MR — Stylized Zombie 5-Archetype Art Direction Critique & Round-2 Polish Report (`BL-283`)

- **Date:** `2026-12-31`
- **App Version:** `0.9.283`
- **Ticket:** `BL-283` — Subagent Artist 0-10 Scrutiny, Cartoon-Anatomy Polish & Critique Sync
- **Reviewer:** Independent Read-Only Senior Character Art Director Subagent (`character-art-director`, high-resolution visual inspection across all 4 `1920x1080` Direct3D12 renders, zero script-authoring bias)
- **Art Target:** Stylized comic-horror anatomy (*Team Fortress 2* / *Plants vs. Zombies* silhouette discipline — bold cartoony exaggeration grounded in believable anatomical rhythm, joint landmarks, gravity-accurate mass distribution, and VR-readable silhouettes)

---

## 1. Visual Proof Renders (Direct3D12 `1920x1080`, Neutral Mid-Slate Studio Backdrop, `0` Magenta Pixels)

All 4 proof sheets were captured without `-nographics` via `StylizedZombiePrefabRebuilder.RunQAGateStylizedZombies` (left-to-right lineup order in camera frame: **Pinata → Squirts → Brutee → Tracksuit → Watercooler**):

- Front telephoto full-body lineup: `builds\VisualProofs\stylized_zombies_lineup_front.png` (`771.6 KB`)
- 3/4 angled full-body lineup: `builds\VisualProofs\stylized_zombies_lineup_three_quarter.png` (`797.5 KB`)
- 90-degree lateral side-profile lineup: `builds\VisualProofs\stylized_zombies_lineup_side_profile.png` (`631.3 KB`)
- Tight heads/necks/shoulders close-up: `builds\VisualProofs\stylized_zombies_heads_closeup.png` (`1104.3 KB`)

---

## 2. Pass-1 `0–10` Independent Artist Baseline Scores

| Archetype | Pass-1 Score | 1-Line Honest Art Direction Justification |
| :--- | :---: | :--- |
| **Watercooler** | **5.5 / 10** | Clean office color-read, but silhouette nearly matched Tracksuit, spine stood bolt-upright (zero slouch), tie read painted-on, and bald olive cone-dome + apex onion bun + leftover nape mullet clashed badly. |
| **Tracksuit** | **5.5 / 10** | Cleanest costume blocking with no mesh clipping, yet read as a flat vertical 2D plank in Side Profile with toothpick limbs, no extra sprinter leg-to-torso ratio vs. Watercooler, hovering plastic headband, and conehead + mullet. |
| **Brutee** | **4.5 / 10** | Height, hardhat, and boots sold the construction cue, but the bodybuilder V-taper failed due to pencil-thin arms, razor-square cardboard vest shoulders, severe vest/plaid clipping, pear-shaped shorts hips, and a sharp rear-knee pinch. |
| **Squirts** | **3.5 / 10** | Weakest Pass-1 archetype: read as a shrunken gaunt adult zombie wearing an origami-boat hat and boxer shorts rather than a chubby comic baby—complete with adult nape mullet, spider arms, and green thigh/stain bleed on the diaper. |
| **Pinata** | **4.5 / 10** | Fun neon costume palette, but obesity mass was broken: sharp triangular UFO/hula-hoop belly with zero gravity sag, completely flat glutes in Side Profile, toothpick arms/calves/neck, and a tall olive conehead under a perched hat. |
| **Overall Lineup Harmony** | **4.8 / 10** | Strong height ladder and VR-readable color coding, but Pass 1 read as one spindly, vertical, mullet-haired base mesh with 5 costumes and 2 harsh torso inflations rather than 5 cohesive stylized cartoon silhouettes. |

---

## 3. Specific Pass-1 Visual Flaws Spotted in the PNGs

### A. Shared Base-Mesh Defects Across All 5 Characters
1. **Tall Olive Conehead Dome & Brow Seam (`Heads Close-Up`, `Side Profile`, `Front`):** `crown_z = 1.922 m` created a tall, tapered olive swim-cap cone with a visible dark ridge around the brow/temples where the original cap rim sat.
2. **Leftover Shaggy Brown Adult Nape Mullet & Sideburns (`Side Profile`, `Heads Close-Up`, `3/4`):** All 5 archetypes (including baby Squirts and man-bun Watercooler) still carried the base mesh's flared 70-face brown nape bob and chunky sideburns.
3. **Toothpick Forearms (`r = 0.0215 m`) & Inverted Shins (`upper calf 0.0389 m < ankle 0.0457 m`) (`Front`, `Side Profile`):** Base forearms and bare calves were too thin for multiplicative-only scaling, and the abrupt drop from baggy shorts cuffs produced a rear-knee V-pinch.
4. **Bolt-Upright Neutral Plumb-Line Posture (`Side Profile`):** All 5 stood vertically straight with hanging arms and zero archetype posture personality.

### B. Archetype-Specific Pass-1 Flaws
- **Squirts:** Gaunt hollow-cheeked adult face + adult mullet; rigid origami-boat/nurse-cap bonnet floating over the forehead and chopped flat in back; white boxer-short legs beneath diaper + side-wrapping green stain reading as hip clipping; sharp mid-chest ridge instead of low toddler pot-belly; long adult spider arms.
- **Brutee:** Pencil-thin arms next to a massive chest; severe yellow/white vest clipping and jagged hem/neckline z-fighting against plaid/gray shirt + square cardboard vest flaps; pear-shaped riding-breeches hips + sharp rear-knee V-notch; thin neck + slightly high hardhat.
- **Pinata:** Sharp horizontal `>` UFO triangle belly with zero gravity sag + completely flat rear seat/glutes in Side Profile; skinny neck/jowls, toothpick arms, and stick calves under wide shorts; tall conehead + tiny vertical party hat.
- **Watercooler:** Bolt-upright spine (zero office slouch), silhouette matching Tracksuit, detached apex onion bun on a bald green egg + nape mullet, flat decal-like tie, and shorts+tie mismatch.
- **Tracksuit:** Flat 2D cardboard plank in Side Profile, nearly identical hip/crotch height to Watercooler, hovering stiff plastic headband, and noodle arms with oversized paddle hands.

---

## 4. Round-2 Geometry, Skeleton, Texture & Prop Adjustments Applied

All adjustments were implemented in `art/scripts/build_stylized_zombies_bl281.py`, `art/scripts/generate_stylized_zombie_textures_bl281.py`, and `unity/Assets/_Project/Editor/StylizedZombiePrefabRebuilder.cs`:

1. **Global Skull, Mullet Removal & Hybrid Limb Rhythm:**
   - Lowered and rounded bare cranium (`crown_z = 1.868 m`, `-5.4 cm` lower, rounded occiput `ry_back = 0.154 m`), relaxed forehead brow rim across `6` smoothing passes, and mapped onto a verified forehead-matched flat-normal zombie skin UV patch (`U[0.056..0.074], V[0.734..0.750]`).
   - Retracted and smoothed `68` nape mullet faces and `18` sideburn faces flush into the anatomical occiput-to-neck contour and remapped their UVs to zombie skin (`100%` watertight, exact `20` eye-socket boundary edges above `Z = 1.60 m`).
   - Added hybrid metric + multiplicative radial limb sculpting (`_apply_limb_hybrid_sculpt`) and global rear-knee/gastrocnemius-to-Achilles curve correction (`_calf_anatomical_fix`).
2. **Watercooler:** Added tired office-worker thoracic slouch + forward-rolled shoulders + forward head poke + soft dad-bod belly (`+0.044 m` anterior); replaced apex bun with a unified **swept-back dark-espresso undercut hair cap + rearward twisted man-bun** (`280` tris); extruded a beveled 3D Windsor-knot crooked tie (`140` tris); converted lower legs + shin UVs into **full-length dark charcoal office slacks** flowing cleanly to his brown dress loafers.
3. **Tracksuit:** Extended sprinter legs `+11%` (`k_leg = 1.11`) with compact torso (`k_spine = 0.94`) raising `hips/H` to `0.572` (visibly higher than Watercooler's `0.543`); added athletic Side-Profile S-curve (forward lean, chest depth, firm glutes, knee micro-bend, ready elbows, `0.86x` trim hands, sculpted high-insertion runner calves tapering to slim Achilles tendons); rebuilt a plush pillowed terrycloth sweatband (`288` tris) shrink-wrapped tightly at `-8°` backward tilt.
4. **Brutee:** Added `+6.5°` forward heroic hunch + meaty `1.32x` fists + bull neck & sloped trapezius ramp (`+0.032 m` radial, `+0.052 m` trap rise); inflated rounded deltoid caps, peaked biceps/triceps, and chunky Popeye forearms (`armR = 2.10x` Watercooler); sharpened V-taper (`V = 2.42`, waist `-14% X`), pulled pear-shaped outer hip breeches inward (`-16% X`), and sculpted diamond bodybuilder calves (`+0.046 m`); lowered hardhat `-2.2 cm` at `-3°` tilt; replaced raw sliced vest with a **brand-new procedural tailored open-front V-neck construction vest** (`426` tris, `+2.5 cm` guaranteed anti-clip clearance, `0` z-fighting).
5. **Squirts:** Rebuilt true `1:4` toddler skeleton (`k_leg = 0.55`, `hips/H = 0.407`, `k_arm = 0.62` stubby arms, `k_head = 1.60` oversized baby cranium `head/H = 0.335`, `0.72x` toddler paws, `0.95 m` world height at `0.64x` scale) with lumbar swayback; sculpted round chubby baby cheeks (`+0.054 m X`), shortened tucked baby jaw/chin, low rounded toddler pot-belly, and plump arms/legs painted as sickly green baby thigh skin below the diaper; built a **brand-new hemispherical baby bonnet cup** with ruffled lace front halo and 3D chin ribbons (`440` tris) and a **plush puffy padded comic diaper** (`200` tris, `+2.8 cm` clearance, centered rear stain kept strictly off side hips, `0` clipping).
6. **Pinata:** Added `-4.5°` backward counterbalance posture, lateral jowls + soft under-chin double chin + thick fat neck (`+0.038 m`), low gravity-rounded belly apron curving smoothly inward at the lower hem (`waist = 1.90x` Watercooler, `0.711 > 0.667` shoulders), heavy rear glute/seat mass (`+0.088 m` posterior), pendulous fat arms (`+0.038 m` upper with tricep sag, `+0.032 m` forearms), and thick chunky calves/ankles (`+0.044 m`); re-seated `cosmetic_party_hat.fbx` lower and wider (`ExtraScale = 1.42`, `WorldOffsetFromBoneUnscaled = (0.012, 0.168, -0.008)`, tilted `(-7°, 0°, 11°)`).

---

## 5. Final Post-Adjustment `0–10` Independent Artist Re-Scores

| Archetype | Pass-1 | Final | Delta | 1-Line Art Direction Justification |
| :--- | :---: | :---: | :---: | :--- |
| **Watercooler** | 5.5 | **8.4** | **+2.9** | Strongest overall polish: unified brown hair cap + rearward man-bun, full-length office slacks, believable desk-worker slouch, and crisp silhouette separation from Tracksuit. |
| **Squirts** | 3.5 | **8.2** | **+4.7** | Biggest turnaround of the lineup: now reads unmistakably as a chubby comic baby/toddler with a snug cupped bonnet, zero diaper clipping, toddler swayback, and pudgy limbs. |
| **Tracksuit** | 5.5 | **8.0** | **+2.5** | Flat 2D side-profile plank is gone—replaced by a lean athletic S-curve, sculpted high-insertion runner calves, clean cranium, and a snug tilted sweatband. |
| **Brutee** | 4.5 | **7.5** | **+3.0** | Vest clipping is 100% eliminated and upper-body/arm/chest mass + V-taper read far stronger; held just shy of 8+ by boxy squared-off plaid shoulders (`Front`/`3/4`) and a remaining rear-knee V-notch (`Side Profile`). |
| **Pinata** | 4.5 | **7.3** | **+2.8** | Huge leap in chunky arm/calf cohesion, glute counterbalance, and conehead/mullet removal; held just shy of 8+ because the mid-belly still holds a slightly angular horizontal wedge crease (`Side Profile`). |
| **Overall Lineup Harmony** | **4.8** | **8.0** | **+3.2** | Major shipping-quality leap: all 5 archetypes now feature clean craniums, distinct side-profile postures, cohesive comic-horror silhouettes, and zero severe mesh-clipping or mullet/conehead artifacts. |

---

## 6. Direct3D12 Verification Summary (`builds\bl283_round2_final_gates.log`)

- **Single-Process 6-Stage Direct3D12 Suite (`StylizedZombiePrefabRebuilder.RunBL281Direct3D12FullSuite`, NO `-nographics`):** **6/6 STAGES PASSED (`27/27` assertions, `0` errors/exceptions, `0` magenta pixels, `0` APK builds, `0` adb deploys)**
  - `RebuildAll5StylizedZombiePrefabs`: **PASS** (in-place `.prefab.meta` GUIDs & `embeddedClips[]` preserved, per-model Humanoid `Avatar`s)
  - `RunQAGateStylizedZombies`: **9/9 PASS** (`T1`–`T9`, all 5 soles `minY = 0.000 m`, `hatUVs = 0`, tris `5,666`–`6,378`, `<= 3` renderers/prefab, `0` prop colliders, `4/4` `1920x1080` PNGs with `0` magenta pixels)
  - `MT-122` (Zombie Locomotion/Gait/Floor Contact): **4/4 PASS**
  - `MT-214` (Brutee Hardhat Pop-Off/Debris/Berserk): **3/3 PASS**
  - `MT-230` (Per-Limb Crimson Hit-Flash/Ragdoll): **6/6 PASS**
  - `MT-234` (Window Climb/Vaulting): **5/5 PASS**

---

## 7. Remaining Honest Art Notes (Optional Future Polish)

1. **Brutee:** Rounding the remaining ~90° outer corner on the short plaid sleeve caps (`Front`/`3/4`) and softening the remaining rear-knee V-notch (`Side Profile`) would push him easily to `8.5+`.
2. **Pinata:** Softening the subtle horizontal `>` crease along the cyan/yellow front belly band (`Side Profile`) into an even softer continuous gravity teardrop would push him to `8.2+`.
3. **Squirts:** Softening the slight horizontal cuff pinch directly above the blue shoes into a smooth chubby toddler ankle roll would push him to `8.8+`.
4. **Watercooler:** Smoothing the subtle horizontal knee-height transition line in the dark office slacks and adding another ~0.5 cm tie depth in `Side Profile`.
5. **Tracksuit:** Optional light `+10–15%` upper-arm/forearm sinew balance to match his sculpted runner calves.
