# BL-288 — Brutee Zero-Overlap Collar Split, 3D Socketed Eye Tracking & 1K Normal Maps Technical Report

- **Ticket:** `bl-288` (`App v0.9.288`)
- **Date:** `2026-12-31`
- **Pipeline Script:** `art/scripts/build_hunyuan_humanoid_zombies_bl288.py` (Headless Blender 5.3.1, Cycles EMIT + OpenGL `+Y` Tangent-Space Normal baking)
- **Authoritative High-Poly Sources:** 6 untouched Hunyuan3D sculpts in `meshes\ZOM\` (`ZOM-WATERCOOLER_clean.fbx`, `ZOM-TRACKSUIT_clean.fbx`, `ZOM-BRUTEE-HELM_clean.fbx`, `ZOM-BRUTEE-NOHELM_clean.fbx`, `ZOM-PINATA_clean.fbx`, `ZOM-SQUIRTS_clean.fbx`) plus `art\references\ZOM-PINATA.png` (rear pocket heart-boxer projection) and `art\references\ZOM-BRUTEE-NOHELM.jpeg` (Brutee Glam crisp lips, violet eyeshadow & upper lash projection). `E:\Hunyuan3D` was never touched.
- **Architectural Guards Preserved:** All 5 canonical `unity/Assets/_Project/Prefabs/Zombies/Zombie_*.prefab` assets rebuilt in-place preserving `.prefab.meta` GUIDs, `0` new runtime MonoBehaviours, `0` new standalone C# QA gate files, `0` APK builds, `0` adb deploys, and `0` colliders on all decorative props and 3D eyeballs.

---

## 1. Brutee Double-Head Zero-Overlap Verification & Tracksuit Mouth/Chin Cleanup

- **Brutee Tilted Collar Cut (`z_plane(y) = 1.578 + 0.45 * y`, ~24.2 deg forward tilt):**
  - Replaced BL-287's flat Z cut + narrow neck cylinder exclusion with an angled cut plane passing strictly below Brutee's front chin (`z = 1.488` at `y = -0.20`) and flush along the top rim of the rusted iron hex-nut collar, recessed `2.5 cm` deep inside the central hex-nut cavity (shaded dark `#1B1E1B`).
  - Added a `2.0 cm` dark tapered neck plug under both `Brute_Head_Helmeted` and `Brute_Head_Unhelmeted` and anchored `Stylized_Zombie_Head` pivot at the anatomical neck center (`y = -0.015 m`) so 35-deg `Zombie_27` MoCap neck tilts produce zero gap and zero head splitting.
  - **Hard Python Overlap Assertion (`bl288_blender_metrics.json`):**
    - `overlap_helmeted_verts = 0`
    - `overlap_unhelmeted_verts = 0`
    - `front_face_body_verts_above_collar = 0`
  - **Helmeted Brutee:** `prop_brutee_hardhat` seated `-4 mm` snugly onto the brow ridge covering the dark eye hollows; `0` eye-socket carvings and `0` 3D eyeball meshes under `Brute_Head_Helmeted`.
  - **Brutee Glam:** `233,491` texels projected from `art\references\ZOM-BRUTEE-NOHELM.jpeg` (`#FF007F` chroma masked out) restoring crisp mauve-pink pouty lips, purple-violet eyeshadow, and dark curled upper lashes, paired with `2` ruby-red 3D tracking eyeballs strictly under `Brute_Head_Unhelmeted`.
- **Tracksuit Mouth Cavity & Chin Skinning Lock:**
  - Rebuilt a smooth, symmetrical rolled lip rim and concave screaming mouth bowl directly on the high-poly sculpt copy (`1,010` high-poly verts) *before* Voxel Remesh, QuadriFlow, Shrinkwrap, and `1024x1024` normal map baking, smoothed `19` low-poly mouth rim vertices, flattened residual mouth-interior normal spikes, and painted `20,895` texels of clean rolled lips, dark interior hollow, curved white upper teeth, and subtle red tongue matching `art\references\ZOM-TRACKSUIT.png`.
  - Enforced strict `1.0` `Stylized_Zombie_Head` weight (`0.0` Neck/Spine2/Shoulders/Arms) down to `head_lock_z = 1.328 m` (`chin_lock_z = 1.312 m` front jaw), eliminating chin pulling in `Zombie_Chase_1_Loop_IPC`.
- **Game-Wide Smooth Shading (Cel Shading & Ink Outlines Disabled):**
  - Disabled hard cel-shading shadow bands, grazing crease ink, and the inverted-hull `ComicInkOutline` pass game-wide in `ComicHorrorToon.shader`, `AccessibilitySettingsManager.cs`, `LobbyHubManager.cs`, and `StylizedZombiePrefabRebuilder.cs` so all characters and props render with clean smooth half-Lambert shading and `1024x1024` normal detail while preserving `Shader.name == "BarricadeGameQuest/ComicHorrorToon"`, portal aperture clipping, and localized hit-flash.

---

## 2. Recessed Orbital Eye Sockets, 3D Eyeball Geometry & Gaze Tracking Telemetry

- **5-Palette Eye Atlas:** `512x512` `unity\Assets\_Project\Art\Textures\StylizedZombies\tex_hunyuan_zombie_eyes_atlas.png` wired to `Mat_Stylized_ZombieEyes.mat` (`BarricadeGameQuest/ComicHorrorToon`, `_GrittySmoothness = 0.35`, `_SpecStrength = 0.14`, `_BumpScale = 0.0`, `_OutlineWidth = 0.0`).
- **Sphere-Center-Pivoted Eyeballs:** `5` per-archetype UV-sphere meshes (`prop_eye_{watercooler,tracksuit,pinata,squirts,brutee_glam}.fbx`), `120` tris each (`240` tris/pair), smooth normals, `0` colliders, `centerErr = 0.000000 m`, `radErr = 0.000000 m`, local `+Z` aligned through the pupil center in Unity.
- **`ZombieEyeGazeTracker` Clamps & Off-Axis Convergence (`35 deg` left, `+10 deg` up, clamped `26 deg` yaw / `16 deg` pitch):**

| Archetype | Eye Parent Transform | Active Eyes | Eyeball Radius | Carved Socket Verts | `EvaluateGazeImmediate` Rotation (`Eye_L` / `Eye_R`) | Sculpted Eyelid Preservation |
| :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| `Watercooler` | `Stylized_Zombie_Head` | 2 | `38.0 mm` | 8 | `24.7 deg` / `24.3 deg` | Bloodshot sclera + 2 watertight 3D quad upper eyelid shells (`140` quads, `+2.8 mm` clearance) draping across top half of eyeballs; natural sage-green skin sockets |
| `Tracksuit` | `Stylized_Zombie_Head` | 2 | `49.0 mm` | 36 | `24.7 deg` / `24.3 deg` | Enlarged wide manic eye rims (`49 mm`) + enlarged rebuilt smooth screaming mouth (`9.6 x 6.8 cm`) |
| `Pinata` | `Stylized_Zombie_Head` | 2 | `29.0 mm` | 6 | `24.7 deg` / `24.3 deg` | Heavy furrowed angry purple V-brow; equalized prominent L/R eye depth + zero-clipping vertex clearance pass (`clipCleared=3`) |
| `Squirts` | `Stylized_Zombie_Head` | 2 | `35.0 mm` | 22 | `24.7 deg` / `24.3 deg` | Post-bake eye carving + `2.5 mm` tight bake cage (1:1 aligned eyebrows & clean nose), angled under-chin seam + `ANGLE_BASED` unwrap (crisp pink chin bow, 0 chin UV tear) |
| `Brutee (Helmeted)` | `Brute_Head_Helmeted` | **0** | N/A | 0 | Skipped (`glamEyesOff=True`) | Isolated part-to-part baking (`z_hat >= 1.744`), crisp yellow hard-hat brim seated `-3 mm` post-bake, solid zombie-green nose (0 orange/yellow bleed) & clean rusted iron hex-nut collar |
| `Brutee (Glam)` | `Brute_Head_Unhelmeted` | **2** | `36.0 mm` | 16 | `24.7 deg` / `24.4 deg` | Body-matched 1:1 collar fit, ruby-red eyes (`cz=1.752 m`), **2 watertight 3D quad purple-eyeshadow upper eyelids (`140` quads, `+2.4 mm` clearance)** with jet-black eyeliner rims, extended purple eyeshadow + winged lashes, solid green nose & anchored mauve-pink pouty lips |

---

## 3. Quad Topology, Conformal UVs & 1024x1024 Tangent-Space Normal Map Telemetry

All body/head/hardhat materials use `2048x2048` sRGB EMIT-baked albedos + `1024x1024` OpenGL (`+Y` green) linear Tangent-Space Normal Maps (`TextureImporterType.NormalMap`, `sRGBTexture = false`, `maxTextureSize = 1024`) wired into `ComicHorrorToon` `_BumpMap` at `_BumpScale = 0.32`.

| Mesh / Component | Quads | Quad % | Mesh Tris | Non-Manifold | UV Islands | Zero/Flipped UV | Normal Map (`1024x1024`) | Normal Median RGB | Detail Std |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- | :--- | :--- | ---: |
| `zom_hunyuan_watercooler.fbx` | 3,035 | 100.0% | 6,070 | 0 | 24 | `0 / 0` | `tex_hunyuan_watercooler_normal.png` | `(0.502, 0.502, 1.000)` | `0.0750` |
| `zom_hunyuan_tracksuit.fbx` | 3,009 | 100.0% | 6,018 | 0 | 13 | `0 / 0` | `tex_hunyuan_tracksuit_normal.png` | `(0.502, 0.502, 1.000)` | `0.0740` |
| `zom_hunyuan_pinata.fbx` | 2,999 | 100.0% | 5,998 | 0 | 13 | `0 / 0` | `tex_hunyuan_pinata_normal.png` | `(0.502, 0.502, 1.000)` | `0.0670` |
| `zom_hunyuan_squirts.fbx` | 2,737 | 100.0% | 5,474 | 0 | 17 | `0 / 0` | `tex_hunyuan_squirts_normal.png` | `(0.502, 0.502, 1.000)` | `0.0680` |
| `zom_hunyuan_brutee.fbx` (`Brute_Body`) | 2,366 | 100.0% | 4,732 | 0 | 23 | `0 / 0` | `tex_hunyuan_brutee_helm_normal.png` | `(0.502, 0.502, 0.996)` | `0.1097` |
| `prop_brutee_head_helmeted.fbx` | 545 | 100.0% | 1,090 | 0 | 2 | `0 / 0` | Shared `tex_hunyuan_brutee_helm_normal.png` | `(0.502, 0.502, 0.996)` | `0.1097` |
| `prop_brutee_hardhat.fbx` | 241 | 100.0% | 482 | 0 | 2 | `0 / 0` | `tex_hunyuan_brutee_hardhat_normal.png` | `(0.502, 0.502, 1.000)` | `0.1060` |
| `prop_brutee_head_unhelmeted.fbx` | 703 | 100.0% | 1,406 | 0 | 4 | `0 / 0` | `tex_hunyuan_brutee_glam_normal.png` | `(0.502, 0.502, 0.996)` | `0.1167` |

| Prefab | Humanoid Avatar | Active Renderers | Active Tris (Budget `5,400..6,850`) | Ground `minY` | Height | Live `Zombie_27` `_IPC` Retarget |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| `Zombie_Watercooler.prefab` | `Valid / Human` | `3` (1 body+3D lids + 2 eyes) | `6,310` | `0.0000 m` | `1.716 m` | `Zombie_Walk_F_1_Loop_IPC` (`83.2 deg`) |
| `Zombie_Tracksuit.prefab` | `Valid / Human` | `3` (1 body + 2 eyes) | `6,258` | `0.0000 m` | `1.799 m` | `Zombie_Chase_1_Loop_IPC` (`96.6 deg`) |
| `Zombie_Brutee.prefab` | `Valid / Human` | `3 -> 4` (0 -> 2 eyes) | `6,220 -> 6,434` | `0.0000 m` | `1.975 m` | `Zombie_Walk_F_2_Loop_IPC` (`86.3 deg`) |
| `Zombie_Squirts.prefab` | `Valid / Human` | `3` (1 body + 2 eyes) | `5,714` | `0.0000 m` | `0.880 m` | `Zombie_Chase_2_Loop_IPC` (`87.1 deg`) |
| `Zombie_Pinata.prefab` | `Valid / Human` | `3` (1 body + 2 eyes) | `6,238` | `0.0000 m` | `1.585 m` | `Zombie_Walk_F_4_Loop_IPC` (`73.8 deg`) |

---

## 4. Direct3D12 7-Stage QA Verification (`UNITY_EXIT_CODE=0`, 7/7 PASS)

| Stage / Gate | Result | Key Verified Metrics |
| :--- | :--- | :--- |
| `RebuildAll5StylizedZombiePrefabs` | **PASS** | 5/5 prefabs rebuilt in-place, `.prefab.meta` GUIDs preserved, 1K normals + 5 eye pairs wired |
| `RunQAGateStylizedZombies` | **9/9 PASS** | Valid Humanoid Avatars, 2K albedos + 1K `_BumpMap` (`0.32`), `0` prop/eye colliders, `3 -> 4` Brutee Glam eye swap, `5,714..6,666` active tris, Squirts proxy (`1` SMR + `2` eyes at `0.37 m`), `EvaluateGazeImmediate` `24.3..24.7 deg` convergence on all 5 eye pairs, `minY = 0.0000 m`, `Zombie_27` MoCap (`73.8..96.6 deg`), `0` `#FF00FF` magenta pixels across all 9 1920x1080 proofs |
| `MT122VfxAndBruteeHelmetQAVerification.RunQAGateMT122` | **4/4 PASS** | `spawn=(1/0, glamEyesOff=True)`, `deflect=(1/0, glamEyesOff=True)`, `popOff=(0/1, glamEyesOn=True, berserk=True, debris3D=True, expiry60s=True)`, `poolReuse=(1/0, glamEyesOff=True)`, `0` lingering particles, `2/2` hard-hat ding SFX |
| `MT214ZombieGroundAccelTurnBoostAndHitStopQAVerification.RunQAGateMT214` | **3/3 PASS** | 0.10 s proportional accel/decel, 2.86x turn boost, 0 B GC, 200 ms localized limb hit-stop |
| `MT230ZombieHitLoopLimpCrawlAndChaosKinematicsQAVerification.RunQAGateMT230` | **6/6 PASS** | Bounded one-shot hit-react, stance-foot slip & limp/crawl kinematics, 4/4 negative fault detectors + witness PNGs |
| `MT234WindowClimbsCrateLandingAndHybridNavMeshQAVerification.RunQAGateMT234` | **5/5 PASS** | Variable-height window climbs, crate-top landing + step-down, hybrid NavMesh U-maze (`0 B` alloc), 6/6 oblique doorway clearance |
| `QuestBudgetAuditor.RunQuestBudgetAudit` | **PASS** | `Audited 99 FBXs -> OverBudget=0` (`builds\quest_budget_audit.md`) |

---

## 5. Direct3D12 1920x1080 Studio Visual Proofs (9x PNGs, 0 Magenta Pixels)

1. `builds\VisualProofs\hunyuan_humanoid_zombies_lineup_front.png`
2. `builds\VisualProofs\hunyuan_humanoid_zombies_lineup_side_profile.png`
3. `builds\VisualProofs\hunyuan_humanoid_zombies_lineup_back.png`
4. `builds\VisualProofs\hunyuan_humanoid_zombies_lineup_three_quarter.png`
5. `builds\VisualProofs\hunyuan_humanoid_zombies_heads_closeup.png`
6. `builds\VisualProofs\hunyuan_humanoid_zombies_brutee_glam_swap.png`
7. `builds\VisualProofs\hunyuan_humanoid_zombies_mocap_pose_test.png`
8. `builds\VisualProofs\hunyuan_humanoid_zombies_topology_and_uv_check.png`
9. `builds\VisualProofs\hunyuan_humanoid_zombies_eye_tracking_proof.png`

---

# BL-289 — Zombie_27 Standalone Humanoid MoCap Suite, MR Lobby Wanderers, `ComicInkOutline` Strip & `v0.9.289` APK

- **Ticket:** `bl-289` (`App v0.9.289`, `bundleVersionCode = 289`)
- **Date:** `2026-12-31`
- **Standalone MoCap Directory:** `unity\Assets\_Project\Art\Animations\ZombieMoCap\` (`55` standalone Humanoid `.anim` clips, `isHumanMotion == true`, root rotation/Y/XZ locked in-place, `0` GUID references to retired third-party packs)

## 1. Curated Standalone Humanoid `ZombieMoCap` Clip Table (55 Clips)

| Archetype | Prefab | Count | Wired Standalone `.anim` Clips (`Assets/_Project/Art/Animations/ZombieMoCap/`) |
| :--- | :--- | ---: | :--- |
| **Watercooler** | `Zombie_Watercooler.prefab` | `10` | `Idle`, `Walk`, `Run`, `ArmSwingAttack`, `BiteAttack`, `HitReact`, `LimpOneLeg`, `CrawlTwoLegs`, `ClimbWindow`, `DeathCollapse` |
| **Tracksuit** | `Zombie_Tracksuit.prefab` | `11` | `Idle`, `Walk`, `Run`, `Scream`, `ArmSwingAttack`, `BiteAttack`, `HitReact`, `LimpOneLeg`, `CrawlTwoLegs`, `ClimbWindow`, `DeathCollapse` |
| **Brutee** | `Zombie_Brutee.prefab` | `12` | `Idle`, `Walk`, `Run` (unhelmeted Berserk charge via `OnBruteHardHatLostEnterBerserk`), `Smash`, `ArmSwingAttack`, `BiteAttack`, `HitFlinch`, `HitReact`, `LimpOneLeg`, `CrawlTwoLegs`, `ClimbWindow`, `DeathCollapse` |
| **Pinata** | `Zombie_Pinata.prefab` | `10` | `Idle`, `Walk`, `Run`, `ArmSwingAttack`, `Explode`, `HitReact`, `LimpOneLeg`, `CrawlTwoLegs`, `ClimbWindow`, `DeathCollapse` |
| **Squirts** | `Zombie_Squirts.prefab` | `12` | `Idle`, `Scurry`, `Run`, `Walk`, `FaceGrab`, `FaceGrabBite`, `BiteAttack`, `HitReact`, `LimpOneLeg`, `CrawlTwoLegs`, `ClimbWindow`, `DeathCollapse` |

## 2. MR Lobby Exterior Wanderers, `ComicInkOutline` Pass Strip & Source Pack Retirement

- **Lightweight Non-Networked Lobby Wanderers (`Assets/_Project/Prefabs/Zombies/Lobby/`):** Authored `LobbyWanderer_Watercooler.prefab`, `LobbyWanderer_Pinata.prefab`, and `LobbyWanderer_Squirts.prefab` on BL-288 smooth-shaded models + `1K` normals + 3D `ZombieEyeGazeTracker` + `LobbyExteriorZombieWanderer` with `ZombieMoCap` walk/scurry clips (`0` `NetworkObject`, `0` `NetworkTransform`, `0` `Rigidbody`, `0` `Collider`, `0` `ZombieBreachAndLimbAI`, `0` `ZombiePhysicalHitController`). Wired onto `MRRoomBoundaryMeshBuilder` in `MainGameplay.unity` & `MainGameplaySceneBuilder.cs`.
- **`ComicHorrorToon.shader` Outline Pass Removal:** Permanently stripped unused second `Pass "ComicInkOutline"` (`LightMode="SRPDefaultUnlit"`, `Cull Front`) while preserving all `49` `Properties`, exact `UnityPerMaterial` `CBUFFER` parity across `ComicToonForward` + `ShadowCaster` (`SRP Batcher` intact), Single-Pass Instanced Stereo, portal clipping, and localized limb hit-flash.
- **Third-Party Source Pack Cleanup:** Verified `0` active `_Project` GUID references across `618` pack GUIDs, then deleted untracked `unity\Assets\Zombie_27`, `unity\Assets\ArtStore3D`, `unity\Assets\Supercyan Character Pack Zombie Sample` (and `.meta` files) + `art\scripts\__pycache__`.

## 3. Direct3D12 Gates, Chaos Smoke & `v0.9.289` Quest 3S APK Audit

- **Direct3D12 Verification (`8/8` Gates PASS):**
  - `RunQAGateStylizedZombies`: **10/10 PASS** (new combat proof `builds\VisualProofs\bl289_zombie27_combat_states_proof.png`, `0` `#FF00FF` magenta pixels)
  - `MT-122`: **4/4 PASS** | `MT-214`: **3/3 PASS** | `MT-230`: **6/6 PASS** (`normSlip = 0.00..0.49 in`, `limpSlip = 0.16..0.97 in`, prone pelvis `1.57..2.28 in`) | `MT-234`: **PASS** | `MT-235`: **4/4 PASS** (`savedMs = 19.66 ms`, `max12VarietyMs = 19.14 ms`, `mainMenuRepeatMs = 17.28 ms` `< 25 ms`) | `MT-110`: **4/4 PASS** (`missingScripts = 0`, `invalidClips = 0`) | `QuestBudgetAuditor`: **PASS** (`99` FBXs, `OverBudget = 0`)
- **Headless Direct3D12 Chaos `ZombiesAndWaves` Smoke (`seed = 289420`):** **PASS** (`RunId = run_20261231_161950_seed289420`, `5.7 s`, `1` hero screenshot, **`0` findings**).
- **Quest 3S Release APK (`builds\BoardToDeathMR.apk`, Manual-Only Sideloading, `0` `adb install`):**
  - `package = com.dyip16.boardtodeathmr`, `versionName = 0.9.289`, `versionCode = 289`, size `145.12 MB` (`152,173,330` bytes)
  - **SHA-256:** `9E3BAF49A8FFE4AFC9910A0DBC9C5D34B6202228C2A80FEDD4CFB2ECA82051F3`
  - `MainGameplay.unity` sole enabled scene (`DevRoom.unity` `enabled: 0`), `com.unity.xr.meta-openxr = 2.1.1`, `OculusQuestFeature = 0`, `stripEngineCode = false`, `lib/arm64-v8a/libil2cpp.so` verified.
