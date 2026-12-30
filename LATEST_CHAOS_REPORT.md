# Board to Death MR — Chaos Audit Report for Gemini Architect

## Run Header
- **Run ID:** `run_20261229_232645_seed414183`
- **Base Seed:** `414183`
- **Mode:** `Headless Direct3D12`
- **Planned / Elapsed Duration:** `7200 s (120.0 m)` / `7234.7 s` *(Completed)*
- **Enabled Categories & Per-Category Minutes:** 8 categories recorded
- **Unique Consolidated Findings:** `4` (from `1234` total raw occurrences)
- **Unique Witness PNG Count:** `4`

## Consolidated Findings (CRITICAL -> ERROR -> WARNING, Highest Repeats First)

### [1] [FAILURE] Zombie 'Zombie_Brutee_BotAudit_0' foot-sliding / ice-gliding detected (stance-foot world slip 2.23 in > 2.20 in) (Repeated 545x)
- **Canonical Group Key:** `zombiesandwaves::zombie_foot_sliding_or_gliding_watchdog::zombie_foot_sliding_zombie_brutee_botaudit`
- **Category / Scenario:** `ZombiesAndWaves` / `zombie_foot_sliding_or_gliding_watchdog`
- **Observed Seeds / Presets:** 177 distinct seed(s)/context(s) — samples: `seed=422102 (zombie_foot_sliding_zombie_brutee_botaudit_0)`, `seed=430021 (zombie_foot_sliding_zombie_brutee_botaudit_0)`, `seed=437940 (zombie_foot_sliding_zombie_brutee_botaudit_0)`, `seed=445859 (zombie_foot_sliding_zombie_brutee_botaudit_0)`, `seed=453778 (zombie_foot_sliding_zombie_brutee_botaudit_0)`, `seed=461697 (zombie_foot_sliding_zombie_brutee_botaudit_0)`
- **Suspected Script & Target Symbols:** `ZombieBreachAndLimbAI.cs | ZombieBreachAndLimbAI.cs, ZombieBreachAndLimbAI.TickAuthoritativeZombie`
- **Failing Assertion:** `zombie_foot_sliding_zombie_brutee_botaudit_0 (RootSpeed=1.38 ft/s, PlayableSpeed=0.34, StanceSlip=2.23 in)`
- **Imperial Telemetry (First & Worst):** First: `RootSpeed=1.38 ft/s, PlayableSpeed=0.34, StanceSlip=2.23 in` | Worst: `RootSpeed=1.38 ft/s, PlayableSpeed=0.34, StanceSlip=5.44 in`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20261229_232645_seed414183\witness_03_zombie_foot_sliding_zombie_brutee_bo.png`
- **Structured Diagnostic Dump:**
```text
Seed=422102 (RunBaseSeed=414183)
Category=ZombiesAndWaves
Focus=(213.39, 1.15, -1.28) ft
Assert=[zombie_foot_sliding_zombie_brutee_botaudit_0 (RootSpeed=1.38 ft/s, PlayableSpeed=0.34, StanceSlip=2.23 in)]
ExpectedVsActual=[RootSpeed=1.38 ft/s, PlayableSpeed=0.34, StanceSlip=2.23 in]
NearbyObjects(2)=[Cat7_MT230_CombatBotFloor{layer=Default,col=BoxCollider,d=1.15ft}; Zombie_Brutee_BotAudit_0{layer=Default,col=SphereCollider,d=1.70ft}]
RenderQueues=[ComicHorrorToon(q=2000), Lit(q=2000)]
ZombiePlayables(7)=[Zombie_Brutee_BotAudit_0{arch=Brutee,loco=Normal,clip=Rig_brute
Walk,t=0.03s,norm=0.03,spd=0.34,walk=1.38ft/s,ragdoll=False}; Zombie_Watercooler{arch=Watercooler,loco=Normal,clip=none,t=0.00s,norm=0.00,spd=0.00,walk=1.44ft/s,ragdoll=False}; Zombie_Tracksuit{arch=Tracksuit,loco=Normal,clip=none,t=0.00s,norm=0.00,spd=0.00,walk=3.77ft/s,ragdoll=False}]
```

### [2] [FAILURE] Zombie 'Zombie_Tracksuit_BotAudit_3' foot-sliding / ice-gliding detected (stance-foot world slip 2.43 in > 2.20 in) (Repeated 476x)
- **Canonical Group Key:** `zombiesandwaves::zombie_foot_sliding_or_gliding_watchdog::zombie_foot_sliding_zombie_tracksuit_botaudit`
- **Category / Scenario:** `ZombiesAndWaves` / `zombie_foot_sliding_or_gliding_watchdog`
- **Observed Seeds / Presets:** 125 distinct seed(s)/context(s) — samples: `seed=414183 (zombie_foot_sliding_zombie_tracksuit_botaudit_3)`, `seed=422102 (zombie_foot_sliding_zombie_tracksuit_botaudit_3)`, `seed=430021 (zombie_foot_sliding_zombie_tracksuit_botaudit_3)`, `seed=437940 (zombie_foot_sliding_zombie_tracksuit_botaudit_3)`, `seed=453778 (zombie_foot_sliding_zombie_tracksuit_botaudit_3)`, `seed=469616 (zombie_foot_sliding_zombie_tracksuit_botaudit_3)`
- **Suspected Script & Target Symbols:** `ZombieBreachAndLimbAI.cs | ZombieBreachAndLimbAI.cs, ZombieBreachAndLimbAI.TickAuthoritativeZombie`
- **Failing Assertion:** `zombie_foot_sliding_zombie_tracksuit_botaudit_3 (RootSpeed=1.60 ft/s, PlayableSpeed=1.24, StanceSlip=2.43 in)`
- **Imperial Telemetry (First & Worst):** First: `RootSpeed=1.60 ft/s, PlayableSpeed=1.24, StanceSlip=2.43 in` | Worst: `RootSpeed=1.14 ft/s, PlayableSpeed=0.88, StanceSlip=5.57 in`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20261229_232645_seed414183\witness_01_zombie_foot_sliding_zombie_tracksuit.png`
- **Structured Diagnostic Dump:**
```text
Seed=414183
Category=ZombiesAndWaves
Focus=(213.19, 1.15, -1.08) ft
Assert=[zombie_foot_sliding_zombie_tracksuit_botaudit_3 (RootSpeed=1.60 ft/s, PlayableSpeed=1.24, StanceSlip=2.43 in)]
ExpectedVsActual=[RootSpeed=1.60 ft/s, PlayableSpeed=1.24, StanceSlip=2.43 in]
NearbyObjects(3)=[Zombie_Tracksuit_BotAudit_3{layer=Default,col=SphereCollider,d=0.00ft}; Cat7_MT230_CombatBotFloor{layer=Default,col=BoxCollider,d=1.15ft}; Decal_PinataPurpleJelly{layer=Default,col=no-col,d=2.62ft}]
RenderQueues=[ComicHorrorToon(q=2000), Lit(q=2000), SurfaceDecalAlpha(q=2990)]
ZombiePlayables(7)=[Zombie_Tracksuit_BotAudit_3{arch=Tracksuit,loco=LimpOneLeg,clip=Rig_screamer
LimpOneLeg,t=0.51s,norm=0.35,spd=1.24,walk=0.75ft/s,ragdoll=False}; Zombie_Watercooler{arch=Watercooler,loco=Normal,clip=none,t=0.00s,norm=0.00,spd=0.00,walk=1.44ft/s,ragdoll=False}; Zombie_Tracksuit{arch=Tracksuit,loco=Normal,clip=none,t=0.00s,norm=0.00,spd=0.00,walk=3.77ft/s,ragdoll=False}]
```

### [3] [FAILURE] Zombie 30 ft full-body rendering, >=2.40s cadence, 150x NGO pool, 2-vs-6 portal spawn invariance, or MT-230 AI Combat Bot kinematics failed (Repeated 210x)
- **Canonical Group Key:** `zombiesandwaves::zombie_archetypes_lod_cadence_and_150x_pool::zombies_lod_cadence_pool_or_spawn`
- **Category / Scenario:** `ZombiesAndWaves` / `zombie_archetypes_lod_cadence_and_150x_pool`
- **Observed Seeds / Presets:** 210 distinct seed(s)/context(s) — samples: `seed=414183 (zombies_lod_cadence_pool_or_spawn)`, `seed=422102 (zombies_lod_cadence_pool_or_spawn)`, `seed=430021 (zombies_lod_cadence_pool_or_spawn)`, `seed=437940 (zombies_lod_cadence_pool_or_spawn)`, `seed=445859 (zombies_lod_cadence_pool_or_spawn)`, `seed=453778 (zombies_lod_cadence_pool_or_spawn)`
- **Suspected Script & Target Symbols:** `ZombieBreachAndLimbAI.cs / ZombiePhysicalHitController.cs / VFXAndEntityPoolManager.cs | ZombieBreachAndLimbAI.cs, ZombiePhysicalHitController.cs, VFXAndEntityPoolManager.cs, ZombieBreachAndLimbAI.TickAuthoritativeZombie, ZombiePhysicalHitController.ApplyPhysicalHit`
- **Failing Assertion:** `zombies_lod_cadence_pool_or_spawn (Watercooler=1.44 ft/s, AttackCooldown>=2.40s, PoolCycles=150, Spawn2v6=3/3, CombatBot5Arch=False)`
- **Imperial Telemetry (First & Worst):** `Watercooler=1.44 ft/s, AttackCooldown>=2.40s, PoolCycles=150, Spawn2v6=3/3, CombatBot5Arch=False`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20261229_232645_seed414183\witness_02_zombies_lod_cadence_pool_or_spawn.png`
- **Structured Diagnostic Dump:**
```text
Seed=414183
Category=ZombiesAndWaves
Focus=(0.00, 3.61, 9.84) ft
Assert=[zombies_lod_cadence_pool_or_spawn (Watercooler=1.44 ft/s, AttackCooldown>=2.40s, PoolCycles=150, Spawn2v6=3/3, CombatBot5Arch=False)]
ExpectedVsActual=[Watercooler=1.44 ft/s, AttackCooldown>=2.40s, PoolCycles=150, Spawn2v6=3/3, CombatBot5Arch=False]
NearbyObjects(9)=[MR_WallCol_C0_E2_2{layer=Default,col=BoxCollider,d=0.00ft}; Zombie_Squirts{layer=Default,col=SphereCollider,d=0.00ft}; MR_PhysicsFloorSlab{layer=Default,col=BoxCollider,d=3.61ft}; ChaosStage_Floor{layer=Default,col=BoxCollider,d=3.61ft}; Zombie_Pinata{layer=Default,col=SphereCollider,d=4.60ft}; Zombie_Brutee{layer=Default,col=SphereCollider,d=7.74ft}; ObstacleCrateOBB{layer=Default,col=BoxCollider,d=8.53ft}; MR_WallCol_C0_E1_1{layer=Default,col=BoxCollider,d=11.48ft}]
RenderQueues=[MRPassthroughDepthOccluder(q=1980), ComicHorrorToon(q=2000), MRPassthroughFloorShadowCatcher(q=2495), Lit(q=2000)]
ZombiePlayables(6)=[Zombie_Squirts{arch=Squirts,loco=Normal,clip=none,t=0.00s,norm=0.00,spd=0.00,walk=4.43ft/s,ragdoll=False}; Zombie_Pinata{arch=Pinata,loco=Normal,clip=none,t=0.00s,norm=0.00,spd=0.00,walk=2.23ft/s,ragdoll=False}; Zombie_Brutee{arch=Brutee,loco=Normal,clip=none,t=0.00s,norm=0.00,spd=0.00,walk=1.38ft/s,ragdoll=False}]
```

### [4] [FAILURE] Zombie 'Zombie_Pinata_BotAudit_1' foot-sliding / ice-gliding detected (stance-foot world slip 2.53 in > 2.20 in) (Repeated 3x)
- **Canonical Group Key:** `zombiesandwaves::zombie_foot_sliding_or_gliding_watchdog::zombie_foot_sliding_zombie_pinata_botaudit`
- **Category / Scenario:** `ZombiesAndWaves` / `zombie_foot_sliding_or_gliding_watchdog`
- **Observed Seeds / Presets:** 2 distinct seed(s)/context(s) — samples: `seed=762619 (zombie_foot_sliding_zombie_pinata_botaudit_1)`, `seed=913080 (zombie_foot_sliding_zombie_pinata_botaudit_1)`
- **Suspected Script & Target Symbols:** `ZombieBreachAndLimbAI.cs | ZombieBreachAndLimbAI.cs, ZombieBreachAndLimbAI.TickAuthoritativeZombie`
- **Failing Assertion:** `zombie_foot_sliding_zombie_pinata_botaudit_1 (RootSpeed=2.23 ft/s, PlayableSpeed=0.94, StanceSlip=2.53 in)`
- **Imperial Telemetry (First & Worst):** First: `RootSpeed=2.23 ft/s, PlayableSpeed=0.94, StanceSlip=2.53 in` | Worst: `RootSpeed=2.23 ft/s, PlayableSpeed=0.94, StanceSlip=3.55 in`
- **Witness PNG:** `E:\Antigravity Projects\BarricadeGameQuest\builds\ChaosAudits\run_20261229_232645_seed414183\witness_04_zombie_foot_sliding_zombie_pinata_bo.png`
- **Structured Diagnostic Dump:**
```text
Seed=762619 (RunBaseSeed=414183)
Category=ZombiesAndWaves
Focus=(213.88, 1.15, -1.26) ft
Assert=[zombie_foot_sliding_zombie_pinata_botaudit_1 (RootSpeed=2.23 ft/s, PlayableSpeed=0.94, StanceSlip=2.53 in)]
ExpectedVsActual=[RootSpeed=2.23 ft/s, PlayableSpeed=0.94, StanceSlip=2.53 in]
NearbyObjects(2)=[Cat7_MT230_CombatBotFloor{layer=Default,col=BoxCollider,d=1.15ft}; Zombie_Pinata_BotAudit_1{layer=Default,col=SphereCollider,d=1.77ft}]
RenderQueues=[ComicHorrorToon(q=2000), Lit(q=2000)]
ZombiePlayables(7)=[Zombie_Pinata_BotAudit_1{arch=Pinata,loco=Normal,clip=Rig_bloat
Walk,t=0.09s,norm=0.07,spd=0.94,walk=2.23ft/s,ragdoll=False}; Zombie_Watercooler{arch=Watercooler,loco=Normal,clip=none,t=0.00s,norm=0.00,spd=0.00,walk=1.44ft/s,ragdoll=False}; Zombie_Tracksuit{arch=Tracksuit,loco=Normal,clip=none,t=0.00s,norm=0.00,spd=0.00,walk=3.77ft/s,ragdoll=False}]
```

## Category Pass & Telemetry Summary
- **1. Space & Multi-Room Geometry:** Executed 1316 seed pass(es) (replayed=0, 6580 space permutations across 7'x8' office @ 6.5 ft ceiling, 16'x3.5' hallway, L-reflex, 35 deg wedge @ 14.0 ft, plus 3-room native Quest scan house), 3.3 ft seated & 6.4 ft tall eye heights, 4 Immovable Heavy Game Crates (1/2 batches), MT-143 held pushback & MT-140 Guardian suppression.
- **2. Native Quest Mesh Setup & Occluder Boxes:** Executed 402 seed pass(es) (replayed=0, 2412 3-Choice/Walk-Adjust/Eraser permutations: MT-160 Mandatory Meta Space Setup w/ 0 Quick-Box bypass, 1-Click 3-room build, cyan ARMesh wireframe, 2 shared-wall InteriorPassages, < 12.0 in overlap rejection, +3.0 in stick resize, 65 in TV & crate stamps, 3.0 ft wall walk-through, MT-157 Eraser & <= 2 batched crate draw calls). || Executed 37 seed pass(es) (replayed=0) across 443/443 Quest Space Setup variety permutations (max wall twist 0.000 deg < 0.25 deg, roomOrigin drift 0.000 in, 812 Immovable Heavy Game Crates in <= 1/3 batches, 849/849 windows w/ cross-beams, <= 2 boot clicks) + 6 AI Lobby Explorer Bots walked 43405.1 ft at 3.8-4.8 ft/s (10 crate orbits, 252 crate rays blocked, 216 windows triggered within 10.0 in, 0 visual/crate breaches).
- **3. Players & Co-Located Passthrough MR:** Executed 239 seed pass(es) (replayed=0, 716 tier simulations across 2/3/6P staggered MR Lobby joins & 2-Huddle GROUP FIST-BUMP SYNC: min huddle spacing 2.35 ft >= 1.60 ft, max 30.0 ft co-location drift 0.000 in < 1.80 in, mid-huddle Host/Joiner + simultaneous/rolling 6-headset +135/-165 deg Meta Origin Resets 0.0001 in / 0.0001 deg, waist belt drift 0.79 in <= 3.00 in, 54/120 batches, 56,827/250k tris). || Executed 4548 seed pass(es) (replayed=0, 4548 recenters cycling 6P/1P/2P/3P + Spectator, MT-160 Incompatible-Device boot & NGO lockout dialog, MT-161 OpenXR Origin-Reset roomOriginRoot re-snap w/ 0.00 in XROrigin shift, 1x <= 12 KB shared mesh chunks, 706 tris, Red/Amber/Green gauge, 2.8 ft reject, 8.2 ft lock, 1.5 in rug leveling, 1.8 s lock-in shimmer, Guest RAM wipe & CellarStone frames).
- **4. Network Jitter, Drop/Reconnect & Quorum:** Executed 38912 seed pass(es) (replayed=0, simulated 40..150 ms packet jitter), mid-wave drop while gripping shared weapon (released cleanly), name-keyed reconnect (`name:KADEN` restored $275 cash, 52 Z-Tokens & 1 shared mesh chunks), and Shopping Break 4th-player drop READY quorum recovery (3/4 @ 120s -> 3/3 clamped to 5.0s).
- **5. Weapons, Waist Belts, Friendly Fire & Revive:** BL-247 Reload/Curl/QuickMenu: 9255 pass(es), 37020 reload-loop checks, 55530 6-kind hand-curl checks, Quick-Menu modal gating & Solo Pause verified.
- **6. Barricade Nailing, MR Windows & Furniture Shatter:** BL-247 Fire/Extinguish: 10720 pass(es) verified plank-to-plank spread (<= 1.50 m), burnout breach gap detection, PlayerFireStatus ignition, and FireExtinguisherTool full extinguishment.
- **7. Zombies, Multi-Room Pathing & 150x NGO Pools:** Executed 246 seed pass(es) (replayed=0) across all 5 NGO zombie prefabs (100% full-body anatomy at 30.0 ft, Watercooler 1.44 ft/s & >= 2.40 s attack spacing, Brutee single-head, Pinata 0-capsule phantoms, Squirts >= 11.0 in gap & face-latch), AI Combat Bot 4-detector kinematics audit, 150x NGO pool cycles, 2-vs-6 spawn invariance (3 == 3), plus 492x End-to-End Wave 1->8 Match & ReturnToLobby Leak Soak cycle(s) (3936 waves, 5 purple wall/crate Breach Portals, 0 mesh/portal leaks).
- **8. Pop-Up Shop, Profiles, Mirror Zone & Quest Budgets:** BL-247 UI/DevRoom/ZTokens/Audio: 2763 pass(es), 46971 UI buttons scanned (<= 1.15x width, 3.2 ft clear ray), MR Dev Room 0-leak isolation, Z-Token OBB clearance, bounded 3D audio pool & VIP Radio Song->Static->Silence verified.
