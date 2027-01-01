# Board to Death MR — Chaos Audit Report for Gemini Architect

## Run Header
- **Run ID:** `run_20270101_121211_seed139600`
- **Base Seed:** `139600`
- **Mode:** `Headless Direct3D12`
- **Planned / Elapsed Duration:** `16 s (0.3 m)` / `10.9 s` *(Completed)*
- **Enabled Categories & Per-Category Minutes:** 8 categories recorded
- **Unique Consolidated Findings:** `4` (from `40` total raw occurrences)
- **Unique Witness PNG Count:** `4`

## Consolidated Findings (CRITICAL -> ERROR -> WARNING, Highest Repeats First)

### [1] [FAILURE] Weapon ergonomics, ActiveLocalBelt Lobby/Wave draws, Friendly Fire, or Revive check failed (Repeated 26x)
- **Canonical Group Key:** `combatandgear::weapons_belts_friendly_fire_and_revive::combat_gear_belt_or_revive`
- **Category / Scenario:** `CombatAndGear` / `weapons_belts_friendly_fire_and_revive`
- **Observed Seeds / Presets:** 26 distinct seed(s)/context(s) — samples: `seed=759022 (combat_gear_belt_or_revive)`, `seed=766941 (combat_gear_belt_or_revive)`, `seed=774860 (combat_gear_belt_or_revive)`, `seed=782779 (combat_gear_belt_or_revive)`, `seed=790698 (combat_gear_belt_or_revive)`, `seed=798617 (combat_gear_belt_or_revive)`
- **Suspected Script & Target Symbols:** `CrossPlatformVRInput.cs / VRWaistToolbeltHolsterSystem.cs | CrossPlatformVRInput.cs, VRWaistToolbeltHolsterSystem.cs, ToolbeltSlotController`
- **Failing Assertion:** `combat_gear_belt_or_revive (PointerPitch=18.0 deg, NailGunTilt=31.0 deg, Waist=43.4 in, BeltCapture=11.0 in)`
- **Imperial Telemetry (First & Worst):** First: `PointerPitch=18.0 deg, NailGunTilt=31.0 deg, Waist=43.4 in, BeltCapture=11.0 in` | Worst: `PointerPitch=18.0 deg, NailGunTilt=31.0 deg, Waist=55.5 in, BeltCapture=11.0 in`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270101_121211_seed139600\witness_01_combat_gear_belt_or_revive.png`
- **Structured Diagnostic Dump:**
```text
Seed=759022 (RunBaseSeed=139600)
Category=CombatAndGear
Focus=(0.00, 3.22, 0.66) ft
Assert=[combat_gear_belt_or_revive (PointerPitch=18.0 deg, NailGunTilt=31.0 deg, Waist=43.4 in, BeltCapture=11.0 in)]
ExpectedVsActual=[PointerPitch=18.0 deg, NailGunTilt=31.0 deg, Waist=43.4 in, BeltCapture=11.0 in]
NearbyObjects(6)=[Holster_Slot2_Flashlight{layer=HolsterZone,col=SphereCollider(trig),d=0.47ft}; Holster_Slot3_Ranged{layer=HolsterZone,col=SphereCollider(trig),d=0.47ft}; Holster_Slot1_NailGun{layer=HolsterZone,col=SphereCollider(trig),d=0.47ft}; Col_Grip{layer=Default,col=BoxCollider,d=2.38ft}; Col_TankBody{layer=Default,col=BoxCollider,d=2.54ft}; ChaosStage_Floor{layer=Default,col=BoxCollider,d=3.22ft}]
RenderQueues=[ComicHorrorToon(q=2000), Lit(q=2000)]
ZombiePlayables=[0-active]
```

### [2] [GAMEPLAY_ARTIFACT] Unity Console Assert: Assertion failed on expression: 'ShouldRunBehaviour()' (Repeated 12x)
- **Canonical Group Key:** `economyandperf::console_watchdog::console_assert_db1c0b0a`
- **Category / Scenario:** `EconomyAndPerf` / `console_watchdog`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (console_Assert_DB1C0B0A)`
- **Suspected Script & Target Symbols:** `ChaosGameplayBlindspotsAndUXScenarios.cs:1654) | ChaosGameplayBlindspotsAndUXScenarios.cs:1654)`
- **Failing Assertion:** `console_Assert_DB1C0B0A (Console error/exception count +1)`
- **Imperial Telemetry (First & Worst):** `Console error/exception count +1`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270101_121211_seed139600\witness_04_console_assert_db1c0b0a.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=EconomyAndPerf
Focus=(0.00, 3.94, 0.00) ft
Assert=[console_Assert_DB1C0B0A (Console error/exception count +1)]
ExpectedVsActual=[Console error/exception count +1]
NearbyObjects(8)=[Btn_VIPRadio_Prev{layer=Default,col=BoxCollider,d=3.51ft}; Btn_VIPRadio_Next{layer=Default,col=BoxCollider,d=3.52ft}; Starter_NailGun{layer=Default,col=BoxCollider,d=3.71ft}; Starter_Flashlight{layer=Default,col=BoxCollider,d=3.71ft}; ChaosStage_Floor{layer=Default,col=BoxCollider,d=3.94ft}; PooledZTokenCoinDrop{layer=Default,col=SphereCollider(trig),d=4.57ft}; ObstacleCrateOBB_TestCrate{layer=Default,col=BoxCollider,d=5.65ft}; TargetBoard{layer=Default,col=BoxCollider,d=7.55ft}]
RenderQueues=[Unlit(q=3000), Occluded3DText(q=3000), Unlit(q=2000), Lit(q=2000), ComicHorrorToon(q=2000)]
ZombiePlayables=[0-active]
```

### [3] [FAILURE] End-to-End Wave 1..8 Match & ReturnToLobby Leak Soak failed (Repeated 1x)
- **Canonical Group Key:** `economyandperf::wave_1_to_8_end_to_end_match_leak_soak::mt233_wave_soak_leak_or_breach_economyandperf`
- **Category / Scenario:** `EconomyAndPerf` / `wave_1_to_8_end_to_end_match_leak_soak`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (mt233_wave_soak_leak_or_breach_EconomyAndPerf)`
- **Suspected Script & Target Symbols:** `MainGameplayMatchController.WaveEntrywayRamp.cs / MRRoomBoundaryMeshBuilder.cs / RoomPortalManager.cs | MainGameplayMatchController.WaveEntrywayRamp.cs, MRRoomBoundaryMeshBuilder.cs, RoomPortalManager.cs, MRRoomBoundaryMeshBuilder.BuildFromProfile, MainGameplayMatchController.ApplyWaveEntrywayProgressionForWave`
- **Failing Assertion:** `mt233_wave_soak_leak_or_breach_EconomyAndPerf (Room=27.6x22.3 ft, LeakedMeshes=0, LeakedPortals=0, FinalMeshDelta=0)`
- **Imperial Telemetry (First & Worst):** `Room=27.6x22.3 ft, LeakedMeshes=0, LeakedPortals=0, FinalMeshDelta=0`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270101_121211_seed139600\witness_03_mt233_wave_soak_leak_or_breach_econo.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=EconomyAndPerf
Focus=(0.00, 3.94, 0.00) ft
Assert=[mt233_wave_soak_leak_or_breach_EconomyAndPerf (Room=27.6x22.3 ft, LeakedMeshes=0, LeakedPortals=0, FinalMeshDelta=0)]
ExpectedVsActual=[Room=27.6x22.3 ft, LeakedMeshes=0, LeakedPortals=0, FinalMeshDelta=0]
NearbyObjects(20)=[Holster_Slot3_Ranged{layer=HolsterZone,col=SphereCollider(trig),d=0.67ft}; Holster_Slot1_NailGun{layer=HolsterZone,col=SphereCollider(trig),d=0.67ft}; Holster_Slot2_Flashlight{layer=HolsterZone,col=SphereCollider(trig),d=1.05ft}; Btn_GameOverReplay{layer=Default,col=BoxCollider,d=3.69ft}; Btn_GameOverReturnLobby{layer=Default,col=BoxCollider,d=3.69ft}; GameOver_VIP_Radio_StaticProp{layer=Default,col=BoxCollider,d=3.79ft}; ChaosStage_Floor{layer=Default,col=BoxCollider,d=3.94ft}; SideCasing_L{layer=Default,col=BoxCollider,d=11.01ft}]
RenderQueues=[ComicHorrorToon(q=2000), Lit(q=2000), MRHazardWarningBox(q=3020), Default(q=3000), Occluded3DText(q=3000), PortalVistaStencilFog(q=2462,stencil=17)]
ZombiePlayables=[0-active]
```

### [4] [FAILURE] End-to-End Wave 1..8 Match & ReturnToLobby Leak Soak failed (Repeated 1x)
- **Canonical Group Key:** `zombiesandwaves::wave_1_to_8_end_to_end_match_leak_soak::mt233_wave_soak_leak_or_breach_zombiesandwaves`
- **Category / Scenario:** `ZombiesAndWaves` / `wave_1_to_8_end_to_end_match_leak_soak`
- **Observed Seeds / Presets:** 1 distinct seed(s)/context(s) — samples: `seed=139600 (mt233_wave_soak_leak_or_breach_ZombiesAndWaves)`
- **Suspected Script & Target Symbols:** `MainGameplayMatchController.WaveEntrywayRamp.cs / MRRoomBoundaryMeshBuilder.cs / RoomPortalManager.cs | MainGameplayMatchController.WaveEntrywayRamp.cs, MRRoomBoundaryMeshBuilder.cs, RoomPortalManager.cs, MRRoomBoundaryMeshBuilder.BuildFromProfile, MainGameplayMatchController.ApplyWaveEntrywayProgressionForWave`
- **Failing Assertion:** `mt233_wave_soak_leak_or_breach_ZombiesAndWaves (Room=27.6x22.3 ft, LeakedMeshes=0, LeakedPortals=0, FinalMeshDelta=0)`
- **Imperial Telemetry (First & Worst):** `Room=27.6x22.3 ft, LeakedMeshes=0, LeakedPortals=0, FinalMeshDelta=0`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20270101_121211_seed139600\witness_02_mt233_wave_soak_leak_or_breach_zombi.png`
- **Structured Diagnostic Dump:**
```text
Seed=139600
Category=ZombiesAndWaves
Focus=(0.00, 3.94, 0.00) ft
Assert=[mt233_wave_soak_leak_or_breach_ZombiesAndWaves (Room=27.6x22.3 ft, LeakedMeshes=0, LeakedPortals=0, FinalMeshDelta=0)]
ExpectedVsActual=[Room=27.6x22.3 ft, LeakedMeshes=0, LeakedPortals=0, FinalMeshDelta=0]
NearbyObjects(17)=[Holster_Slot3_Ranged{layer=HolsterZone,col=SphereCollider(trig),d=0.67ft}; Holster_Slot1_NailGun{layer=HolsterZone,col=SphereCollider(trig),d=0.67ft}; Holster_Slot2_Flashlight{layer=HolsterZone,col=SphereCollider(trig),d=1.05ft}; ChaosStage_Floor{layer=Default,col=BoxCollider,d=3.94ft}; SideCasing_L{layer=Default,col=BoxCollider,d=11.01ft}; SideJamb_L{layer=Default,col=CapsuleCollider,d=11.05ft}; SideCasing_R{layer=Default,col=BoxCollider,d=11.22ft}; WindowOutlineBottomCasing{layer=Default,col=BoxCollider,d=11.27ft}]
RenderQueues=[ComicHorrorToon(q=2000), Lit(q=2000), MRHazardWarningBox(q=3020), Default(q=3000), Occluded3DText(q=3000), PortalVistaStencilFog(q=2462,stencil=18)]
ZombiePlayables=[0-active]
```

## Category Pass & Telemetry Summary
- **1. Space & Multi-Room Geometry:** Executed 1 seed pass(es) (replayed=0, 5 space permutations across 7'x8' office @ 6.5 ft ceiling, 16'x3.5' hallway, L-reflex, 35 deg wedge @ 14.0 ft, plus 3-room native Quest scan house), 3.3 ft seated & 6.4 ft tall eye heights, 3 Immovable Heavy Game Crates (1/2 batches), MT-143 held pushback & MT-140 Guardian suppression.
- **2. Native Quest Mesh Setup & Occluder Boxes:** Executed 1 seed pass(es) (replayed=0, 6 3-Choice/Walk-Adjust/Eraser permutations: MT-160 Mandatory Meta Space Setup w/ 0 Quick-Box bypass, 1-Click 3-room build, cyan ARMesh wireframe, 2 shared-wall InteriorPassages, < 12.0 in overlap rejection, +3.0 in stick resize, 65 in TV & crate stamps, 3.0 ft wall walk-through, MT-157 Eraser & <= 2 batched crate draw calls). || Executed 1 seed pass(es) (replayed=0) across 12/12 Quest Space Setup variety permutations (max wall twist 0.000 deg < 0.25 deg, roomOrigin drift 0.000 in, 20 Immovable Heavy Game Crates in <= 1/3 batches, 23/23 windows w/ cross-beams, <= 2 boot clicks) + 6 AI Lobby Explorer Bots walked 1278.7 ft at 3.8-4.8 ft/s (12 crate orbits, 8 crate rays blocked, 6 windows triggered within 10.0 in, 0 visual/crate breaches).
- **3. Players & Co-Located Passthrough MR:** Executed 1 seed pass(es) (replayed=0, 3 tier simulations across 2/3/6P staggered MR Lobby joins & 2-Huddle GROUP FIST-BUMP SYNC: min huddle spacing 2.35 ft >= 1.60 ft, max 30.0 ft co-location drift 0.000 in < 1.80 in, mid-huddle Host/Joiner + simultaneous/rolling 6-headset +135/-165 deg Meta Origin Resets 0.0001 in / 0.0000 deg, waist belt drift 0.00 in <= 3.00 in, 60/120 batches, 96,658/250k tris). || Executed 1 seed pass(es) (replayed=0, 1 recenters cycling 6P + Spectator, MT-160 Incompatible-Device boot & NGO lockout dialog, MT-161 OpenXR Origin-Reset roomOriginRoot re-snap w/ 0.00 in XROrigin shift, 1x <= 12 KB shared mesh chunks, 706 tris, Red/Amber/Green gauge, 2.8 ft reject, 8.2 ft lock, 1.5 in rug leveling, 1.8 s lock-in shimmer, Guest RAM wipe & CabinTimber frames).
- **4. Network Jitter, Drop/Reconnect & Quorum:** Executed 1 seed pass(es) (replayed=0, simulated 129 ms packet jitter), mid-wave drop while gripping shared weapon (released cleanly), name-keyed reconnect (`name:KADEN` restored $275 cash, 52 Z-Tokens & 1 shared mesh chunks), and Shopping Break 4th-player drop READY quorum recovery (3/4 @ 120s -> 3/3 clamped to 5.0s).
- **5. Weapons, Waist Belts, Friendly Fire & Revive:** BL-247 Reload/Curl/QuickMenu: 26 pass(es), 104 reload-loop checks, 156 6-kind hand-curl checks, Quick-Menu modal gating & Solo Pause verified.
- **6. Barricade Nailing, MR Windows & Furniture Shatter:** BL-247 Fire/Extinguish: 1 pass(es) verified plank-to-plank spread (<= 1.50 m), burnout breach gap detection, PlayerFireStatus ignition, and FireExtinguisherTool full extinguishment.
- **7. Zombies, Multi-Room Pathing & 150x NGO Pools:** Executed 1 seed pass(es) (replayed=0) across all 5 NGO zombie prefabs (100% full-body anatomy at 30.0 ft, Watercooler 1.44 ft/s & >= 2.40 s attack spacing, Brutee single-head, Pinata 0-capsule phantoms, Squirts >= 11.0 in gap & face-latch), AI Combat Bot 4-detector kinematics audit, 150x NGO pool cycles, 2-vs-6 spawn invariance (3 == 3), plus 1x End-to-End Wave 1->8 Match & ReturnToLobby Leak Soak cycle(s) (8 waves, 5 purple wall/crate Breach Portals, 0 mesh/portal leaks).
- **8. Pop-Up Shop, Profiles, Mirror Zone & Quest Budgets:** BL-247 UI/DevRoom/ZTokens/Audio: 1 pass(es), 18 UI buttons scanned (<= 1.15x width, 3.2 ft clear ray), MR Dev Room 0-leak isolation, Z-Token OBB clearance, bounded 3D audio pool & VIP Radio Song->Static->Silence verified.
