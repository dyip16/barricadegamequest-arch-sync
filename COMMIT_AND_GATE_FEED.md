# BarricadeGameQuest -- Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-31T19:41:23-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `add39c9a5ae8bbe9137cca553847ef32c323533b`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
 M docs/project-state.json
 M unity/Assets/Settings/UniversalRenderPipelineGlobalSettings.asset
 M "unity/Assets/XR/Settings/OpenXR Package Settings.asset"
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_ceiling_wood.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_floor_planks.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_soft_particle.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_stone.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_trim_wood.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_wall_logs.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_wall_logs_dark.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_cabin_wrought_iron.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_vfx_flame_core.mat
 M unity/Assets/_Project/Art/Materials/Cabin/mat_vfx_flame_outer.mat
 M unity/Assets/_Project/Art/Materials/Mat_PooledSoftParticle.mat
 M unity/Assets/_Project/Art/Materials/Mat_TitleCard_Illustrated.mat
 M unity/Assets/_Project/Art/Materials/Mat_UI_Controller_Quest3Touch.mat
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Armchair.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Bed.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Chair.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Dining_Table.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Dresser.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Loveseat.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Shelf.prefab
 M unity/Assets/_Project/Prefabs/Furniture/FURN_Side_Table.prefab
 M unity/Assets/_Project/Prefabs/Furniture/SPECIAL_Drop_Crate.prefab
 M unity/Assets/_Project/Prefabs/NetworkPlayerRig.prefab
 M unity/Assets/_Project/Prefabs/UI/SPECIAL_TitleCard_BoardToDeathMR.prefab
 M unity/Assets/_Project/Prefabs/VFX/VFX_Pooled_Burst.prefab
 M unity/Assets/_Project/Prefabs/VFX/VFX_Pooled_Fire.prefab
 M unity/Assets/_Project/Prefabs/VFX/VFX_Pooled_Smoke.prefab
 M unity/Assets/_Project/Prefabs/VFX/VFX_Pooled_Splinters.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_FireExtinguisher.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Flaregun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Flashlight.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_NailGun.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Revolver.prefab
 M unity/Assets/_Project/Prefabs/Weapons/Weapon_Shotgun.prefab
 M unity/Assets/_Project/Prefabs/Zombies/Zombie_Brutee.prefab
 M unity/Assets/_Project/Prefabs/Zombies/Zombie_Pinata.prefab
 M unity/Assets/_Project/Prefabs/Zombies/Zombie_Squirts.prefab
 M unity/Assets/_Project/Prefabs/Zombies/Zombie_Tracksuit.prefab
 M unity/Assets/_Project/Prefabs/Zombies/Zombie_Watercooler.prefab
 M unity/Assets/_Project/Scenes/DevRoom.unity
 M unity/Assets/_Project/Scenes/MainGameplay.unity
 M unity/ProjectSettings/DynamicsManager.asset
 M unity/ProjectSettings/PackageManagerSettings.asset
```

## Last 20 Commits (Newest First)

### `add39c9` -- BL-292: Dashboard 15-slider audio mix, zombie vocal cadence & v0.9.292 Quest 3S APK
- **Commit SHA:** `add39c9a5ae8bbe9137cca553847ef32c323533b`
- **Timestamp:** `2026-12-31T19:23:29-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 320 +++++++++++++++++----
 dashboard/index.html                               |  11 +-
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |  35 ++-
 .../_Project/Editor/DashboardTunableWatcher.cs     | 195 ++++++++++++-
 ...alIPPurgeAndPlainspeakTunablesQAVerification.cs |  25 +-
 .../_Project/Resources/GameTunablesConfig.asset    | 107 +++++++
 .../Resources/GameTunablesConfig.asset.meta        |   8 +
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   | 168 +++++++++--
 .../_Project/Scripts/Audio/BGMusicManager.cs       |  95 ++++--
 .../_Project/Scripts/Audio/ComicAudioManager.cs    | 225 ++++++++++++++-
 .../_Project/Scripts/Core/GameTunablesConfig.cs    |  29 +-
 .../_Project/Scripts/Gameplay/FlammableSurface.cs  |  27 +-
 .../PerPlayerPopUpShopStation.WristHologram.cs     |  58 +++-
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |  45 ++-
 unity/ProjectSettings/ProjectSettings.asset        |   4 +-
 16 files changed, 1201 insertions(+), 152 deletions(-)
```

### `7ec003b` -- BL-291: Shoot/bounce held Squirts, Brutee 0.102 m/s (2.0x Berserk) & Dev Mode injured/crawler spawn selector (v0.9.291)
- **Commit SHA:** `7ec003bdc58cef1673701131a5fa04183a59f92f`
- **Timestamp:** `2026-12-31T19:03:39-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |  14 +-
 docs/MASTER_GDD.md                                 |   3 +-
 docs/project-state.json                            |  22 +-
 .../_Project/Editor/DashboardTunableWatcher.cs     |  12 +-
 .../MT122VfxAndBruteeHelmetQAVerification.cs       |  15 +-
 ...alIPPurgeAndPlainspeakTunablesQAVerification.cs |   4 +-
 ...GroundAccelTurnBoostAndHitStopQAVerification.cs |   2 +-
 ...oopLimpCrawlAndChaosKinematicsQAVerification.cs | 182 +++++++++++-
 .../Scripts/AI/ZombieBreachAndLimbAI.Navigation.cs |  15 +-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   | 317 +++++++++++++++++----
 .../Scripts/AI/ZombiePhysicalHitController.cs      | 106 ++++++-
 .../_Project/Scripts/Core/GameTunablesConfig.cs    |   4 +-
 .../MainGameplayMatchController.MRDevRoom.cs       |  94 ++++--
 ...MainGameplayMatchController.MRDevWristTablet.cs |  50 ++--
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |  66 +++++
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |  22 ++
 unity/ProjectSettings/ProjectSettings.asset        |   4 +-
 17 files changed, 791 insertions(+), 141 deletions(-)
```

### `39495eb` -- BL-290: Fix MR recenter Delta^-1, mid-room occluders, hip Host Pod, Brutee skinned neck & pinky grip
- **Commit SHA:** `39495eb96b2b52d46cbdc917ef19258838ff5d71`
- **Timestamp:** `2026-12-31T17:36:56-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |   90 +-
 docs/MASTER_GDD.md                                 |    3 +-
 docs/project-state.json                            |   18 +-
 .../StylizedZombies/Props/bl288_eye_sockets.json   |    2 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx.meta       |    2 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx.meta     |    2 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 ...nifiedWorldZeroRecenterAndCoOpQAVerification.cs |    4 +-
 .../Editor/StylizedZombiePrefabRebuilder.cs        |  305 +++-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1474 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  836 +++++------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  890 ++++++------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1126 +++++++--------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      | 1030 +++++++-------
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   43 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |   52 +-
 .../QuestPerformanceProfilerHUD.FlightRecorder.cs  |   30 +-
 .../Scripts/Core/VFXAndEntityPoolManager.cs        |   25 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  122 +-
 ...MainGameplayMatchController.MRDevWristTablet.cs |   31 +-
 .../SessionLaunchGateController.InGameQuickMenu.cs |   64 +-
 .../Gameplay/SessionLaunchGateController.cs        |   61 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |   11 +-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |  139 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |   57 +
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |  210 ++-
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |   64 +-
 36 files changed, 3872 insertions(+), 2859 deletions(-)
```

### `c35cca5` -- BL-289: Standalone Zombie_27 Humanoid MoCap suite, MR Lobby wanderers, ComicInkOutline pass strip & v0.9.289 APK
- **Commit SHA:** `c35cca5a769bde69318ecc558148b2ce25566bdb`
- **Timestamp:** `2026-12-31T16:24:56-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../carve_sockets_and_seat_3d_eyes.cpython-313.pyc |    Bin 11605 -> 0 bytes
 .../__pycache__/env_pbr_common.cpython-313.pyc     |    Bin 19437 -> 0 bytes
 .../hunyuan_unity_pipeline.cpython-313.pyc         |    Bin 27504 -> 0 bytes
 .../rig_hunyuan_cosmetics.cpython-313.pyc          |    Bin 22153 -> 0 bytes
 .../upgrade_zombie_eyes_mouths.cpython-313.pyc     |    Bin 23363 -> 0 bytes
 docs/MASTER_GDD.md                                 |      3 +-
 docs/chaos-catalog.json                            |     34 +-
 docs/chaos-regression-seeds.json                   |    176 +-
 docs/project-state.json                            |     14 +-
 unity/Assets/_Project/Art/Animations.meta          |      8 +
 .../_Project/Art/Animations/ZombieMoCap.meta       |      8 +
 .../ZombieMoCap/Brutee_ArmSwingAttack.anim         | 447383 ++++++++++++
 .../ZombieMoCap/Brutee_ArmSwingAttack.anim.meta    |      8 +
 .../Animations/ZombieMoCap/Brutee_BiteAttack.anim  | 446213 ++++++++++++
 .../ZombieMoCap/Brutee_BiteAttack.anim.meta        |      8 +
 .../Animations/ZombieMoCap/Brutee_ClimbWindow.anim | 273053 +++++++
 .../ZombieMoCap/Brutee_ClimbWindow.anim.meta       |      8 +
 .../ZombieMoCap/Brutee_CrawlTwoLegs.anim           | 321023 +++++++++
 .../ZombieMoCap/Brutee_CrawlTwoLegs.anim.meta      |      8 +
 .../ZombieMoCap/Brutee_DeathCollapse.anim          |  75323 ++
 .../ZombieMoCap/Brutee_DeathCollapse.anim.meta     |      8 +
 .../Animations/ZombieMoCap/Brutee_HitFlinch.anim   | 198173 ++++++
 .../ZombieMoCap/Brutee_HitFlinch.anim.meta         |      8 +
 .../Animations/ZombieMoCap/Brutee_HitReact.anim    | 198173 ++++++
 .../ZombieMoCap/Brutee_HitReact.anim.meta          |      8 +
 .../Art/Animations/ZombieMoCap/Brutee_Idle.anim    | 552683 +++++++++++++++
 .../Animations/ZombieMoCap/Brutee_Idle.anim.meta   |      8 +
 .../Animations/ZombieMoCap/Brutee_LimpOneLeg.anim  | 591293 ++++++++++++++++
 .../ZombieMoCap/Brutee_LimpOneLeg.anim.meta        |      8 +
 .../Art/Animations/ZombieMoCap/Brutee_Run.anim     | 112763 +++
 .../Animations/ZombieMoCap/Brutee_Run.anim.meta    |      8 +
 .../Art/Animations/ZombieMoCap/Brutee_Smash.anim   |  85853 +++
 .../Animations/ZombieMoCap/Brutee_Smash.anim.meta  |      8 +
 .../Art/Animations/ZombieMoCap/Brutee_Walk.anim    | 172433 +++++
 .../Animations/ZombieMoCap/Brutee_Walk.anim.meta   |      8 +
 .../ZombieMoCap/Pinata_ArmSwingAttack.anim         |  64793 ++
 .../ZombieMoCap/Pinata_ArmSwingAttack.anim.meta    |      8 +
 .../Animations/ZombieMoCap/Pinata_ClimbWindow.anim | 324533 +++++++++
 .../ZombieMoCap/Pinata_ClimbWindow.anim.meta       |      8 +
 .../ZombieMoCap/Pinata_CrawlTwoLegs.anim           | 220403 ++++++
 .../ZombieMoCap/Pinata_CrawlTwoLegs.anim.meta      |      8 +
 .../ZombieMoCap/Pinata_DeathCollapse.anim          |  95213 +++
 .../ZombieMoCap/Pinata_DeathCollapse.anim.meta     |      8 +
 .../Art/Animations/ZombieMoCap/Pinata_Explode.anim | 113933 +++
 .../ZombieMoCap/Pinata_Explode.anim.meta           |      8 +
 .../Animations/ZombieMoCap/Pinata_HitReact.anim    | 247313 +++++++
 .../ZombieMoCap/Pinata_HitReact.anim.meta          |      8 +
 .../Art/Animations/ZombieMoCap/Pinata_Idle.anim    | 666173 ++++++++++++++++++
 .../Animations/ZombieMoCap/Pinata_Idle.anim.meta   |      8 +
 .../Animations/ZombieMoCap/Pinata_LimpOneLeg.anim  | 288263 ++++++++
 .../ZombieMoCap/Pinata_LimpOneLeg.anim.meta        |      8 +
 .../Art/Animations/ZombieMoCap/Pinata_Run.anim     | 132653 ++++
 .../Animations/ZombieMoCap/Pinata_Run.anim.meta    |      8 +
 .../Art/Animations/ZombieMoCap/Pinata_Walk.anim    | 150203 ++++
 .../Animations/ZombieMoCap/Pinata_Walk.anim.meta   |      8 +
 .../Animations/ZombieMoCap/Squirts_BiteAttack.anim |  85853 +++
 .../ZombieMoCap/Squirts_BiteAttack.anim.meta       |      8 +
 .../ZombieMoCap/Squirts_ClimbWindow.anim           | 324533 +++++++++
 .../ZombieMoCap/Squirts_ClimbWindow.anim.meta      |      8 +
 .../ZombieMoCap/Squirts_CrawlTwoLegs.anim          | 220403 ++++++
 .../ZombieMoCap/Squirts_CrawlTwoLegs.anim.meta     |      8 +
 .../ZombieMoCap/Squirts_DeathCollapse.anim         |  84683 +++
 .../ZombieMoCap/Squirts_DeathCollapse.anim.meta    |      8 +
 .../Animations/ZombieMoCap/Squirts_FaceGrab.anim   | 209873 ++++++
 .../ZombieMoCap/Squirts_FaceGrab.anim.meta         |      8 +
 .../ZombieMoCap/Squirts_FaceGrabBite.anim          |  47243 ++
 .../ZombieMoCap/Squirts_FaceGrabBite.anim.meta     |      8 +
 .../Animations/ZombieMoCap/Squirts_HitReact.anim   | 266033 +++++++
 .../ZombieMoCap/Squirts_HitReact.anim.meta         |      8 +
 .../Art/Animations/ZombieMoCap/Squirts_Idle.anim   | 483653 +++++++++++++
 .../Animations/ZombieMoCap/Squirts_Idle.anim.meta  |      8 +
 .../Animations/ZombieMoCap/Squirts_LimpOneLeg.anim |  81173 +++
 .../ZombieMoCap/Squirts_LimpOneLeg.anim.meta       |      8 +
 .../Art/Animations/ZombieMoCap/Squirts_Run.anim    |  81173 +++
 .../Animations/ZombieMoCap/Squirts_Run.anim.meta   |      8 +
 .../Art/Animations/ZombieMoCap/Squirts_Scurry.anim |  39053 +
 .../ZombieMoCap/Squirts_Scurry.anim.meta           |      8 +
 .../Art/Animations/ZombieMoCap/Squirts_Walk.anim   | 168923 +++++
 .../Animations/ZombieMoCap/Squirts_Walk.anim.meta  |      8 +
 .../ZombieMoCap/Tracksuit_ArmSwingAttack.anim      |  81173 +++
 .../ZombieMoCap/Tracksuit_ArmSwingAttack.anim.meta |      8 +
 .../ZombieMoCap/Tracksuit_BiteAttack.anim          | 120953 ++++
 .../ZombieMoCap/Tracksuit_BiteAttack.anim.meta     |      8 +
 .../ZombieMoCap/Tracksuit_ClimbWindow.anim         |  32033 +
 .../ZombieMoCap/Tracksuit_ClimbWindow.anim.meta    |      8 +
 .../ZombieMoCap/Tracksuit_CrawlTwoLegs.anim        | 220403 ++++++
 .../ZombieMoCap/Tracksuit_CrawlTwoLegs.anim.meta   |      8 +
 .../ZombieMoCap/Tracksuit_DeathCollapse.anim       |  71813 ++
 .../ZombieMoCap/Tracksuit_DeathCollapse.anim.meta  |      8 +
 .../Animations/ZombieMoCap/Tracksuit_HitReact.anim | 202853 ++++++
 .../ZombieMoCap/Tracksuit_HitReact.anim.meta       |      8 +
 .../Art/Animations/ZombieMoCap/Tracksuit_Idle.anim | 483653 +++++++++++++
 .../ZombieMoCap/Tracksuit_Idle.anim.meta           |      8 +
 .../ZombieMoCap/Tracksuit_LimpOneLeg.anim          | 138503 ++++
 .../ZombieMoCap/Tracksuit_LimpOneLeg.anim.meta     |      8 +
 .../Art/Animations/ZombieMoCap/Tracksuit_Run.anim  |  70643 ++
 .../Animations/ZombieMoCap/Tracksuit_Run.anim.meta |      8 +
 .../Animations/ZombieMoCap/Tracksuit_Scream.anim   |  53093 ++
 .../ZombieMoCap/Tracksuit_Scream.anim.meta         |      8 +
 .../Art/Animations/ZombieMoCap/Tracksuit_Walk.anim | 161903 +++++
 .../ZombieMoCap/Tracksuit_Walk.anim.meta           |      8 +
 .../ZombieMoCap/Watercooler_ArmSwingAttack.anim    |  63623 ++
 .../Watercooler_ArmSwingAttack.anim.meta           |      8 +
 .../ZombieMoCap/Watercooler_BiteAttack.anim        | 228593 ++++++
 .../ZombieMoCap/Watercooler_BiteAttack.anim.meta   |      8 +
 .../ZombieMoCap/Watercooler_ClimbWindow.anim       | 273053 +++++++
 .../ZombieMoCap/Watercooler_ClimbWindow.anim.meta  |      8 +
 .../ZombieMoCap/Watercooler_CrawlTwoLegs.anim      | 321023 +++++++++
 .../ZombieMoCap/Watercooler_CrawlTwoLegs.anim.meta |      8 +
 .../ZombieMoCap/Watercooler_DeathCollapse.anim     | 101063 +++
 .../Watercooler_DeathCollapse.anim.meta            |      8 +
 .../ZombieMoCap/Watercooler_HitReact.anim          | 195833 +++++
 .../ZombieMoCap/Watercooler_HitReact.anim.meta     |      8 +
 .../Animations/ZombieMoCap/Watercooler_Idle.anim   | 442703 ++++++++++++
 .../ZombieMoCap/Watercooler_Idle.anim.meta         |      8 +
 .../ZombieMoCap/Watercooler_LimpOneLeg.anim        | 288263 ++++++++
 .../ZombieMoCap/Watercooler_LimpOneLeg.anim.meta   |      8 +
 .../Animations/ZombieMoCap/Watercooler_Run.anim    |  96383 +++
 .../ZombieMoCap/Watercooler_Run.anim.meta          |      8 +
 .../Animations/ZombieMoCap/Watercooler_Walk.anim   | 161903 +++++
 .../ZombieMoCap/Watercooler_Walk.anim.meta         |      8 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |     33 +-
 .../StylizedZombiePrefabRebuilder.HunyuanAudit.cs  |     24 +-
 ...lizedZombiePrefabRebuilder.HunyuanAudit.cs.meta |      2 +
 ...zedZombiePrefabRebuilder.ZombieMoCapAndLobby.cs |    798 +
 ...mbiePrefabRebuilder.ZombieMoCapAndLobby.cs.meta |      2 +
 .../Editor/StylizedZombiePrefabRebuilder.cs        |     36 +-
 unity/Assets/_Project/Prefabs/Zombies/Lobby.meta   |      8 +
 .../Zombies/Lobby/LobbyWanderer_Pinata.prefab      |   1209 +
 .../Zombies/Lobby/LobbyWanderer_Pinata.prefab.meta |      7 +
 .../Zombies/Lobby/LobbyWanderer_Squirts.prefab     |   1209 +
 .../Lobby/LobbyWanderer_Squirts.prefab.meta        |      7 +
 .../Zombies/Lobby/LobbyWanderer_Watercooler.prefab |   1209 +
 .../Lobby/LobbyWanderer_Watercooler.prefab.meta    |      7 +
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |     23 +-
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |     20 +-
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |     24 +-
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |     22 +-
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |     19 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    |  18868 +-
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |     14 +-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |     20 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |      3 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |    149 +-
 unity/ProjectSettings/ProjectSettings.asset        |      4 +-
 145 files changed, 11694601 insertions(+), 9704 deletions(-)
```

### `10563b5` -- BL-288 polish: fix Squirts brow/nostril bake alignment, fix Brutee green nose & hard-hat brim isolation, add 3D purple eyelids to Brutee Glam
- **Commit SHA:** `10563b57816dbbfa93d74c7aacdacb762020f021`
- **Timestamp:** `2026-12-31T16:04:51-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |  553 ++++++++--
 .../StylizedZombies/Props/bl288_eye_sockets.json   |    2 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    2 +-
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    2 +-
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    2 +-
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    2 +-
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    2 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    2 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    4 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_albedo.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_normal.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_normal.png |    4 +-
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_tracksuit_normal.png               |    4 +-
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    4 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1062 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  916 ++++++++---------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  872 ++++++++--------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |  998 +++++++++---------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  910 ++++++++---------
 34 files changed, 2901 insertions(+), 2508 deletions(-)
```

### `b4dbcd8` -- BL-288 polish: add Brutee Glam purple eyeshadow & eyeliner, fix Squirts chin UV tear, enlarge Tracksuit mouth & eyes
- **Commit SHA:** `b4dbcd8461c911318b0a6481178c446322ffab81`
- **Timestamp:** `2026-12-31T15:50:01-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |  266 +++-
 .../StylizedZombies/Props/bl288_eye_sockets.json   |   16 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    2 +-
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    2 +-
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    2 +-
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    4 +-
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    2 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    2 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    4 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    4 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    2 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_normal.png |    4 +-
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_tracksuit_normal.png               |    4 +-
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    4 +-
 .../tex_hunyuan_zombie_eyes_atlas.png              |    4 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1488 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  872 ++++++------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab | 1068 +++++++-------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1156 +++++++--------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  936 ++++++------
 33 files changed, 3023 insertions(+), 2871 deletions(-)
```

### `97ac947` -- BL-288 polish: disable cel shading game-wide, raise Brutee Glam eyes, rebuild Tracksuit mouth, add Watercooler 3D eyelids & bloodshot sclera, fix Pinata eye clipping
- **Commit SHA:** `97ac947e3ec1f2bfb87fd3d89d24b2029b57bce3`
- **Timestamp:** `2026-12-31T15:34:56-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |  629 +++++++--
 docs/MASTER_GDD.md                                 |    2 +-
 .../StylizedZombies/Props/bl288_eye_sockets.json   |   40 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    2 +-
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    2 +-
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    2 +-
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    2 +-
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    2 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    4 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    4 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_albedo.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_normal.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_normal.png |    4 +-
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_tracksuit_normal.png               |    4 +-
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    4 +-
 .../tex_hunyuan_zombie_eyes_atlas.png              |    4 +-
 .../StylizedZombiePrefabRebuilder.HunyuanAudit.cs  |  865 +++++++++++++
 .../Editor/StylizedZombiePrefabRebuilder.cs        |    6 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1358 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  958 +++++++-------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  946 +++++++-------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1260 +++++++++---------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  972 +++++++-------
 .../Scripts/Core/AccessibilitySettingsManager.cs   |   24 +-
 .../_Project/Scripts/Gameplay/LobbyHubManager.cs   |    6 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |   19 +-
 41 files changed, 4233 insertions(+), 2954 deletions(-)
```

### `6636793` -- BL-288 polish v2: enlarged toon eyes, raised Brutee Glam eyes, balanced Pinata & Watercooler halo cleanup
- **Commit SHA:** `663679371aa11bc2157745e8644c3ae2b5538de5`
- **Timestamp:** `2026-12-31T15:15:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |  254 ++--
 .../StylizedZombies/Props/bl288_eye_sockets.json   |   60 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    4 +-
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    4 +-
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    4 +-
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    4 +-
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    4 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    4 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_albedo.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_normal.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_normal.png |    4 +-
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_tracksuit_normal.png               |    4 +-
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    4 +-
 .../tex_hunyuan_zombie_eyes_atlas.png              |    4 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1304 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 1024 +++++++--------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  814 ++++++------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1014 +++++++--------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  944 +++++++-------
 35 files changed, 2818 insertions(+), 2708 deletions(-)
```

### `c5ddf02` -- BL-288 polish: skin-matched eye sockets, Pinata eye alignment & 1:1 Brutee Glam head scale
- **Commit SHA:** `c5ddf02b7805d0f554c121cdfbd31c4b39ab2cf4`
- **Timestamp:** `2026-12-31T15:05:42-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |  156 +--
 .../StylizedZombies/Props/bl288_eye_sockets.json   |   36 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    4 +-
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    2 +-
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    2 +-
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    2 +-
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    4 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    2 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_albedo.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_normal.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    4 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1090 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 1032 +++++++++---------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab | 1072 +++++++++----------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1030 +++++++++---------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      | 1062 +++++++++----------
 32 files changed, 2792 insertions(+), 2778 deletions(-)
```

### `559d71d` -- BL-288: Fix Brutee zero-overlap collar split, carve 3D tracking eyes & bake 1K normal maps
- **Commit SHA:** `559d71d4a781457a3529033798ff24a057ec308f`
- **Timestamp:** `2026-12-31T14:56:07-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        | 3461 ++++++++++++++++++++
 docs/MASTER_GDD.md                                 |    1 +
 docs/project-state.json                            |   14 +-
 .../StylizedZombies/Mat_Stylized_Brutee.mat        |    4 +-
 .../StylizedZombies/Mat_Stylized_Brutee_Glam.mat   |    4 +-
 .../Mat_Stylized_Brutee_HardHat.mat                |    4 +-
 .../StylizedZombies/Mat_Stylized_Pinata.mat        |    4 +-
 .../StylizedZombies/Mat_Stylized_Squirts.mat       |    4 +-
 .../StylizedZombies/Mat_Stylized_Tracksuit.mat     |    4 +-
 .../StylizedZombies/Mat_Stylized_Watercooler.mat   |    4 +-
 .../StylizedZombies/Mat_Stylized_ZombieEyes.mat    |   95 +
 .../Mat_Stylized_ZombieEyes.mat.meta               |    8 +
 .../StylizedZombies/Mat_Stylized_ZombieProps.mat   |    4 +-
 .../StylizedZombies/Props/bl288_eye_sockets.json   |   83 +
 .../Props/bl288_eye_sockets.json.meta              |    7 +
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    3 +
 .../Props/prop_eye_brutee_glam.fbx.meta            |  111 +
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    3 +
 .../StylizedZombies/Props/prop_eye_pinata.fbx.meta |  111 +
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    3 +
 .../Props/prop_eye_squirts.fbx.meta                |  111 +
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    3 +
 .../Props/prop_eye_tracksuit.fbx.meta              |  111 +
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    3 +
 .../Props/prop_eye_watercooler.fbx.meta            |  111 +
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    4 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    4 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    3 +
 .../tex_hunyuan_brutee_glam_normal.png.meta        |  130 +
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    3 +
 .../tex_hunyuan_brutee_hardhat_normal.png.meta     |  130 +
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    3 +
 .../tex_hunyuan_brutee_helm_normal.png.meta        |  130 +
 .../StylizedZombies/tex_hunyuan_pinata_albedo.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_normal.png  |    3 +
 .../tex_hunyuan_pinata_normal.png.meta             |  130 +
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_normal.png |    3 +
 .../tex_hunyuan_squirts_normal.png.meta            |  130 +
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_tracksuit_normal.png               |    3 +
 .../tex_hunyuan_tracksuit_normal.png.meta          |  130 +
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    3 +
 .../tex_hunyuan_watercooler_normal.png.meta        |  130 +
 .../tex_hunyuan_zombie_eyes_atlas.png              |    3 +
 .../tex_hunyuan_zombie_eyes_atlas.png.meta         |  130 +
 .../MT122VfxAndBruteeHelmetQAVerification.cs       |   31 +-
 .../Editor/StylizedZombiePrefabRebuilder.cs        |  442 ++-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1256 ++++---
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 1064 +++---
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  886 +++--
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |  856 +++--
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  996 +++---
 .../_Project/Scripts/AI/ZombieEyeGazeTracker.cs    |  164 +-
 64 files changed, 8857 insertions(+), 2233 deletions(-)
```

### `048d520` -- BL-287: Quad retopology, Conformal UVs, 2K EMIT bake & Humanoid MoCap zombies (0.9.287)
- **Commit SHA:** `048d5204d183b92742394052249b08f024363d46`
- **Timestamp:** `2026-12-31T14:08:40-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl287.py        | 2267 ++++++++++++++++
 docs/MASTER_GDD.md                                 |    5 +-
 docs/project-state.json                            |   27 +-
 .../StylizedZombies/Mat_Stylized_Brutee.mat        |    8 +-
 .../StylizedZombies/Mat_Stylized_Brutee_Glam.mat   |    6 +-
 .../Mat_Stylized_Brutee_HardHat.mat                |   95 +
 .../Mat_Stylized_Brutee_HardHat.mat.meta           |    8 +
 .../StylizedZombies/Mat_Stylized_Pinata.mat        |    6 +-
 .../Mat_Stylized_PinataPartyHat.mat                |    2 +-
 .../StylizedZombies/Mat_Stylized_Squirts.mat       |    6 +-
 .../StylizedZombies/Mat_Stylized_Tracksuit.mat     |    6 +-
 .../StylizedZombies/Mat_Stylized_Watercooler.mat   |    8 +-
 .../StylizedZombies/Mat_Stylized_ZombieProps.mat   |    4 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../Props/prop_pinata_hair_and_hat.fbx             |    3 -
 .../Props/prop_pinata_hair_and_hat.fbx.meta        |  111 -
 .../StylizedZombies/Props/prop_squirts_bonnet.fbx  |    3 -
 .../Props/prop_squirts_bonnet.fbx.meta             |  111 -
 .../StylizedZombies/Props/prop_squirts_diaper.fbx  |    3 -
 .../Props/prop_squirts_diaper.fbx.meta             |  111 -
 .../Props/prop_tracksuit_hair_and_headband.fbx     |    3 -
 .../prop_tracksuit_hair_and_headband.fbx.meta      |  111 -
 .../Props/prop_watercooler_manbun.fbx              |    3 -
 .../Props/prop_watercooler_manbun.fbx.meta         |  111 -
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    3 +
 .../StylizedZombies/zom_hunyuan_brutee.fbx.meta    |  111 +
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    3 +
 .../StylizedZombies/zom_hunyuan_pinata.fbx.meta    |  111 +
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    3 +
 .../StylizedZombies/zom_hunyuan_squirts.fbx.meta   |  111 +
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    3 +
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx.meta |  111 +
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    3 +
 .../zom_hunyuan_watercooler.fbx.meta               |  111 +
 .../tex_hunyuan_brutee_glam_albedo.png             |    3 +
 .../tex_hunyuan_brutee_glam_albedo.png.meta        |  130 +
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    3 +
 .../tex_hunyuan_brutee_hardhat_albedo.png.meta     |  130 +
 .../tex_hunyuan_brutee_helm_albedo.png             |    3 +
 .../tex_hunyuan_brutee_helm_albedo.png.meta        |  130 +
 .../StylizedZombies/tex_hunyuan_pinata_albedo.png  |    3 +
 .../tex_hunyuan_pinata_albedo.png.meta             |  130 +
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    3 +
 .../tex_hunyuan_squirts_albedo.png.meta            |  130 +
 .../tex_hunyuan_tracksuit_albedo.png               |    3 +
 .../tex_hunyuan_tracksuit_albedo.png.meta          |  130 +
 .../tex_hunyuan_watercooler_albedo.png             |    3 +
 .../tex_hunyuan_watercooler_albedo.png.meta        |  130 +
 .../Editor/StylizedZombiePrefabRebuilder.cs        |  776 ++++--
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 2831 ++++++--------------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 2026 +++-----------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab | 2197 +++------------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 2262 +++-------------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      | 2496 ++++-------------
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   38 +-
 57 files changed, 6954 insertions(+), 10203 deletions(-)
```

### `1babf8a` -- BL-285: Adversarial 2D-ref zombie likeness overhaul & Brutee dual-head Glam swap (8.7/10, 6/6 PASS, v0.9.285)
- **Commit SHA:** `1babf8acba10fabf17dfb15837a2dc9f20eb2f5c`
- **Timestamp:** `2026-12-31T11:42:31-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/build_stylized_zombies_bl281.py        | 2089 ++++++++++++++----
 .../generate_stylized_zombie_textures_bl281.py     | 1291 +++++++++---
 docs/MASTER_GDD.md                                 |    1 +
 docs/project-state.json                            |    6 +-
 .../StylizedZombies/Mat_Stylized_Brutee.mat        |    4 +-
 .../StylizedZombies/Mat_Stylized_Brutee_Glam.mat   |   95 +
 .../Mat_Stylized_Brutee_Glam.mat.meta              |    8 +
 .../StylizedZombies/Mat_Stylized_Pinata.mat        |    6 +-
 .../StylizedZombies/Mat_Stylized_Squirts.mat       |    6 +-
 .../StylizedZombies/Mat_Stylized_Tracksuit.mat     |    6 +-
 .../StylizedZombies/Mat_Stylized_Watercooler.mat   |    4 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    3 +
 .../Props/prop_brutee_head_helmeted.fbx.meta       |  111 +
 .../Props/prop_brutee_head_unhelmeted.fbx          |    3 +
 .../Props/prop_brutee_head_unhelmeted.fbx.meta     |  111 +
 .../StylizedZombies/Props/prop_brutee_vest.fbx     |    3 -
 .../Props/prop_brutee_vest.fbx.meta                |  111 -
 .../Props/prop_pinata_hair_and_hat.fbx             |    3 +
 .../Props/prop_pinata_hair_and_hat.fbx.meta        |  111 +
 .../StylizedZombies/Props/prop_squirts_bonnet.fbx  |    4 +-
 .../StylizedZombies/Props/prop_squirts_diaper.fbx  |    4 +-
 .../Props/prop_tracksuit_hair_and_headband.fbx     |    3 +
 .../prop_tracksuit_hair_and_headband.fbx.meta      |  111 +
 .../Props/prop_tracksuit_headband.fbx              |    3 -
 .../Props/prop_tracksuit_headband.fbx.meta         |  111 -
 .../Props/prop_watercooler_manbun.fbx              |    4 +-
 .../StylizedZombies/Props/prop_watercooler_tie.fbx |    3 -
 .../Props/prop_watercooler_tie.fbx.meta            |  111 -
 .../Models/StylizedZombies/zom_stylized_brutee.fbx |    4 +-
 .../Models/StylizedZombies/zom_stylized_pinata.fbx |    4 +-
 .../StylizedZombies/zom_stylized_squirts.fbx       |    4 +-
 .../StylizedZombies/zom_stylized_tracksuit.fbx     |    4 +-
 .../StylizedZombies/zom_stylized_watercooler.fbx   |    4 +-
 .../StylizedZombies/tex_stylized_brutee_albedo.png |    4 +-
 .../tex_stylized_brutee_glam_albedo.png            |    3 +
 .../tex_stylized_brutee_glam_albedo.png.meta       |  130 ++
 .../StylizedZombies/tex_stylized_pinata_albedo.png |    4 +-
 .../tex_stylized_squirts_albedo.png                |    4 +-
 .../tex_stylized_tracksuit_albedo.png              |    4 +-
 .../tex_stylized_watercooler_albedo.png            |    4 +-
 .../tex_stylized_zombie_props_albedo.png           |    4 +-
 .../Editor/StylizedZombiePrefabRebuilder.cs        |  161 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1999 +++++++++---------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 2226 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab | 1872 ++++++++--------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1856 ++++++++--------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      | 1847 ++++++++--------
 .../Scripts/AI/ZombiePhysicalHitController.cs      |    2 +
 49 files changed, 8410 insertions(+), 6060 deletions(-)
```

### `8b5c9fe` -- BL-284: Brutee bull-neck/limbs/calves & Pinata fat face, breast mass & belly sag (v0.9.284)
- **Commit SHA:** `8b5c9fe1f5b67ca4f1bb147ad0436531de1a516f`
- **Timestamp:** `2026-12-31T10:17:35-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/build_stylized_zombies_bl281.py        |  640 ++++--
 docs/MASTER_GDD.md                                 |    1 +
 docs/project-state.json                            |   30 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    2 +-
 .../StylizedZombies/Props/prop_brutee_vest.fbx     |    4 +-
 .../StylizedZombies/Props/prop_squirts_bonnet.fbx  |    4 +-
 .../StylizedZombies/Props/prop_squirts_diaper.fbx  |    2 +-
 .../Props/prop_tracksuit_headband.fbx              |    2 +-
 .../Props/prop_watercooler_manbun.fbx              |    2 +-
 .../StylizedZombies/Props/prop_watercooler_tie.fbx |    2 +-
 .../Models/StylizedZombies/zom_stylized_brutee.fbx |    4 +-
 .../Models/StylizedZombies/zom_stylized_pinata.fbx |    4 +-
 .../StylizedZombies/zom_stylized_squirts.fbx       |    2 +-
 .../StylizedZombies/zom_stylized_tracksuit.fbx     |    2 +-
 .../StylizedZombies/zom_stylized_watercooler.fbx   |    2 +-
 .../Editor/StylizedZombiePrefabRebuilder.cs        |  159 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 2114 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 1968 +++++++++---------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab | 1790 ++++++++---------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1854 ++++++++---------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      | 1968 +++++++++---------
 21 files changed, 5496 insertions(+), 5060 deletions(-)
```

### `33375f7` -- BL-283: Subagent artist 0-10 scrutiny, cartoon-anatomy polish & critique sync (v0.9.283)
- **Commit SHA:** `33375f7835063c28541a36294f029a2bf5e94886`
- **Timestamp:** `2026-12-31T08:24:38-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .gitignore                                         |     3 +-
 art/scripts/build_stylized_zombies_bl281.py        |  1755 +-
 .../generate_stylized_zombie_textures_bl281.py     |    64 +-
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            | 20018 +++++++++----------
 scripts/sync-gemini-spec.ps1                       |     6 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |     4 +-
 .../StylizedZombies/Props/prop_brutee_vest.fbx     |     4 +-
 .../StylizedZombies/Props/prop_squirts_bonnet.fbx  |     4 +-
 .../StylizedZombies/Props/prop_squirts_diaper.fbx  |     4 +-
 .../Props/prop_tracksuit_headband.fbx              |     4 +-
 .../Props/prop_watercooler_manbun.fbx              |     4 +-
 .../StylizedZombies/Props/prop_watercooler_tie.fbx |     4 +-
 .../Models/StylizedZombies/zom_stylized_brutee.fbx |     4 +-
 .../Models/StylizedZombies/zom_stylized_pinata.fbx |     4 +-
 .../StylizedZombies/zom_stylized_squirts.fbx       |     4 +-
 .../StylizedZombies/zom_stylized_tracksuit.fbx     |     4 +-
 .../StylizedZombies/zom_stylized_watercooler.fbx   |     4 +-
 .../tex_stylized_squirts_albedo.png                |     4 +-
 .../tex_stylized_watercooler_albedo.png            |     4 +-
 .../tex_stylized_zombie_props_albedo.png           |     4 +-
 .../Editor/StylizedZombiePrefabRebuilder.cs        |    50 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |  1970 +-
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  1760 +-
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  1936 +-
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |  1764 +-
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  1818 +-
 27 files changed, 15766 insertions(+), 15439 deletions(-)
```

### `d3b8f4d` -- BL-282: Strip baked hat, seal bare crania & sculpt 5 anatomical zombie silhouettes (v0.9.282)
- **Commit SHA:** `d3b8f4d60280de36e8030003ea7d7fd9212072e4`
- **Timestamp:** `2026-12-31T08:04:21-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/build_stylized_zombies_bl281.py        |  1908 +-
 docs/MASTER_GDD.md                                 |     1 +
 docs/project-state.json                            | 19993 ++++++++++---------
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |     4 +-
 .../StylizedZombies/Props/prop_brutee_vest.fbx     |     2 +-
 .../StylizedZombies/Props/prop_squirts_bonnet.fbx  |     4 +-
 .../StylizedZombies/Props/prop_squirts_diaper.fbx  |     4 +-
 .../Props/prop_tracksuit_headband.fbx              |     4 +-
 .../Props/prop_watercooler_manbun.fbx              |     4 +-
 .../StylizedZombies/Props/prop_watercooler_tie.fbx |     4 +-
 .../Models/StylizedZombies/zom_stylized_brutee.fbx |     4 +-
 .../Models/StylizedZombies/zom_stylized_pinata.fbx |     4 +-
 .../StylizedZombies/zom_stylized_squirts.fbx       |     3 +
 .../StylizedZombies/zom_stylized_squirts.fbx.meta  |   111 +
 .../StylizedZombies/zom_stylized_tracksuit.fbx     |     3 +
 .../zom_stylized_tracksuit.fbx.meta                |   111 +
 .../StylizedZombies/zom_stylized_watercooler.fbx   |     3 +
 .../zom_stylized_watercooler.fbx.meta              |   111 +
 .../Editor/StylizedZombiePrefabRebuilder.cs        |   286 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |  2036 +-
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  1802 +-
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  1932 +-
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |  1792 +-
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  1972 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |    57 +-
 25 files changed, 17072 insertions(+), 15083 deletions(-)
```

### `61597aa` -- BL-281: Stylized Zombie 5-archetype Humanoid mesh, UV-masked textures, conformal props & Direct3D12 QA (v0.9.281)
- **Commit SHA:** `61597aa723a97dc36d93344400f2aa182fa3b57a`
- **Timestamp:** `2026-12-30T22:46:56-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 art/scripts/build_stylized_zombies_bl281.py        |  806 ++++++
 .../generate_stylized_zombie_textures_bl281.py     |  441 +++
 docs/MASTER_GDD.md                                 |    1 +
 docs/project-state.json                            |   10 +-
 .../_Project/Art/Materials/StylizedZombies.meta    |    8 +
 .../StylizedZombies/Mat_Stylized_Brutee.mat        |   95 +
 .../StylizedZombies/Mat_Stylized_Brutee.mat.meta   |    8 +
 .../StylizedZombies/Mat_Stylized_Pinata.mat        |   95 +
 .../StylizedZombies/Mat_Stylized_Pinata.mat.meta   |    8 +
 .../Mat_Stylized_PinataPartyHat.mat                |   95 +
 .../Mat_Stylized_PinataPartyHat.mat.meta           |    8 +
 .../StylizedZombies/Mat_Stylized_Squirts.mat       |   95 +
 .../StylizedZombies/Mat_Stylized_Squirts.mat.meta  |    8 +
 .../StylizedZombies/Mat_Stylized_Tracksuit.mat     |   95 +
 .../Mat_Stylized_Tracksuit.mat.meta                |    8 +
 .../StylizedZombies/Mat_Stylized_Watercooler.mat   |   95 +
 .../Mat_Stylized_Watercooler.mat.meta              |    8 +
 .../StylizedZombies/Mat_Stylized_ZombieProps.mat   |   95 +
 .../Mat_Stylized_ZombieProps.mat.meta              |    8 +
 .../_Project/Art/Models/StylizedZombies.meta       |    8 +
 .../_Project/Art/Models/StylizedZombies/Props.meta |    8 +
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    3 +
 .../Props/prop_brutee_hardhat.fbx.meta             |  111 +
 .../StylizedZombies/Props/prop_brutee_vest.fbx     |    3 +
 .../Props/prop_brutee_vest.fbx.meta                |  111 +
 .../StylizedZombies/Props/prop_squirts_bonnet.fbx  |    3 +
 .../Props/prop_squirts_bonnet.fbx.meta             |  111 +
 .../StylizedZombies/Props/prop_squirts_diaper.fbx  |    3 +
 .../Props/prop_squirts_diaper.fbx.meta             |  111 +
 .../Props/prop_tracksuit_headband.fbx              |    3 +
 .../Props/prop_tracksuit_headband.fbx.meta         |  111 +
 .../Props/prop_watercooler_manbun.fbx              |    3 +
 .../Props/prop_watercooler_manbun.fbx.meta         |  111 +
 .../StylizedZombies/Props/prop_watercooler_tie.fbx |    3 +
 .../Props/prop_watercooler_tie.fbx.meta            |  111 +
 .../Models/StylizedZombies/zom_stylized_brutee.fbx |    3 +
 .../StylizedZombies/zom_stylized_brutee.fbx.meta   |  111 +
 .../Models/StylizedZombies/zom_stylized_pinata.fbx |    3 +
 .../StylizedZombies/zom_stylized_pinata.fbx.meta   |  111 +
 .../_Project/Art/Textures/StylizedZombies.meta     |    8 +
 .../StylizedZombies/tex_stylized_brutee_albedo.png |    3 +
 .../tex_stylized_brutee_albedo.png.meta            |  130 +
 .../StylizedZombies/tex_stylized_pinata_albedo.png |    3 +
 .../tex_stylized_pinata_albedo.png.meta            |  130 +
 .../tex_stylized_squirts_albedo.png                |    3 +
 .../tex_stylized_squirts_albedo.png.meta           |  130 +
 .../tex_stylized_tracksuit_albedo.png              |    3 +
 .../tex_stylized_tracksuit_albedo.png.meta         |  130 +
 .../tex_stylized_watercooler_albedo.png            |    3 +
 .../tex_stylized_watercooler_albedo.png.meta       |  130 +
 .../tex_stylized_zombie_props_albedo.png           |    3 +
 .../tex_stylized_zombie_props_albedo.png.meta      |  130 +
 ...GroundAccelTurnBoostAndHitStopQAVerification.cs |    2 +-
 .../Editor/StylizedZombiePrefabRebuilder.cs        | 1013 +++++++
 .../Editor/StylizedZombiePrefabRebuilder.cs.meta   |    2 +
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 2935 +++++++++++++++++---
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 2810 +++++++++++++++++--
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab | 2499 ++++++++++++++++-
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 2402 +++++++++++++++-
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      | 2891 +++++++++++++++++--
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |  214 +-
 .../_Project/Scripts/AI/ZombieEyeGazeTracker.cs    |   11 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |  187 +-
 .../ChaosArtifactWatchdog.ZombieKinematics.cs      |    2 +-
 64 files changed, 17714 insertions(+), 1089 deletions(-)
```

### `80ad6d2` -- BL-280: Spec A3 balance sliders, Unity menu cleanup, D3D12 gates & v0.9.280 APK
- **Commit SHA:** `80ad6d225463e87a4eed0d82bf9b6c4ea4a2c425`
- **Timestamp:** `2026-12-30T22:16:24-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |  18 ++--
 dashboard/index.html                               |  10 +--
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |  14 +--
 scripts/start-dashboard.ps1                        |  49 ++++++----
 .../Data/Weapons/WeaponDef_FireExtinguisher.asset  |   6 +-
 .../_Project/Data/Weapons/WeaponDef_Flaregun.asset |   4 +-
 .../_Project/Data/Weapons/WeaponDef_Pistol.asset   |   2 +-
 .../_Project/Data/Weapons/WeaponDef_Shotgun.asset  |   4 +-
 .../_Project/Editor/DashboardTunableWatcher.cs     |  97 +++++++++++++++++---
 .../Editor/GloveSkinningIsolationQAVerification.cs |   2 +-
 .../Editor/HardeningBatchAQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchBQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchCQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchDQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchEQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchFQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchGQAVerification.cs        |   2 +-
 .../HardeningPlaytestBatchPQAVerification.cs       |   2 +-
 .../MT107SurfaceDecalTransparencyQAVerification.cs |   2 +-
 .../MT110QuestLevel0SerializationQAVerification.cs |   4 +-
 ...17FingerLaserAndPinchMagnetismQAVerification.cs |   2 +-
 .../MT122VfxAndBruteeHelmetQAVerification.cs       |  76 ++++++++++++----
 ...hopOwnerCompactKioskAndPhantomQAVerification.cs |   2 +-
 ...eKeyedCareerStatsAndMirrorZoneQAVerification.cs |   2 +-
 ...SelectorAutoGameOverAndVersionQAVerification.cs |   2 +-
 ...mpoundFurnitureAndHeldPushbackQAVerification.cs |   2 +-
 ...erNailGunErgonomicsAndBeltGearQAVerification.cs | 100 +++++++++++++--------
 .../MT166PureMRSceneAndLocomotionQAVerification.cs |  48 ++++++++--
 .../MT16NetworkedWaveAndCombatVerification.cs      |   2 +-
 .../Editor/MT17ShopAndGrabOwnershipVerification.cs |   2 +-
 ...PushbackAndExtinguisherRespawnQAVerification.cs |   2 +-
 ...egeticAmmoWristSOSAndCoinDropsQAVerification.cs |   2 +-
 ...ltModeNormalMapsTangentsAndRimQAVerification.cs |   2 +-
 ...irrorAlignedShopAndLobbyBudgetQAVerification.cs |   2 +-
 ...enuHandTrackingAndPoseFallbackQAVerification.cs |   2 +-
 .../Editor/MT18BonusObjectivesVerification.cs      |   2 +-
 ...VoidVisibilityAndPalmAlignmentQAVerification.cs |   2 +-
 ...ResetBeltReattachAndDropBeaconQAVerification.cs |   2 +-
 ...luderCompactCrestAndFloorVistaQAVerification.cs |   2 +-
 ...tMeshUITextControlsAndMainMenuQAVerification.cs |   2 +-
 .../MT19SpatialAudioAndOcclusionVerification.cs    |   2 +-
 .../_Project/Editor/MT20FoleySfxVerification.cs    |   2 +-
 ...alIPPurgeAndPlainspeakTunablesQAVerification.cs |  17 ++--
 ...GroundAccelTurnBoostAndHitStopQAVerification.cs |  96 ++++++++++++--------
 .../Editor/MT21LobbyFireDevRoomVerification.cs     |   2 +-
 ...ughAndUnalignedJoinerCleanGateQAVerification.cs |   2 +-
 ...tIncrementalQuestBuildPipelineQAVerification.cs |   2 +-
 .../MT22ObjectPoolingAndLightCapVerification.cs    |   2 +-
 ...oopLimpCrawlAndChaosKinematicsQAVerification.cs |  49 +++++++++-
 ...1PistolGripAndSubMeshIsolationQAVerification.cs |  47 ++++++++--
 ...loorGearAndSoloPlayNonBlockingQAVerification.cs |   2 +-
 .../Editor/MT23ArchitectureAndPerformanceGuard.cs  |   2 +-
 ...5SinglePodLobbyUIDeduplicationQAVerification.cs |   2 +-
 .../MT39FurnitureMasterAtlasQAVerification.cs      |   2 +-
 .../MT40ModularTablesAndChairQAVerification.cs     |   2 +-
 .../MT41ModularStorageAndBedQAVerification.cs      |   2 +-
 .../MT42ModularUpholsteredSeatingQAVerification.cs |   2 +-
 .../MT43ModularFurnitureBreakQAVerification.cs     |   2 +-
 ...MT44CleanupAndSecondarySystemsQAVerification.cs |   2 +-
 .../MT45MusicManagerAndPlaylistVerification.cs     |   2 +-
 .../MT46VIPRadioTunerAndLobbyAudioVerification.cs  |   2 +-
 .../MT47ShopAndGameOverVIPRadioVerification.cs     |   2 +-
 .../MT52FlushBarricadeNailsQAVerification.cs       |   2 +-
 .../MT54HolsterBackAlignmentQAVerification.cs      |   2 +-
 .../MT56StarterFurnitureStagingQAVerification.cs   |   2 +-
 ...MT58GameOverBoardWallClearanceQAVerification.cs |   2 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       |   2 +-
 .../MT63LobbyHideAndOccludedTextQAVerification.cs  |   2 +-
 ...4GloveBoundsAndBeltHoverPolishQAVerification.cs |   2 +-
 ...MRHazardBoxAndVisibleRadioTuneQAVerification.cs |   2 +-
 ...ConicalPinesAndTitleCardPolishQAVerification.cs |   2 +-
 ...7IllustratedTitleCardAndRopeMRQAVerification.cs |   2 +-
 .../MT69CustomComicHorrorFontsQAVerification.cs    |   2 +-
 .../MT73MRHolographicHazardTunnelQAVerification.cs |   2 +-
 ...sistentPlayerIdentityAndWalletQAVerification.cs |   2 +-
 .../Editor/MT88DarkOakPlankFramesQAVerification.cs |   2 +-
 ...LobbyLeaderboardBruteeAndCoinsQAVerification.cs |   2 +-
 .../MT90SquirtsWalkAnimationQAVerification.cs      |   2 +-
 ...T92MatchTelemetryAndHighlightsQAVerification.cs |   2 +-
 .../MT96MRMultiRoomWallOcclusionQAVerification.cs  |   2 +-
 ...97MRMultiRoomHallwayNavigationQAVerification.cs |   2 +-
 .../Editor/TitleCardAndRebrandQAVerification.cs    |   2 +-
 .../Editor/WeaponDefinitionAssetGenerator.cs       |  24 ++---
 .../Scripts/AI/ZombiePhysicalHitController.cs      |   1 +
 .../Scripts/Gameplay/DualModeVFXManager.cs         |   5 +-
 .../ChaosArtifactWatchdog.ZombieKinematics.cs      |  16 +++-
 87 files changed, 560 insertions(+), 258 deletions(-)
```

### `cce65b9` -- BL-279: Limb red flash, 0.2s jerk freeze, prone crawler, Brutee helmet/Berserk & Squirts hops (v0.9.279)
- **Commit SHA:** `cce65b96c983335df5f13e11406e9d98eb5631dc`
- **Timestamp:** `2026-12-30T21:49:32-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 191 ++++-
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |  69 +-
 .../_Project/Editor/DashboardTunableWatcher.cs     |  55 +-
 .../Scripts/AI/ZombieBreachAndLimbAI.Navigation.cs | 242 ++++++-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   | 275 ++++++--
 unity/Assets/_Project/Scripts/AI/ZombieHitZone.cs  |   8 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      | 783 ++++++++++++++++++---
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |   9 +-
 .../_Project/Scripts/Audio/ComicAudioManager.cs    |  73 +-
 .../_Project/Scripts/Core/GameTunablesConfig.cs    |  27 +-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |   8 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |  36 +-
 13 files changed, 1577 insertions(+), 200 deletions(-)
```

### `22d588e` -- BL-277: Live Solo scan priority, phantom occluder purge, frame hits & 60s nail/decal expiry
- **Commit SHA:** `22d588ef15e99e9408ba82af087a07ed329f50d7`
- **Timestamp:** `2026-12-30T21:16:47-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |   3 +-
 .../_Project/Scripts/Gameplay/NailVisualPool.cs    |  77 +++++-
 .../Gameplay/SessionLaunchGateController.cs        | 306 ++++++++++++++++++---
 .../Scripts/Gameplay/SurfaceDecalManager.cs        | 110 ++++++--
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |  53 +++-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |  90 +++++-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |  13 +-
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  |  31 ++-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |   2 +
 10 files changed, 607 insertions(+), 79 deletions(-)
```

### `914fdc7` -- BL-278: Quest 3S hip belt overhaul, 4 weapon grips, [GRIP] tuner & extinguisher VFX (v0.9.278)
- **Commit SHA:** `914fdc7a979d5f447346ea651d0fc42bec5eb131`
- **Timestamp:** `2026-12-30T21:11:53-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |  31 ++-
 .../QuestPerformanceProfilerHUD.FlightRecorder.cs  |   5 +
 .../Scripts/Gameplay/FireExtinguisherTool.cs       |  48 +++-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  36 ++-
 ...MainGameplayMatchController.MRDevWristTablet.cs | 233 ++++++++++++++++--
 .../_Project/Scripts/Gameplay/PlayerFireStatus.cs  |   9 +-
 .../Scripts/Gameplay/PlayerProfilePersistence.cs   |   5 +-
 .../Scripts/Gameplay/Weapons/VRHolsterableItem.cs  |  92 ++++++-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |  21 +-
 .../Scripts/Gameplay/Weapons/WeaponDefinitionSO.cs |  16 +-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |  20 +-
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |  27 ++-
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     | 269 ++++++++++++++++++---
 .../_Project/Scripts/XR/VRWeaponGripProfile.cs     | 231 +++++++++++++++++-
 unity/ProjectSettings/TagManager.asset             |   2 +-
 16 files changed, 933 insertions(+), 113 deletions(-)
```

