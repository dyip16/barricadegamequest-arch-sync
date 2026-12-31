# BL-286 — Side-by-Side Studio Render & Rig Audit of Existing Hunyuan3D Zombies

- **Milestone:** `BL-286` — Side-by-Side Studio Render & Rig Audit of Existing Hunyuan3D Zombies (`App v0.9.286`)
- **Date:** `2026-12-31`
- **Scope:** Strictly non-destructive read-only provenance, rig, texture, and Direct3D12 `1920x1080` visual diagnostic audit of the 5 existing Hunyuan3D zombie FBX models under `unity/Assets/_Project/Art/Models/` (`0` runtime prefabs modified, `0` scenes modified, `0` new runtime MonoBehaviours, `0` APK builds, `0` `adb` deploys, `E:\Hunyuan3D` untouched).
- **Direct3D12 Execution:** `Unity.exe -batchmode -force-d3d12 -executeMethod BarricadeGameQuest.EditorTools.StylizedZombiePrefabRebuilder.RunHunyuanZombieDiagnosticRenders -quit` (`UNITY_EXIT = 0`, `0` compiler/runtime errors, `0` `#FF00FF` magenta pixels across all 7 `1920x1080` renders).

---

## 1. Generated Direct3D12 `1920x1080` Studio Proof Renders (Plain Windows Paths)

All 7 renders were captured under identical neutral mid-gray slate studio backdrop (`RGB 0.35, 0.38, 0.43`), matte `ComicHorrorToon` floor plane, 3-point directional lighting, left-to-right lineup order (`Pinata | Squirts | Brutee | Tracksuit | Watercooler`), and `minY = 0.000 m` floor grounding as the `BL-285` `stylized_zombies_*` set for direct apples-to-apples comparison:

1. Front Lineup: `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\hunyuan_zombies_lineup_front.png`
2. 90-Degree Side Profile Lineup: `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\hunyuan_zombies_lineup_side_profile.png`
3. 180-Degree Back Lineup: `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\hunyuan_zombies_lineup_back.png`
4. 3/4 Perspective Lineup: `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\hunyuan_zombies_lineup_three_quarter.png`
5. 5-Archetype Heads & Upper-Body Close-Up: `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\hunyuan_zombies_heads_closeup.png`
6. Brutee Helmeted vs Unhelmeted Glam Head Swap: `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\hunyuan_zombies_brutee_glam_swap.png`
7. Mid-Action Rig Pose Test (`25%` normalized time of primary embedded `Walk`/`Run`/`Scurry` clip): `E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\hunyuan_zombies_rig_pose_test.png`

---

## 2. Per-FBX Diagnostic Table (`unity/Assets/_Project/Art/Models/*.fbx`)

| Archetype (Left -> Right) | FBX Asset (`Art/Models/`) | File Size | Total Tris / Verts | Active Rends / Tris | `ModelImporter` / Avatar | Skinned Bones / Rig Nodes | Embedded Clips (`Primary @ 25%`) | Wired Body Albedo & Normal (`ComicHorrorToon`) | Raw `minY` / Height |
|---|---|---:|---:|---:|---|---:|---|---|---:|
| **Pinata** | `bloat.fbx` | 1,501,212 B | 4,858 / 4,485 | 3 / 4,858 | `Generic` (`2`) / `bloatAvatar` (`isValid=True`, `isHuman=False`) | 22 / 23 | 10 (`Rig_bloat\|Walk` @ `0.32s/1.29s`, `maxBoneDelta=23.9 deg`) | `tex_zom_bloat_albedo.png` (`1024x1024`), `tex_zombie_eye_comic.png` (`512x512`), `tex_gritty_normal.png` (`256x256`) | `0.0000 m` / `1.584 m` |
| **Squirts** | `mini_zombie.fbx` | 1,686,556 B | 3,814 / 3,983 | 5 / 3,814 | `Generic` (`2`) / `mini_zombieAvatar` (`isValid=True`, `isHuman=False`) | 22 / 23 | 12 (`Rig_mini_zombie\|Scurry` @ `0.25s/1.00s`, `maxBoneDelta=68.1 deg`) | `tex_zom_mini_zombie_albedo.png` (`1024x1024`), `tex_zombie_eye_comic.png` (`512x512`), `tex_zombie_teeth_comic.png` (`256x256`), `tex_gritty_normal.png` (`256x256`) | `0.0000 m` / `0.395 m` |
| **Brutee** | `brute.fbx` | 1,735,804 B | 7,358 / 8,134 | 2 / 5,562 (Helm); 4 / 6,351 (Glam) | `Generic` (`2`) / `bruteAvatar` (`isValid=True`, `isHuman=False`) | 22 / 23 | 11 (`Rig_brute\|Walk` @ `0.32s/1.29s`, `maxBoneDelta=34.8 deg`) | `tex_zom_brute_helm_albedo.png` (`2048x2048`), `tex_zom_brute_nohelm_albedo.png` (`2048x2048`), `tex_brute_anime_heart_eye.png` (`512x512`), `tex_gritty_normal.png` (`256x256`) | `-0.0004 m` / `2.133 m` |
| **Tracksuit** | `screamer.fbx` | 1,575,468 B | 4,408 / 3,816 | 3 / 4,408 | `Generic` (`2`) / `screamerAvatar` (`isValid=True`, `isHuman=False`) | 22 / 23 | 11 (`Rig_screamer\|Run` @ `0.20s/0.79s`, `maxBoneDelta=62.1 deg`) | `tex_zom_screamer_albedo.png` (`1024x1024`), `tex_zombie_eye_comic.png` (`512x512`), `tex_gritty_normal.png` (`256x256`) | `-0.0081 m` / `1.787 m` |
| **Watercooler** | `shambler.fbx` | 1,374,284 B | 4,876 / 4,510 | 3 / 4,876 | `Generic` (`2`) / `shamblerAvatar` (`isValid=True`, `isHuman=False`) | 22 / 23 | 9 (`Rig_shambler\|Walk` @ `0.32s/1.29s`, `maxBoneDelta=23.9 deg`) | `tex_zom_shambler_albedo.png` (`1024x1024`), `tex_zombie_eye_comic.png` (`512x512`), `tex_gritty_normal.png` (`256x256`) | `0.0000 m` / `1.678 m` |

### Submesh & Child-Renderer Inventory

- **`bloat.fbx` (`3` renderers):** `Mesh_bloat` (`4,282` tris, `4,115` verts, `Mat_Zom_bloat.mat`), `Eye_Left_Mesh` (`288` tris, `185` verts, `mat_zombie_eye_comic.mat`), `Eye_Right_Mesh` (`288` tris, `185` verts, `mat_zombie_eye_comic.mat`).
- **`mini_zombie.fbx` (`5` renderers):** `Mesh_mini_zombie` (`2,958` tris, `3,165` verts, `Mat_Zom_mini_zombie.mat`), `Eye_Left_Mesh` (`288` tris, `185` verts), `Eye_Right_Mesh` (`288` tris, `185` verts), `Teeth_Lower` (`140` tris, `224` verts, `mat_zombie_teeth_comic.mat`), `Teeth_Upper` (`140` tris, `224` verts, `mat_zombie_teeth_comic.mat`).
- **`brute.fbx` (`5` renderers — dual-head native):** `Brute_Body` (`4,555` tris, `4,390` verts, `mat_zom_brute_helm.mat`), `Brute_Head_Helmeted` (`1,007` tris, `1,094` verts, `mat_zom_brute_helm.mat`), `Brute_Head_Unhelmeted` (`1,092` tris, `1,178` verts, `mat_zom_brute_nohelm.mat`), `Brute_Eye_Left` (`352` tris, `736` verts, `mat_brute_anime_heart_eye.mat`), `Brute_Eye_Right` (`352` tris, `736` verts, `mat_brute_anime_heart_eye.mat`).
- **`screamer.fbx` (`3` renderers):** `Mesh_screamer` (`3,832` tris, `3,446` verts, `Mat_Zom_screamer.mat`), `Eye_Left_Mesh` (`288` tris, `185` verts), `Eye_Right_Mesh` (`288` tris, `185` verts).
- **`shambler.fbx` (`3` renderers):** `Mesh_shambler` (`4,300` tris, `4,140` verts, `Mat_Zom_shambler.mat`), `Eye_Left_Mesh` (`288` tris, `185` verts), `Eye_Right_Mesh` (`288` tris, `185` verts).

### Shared 22-Bone Rig Hierarchy & `Zombie_27` `_IPC` Retargeting Status

- **Exact Bone List (identical across all 5 FBXs — `23` rig nodes = `Rig_<name>` root + `22` skinned bones):**
  `Rig_<name>`, `Hips`, `Spine`, `Chest`, `Neck`, `Head`, `Jaw`, `Eye_Left`, `Eye_Right`, `LeftShoulder`, `LeftUpperArm`, `LeftLowerArm`, `LeftHand`, `RightShoulder`, `RightUpperArm`, `RightLowerArm`, `RightHand`, `LeftUpperLeg`, `LeftLowerLeg`, `LeftFoot`, `RightUpperLeg`, `RightLowerLeg`, `RightFoot`.
- **`Zombie_27` `_IPC` Humanoid Retargeting Check:** All 5 FBXs currently have `ModelImporter.animationType == ModelImporterAnimationType.Generic` (`animationType: 2`, `avatar.isHuman == false`). Consequently, `Assets/Zombie_27/Animation/In_Place/*_IPC.fbx` Humanoid animation clips **cannot** retarget onto these FBXs in their current import configuration. All 22 bone names map cleanly to standard Unity Humanoid slots (`Hips`, `Spine`, `Chest`, `Neck`, `Head`, `Jaw`, `Left/RightEye`, `Left/RightShoulder/UpperArm/LowerArm/Hand`, `Left/RightUpperLeg/LowerLeg/Foot`), but converting them to `Humanoid` (`animationType: 3`) would require handling their non-T-pose rest poses (Watercooler, Tracksuit, and Pinata have arms modeled forward in zombie reach; Brutee is in A-pose; Squirts is in T-pose).
- **Embedded `AnimationClip` Coverage:**
  - Shared 9 clips on all 5 FBXs: `ArmSwingAttack` (`1.13s`), `BiteAttack` (`1.13s`), `ClimbWindow` (`1.38s`), `CrawlTwoLegs` (`1.46s`), `DeathCollapse` (`1.21s`), `HitReact` (`0.63s`), `Idle` (`1.29s`), `LimpOneLeg` (`1.46s`), `Walk` (`1.29s`; `1.17s` on `mini_zombie`).
  - Archetype-specific extra clips: `bloat` adds `Explode` (`1.29s`); `mini_zombie` adds `FaceGrab` (`0.96s`), `FaceGrabBite` (`0.79s`), `Scurry` (`1.00s`); `brute` adds `HitFlinch` (`0.63s`), `Smash` (`1.29s`); `screamer` adds `Run` (`0.79s`), `Scream` (`1.21s`).

---

## 3. Disk & Git Provenance Cross-Check (`Art/Models/*.fbx` vs `meshes/ZOM/` vs `dashboard/previews/` vs `art/blender/`)

### Provenance Determination

**Confirmed: All 5 `unity/Assets/_Project/Art/Models/{bloat,mini_zombie,brute,screamer,shambler}.fbx` models are genuine decimated & rigged Hunyuan3D meshes derived directly from `meshes/ZOM/ZOM-*/*_clean.fbx`.** They were **not** overwritten by the `2026-12-31` procedural `art/scripts/build_*_character.py` scripts.

| Source Location | Contents & Fidelity | Relationship to `Art/Models/*.fbx` |
|---|---|---|
| `meshes/ZOM/ZOM-PINATA/` | `ZOM-PINATA_clean.fbx` (`11.57 MB`), `_clean.obj` (`183,680` faces), `_clean_albedo.png` (`2048x2048`, `sha=10a0b0b5cc33`) | Raw unrigged Hunyuan3D source. `bloat.fbx` was decimated to `4,282` body tris + rigged by `rig_hunyuan_zombies.py` & `fix_zombies_rig_weights_eyes_arms.py`; `tex_zom_bloat_albedo.png` was downscaled to `1024x1024` (`sha=8bc0bdb89c0b`) with socket paint. |
| `meshes/ZOM/ZOM-SQUIRTS/` | `ZOM-SQUIRTS_clean.fbx` (`12.84 MB`), `_clean.obj` (`214,166` faces), `_clean_albedo.png` (`2048x2048`, `sha=5d81bb3744e6`) | Raw unrigged Hunyuan3D source. `mini_zombie.fbx` was decimated to `2,958` body tris + rigged + given 3D eyes/teeth; `tex_zom_mini_zombie_albedo.png` was downscaled to `1024x1024` (`sha=dfb59bc0d03c`). |
| `meshes/ZOM/ZOM-BRUTEE-HELM/` & `ZOM-BRUTEE-NOHELM/` | `ZOM-BRUTEE-HELM_clean.fbx` (`10.75 MB`, `173,876` faces) + `_clean_albedo.png` (`2048x2048`, `sha=d9a0237bd297`); `ZOM-BRUTEE-NOHELM_clean.fbx` (`11.01 MB`, `178,234` faces) + `_clean_albedo.png` (`2048x2048`, `sha=9a16abfd93e2`) | Raw unrigged Hunyuan3D dual-head sources. `brute.fbx` was assembled by `build_brute_zombie.py` (splitting both meshes at `SEAM_Z = 1.660 m` inside the hex-nut collar into `Brute_Body`, `Brute_Head_Helmeted`, `Brute_Head_Unhelmeted` + `Brute_Eye_Left/Right`) and budget-decimated by `mt24_optimize_brute_budget.py`. Both `tex_zom_brute_helm_albedo.png` (`sha=d9a0237bd297`) and `tex_zom_brute_nohelm_albedo.png` (`sha=9a16abfd93e2`) remain byte-identical `2048x2048` copies of the raw Hunyuan3D albedos. |
| `meshes/ZOM/ZOM-TRACKSUIT/` | `ZOM-TRACKSUIT_clean.fbx` (`6.79 MB`), `_clean.obj` (`92,166` faces), `_clean_albedo.png` (`2048x2048`, `sha=265eddcdb34e`) | Raw unrigged Hunyuan3D source. `screamer.fbx` was decimated to `3,832` body tris + rigged + given 3D eyes; `tex_zom_screamer_albedo.png` was downscaled to `1024x1024` (`sha=d3aafdd33497`). |
| `meshes/ZOM/ZOM-WATERCOOLER/` | `ZOM-WATERCOOLER_clean.fbx` (`9.18 MB`), `_clean.obj` (`139,660` faces), `_clean_albedo.png` (`2048x2048`, `sha=b4732bb0ebc8`) | Raw unrigged Hunyuan3D source. `shambler.fbx` was decimated to `4,300` body tris + rigged + given 3D eyes; `tex_zom_shambler_albedo.png` was downscaled to `1024x1024` (`sha=8495c3b925dd`). |
| `dashboard/previews/models/asset-ZOM-*.glb` | 5 web-viewer `.glb` files (`339 KB`–`403 KB`; note: located under `dashboard/previews/models/`, not `dashboard/public/previews/models/`) | Lightweight GLB exports of the decimated rigged `Art/Models/*.fbx` assets (`3,814`–`7,358` tris, identical submesh & bone names such as `Brute_Head_Helmeted`, `Brute_Head_Unhelmeted`, `Mesh_bloat`, `Eye_Left_Mesh`). |
| `art/blender/*.blend` | Two distinct generations: (a) Dec 19–20 Hunyuan rigged working `.blend` files (`bloat.blend`, `brute.blend`, `mini_zombie.blend`, `screamer.blend`, `shambler.blend`); (b) Dec 31 untracked procedural all-quad `.blend` files (`brute_glam_character.blend`, `brute_hardhat_character.blend`, `mini_baby_character.blend`, `party_bloat_character.blend`, `screamer_tracksuit_character.blend`, `shambler_manbun_character.blend`) built by `art/scripts/build_*_character.py`. | Group (a) produced `Art/Models/*.fbx`. Group (b) are unrigged/separate procedural Blender experiments that were never exported into `Art/Models/*.fbx`. |

### Git History of `unity/Assets/_Project/Art/Models/*.fbx`

- `706cee9` — `fix(anim,audio): MT-103 Brutee Walk A-pose quaternion rig repair & VIP Radio knob/dial clearance` (updated `brute.fbx`)
- `41a06fc` — `feat(art): implement MT-90 Squirts alternating-stride Scurry walk cycle in Blender 5.3 & QA gate` (updated `mini_zombie.fbx`)
- `90ef546` — `chore: initial private baseline after Hardening Batch A (QA Gate HA)` (initial commit of all 5 FBXs; `bloat.fbx`, `screamer.fbx`, and `shambler.fbx` have remained unchanged since this baseline)

---

## 4. Objective Visual & Rig Observations from the 7 Direct3D12 Renders

- **Brutee Dual-Head Glam Availability (`hunyuan_zombies_brutee_glam_swap.png`):** `brute.fbx` already contains both `Brute_Head_Helmeted` and `Brute_Head_Unhelmeted` split cleanly inside the hex-nut collar, both using full `2048x2048` Hunyuan3D diffuse textures. In the unhelmeted state, the aftermarket 3D `Brute_Eye_Left` / `Brute_Eye_Right` anime heart-eye spheres (`mat_brute_anime_heart_eye.mat`) sit noticeably forward of the painted eye makeup on `tex_zom_brute_nohelm_albedo.png`, partially overlapping the brow/eyeshadow region.
- **Texture Resolution Split:** `brute.fbx` retains full `2048x2048` Hunyuan3D diffuse textures on both heads/body, whereas `bloat.fbx`, `mini_zombie.fbx`, `screamer.fbx`, and `shambler.fbx` currently sample `1024x1024` downscaled copies (`tex_zom_*_albedo.png`) while their `2048x2048` sources remain intact in `meshes/ZOM/ZOM-*/`.
- **Silhouette & Scale Differences vs Active Prefabs:**
  - `mini_zombie.fbx` (Squirts) stands `0.395 m` tall unscaled (`1.0x`), noticeably smaller than the `0.94 m` stylized `Zombie_Squirts.prefab`.
  - `brute.fbx` stands `2.133 m` tall (`7'0"`), taller than the `1.89 m` stylized `Zombie_Brutee.prefab`.
  - `bloat.fbx` (Pinata) has `1.584 m` height and shows worn dark-tan patches on the rear of the purple trousers in `hunyuan_zombies_lineup_back.png` (no red white-heart underwear rip).
  - `shambler.fbx` (Watercooler, `1.678 m`), `screamer.fbx` (Tracksuit, `1.787 m`), and `bloat.fbx` (Pinata, `1.584 m`) are bound with arms reaching forward in rest pose; `brute.fbx` is bound in an A-pose and `mini_zombie.fbx` in a T-pose.
- **Mid-Action Joint Deformation (`hunyuan_zombies_rig_pose_test.png`):** All 5 embedded primary locomotion clips evaluate cleanly at `25%` normalized time with visible hip, knee, shoulder, and elbow articulation (`23.9 deg` to `68.1 deg` peak bone rotation delta). `brute.fbx` (`Walk`), `screamer.fbx` (`Run`), and `mini_zombie.fbx` (`Scurry`) display pronounced limb stride separation; `bloat.fbx` (`Walk`) and `shambler.fbx` (`Walk`) display tighter, shuffling stride and upper-body sway (`23.9 deg` max bone delta).
