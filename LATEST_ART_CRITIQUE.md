# BL-287 — Quad Retopology, Conformal UVs, 2K EMIT Bake & Humanoid MoCap Zombies Technical Report

- **Ticket:** `bl-287` (`App v0.9.287`)
- **Date:** `2026-12-31`
- **Pipeline Script:** `art/scripts/build_hunyuan_humanoid_zombies_bl287.py` (Headless Blender 5.3.1, Cycles EMIT bake)
- **Authoritative High-Poly Sources:** 6 untouched Hunyuan3D sculpts in `meshes\ZOM\` (`ZOM-WATERCOOLER_clean.fbx`, `ZOM-TRACKSUIT_clean.fbx`, `ZOM-BRUTEE-HELM_clean.fbx`, `ZOM-BRUTEE-NOHELM_clean.fbx`, `ZOM-PINATA_clean.fbx`, `ZOM-SQUIRTS_clean.fbx`) plus `art\references\ZOM-PINATA.png` (4th Back turnaround panel for Pinata rear-right pocket rip projection only).
- **Prefab Preservation:** All 5 canonical `unity/Assets/_Project/Prefabs/Zombies/Zombie_*.prefab` assets rebuilt in-place with zero `.prefab.meta` GUID changes, zero new runtime MonoBehaviours, zero new standalone C# QA gate files, zero tacked-on eyeball/teeth meshes, and zero colliders on decorative props.

---

## 1. Per-Mesh Quad Topology & Conformal UV Telemetry

Every mesh underwent Voxel Remesh (`adaptivity = 0.0`) -> QuadriFlow all-quad retopology -> Shrinkwrap (`NEAREST_SURFACEPOINT`, `ON_SURFACE`) + Corrective Smooth (3 iters, 0.25) + tight BVH head/face re-projection, followed by tailor-style anatomical seam marking (`CONFORMAL` unwrap + `uv.minimize_stretch` 256 iterations, zero Smart UV Project) and `2048x2048` sRGB Cycles `EMIT` selected-to-active baking (16 px extend margin).

| Mesh / Component | Quads | Quad % | Active Tris | Non-Manifold Edges | UV Islands | Zero-Area UV Faces | Flipped UV Faces | UV Coverage % | Area Stretch Mean | Area Stretch P95 | Head Texel Ratio |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `zom_hunyuan_watercooler.fbx` (`Zom_Watercooler`) | 3,213 | 100.0% | 6,426 | 0 | 16 | 0 | 0 | 65.21% | 0.2711 | 0.7280 | 1.279x |
| `zom_hunyuan_tracksuit.fbx` (`Zom_Tracksuit`) | 3,111 | 100.0% | 6,222 | 0 | 15 | 0 | 0 | 71.38% | 0.2728 | 0.7329 | 1.364x |
| `zom_hunyuan_pinata.fbx` (`Zom_Pinata`) | 2,999 | 100.0% | 5,998 | 0 | 13 | 0 | 0 | 63.56% | 0.2989 | 0.8409 | 1.328x |
| `zom_hunyuan_squirts.fbx` (`Zom_Squirts`) | 2,737 | 100.0% | 5,474 | 0 | 19 | 0 | 0 | 66.80% | 0.2950 | 0.7961 | 0.999x |
| `zom_hunyuan_brutee.fbx` (`Brute_Body`) | 2,380 | 100.0% | 4,760 | 0 | 19 | 0 | 0 | 66.12% | 0.4985 | 1.2559 | 1.000x |
| `prop_brutee_head_helmeted.fbx` (`Brute_Head_Helmeted`) | 498 | 100.0% | 996 | 0 | 5 | 0 | 0 | 60.79% | 0.3490 | 0.8241 | 1.000x |
| `prop_brutee_hardhat.fbx` (`prop_brutee_hardhat`) | 245 | 100.0% | 490 | 0 | 7 | 0 | 0 | 55.59% | 0.1540 | 0.3146 | 1.000x |
| `prop_brutee_head_unhelmeted.fbx` (`Brute_Head_Unhelmeted`) | 609 | 100.0% | 1,218 | 0 | 2 | 0 | 0 | 71.92% | 0.2152 | 0.6123 | 1.000x |

- **Brutee Combined Active Triangle Totals:** `6,246` tris helmeted (`Brute_Body` + `Brute_Head_Helmeted` + `prop_brutee_hardhat`, 3 active renderers) -> `5,978` tris unhelmeted Glam swap (`Brute_Body` + `Brute_Head_Unhelmeted`, 2 active renderers).
- **Pinata Rear-Right Pocket Projection:** `21,896` texels projected cleanly from the 4th (Back) turnaround panel of `art\references\ZOM-PINATA.png` (`#FF007F` chroma masked out, feathered at denim tear rim) onto `unity\Assets\_Project\Art\Textures\StylizedZombies\tex_hunyuan_pinata_albedo.png`.

---

## 2. Unity Humanoid Avatar, Grounding, Material & MoCap Verification

| Prefab | Humanoid Avatar (`isValid && isHuman`) | Active Renderers | Active Tris | Ground `minY` | Measured Height | Albedo Resolution | Live `Zombie_27` `_IPC` MoCap Clip (Peak Bone Delta) |
| :--- | :--- | ---: | ---: | ---: | ---: | :--- | :--- |
| `Zombie_Watercooler.prefab` | `True` | 1 | 6,426 | `0.0000 m` | `1.717 m` | `2048x2048` | `Zombie_Walk_F_1_Loop_IPC` (`83.2 deg`) |
| `Zombie_Tracksuit.prefab` | `True` | 1 | 6,222 | `0.0000 m` | `1.800 m` | `2048x2048` | `Zombie_Chase_1_Loop_IPC` (`96.6 deg`) |
| `Zombie_Brutee.prefab` | `True` | 3 -> 2 | 6,246 -> 5,978 | `0.0000 m` | `1.975 m` | `2048x2048` | `Zombie_Walk_F_2_Loop_IPC` (`86.3 deg`) |
| `Zombie_Squirts.prefab` | `True` | 1 | 5,474 | `0.0000 m` | `0.880 m` | `2048x2048` | `Zombie_Chase_2_Loop_IPC` (`87.1 deg`) |
| `Zombie_Pinata.prefab` | `True` | 1 | 5,998 | `0.0000 m` | `1.585 m` | `2048x2048` | `Zombie_Walk_F_4_Loop_IPC` (`73.8 deg`) |

- **Shader Contract:** `BarricadeGameQuest/ComicHorrorToon` (`_GrittySmoothness = 0.16`, `_SpecStrength = 0.02`, `_ProceduralDetailMode = 0.0`, `_SubsurfaceWrap = 0.0`, `_BumpScale = 0.14`) across all body, Brutee Glam head, and Brutee HardHat materials.

---

## 3. Direct3D12 QA Gate Results (`UNITY_EXIT_CODE=0`, 7/7 PASS)

| Stage / Gate | Result | Key Metrics |
| :--- | :--- | :--- |
| `RebuildAll5StylizedZombiePrefabs` | **PASS** | 5/5 canonical prefabs rebuilt in-place, `.prefab.meta` GUIDs preserved |
| `RunQAGateStylizedZombies` | **9/9 PASS** | All 5 valid Humanoid Avatars, 2048x2048 matte textures, 0 prop colliders, 0 eyeball/teeth props, 5,474..6,426 active tris, 3->2 Brutee Glam swap, unified Squirts proxy at 0.37 m, live `Zombie_27` `_IPC` retarget (`73.8..96.6 deg`), 0 `#FF00FF` magenta pixels across all 8 1920x1080 proofs |
| `MT122VfxAndBruteeHelmetQAVerification.RunQAGateMT122` | **4/4 PASS** | `spawn=(1/0)`, `deflect=(1/0)`, `popOff=(0/1, berserk=True, debris3D=True, expiry60s=True)`, `poolReuse=(1/0)`, 0 lingering particles, 2/2 hard-hat ding SFX |
| `MT214ZombieGroundAccelTurnBoostAndHitStopQAVerification.RunQAGateMT214` | **3/3 PASS** | 0.10 s proportional accel/decel, 2.86x turn boost, 0 B GC, 200 ms localized limb hit-stop |
| `MT230ZombieHitLoopLimpCrawlAndChaosKinematicsQAVerification.RunQAGateMT230` | **6/6 PASS** | Normal stance-foot slip `0.00 in` across all 5 archetypes; LimpOneLeg slip `0.00..0.64 in` (`< 1.50 in`), `mult=[0.18..1.56]`, 0 ChaosArtifactWatchdog failures, 4/4 fault detectors |
| `MT234WindowClimbsCrateLandingAndHybridNavMeshQAVerification.RunQAGateMT234` | **5/5 PASS** | Variable-height window climbs, crate-top landing + floor step-down, hybrid NavMesh U-maze (`0 B` alloc), 6/6 oblique doorway clearance |
| `QuestBudgetAuditor.RunQuestBudgetAudit` | **PASS** | `Audited 94 FBXs -> OverBudget=0` (`builds\quest_budget_audit.md`) |

---

## 4. Direct3D12 1920x1080 Studio Visual Proofs (0 Magenta Pixels)

1. `builds\VisualProofs\hunyuan_humanoid_zombies_lineup_front.png`
2. `builds\VisualProofs\hunyuan_humanoid_zombies_lineup_side_profile.png`
3. `builds\VisualProofs\hunyuan_humanoid_zombies_lineup_back.png`
4. `builds\VisualProofs\hunyuan_humanoid_zombies_lineup_three_quarter.png`
5. `builds\VisualProofs\hunyuan_humanoid_zombies_heads_closeup.png`
6. `builds\VisualProofs\hunyuan_humanoid_zombies_brutee_glam_swap.png`
7. `builds\VisualProofs\hunyuan_humanoid_zombies_mocap_pose_test.png`
8. `builds\VisualProofs\hunyuan_humanoid_zombies_topology_and_uv_check.png`
