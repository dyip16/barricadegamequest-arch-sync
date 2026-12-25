# BarricadeGameQuest — Rolling Commit & QA Gate Feed

- **Generated:** `2026-12-25T12:43:09-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `b908ab110e40b9aaa72d7a86789e07bcbd695d95`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
```

## Last 20 Commits (Newest First)

### `b908ab1` — feat(MT-186): smooth outlines, starburst muzzle, caustics, hit-flash, 5/5 limb mats, Resources cracks, 2x MSAA & v0.9.132 APK
- **Commit SHA:** `b908ab110e40b9aaa72d7a86789e07bcbd695d95`
- **Timestamp:** `2026-12-25T12:43:05-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/chaos-catalog.json                            |   2 +-
 docs/project-state.json                            |  24 +-
 unity/Assets/Settings/Mobile_RPAsset.asset         |   8 +-
 .../Editor/ChaosCombatPhysicsAndWaveScenarios.cs   |   3 +-
 .../MT172PureMRFullRegressionQAVerification.cs     |  27 +-
 ...MT186VisualPolishAndReleaseAPKQAVerification.cs | 281 +++++++++++++++++++++
 ...VisualPolishAndReleaseAPKQAVerification.cs.meta |   2 +
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |   2 +-
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |   2 +-
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |   2 +-
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |   2 +-
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |   2 +-
 unity/Assets/_Project/Resources/VFX.meta           |   8 +
 .../_Project/Resources/VFX/PlankCrackStage_1.png   |   3 +
 .../Resources/VFX/PlankCrackStage_1.png.meta       | 130 ++++++++++
 .../_Project/Resources/VFX/PlankCrackStage_2.png   |   3 +
 .../Resources/VFX/PlankCrackStage_2.png.meta       | 130 ++++++++++
 .../_Project/Resources/VFX/PlankCrackStage_3.png   |   3 +
 .../Resources/VFX/PlankCrackStage_3.png.meta       | 130 ++++++++++
 .../Scripts/AI/ZombiePhysicalHitController.cs      |  65 +++++
 .../Scripts/Gameplay/WoodDamageCrackVisualizer.cs  |  49 ++--
 .../_Project/Scripts/XR/VRWeaponRecoilSpring.cs    | 131 +++++++++-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |  43 +++-
 unity/ProjectSettings/ProjectSettings.asset        |   2 +-
 24 files changed, 983 insertions(+), 71 deletions(-)
```

### `60c18a0` — feat(MT-185): unify Gravity-Glove/UI aim ray, lock mid-wave B/Y, shop auto-holster, plank nail halos & unstripped belt mesh
- **Commit SHA:** `60c18a08c7ac5caeab9ee9dea950931f41566029`
- **Timestamp:** `2026-12-25T12:26:22-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  17 +-
 ...iedLaserShopHolsterAndNailHaloQAVerification.cs | 272 +++++++++++++++++++
 ...serShopHolsterAndNailHaloQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |  29 +++
 .../Scripts/XR/DevRoomVRPointerInteractor.cs       |   7 +-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  | 288 +++++++++++++++++++--
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     | 140 ++++++++--
 7 files changed, 707 insertions(+), 48 deletions(-)
```

### `90f191a` — feat(MT-184): upright off-axis planar mirror frustum, roomOriginRoot shop alignment, batched Lobby cabinets & 1.10m WindowSafetyZone gate
- **Commit SHA:** `90f191a5aa52531f5b3befca963225bc3f918350`
- **Timestamp:** `2026-12-25T12:19:07-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  17 +-
 ...irrorAlignedShopAndLobbyBudgetQAVerification.cs | 295 +++++++++++++++++++++
 ...AlignedShopAndLobbyBudgetQAVerification.cs.meta |   2 +
 .../Gameplay/LobbyInteractivePanelsController.cs   |  81 ++++++
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  | 125 ++++++++-
 .../Scripts/XR/LobbyMirrorCalibrationStation.cs    | 128 +++++++--
 .../Assets/_Project/Scripts/XR/WindowSafetyZone.cs |  75 +++++-
 7 files changed, 675 insertions(+), 48 deletions(-)
```

### `645cca2` — feat(MT-183): activate default Mode 0/1 hero normal+grunge maps, portal tangents, CabinTimber (1,1) UVs & RimStrength migration
- **Commit SHA:** `645cca25b06e3689b1d2015323dcdaaa52cd53dc`
- **Timestamp:** `2026-12-25T12:12:14-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  13 +-
 .../_Project/Art/Materials/Armchair_Crimson.mat    |  39 ++-
 .../Art/Materials/Armchair_DarkCrimson.mat         |  39 ++-
 .../_Project/Art/Materials/Armchair_GoldButton.mat |  39 ++-
 .../_Project/Art/Materials/Armchair_Wood.mat       |  39 ++-
 .../_Project/Art/Materials/Axe_DarkSteel.mat       |  39 ++-
 .../Assets/_Project/Art/Materials/Axe_FireRed.mat  |  39 ++-
 .../_Project/Art/Materials/Axe_HickoryWood.mat     |  39 ++-
 .../_Project/Art/Materials/Axe_PolishedEdge.mat    |  39 ++-
 .../_Project/Art/Materials/Axe_RubberGrip.mat      |  39 ++-
 .../Assets/_Project/Art/Materials/Bat_AshWood.mat  |  39 ++-
 .../_Project/Art/Materials/Bat_CharredWood.mat     |  39 ++-
 .../Assets/_Project/Art/Materials/Bat_GripTape.mat |  39 ++-
 .../Assets/_Project/Art/Materials/Bat_IronBand.mat |  39 ++-
 .../_Project/Art/Materials/Bat_RedStripe.mat       |  39 ++-
 .../_Project/Art/Materials/Bat_SpikeSteel.mat      |  39 ++-
 .../_Project/Art/Materials/Bed_BrassFinial.mat     |  39 ++-
 .../Assets/_Project/Art/Materials/Bed_DarkTrim.mat |  39 ++-
 .../_Project/Art/Materials/Bed_MattressCream.mat   |  39 ++-
 .../_Project/Art/Materials/Bed_PillowBlue.mat      |  39 ++-
 .../Assets/_Project/Art/Materials/Bed_QuiltRed.mat |  39 ++-
 .../Assets/_Project/Art/Materials/Bed_WarmOak.mat  |  39 ++-
 .../_Project/Art/Materials/Bloat_LimeSkin.mat      |  39 ++-
 .../_Project/Art/Materials/Bloat_NeonSlime.mat     |  39 ++-
 .../_Project/Art/Materials/Bloat_PinataCyan.mat    |  39 ++-
 .../_Project/Art/Materials/Bloat_PinataMagenta.mat |  39 ++-
 .../_Project/Art/Materials/Bloat_PinataYellow.mat  |  39 ++-
 .../Assets/_Project/Art/Materials/Bloat_Pupil.mat  |  39 ++-
 .../_Project/Art/Materials/Bloat_PurpleShorts.mat  |  39 ++-
 .../_Project/Art/Materials/Bloat_SwirlEye.mat      |  39 ++-
 .../_Project/Art/Materials/Brute_AngryEye.mat      |  39 ++-
 .../_Project/Art/Materials/Brute_DarkSkin.mat      |  39 ++-
 .../_Project/Art/Materials/Brute_DenimOveralls.mat |  39 ++-
 .../_Project/Art/Materials/Brute_HardHatYellow.mat |  39 ++-
 .../_Project/Art/Materials/Brute_HiVisOrange.mat   |  39 ++-
 .../_Project/Art/Materials/Brute_OliveSkin.mat     |  39 ++-
 .../_Project/Art/Materials/Brute_ReflectStripe.mat |  39 ++-
 .../_Project/Art/Materials/Brute_WorkBoots.mat     |  39 ++-
 .../_Project/Art/Materials/Brute_WrenchSteel.mat   |  39 ++-
 .../Art/Materials/Cabin/mat_cabin_ceiling_wood.mat |  19 +-
 .../Art/Materials/Cabin/mat_cabin_floor_planks.mat |  19 +-
 .../Art/Materials/Cabin/mat_cabin_stone.mat        |  17 +-
 .../Art/Materials/Cabin/mat_cabin_trim_wood.mat    |  11 +-
 .../Art/Materials/Cabin/mat_cabin_wall_logs.mat    |  19 +-
 .../Materials/Cabin/mat_cabin_wall_logs_dark.mat   |  11 +-
 .../Art/Materials/Cabin/mat_cabin_wrought_iron.mat |  17 +-
 .../Art/Materials/Cabin/mat_vfx_flame_outer.mat    |  17 +-
 .../_Project/Art/Materials/Chair_DarkWood.mat      |  39 ++-
 .../_Project/Art/Materials/Chair_GoldButton.mat    |  39 ++-
 unity/Assets/_Project/Art/Materials/Chair_Pine.mat |  39 ++-
 .../_Project/Art/Materials/Chair_RedFabric.mat     |  39 ++-
 .../_Project/Art/Materials/Charm_DiceRed.mat       |  39 ++-
 .../_Project/Art/Materials/Charm_DiceWhite.mat     |  39 ++-
 .../_Project/Art/Materials/Charm_GlowEye.mat       |  39 ++-
 unity/Assets/_Project/Art/Materials/Charm_Gold.mat |  39 ++-
 .../_Project/Art/Materials/Charm_RingSteel.mat     |  39 ++-
 .../_Project/Art/Materials/Charm_SkullBone.mat     |  39 ++-
 .../_Project/Art/Materials/Cosmetic_BlackFrame.mat |  39 ++-
 .../_Project/Art/Materials/Cosmetic_ConeBase.mat   |  39 ++-
 .../_Project/Art/Materials/Cosmetic_ConeOrange.mat |  39 ++-
 .../Art/Materials/Cosmetic_ConeReflect.mat         |  39 ++-
 .../_Project/Art/Materials/Cosmetic_FunnyNose.mat  |  39 ++-
 .../_Project/Art/Materials/Cosmetic_GlassLens.mat  |  39 ++-
 .../_Project/Art/Materials/Cosmetic_Mustache.mat   |  39 ++-
 .../_Project/Art/Materials/Cosmetic_PartyCyan.mat  |  39 ++-
 .../Art/Materials/Cosmetic_PartyMagenta.mat        |  39 ++-
 .../Art/Materials/Cosmetic_PartyYellow.mat         |  39 ++-
 .../Art/Materials/Cosmetic_PirateBlack.mat         |  39 ++-
 .../_Project/Art/Materials/Cosmetic_PirateGold.mat |  39 ++-
 .../_Project/Art/Materials/Cosmetic_PirateRed.mat  |  39 ++-
 .../_Project/Art/Materials/Cosmetic_SkullWhite.mat |  39 ++-
 .../_Project/Art/Materials/Cosmetic_WatchFace.mat  |  39 ++-
 .../_Project/Art/Materials/Cosmetic_WatchGold.mat  |  39 ++-
 .../_Project/Art/Materials/Cosmetic_WatchHands.mat |  39 ++-
 .../_Project/Art/Materials/Cosmetic_WatchStrap.mat |  39 ++-
 .../_Project/Art/Materials/Crate_FrameWood.mat     |  39 ++-
 .../_Project/Art/Materials/Crate_IronCorner.mat    |  39 ++-
 .../_Project/Art/Materials/Crate_PineWood.mat      |  39 ++-
 .../_Project/Art/Materials/Crate_StencilDark.mat   |  39 ++-
 .../_Project/Art/Materials/Crate_StencilYellow.mat |  39 ++-
 .../_Project/Art/Materials/Damaged_Bloat_Limb.mat  |  41 ++-
 .../_Project/Art/Materials/Damaged_Brute_Limb.mat  |  41 ++-
 .../_Project/Art/Materials/Damaged_Mini_Limb.mat   |  41 ++-
 .../Art/Materials/Damaged_Screamer_Limb.mat        |  41 ++-
 .../Art/Materials/Damaged_Shambler_Limb.mat        |  41 ++-
 .../_Project/Art/Materials/Dining_DarkWood.mat     |  39 ++-
 .../_Project/Art/Materials/Dining_IronStrap.mat    |  39 ++-
 .../_Project/Art/Materials/Dining_Walnut.mat       |  39 ++-
 .../_Project/Art/Materials/Dining_WarmOak.mat      |  39 ++-
 .../_Project/Art/Materials/Dresser_BrassKnob.mat   |  39 ++-
 .../_Project/Art/Materials/Dresser_DrawerWood.mat  |  39 ++-
 .../_Project/Art/Materials/Dresser_IronStrap.mat   |  39 ++-
 .../_Project/Art/Materials/Dresser_Mahogany.mat    |  39 ++-
 .../Environment/MAT_Cellar_Cinderblock_CMU.mat     |   7 +-
 .../Environment/MAT_Cellar_Damp_Concrete.mat       |  61 +++-
 .../MAT_Cellar_Dark_Joists_Subfloor.mat            |  61 +++-
 .../Environment/MAT_Cellar_Rough_Concrete.mat      |   7 +-
 .../Environment/MAT_Exterior_Damp_Gravel.mat       |  61 +++-
 .../Environment/MAT_Forest_Dirt_PineNeedles.mat    |  61 +++-
 .../Environment/MAT_House_Ceiling_Plaster.mat      |  61 +++-
 .../Environment/MAT_House_Drywall_Plaster.mat      |   7 +-
 .../Environment/MAT_House_Hardwood_Planks.mat      |   7 +-
 .../Environment/MAT_House_Wood_Molding.mat         |  61 +++-
 .../Environment/MAT_House_Woven_AreaRug.mat        |  61 +++-
 .../Environment/MAT_Industrial_Corrugated_Roof.mat |  61 +++-
 .../Environment/MAT_Industrial_Cracked_Asphalt.mat |  61 +++-
 .../Environment/MAT_Industrial_Dark_Steel.mat      |   7 +-
 .../Environment/MAT_Industrial_Weathered_Brick.mat |   7 +-
 .../MAT_Industrial_Weathered_Concrete.mat          |  61 +++-
 .../Environment/MAT_Suburban_Night_Grass.mat       |  61 +++-
 .../Art/Materials/Extinguisher_BrassValve.mat      |  39 ++-
 .../Art/Materials/Extinguisher_FireRed.mat         |  39 ++-
 .../Art/Materials/Extinguisher_GaugeGreen.mat      |  39 ++-
 .../Art/Materials/Extinguisher_HoseBlack.mat       |  39 ++-
 .../Art/Materials/Extinguisher_LabelWhite.mat      |  39 ++-
 .../Art/Materials/Extinguisher_SafetyPin.mat       |  39 ++-
 .../_Project/Art/Materials/FX_FlameOrangeMid.mat   |  39 ++-
 .../_Project/Art/Materials/FX_FlameRedTip.mat      |  39 ++-
 .../_Project/Art/Materials/FX_FlameYellowCore.mat  |  39 ++-
 .../Assets/_Project/Art/Materials/Flare_Brass.mat  |  39 ++-
 .../_Project/Art/Materials/Flare_DarkMetal.mat     |  39 ++-
 .../_Project/Art/Materials/Flare_GripRubber.mat    |  39 ++-
 .../_Project/Art/Materials/Flare_SafetyOrange.mat  |  39 ++-
 .../_Project/Art/Materials/Flare_ShellRed.mat      |  39 ++-
 .../_Project/Art/Materials/Flare_WarningYellow.mat |  39 ++-
 .../_Project/Art/Materials/Flashlight_Black.mat    |  39 ++-
 .../_Project/Art/Materials/Flashlight_Chrome.mat   |  39 ++-
 .../_Project/Art/Materials/Flashlight_GlowLens.mat |  39 ++-
 .../Art/Materials/Flashlight_RedSwitch.mat         |  39 ++-
 .../_Project/Art/Materials/Flashlight_Yellow.mat   |  39 ++-
 .../_Project/Art/Materials/Fusebox_BreakerRed.mat  |  39 ++-
 .../_Project/Art/Materials/Fusebox_Copper.mat      |  39 ++-
 .../Art/Materials/Fusebox_DarkInterior.mat         |  39 ++-
 .../Art/Materials/Fusebox_HazardYellow.mat         |  39 ++-
 .../_Project/Art/Materials/Fusebox_NeonGreen.mat   |  39 ++-
 .../_Project/Art/Materials/Fusebox_SteelGrey.mat   |  39 ++-
 .../_Project/Art/Materials/Glove_Hazard_Accent.mat |  39 ++-
 .../_Project/Art/Materials/Glove_Hazard_Base.mat   |  39 ++-
 .../Art/Materials/Glove_Hazard_Knuckle.mat         |  39 ++-
 .../Art/Materials/Glove_Tactical_Accent.mat        |  39 ++-
 .../_Project/Art/Materials/Glove_Tactical_Base.mat |  39 ++-
 .../Art/Materials/Glove_Tactical_Knuckle.mat       |  39 ++-
 .../_Project/Art/Materials/Index_AccentCyan.mat    |  23 +-
 .../_Project/Art/Materials/Index_ButtonGold.mat    |  23 +-
 .../_Project/Art/Materials/Index_MatteCharcoal.mat |  23 +-
 .../_Project/Art/Materials/Index_SensorBow.mat     |  23 +-
 .../_Project/Art/Materials/Index_TriggerOrange.mat |  23 +-
 .../_Project/Art/Materials/Loveseat_DarkTeal.mat   |  39 ++-
 .../_Project/Art/Materials/Loveseat_GoldButton.mat |  39 ++-
 .../_Project/Art/Materials/Loveseat_TealFabric.mat |  39 ++-
 .../_Project/Art/Materials/Loveseat_Wood.mat       |  39 ++-
 .../Materials/MAT_Cellar_Cinderblock_CMU.001.mat   |  26 +-
 .../Art/Materials/MAT_Cellar_Damp_Concrete.001.mat |  26 +-
 .../MAT_Cellar_Dark_Joists_Subfloor.001.mat        |  26 +-
 .../Materials/MAT_Cellar_Rough_Concrete.001.mat    |  26 +-
 .../Art/Materials/MAT_Cellar_Rough_Concrete.mat    |  26 +-
 .../Art/Materials/MAT_Exterior_Damp_Gravel.001.mat |  26 +-
 .../Materials/MAT_Forest_Dirt_PineNeedles.001.mat  |  26 +-
 .../Materials/MAT_House_Ceiling_Plaster.001.mat    |  26 +-
 .../Materials/MAT_House_Drywall_Plaster.001.mat    |  26 +-
 .../Materials/MAT_House_Hardwood_Planks.001.mat    |  26 +-
 .../Art/Materials/MAT_House_Wood_Molding.001.mat   |  26 +-
 .../Art/Materials/MAT_House_Woven_AreaRug.001.mat  |  26 +-
 .../MAT_Industrial_Corrugated_Roof.001.mat         |  26 +-
 .../MAT_Industrial_Cracked_Asphalt.001.mat         |  26 +-
 .../Materials/MAT_Industrial_Dark_Steel.001.mat    |  26 +-
 .../Art/Materials/MAT_Industrial_Dark_Steel.mat    |  26 +-
 .../MAT_Industrial_Weathered_Brick.001.mat         |  26 +-
 .../MAT_Industrial_Weathered_Concrete.001.mat      |  26 +-
 .../Art/Materials/MAT_Suburban_Night_Grass.001.mat |  26 +-
 .../Art/Materials/Mat_Burnout_Smoke_Black.mat      |  39 ++-
 .../_Project/Art/Materials/Mat_CabinPine_Bark.mat  |  23 +-
 .../Art/Materials/Mat_CabinPine_Foliage.mat        |  17 +-
 .../Materials/Mat_Cos_cosmetic_funny_glasses.mat   |  43 ++-
 .../Art/Materials/Mat_Cos_cosmetic_party_hat.mat   |  43 ++-
 .../Art/Materials/Mat_Cos_cosmetic_pirate_hat.mat  |  43 ++-
 .../Materials/Mat_Cos_cosmetic_traffic_cone.mat    |  43 ++-
 .../Art/Materials/Mat_Cos_cosmetic_wristwatch.mat  |  43 ++-
 .../Art/Materials/Mat_Cos_player_cat_ears.mat      |  43 ++-
 .../Art/Materials/Mat_Cos_player_crown.mat         |  43 ++-
 .../Art/Materials/Mat_Cos_player_gloves_hazard.mat |  43 ++-
 .../Materials/Mat_Cos_player_gloves_tactical.mat   |  43 ++-
 .../Materials/Mat_Cos_player_toolbelt_tactical.mat |  41 ++-
 .../Art/Materials/Mat_Extinguisher_Smoke_White.mat |  39 ++-
 .../Art/Materials/Mat_Furniture_MasterAtlas.mat    |  23 +-
 .../_Project/Art/Materials/Mat_Prop_popup_shop.mat |  43 ++-
 .../_Project/Art/Materials/Mat_Prop_vip_radio.mat  |  43 ++-
 .../Art/Materials/Mat_TitleCard_BonnetPink.mat     |  23 +-
 .../Art/Materials/Mat_TitleCard_DiaperWhite.mat    |  23 +-
 .../Art/Materials/Mat_TitleCard_EyeWhite.mat       |  23 +-
 .../Art/Materials/Mat_TitleCard_Illustrated.mat    |  17 +-
 .../Art/Materials/Mat_TitleCard_InkDark.mat        |  23 +-
 .../Art/Materials/Mat_TitleCard_RecessDark.mat     |  23 +-
 .../Art/Materials/Mat_TitleCard_RopeWood.mat       |  23 +-
 .../Art/Materials/Mat_TitleCard_SlimeGreen.mat     |  23 +-
 .../Art/Materials/Mat_TitleCard_SquirtsSkin.mat    |  23 +-
 .../Art/Materials/Mat_TitleCard_SquirtsSpot.mat    |  23 +-
 .../Art/Materials/Mat_TitleCard_SteelMetal.mat     |  23 +-
 .../Art/Materials/Mat_TitleCard_WoodDark.mat       |  23 +-
 .../Art/Materials/Mat_TitleCard_WoodWarm.mat       |  23 +-
 .../Art/Materials/Mat_Wep_flare_launcher.mat       |   7 +-
 .../_Project/Art/Materials/Mat_Wep_nail_gun.mat    |  43 ++-
 .../Art/Materials/Mat_Wep_pump_shotgun.mat         |   7 +-
 .../_Project/Art/Materials/Mat_Wep_revolver.mat    |   7 +-
 .../_Project/Art/Materials/Mat_Zom_bloat.mat       |  26 +-
 .../_Project/Art/Materials/Mat_Zom_mini_zombie.mat |  45 ++-
 .../_Project/Art/Materials/Mat_Zom_screamer.mat    |  45 ++-
 .../_Project/Art/Materials/Mat_Zom_shambler.mat    |  45 ++-
 .../_Project/Art/Materials/Mini_DarkGreen.mat      |  39 ++-
 unity/Assets/_Project/Art/Materials/Mini_Pupil.mat |  39 ++-
 .../_Project/Art/Materials/Mini_PurpleHair.mat     |  39 ++-
 .../_Project/Art/Materials/Mini_RedShorts.mat      |  39 ++-
 .../_Project/Art/Materials/Mini_ToxicLime.mat      |  39 ++-
 .../_Project/Art/Materials/Mini_WhiteTeeth.mat     |  39 ++-
 .../_Project/Art/Materials/Mini_YellowEye.mat      |  39 ++-
 .../_Project/Art/Materials/Mount_BracketRed.mat    |  39 ++-
 .../_Project/Art/Materials/Mount_SteelStrap.mat    |  39 ++-
 .../_Project/Art/Materials/NailGun_AccentRed.mat   |  39 ++-
 .../_Project/Art/Materials/NailGun_CopperNails.mat |  39 ++-
 .../_Project/Art/Materials/NailGun_RubberBlack.mat |  39 ++-
 .../Art/Materials/NailGun_SafetyYellow.mat         |  39 ++-
 .../_Project/Art/Materials/NailGun_Steel.mat       |  39 ++-
 .../_Project/Art/Materials/Nail_DarkHead.mat       |  39 ++-
 .../_Project/Art/Materials/Nail_IronSteel.mat      |  39 ++-
 .../_Project/Art/Materials/Plank_IronStrap.mat     |  39 ++-
 unity/Assets/_Project/Art/Materials/Plank_Oak.mat  |  39 ++-
 .../_Project/Art/Materials/Plank_OakTrim.mat       |  39 ++-
 unity/Assets/_Project/Art/Materials/Plank_Pine.mat |  39 ++-
 .../_Project/Art/Materials/Plank_PineGrain.mat     |  39 ++-
 .../Art/Materials/Plank_ReinforcedWood.mat         |  39 ++-
 .../_Project/Art/Materials/Plank_SteelBolt.mat     |  39 ++-
 .../_Project/Art/Materials/Player_CrownGold.mat    |  39 ++-
 .../_Project/Art/Materials/Player_GemEmerald.mat   |  39 ++-
 .../_Project/Art/Materials/Player_GemRuby.mat      |  39 ++-
 .../_Project/Art/Materials/Player_VisorBlack.mat   |  39 ++-
 .../_Project/Art/Materials/Player_VisorCyan.mat    |  39 ++-
 .../_Project/Art/Materials/Player_VisorMagenta.mat |  39 ++-
 .../_Project/Art/Materials/Quest3_AccentCyan.mat   |  23 +-
 .../_Project/Art/Materials/Quest3_ButtonGold.mat   |  23 +-
 .../_Project/Art/Materials/Quest3_FaceBlack.mat    |  23 +-
 .../_Project/Art/Materials/Quest3_ShellWhite.mat   |  23 +-
 .../Art/Materials/Quest3_TriggerOrange.mat         |  23 +-
 .../_Project/Art/Materials/Radio_BeaconRed.mat     |  39 ++-
 .../_Project/Art/Materials/Radio_BrassDial.mat     |  39 ++-
 .../Assets/_Project/Art/Materials/Radio_Chrome.mat |  39 ++-
 .../_Project/Art/Materials/Radio_DarkFrame.mat     |  39 ++-
 .../_Project/Art/Materials/Radio_FreqGreen.mat     |  39 ++-
 .../_Project/Art/Materials/Radio_OliveMetal.mat    |  39 ++-
 .../_Project/Art/Materials/Revolver_Brass.mat      |  39 ++-
 .../_Project/Art/Materials/Revolver_DarkMetal.mat  |  39 ++-
 .../_Project/Art/Materials/Revolver_Mahogany.mat   |  39 ++-
 .../_Project/Art/Materials/Revolver_Steel.mat      |  39 ++-
 .../_Project/Art/Materials/Screamer_DarkTeal.mat   |  39 ++-
 .../_Project/Art/Materials/Screamer_Fangs.mat      |  39 ++-
 .../_Project/Art/Materials/Screamer_MouthDark.mat  |  39 ++-
 .../_Project/Art/Materials/Screamer_NeonOrange.mat |  39 ++-
 .../_Project/Art/Materials/Screamer_PaleMint.mat   |  39 ++-
 .../_Project/Art/Materials/Screamer_RedEye.mat     |  39 ++-
 .../_Project/Art/Materials/Screamer_SpikyHair.mat  |  39 ++-
 .../_Project/Art/Materials/Screamer_TrackBlack.mat |  39 ++-
 .../Art/Materials/Screamer_WhiteStripe.mat         |  39 ++-
 .../_Project/Art/Materials/Shambler_Boots.mat      |  39 ++-
 .../_Project/Art/Materials/Shambler_DarkGreen.mat  |  39 ++-
 .../_Project/Art/Materials/Shambler_GlowEye.mat    |  39 ++-
 .../_Project/Art/Materials/Shambler_Green.mat      |  39 ++-
 .../_Project/Art/Materials/Shambler_Jeans.mat      |  39 ++-
 .../_Project/Art/Materials/Shambler_Pupil.mat      |  39 ++-
 .../Art/Materials/Shambler_PurpleJacket.mat        |  39 ++-
 .../_Project/Art/Materials/Shambler_RedTie.mat     |  39 ++-
 .../_Project/Art/Materials/Shambler_Shirt.mat      |  39 ++-
 .../_Project/Art/Materials/Shambler_Teeth.mat      |  39 ++-
 .../_Project/Art/Materials/Shelf_BackDark.mat      |  39 ++-
 .../_Project/Art/Materials/Shelf_IronBracket.mat   |  39 ++-
 unity/Assets/_Project/Art/Materials/Shelf_Oak.mat  |  39 ++-
 .../_Project/Art/Materials/Shelf_PlankPine.mat     |  39 ++-
 unity/Assets/_Project/Art/Materials/Shop_Cream.mat |  39 ++-
 .../_Project/Art/Materials/Shop_DarkWood.mat       |  39 ++-
 unity/Assets/_Project/Art/Materials/Shop_Gold.mat  |  39 ++-
 unity/Assets/_Project/Art/Materials/Shop_Metal.mat |  39 ++-
 .../_Project/Art/Materials/Shop_NeonGreen.mat      |  39 ++-
 .../Assets/_Project/Art/Materials/Shop_Orange.mat  |  39 ++-
 .../_Project/Art/Materials/Shop_ReadyRed.mat       |  39 ++-
 unity/Assets/_Project/Art/Materials/Shop_Wood.mat  |  39 ++-
 .../_Project/Art/Materials/Shotgun_Brass.mat       |  39 ++-
 .../_Project/Art/Materials/Shotgun_ChromeBolt.mat  |  39 ++-
 .../_Project/Art/Materials/Shotgun_DarkSteel.mat   |  39 ++-
 .../_Project/Art/Materials/Shotgun_Gunmetal.mat    |  39 ++-
 .../_Project/Art/Materials/Shotgun_PumpWood.mat    |  39 ++-
 .../_Project/Art/Materials/Shotgun_ShellRed.mat    |  39 ++-
 .../_Project/Art/Materials/Shotgun_Walnut.mat      |  39 ++-
 .../Art/Materials/Skin_Weapon_CarbonTactical.mat   |  39 ++-
 .../Art/Materials/Skin_Weapon_GoldPlated.mat       |  39 ++-
 .../Art/Materials/Skin_Weapon_HazardOrange.mat     |  39 ++-
 .../Art/Materials/Skin_Weapon_NeonToxic.mat        |  39 ++-
 .../_Project/Art/Materials/Table_DarkOak.mat       |  39 ++-
 .../_Project/Art/Materials/Table_IronBracket.mat   |  39 ++-
 .../_Project/Art/Materials/Table_LightOak.mat      |  39 ++-
 unity/Assets/_Project/Art/Materials/Table_Oak.mat  |  39 ++-
 .../Art/Materials/Toolbelt_BrassBuckle.mat         |  39 ++-
 .../Art/Materials/Toolbelt_HazardYellow.mat        |  39 ++-
 .../_Project/Art/Materials/Toolbelt_Leather.mat    |  39 ++-
 .../Art/Materials/Toolbelt_TacticalGrey.mat        |  39 ++-
 .../_Project/Art/Materials/ZToken_EyeDark.mat      |  39 ++-
 .../Assets/_Project/Art/Materials/ZToken_Gold.mat  |  39 ++-
 .../_Project/Art/Materials/ZToken_GoldRim.mat      |  39 ++-
 .../_Project/Art/Materials/ZToken_NeonGreen.mat    |  39 ++-
 .../_Project/Art/Materials/mat_barricade_nail.mat  |  43 ++-
 .../Art/Materials/mat_brute_anime_heart_eye.mat    |  43 ++-
 .../_Project/Art/Materials/mat_cabin_fireplace.mat |  64 +++-
 .../_Project/Art/Materials/mat_cabin_pine_tree.mat |  64 +++-
 .../Art/Materials/mat_cabin_wall_sconce.mat        |  64 +++-
 .../Art/Materials/mat_charm_golden_nail.mat        |  43 ++-
 .../Art/Materials/mat_charm_lucky_dice.mat         |  43 ++-
 .../Art/Materials/mat_charm_mini_skull.mat         |  43 ++-
 .../_Project/Art/Materials/mat_drop_crate.001.mat  |  31 +-
 .../_Project/Art/Materials/mat_drop_crate.002.mat  |  31 +-
 .../_Project/Art/Materials/mat_drop_crate.003.mat  |  31 +-
 .../_Project/Art/Materials/mat_drop_crate.mat      |  43 ++-
 .../Art/Materials/mat_fire_extinguisher.mat        |   7 +-
 .../_Project/Art/Materials/mat_flashlight.mat      |   7 +-
 .../Assets/_Project/Art/Materials/mat_fusebox.mat  |  43 ++-
 .../Assets/_Project/Art/Materials/mat_nail_gun.mat |   7 +-
 .../_Project/Art/Materials/mat_plank_oak.mat       |   7 +-
 .../_Project/Art/Materials/mat_plank_pine.mat      |   7 +-
 .../Art/Materials/mat_plank_reinforced.mat         |   7 +-
 .../Art/Materials/mat_shambler_eyelids.mat         |  43 ++-
 .../_Project/Art/Materials/mat_wall_mount.mat      |  43 ++-
 .../_Project/Art/Materials/mat_zom_brute_helm.mat  |  45 ++-
 .../Art/Materials/mat_zom_brute_nohelm.mat         |  45 ++-
 .../Art/Materials/mat_zombie_eye_comic.mat         |  43 ++-
 .../Art/Materials/mat_zombie_teeth_comic.mat       |  43 ++-
 .../_Project/Art/Materials/mat_ztoken_coin.mat     |  43 ++-
 .../_Project/Editor/HeroPBRDetailMapBaker.cs       |  83 +++++
 ...ltModeNormalMapsTangentsAndRimQAVerification.cs | 343 +++++++++++++++++++++
 ...eNormalMapsTangentsAndRimQAVerification.cs.meta |   2 +
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  |  33 +-
 .../_Project/Scripts/XR/RoomPortalManager.cs       |  16 +
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |  35 ++-
 338 files changed, 10799 insertions(+), 1716 deletions(-)
```

### `5ee0ce4` — feat(MT-182): diegetic weapon ammo/reload arc, palm-up wrist HUD, downed 3D SOS ring & server zombie Z-coin drops
- **Commit SHA:** `5ee0ce4c481005dbabc5960965d47b3f837168ed`
- **Timestamp:** `2026-12-25T12:07:01-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  15 +-
 ...egeticAmmoWristSOSAndCoinDropsQAVerification.cs | 288 +++++++++++++++++++++
 ...cAmmoWristSOSAndCoinDropsQAVerification.cs.meta |   2 +
 .../Scripts/AI/ZombiePhysicalHitController.cs      |  10 +
 .../Scripts/Gameplay/PlayerHealthAndRevive.cs      | 168 +++++++++++-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   | 146 +++++++++++
 .../_Project/Scripts/XR/CoLocatedPlayerRig.cs      | 162 ++++++++++++
 7 files changed, 784 insertions(+), 7 deletions(-)
```

### `f4d20ab` — feat(MT-181): held-weapon solid-wall barrel pushback, 18 Hz 2H foregrip damping & FireExtinguisherTool 30s respawn wiring
- **Commit SHA:** `f4d20ab0a8255959ab17f9415ef07f682114032f`
- **Timestamp:** `2026-12-25T12:02:20-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  15 +-
 ...PushbackAndExtinguisherRespawnQAVerification.cs | 295 +++++++++++++++++++++
 ...ackAndExtinguisherRespawnQAVerification.cs.meta |   2 +
 .../Scripts/Gameplay/FireExtinguisherTool.cs       |  22 +-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   | 238 ++++++++++++++++-
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |  75 +++++-
 6 files changed, 628 insertions(+), 19 deletions(-)
```

### `d27f057` — feat(ai): MT-180 zero-alloc melee LOS gate, 0.38s interruptible windup, portal throat queue & crawler Y
- **Commit SHA:** `d27f0577b10eabcf98d3fe38500a78ba678162e3`
- **Timestamp:** `2026-12-25T11:55:58-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  15 +-
 ...ZombieMeleeLOSWindupAndCrawlerQAVerification.cs | 290 +++++++++++++++++++++
 ...eMeleeLOSWindupAndCrawlerQAVerification.cs.meta |   2 +
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   | 180 ++++++++++++-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |  82 +++++-
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |  96 +++++++
 6 files changed, 643 insertions(+), 22 deletions(-)
```

### `5c9bff6` — feat(xr): MT-179 4.20m vista canopy, MPB exterior zombie aperture clip & hollow furniture occluders
- **Commit SHA:** `5c9bff6e62da8e0ab27c2db99cc699b4957166be`
- **Timestamp:** `2026-12-25T11:52:21-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  17 +-
 ...ceZombieClipAndHollowOccludersQAVerification.cs | 488 +++++++++++++++++++++
 ...bieClipAndHollowOccludersQAVerification.cs.meta |   2 +
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   | 125 ++++++
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        | 134 +++++-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |  19 +
 .../Scripts/XR/PortalArchitecturalFrameBuilder.cs  |  36 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |  78 ++++
 8 files changed, 856 insertions(+), 43 deletions(-)
```

### `933c9b1` — fix(shaders): MT-178 premultiplied passthrough floor shadow alpha & doorway mist alpha preservation
- **Commit SHA:** `933c9b1cffcf58beb5e12f0de7544d44a20e2bf5`
- **Timestamp:** `2026-12-25T11:44:46-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  15 +-
 ...ssthroughSoftShadowsAndFloorAOQAVerification.cs |  26 +-
 ...8PremultipliedPassthroughAlphaQAVerification.cs | 373 +++++++++++++++++++++
 ...ultipliedPassthroughAlphaQAVerification.cs.meta |   2 +
 .../Shaders/MRPassthroughFloorShadowCatcher.shader |   7 +-
 .../_Project/Shaders/PortalVistaStencilFog.shader  |   2 +-
 6 files changed, 403 insertions(+), 22 deletions(-)
```

### `b0409f4` — chore(qa): MT-177 purge 7 obsolete Cabin/VR QA scripts, scrub Editor MenuItems & wire MT-173..188
- **Commit SHA:** `b0409f44e16c34f896d4f80b936c9ac6de027fa6`
- **Timestamp:** `2026-12-25T11:41:42-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  17 +-
 .../Editor/MT167ValveIndexPurgeQAVerification.cs   |   2 +-
 .../MT171DashboardPureMRCleanupQAVerification.cs   |   2 +-
 .../MT172PureMRFullRegressionQAVerification.cs     |  30 +-
 ...MT177PureMREditorQAMenuCleanupQAVerification.cs | 145 ++++
 ...PureMREditorQAMenuCleanupQAVerification.cs.meta |   2 +
 ...atricalSpotlightAndCabinRevealQAVerification.cs | 302 ---------
 ...alSpotlightAndCabinRevealQAVerification.cs.meta |   2 -
 ...MT37CabinLobbyZombiesAndFramesQAVerification.cs | 518 ---------------
 ...abinLobbyZombiesAndFramesQAVerification.cs.meta |   2 -
 .../MT38VRScreenshotAndReleaseQAVerification.cs    |   2 +-
 .../Editor/MT51ProceduralShadowsQAVerification.cs  | 400 -----------
 .../MT51ProceduralShadowsQAVerification.cs.meta    |   2 -
 .../MT53NailGunGripAlignmentQAVerification.cs      | 263 --------
 .../MT53NailGunGripAlignmentQAVerification.cs.meta |   2 -
 ...obbySpotlightShadowAndBlackoutQAVerification.cs | 326 ---------
 ...potlightShadowAndBlackoutQAVerification.cs.meta |   2 -
 ...PreLobbyThreeKeylightsAndPinesQAVerification.cs | 551 ---------------
 ...bbyThreeKeylightsAndPinesQAVerification.cs.meta |   2 -
 .../MT68OfficialControllerMeshesQAVerification.cs  |   2 +-
 .../_Project/Editor/UnifiedRoadmapFinalQASuite.cs  | 736 ---------------------
 .../Editor/UnifiedRoadmapFinalQASuite.cs.meta      |   2 -
 22 files changed, 190 insertions(+), 3122 deletions(-)
```

### `127be65` — feat(xr): MT-188 6-weapon sight-in v3 grid nudges & repo-root builds/VisualProofs output
- **Commit SHA:** `127be6556f743f4510e6a523fc7c6c42e9ad2d1c`
- **Timestamp:** `2026-12-25T11:38:13-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  13 +-
 .../_Project/Data/Weapons/WeaponDef_Flaregun.asset |   2 +-
 .../_Project/Data/Weapons/WeaponDef_NailGun.asset  |   2 +-
 .../_Project/Data/Weapons/WeaponDef_Pistol.asset   |   2 +-
 ...8PlayerToolbeltsAndWeaponGripsQAVerification.cs |   6 +-
 ...erNailGunErgonomicsAndBeltGearQAVerification.cs |   2 +-
 ...iveAimPalmPoseAndWeaponSightInQAVerification.cs |  18 +-
 .../Editor/WeaponDefinitionAssetGenerator.cs       |  12 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |   6 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         | 172 ++++++++---------
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab | 168 ++++++++---------
 .../Prefabs/Weapons/Weapon_Revolver.prefab         | 142 +++++++-------
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab | 210 ++++++++++-----------
 .../Scripts/Gameplay/Weapons/WeaponDefinitionSO.cs |   8 +-
 14 files changed, 389 insertions(+), 374 deletions(-)
```

### `44ce818` — chore(backlog): seed MT-188 weapon sight-in v3 grid nudges & fix report path rule
- **Commit SHA:** `44ce8183cebd8e39f17991ca17e4c7af2979426e`
- **Timestamp:** `2026-12-25T11:33:41-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .agent/rules/windows-report-links.md |  8 ++++----
 docs/project-state.json              | 25 +++++++++++++++++++++----
 scripts/sync_backlog_to_phases.py    |  2 +-
 3 files changed, 26 insertions(+), 9 deletions(-)
```

### `372acba` — chore(roadmap): sort all 153 backlog items into Phase 0-8 roadmap subtasks
- **Commit SHA:** `372acba13e05e5850653678f46c51aef11417808`
- **Timestamp:** `2026-12-25T11:20:41-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json           | 1126 ++++++++++++++++++++++++++++++++++++-
 scripts/sync_backlog_to_phases.py |  130 +++++
 2 files changed, 1234 insertions(+), 22 deletions(-)
```

### `bc185cb` — feat(MT-187): 6-weapon sight-in v2 trigger-guard saddles, overhand flashlight & over-top extinguisher
- **Commit SHA:** `bc185cbdcd9477331865c0b3427d1212a403744e`
- **Timestamp:** `2026-12-25T11:19:24-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   6 +-
 .../Data/Weapons/WeaponDef_FireExtinguisher.asset  |   6 +-
 .../_Project/Data/Weapons/WeaponDef_Flaregun.asset |   2 +-
 .../Data/Weapons/WeaponDef_Flashlight.asset        |   8 +-
 .../_Project/Data/Weapons/WeaponDef_NailGun.asset  |   4 +-
 .../_Project/Data/Weapons/WeaponDef_Pistol.asset   |   2 +-
 .../_Project/Data/Weapons/WeaponDef_Shotgun.asset  |   2 +-
 ...8PlayerToolbeltsAndWeaponGripsQAVerification.cs |  20 +-
 ...erNailGunErgonomicsAndBeltGearQAVerification.cs |  10 +-
 ...iveAimPalmPoseAndWeaponSightInQAVerification.cs | 119 +++++++++---
 .../Editor/WeaponDefinitionAssetGenerator.cs       |  42 ++--
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |  16 +-
 .../Prefabs/Weapons/Weapon_FireExtinguisher.prefab |   8 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         | 148 +++++++-------
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |  10 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |  80 ++++----
 .../Prefabs/Weapons/Weapon_Revolver.prefab         | 214 ++++++++++-----------
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab | 190 +++++++++---------
 .../Scripts/Gameplay/Weapons/WeaponDefinitionSO.cs |  31 +--
 .../_Project/Scripts/XR/VRWeaponGripProfile.cs     |   4 +-
 20 files changed, 498 insertions(+), 424 deletions(-)
```

### `7af359b` — chore(backlog): seed and sync MT-177..MT-187 Pure-MR polish & sight-in v2 tickets
- **Commit SHA:** `7af359b6db56f35cec30965d672012d9ec2da998`
- **Timestamp:** `2026-12-25T11:00:09-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .agent/rules/windows-report-links.md |  4 ++--
 docs/project-state.json              | 45 ++++++++++++++++++++++--------------
 2 files changed, 30 insertions(+), 19 deletions(-)
```

### `e00b9c8` — chore(backlog): install Windows link-safety rule & seed MT-178..MT-186 AAA MR graphics/gameplay fix batch
- **Commit SHA:** `e00b9c8fb16e09cfbab4a1cc051cd1f0beb0d4db`
- **Timestamp:** `2026-12-25T09:05:15-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .agent/rules/windows-report-links.md |  5 ++
 docs/project-state.json              | 94 +++++++++++++++++++++++++++++++++++-
 2 files changed, 97 insertions(+), 2 deletions(-)
```

### `ea9cb53` — feat(xr): MT-176 native OpenXR aim/palm pose & headless 6-weapon Quest 3 sight-in
- **Commit SHA:** `ea9cb53e0037f2d68a465efd1a0963d2e89f0276`
- **Timestamp:** `2026-12-25T08:57:23-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   6 +-
 .../XR/Settings/OpenXR Package Settings.asset      |   4 +-
 .../Data/Weapons/WeaponDef_FireExtinguisher.asset  |   2 +-
 .../_Project/Data/Weapons/WeaponDef_Flaregun.asset |   2 +-
 .../Data/Weapons/WeaponDef_Flashlight.asset        |   4 +-
 .../_Project/Data/Weapons/WeaponDef_Pistol.asset   |   2 +-
 .../_Project/Data/Weapons/WeaponDef_Shotgun.asset  |   2 +-
 ...erNailGunErgonomicsAndBeltGearQAVerification.cs |  25 +-
 ...iveAimPalmPoseAndWeaponSightInQAVerification.cs | 918 +++++++++++++++++++++
 ...mPalmPoseAndWeaponSightInQAVerification.cs.meta |   2 +
 .../_Project/Editor/QuestProjectConfigurator.cs    |  15 +-
 .../Editor/WeaponDefinitionAssetGenerator.cs       |  19 +-
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |  41 +-
 .../Prefabs/Weapons/Weapon_FireExtinguisher.prefab |  60 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         | 102 +--
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       | 132 ++-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab | 126 +--
 .../Prefabs/Weapons/Weapon_Revolver.prefab         | 166 ++--
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab | 222 +++--
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |  30 +-
 .../Scripts/Gameplay/Weapons/WeaponDefinitionSO.cs |  32 +-
 .../_Project/Scripts/XR/CrossPlatformVRInput.cs    | 448 +++++++++-
 .../Scripts/XR/DevRoomVRPointerInteractor.cs       |   9 +-
 .../_Project/Scripts/XR/VRWeaponGripProfile.cs     |   8 +-
 24 files changed, 1951 insertions(+), 426 deletions(-)
```

### `ac2e2d0` — chore(backlog): seed MT-176 OpenXR aim/palm weapon sight-in and MT-177 Pure-MR QA housekeeping
- **Commit SHA:** `ac2e2d030533ee98af07fbcb0c551448502c0694`
- **Timestamp:** `2026-12-25T07:20:58-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json | 20 ++++++++++++++++++++
 1 file changed, 20 insertions(+)
```

### `5906a78` — feat(xr,art): MT-175 bake ASTC 6x6 hero normal/grunge maps, add 36 Hz lobby planar mirror & bump v0.9.131 APK
- **Commit SHA:** `5906a78d526517abd41936e54ee7acd8098bf86d`
- **Timestamp:** `2026-12-25T07:18:24-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  17 +-
 .../Art/Materials/Cabin/mat_cabin_trim_wood.mat    |  22 +-
 .../Materials/Cabin/mat_cabin_wall_logs_dark.mat   |  22 +-
 .../Environment/MAT_Cellar_Cinderblock_CMU.mat     |  60 +-
 .../Environment/MAT_Cellar_Rough_Concrete.mat      |  60 +-
 .../Environment/MAT_House_Drywall_Plaster.mat      |  60 +-
 .../Environment/MAT_House_Hardwood_Planks.mat      |  60 +-
 .../Environment/MAT_Industrial_Dark_Steel.mat      |  60 +-
 .../Environment/MAT_Industrial_Weathered_Brick.mat |  60 +-
 .../Art/Materials/Mat_Wep_flare_launcher.mat       |  48 +-
 .../Art/Materials/Mat_Wep_pump_shotgun.mat         |  48 +-
 .../_Project/Art/Materials/Mat_Wep_revolver.mat    |  48 +-
 .../Art/Materials/mat_fire_extinguisher.mat        |  48 +-
 .../_Project/Art/Materials/mat_flashlight.mat      |  48 +-
 .../Assets/_Project/Art/Materials/mat_nail_gun.mat |  29 +-
 .../_Project/Art/Materials/mat_plank_oak.mat       |  48 +-
 .../_Project/Art/Materials/mat_plank_pine.mat      |  48 +-
 .../Art/Materials/mat_plank_reinforced.mat         |  48 +-
 .../_Project/Art/Textures/GeneratedDetailMaps.meta |   8 +
 .../MAT_Cellar_Cinderblock_CMU_HeroGrunge.png      |   3 +
 .../MAT_Cellar_Cinderblock_CMU_HeroGrunge.png.meta | 130 ++++
 .../MAT_Cellar_Cinderblock_CMU_HeroNormal.png      |   3 +
 .../MAT_Cellar_Cinderblock_CMU_HeroNormal.png.meta | 130 ++++
 .../MAT_Cellar_Rough_Concrete_HeroGrunge.png       |   3 +
 .../MAT_Cellar_Rough_Concrete_HeroGrunge.png.meta  | 130 ++++
 .../MAT_Cellar_Rough_Concrete_HeroNormal.png       |   3 +
 .../MAT_Cellar_Rough_Concrete_HeroNormal.png.meta  | 130 ++++
 .../MAT_House_Drywall_Plaster_HeroGrunge.png       |   3 +
 .../MAT_House_Drywall_Plaster_HeroGrunge.png.meta  | 130 ++++
 .../MAT_House_Drywall_Plaster_HeroNormal.png       |   3 +
 .../MAT_House_Drywall_Plaster_HeroNormal.png.meta  | 130 ++++
 .../MAT_House_Hardwood_Planks_HeroGrunge.png       |   3 +
 .../MAT_House_Hardwood_Planks_HeroGrunge.png.meta  | 130 ++++
 .../MAT_House_Hardwood_Planks_HeroNormal.png       |   3 +
 .../MAT_House_Hardwood_Planks_HeroNormal.png.meta  | 130 ++++
 .../MAT_Industrial_Dark_Steel_HeroGrunge.png       |   3 +
 .../MAT_Industrial_Dark_Steel_HeroGrunge.png.meta  | 130 ++++
 .../MAT_Industrial_Dark_Steel_HeroNormal.png       |   3 +
 .../MAT_Industrial_Dark_Steel_HeroNormal.png.meta  | 130 ++++
 .../MAT_Industrial_Weathered_Brick_HeroGrunge.png  |   3 +
 ..._Industrial_Weathered_Brick_HeroGrunge.png.meta | 130 ++++
 .../MAT_Industrial_Weathered_Brick_HeroNormal.png  |   3 +
 ..._Industrial_Weathered_Brick_HeroNormal.png.meta | 130 ++++
 .../Mat_Wep_flare_launcher_HeroGrunge.png          |   3 +
 .../Mat_Wep_flare_launcher_HeroGrunge.png.meta     | 130 ++++
 .../Mat_Wep_flare_launcher_HeroNormal.png          |   3 +
 .../Mat_Wep_flare_launcher_HeroNormal.png.meta     | 130 ++++
 .../Mat_Wep_pump_shotgun_HeroGrunge.png            |   3 +
 .../Mat_Wep_pump_shotgun_HeroGrunge.png.meta       | 130 ++++
 .../Mat_Wep_pump_shotgun_HeroNormal.png            |   3 +
 .../Mat_Wep_pump_shotgun_HeroNormal.png.meta       | 130 ++++
 .../Mat_Wep_revolver_HeroGrunge.png                |   3 +
 .../Mat_Wep_revolver_HeroGrunge.png.meta           | 130 ++++
 .../Mat_Wep_revolver_HeroNormal.png                |   3 +
 .../Mat_Wep_revolver_HeroNormal.png.meta           | 130 ++++
 .../mat_cabin_trim_wood_HeroGrunge.png             |   3 +
 .../mat_cabin_trim_wood_HeroGrunge.png.meta        | 130 ++++
 .../mat_cabin_trim_wood_HeroNormal.png             |   3 +
 .../mat_cabin_trim_wood_HeroNormal.png.meta        | 130 ++++
 .../mat_cabin_wall_logs_dark_HeroGrunge.png        |   3 +
 .../mat_cabin_wall_logs_dark_HeroGrunge.png.meta   | 130 ++++
 .../mat_cabin_wall_logs_dark_HeroNormal.png        |   3 +
 .../mat_cabin_wall_logs_dark_HeroNormal.png.meta   | 130 ++++
 .../mat_fire_extinguisher_HeroGrunge.png           |   3 +
 .../mat_fire_extinguisher_HeroGrunge.png.meta      | 130 ++++
 .../mat_fire_extinguisher_HeroNormal.png           |   3 +
 .../mat_fire_extinguisher_HeroNormal.png.meta      | 130 ++++
 .../mat_flashlight_HeroGrunge.png                  |   3 +
 .../mat_flashlight_HeroGrunge.png.meta             | 130 ++++
 .../mat_flashlight_HeroNormal.png                  |   3 +
 .../mat_flashlight_HeroNormal.png.meta             | 130 ++++
 .../mat_nail_gun_HeroGrunge.png                    |   3 +
 .../mat_nail_gun_HeroGrunge.png.meta               | 130 ++++
 .../mat_nail_gun_HeroNormal.png                    |   3 +
 .../mat_nail_gun_HeroNormal.png.meta               | 130 ++++
 .../mat_plank_oak_HeroGrunge.png                   |   3 +
 .../mat_plank_oak_HeroGrunge.png.meta              | 130 ++++
 .../mat_plank_oak_HeroNormal.png                   |   3 +
 .../mat_plank_oak_HeroNormal.png.meta              | 130 ++++
 .../mat_plank_pine_HeroGrunge.png                  |   3 +
 .../mat_plank_pine_HeroGrunge.png.meta             | 130 ++++
 .../mat_plank_pine_HeroNormal.png                  |   3 +
 .../mat_plank_pine_HeroNormal.png.meta             | 130 ++++
 .../mat_plank_reinforced_HeroGrunge.png            |   3 +
 .../mat_plank_reinforced_HeroGrunge.png.meta       | 130 ++++
 .../mat_plank_reinforced_HeroNormal.png            |   3 +
 .../mat_plank_reinforced_HeroNormal.png.meta       | 130 ++++
 .../_Project/Editor/HeroPBRDetailMapBaker.cs       | 754 +++++++++++++++++++++
 .../_Project/Editor/HeroPBRDetailMapBaker.cs.meta  |   2 +
 ...aderFilmicFresnelNoiseCausticsQAVerification.cs |  10 +-
 ...NormalMapsAndLobbyPlanarMirrorQAVerification.cs | 606 +++++++++++++++++
 ...lMapsAndLobbyPlanarMirrorQAVerification.cs.meta |   2 +
 .../Editor/MT59VisualProofScreencapRunner.cs       |   5 +
 .../Scripts/XR/LobbyMirrorCalibrationStation.cs    | 566 +++++++++++++++-
 unity/ProjectSettings/ProjectSettings.asset        |   2 +-
 95 files changed, 7138 insertions(+), 173 deletions(-)
```

### `a1c3dbd` — feat(xr-rendering): MT-174 36ft soft directional shadows & single merged MR floor shadow/AO catcher
- **Commit SHA:** `a1c3dbd92a08c5c5ca9807f6f046401ff6a654e2`
- **Timestamp:** `2026-12-25T06:47:01-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |   9 +-
 unity/Assets/Settings/Mobile_RPAsset.asset         |   8 +-
 .../MT164TexturedMRPortalFramesQAVerification.cs   |   5 +
 ...ssthroughSoftShadowsAndFloorAOQAVerification.cs | 473 +++++++++++++++++
 ...oughSoftShadowsAndFloorAOQAVerification.cs.meta |   2 +
 unity/Assets/_Project/Resources/Shaders.meta       |   8 +
 .../Shaders/MRPassthroughFloorShadowCatcher.shader |  93 ++++
 .../MRPassthroughFloorShadowCatcher.shader.meta    |   9 +
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        | 575 +++++++++++++++++++++
 9 files changed, 1175 insertions(+), 7 deletions(-)
```

