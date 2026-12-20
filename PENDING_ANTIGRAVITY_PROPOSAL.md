# QA Gate HF — Hardening Batch F (`HB-F1`, `HB-F2`, `HB-F3`) Verification Report

- **Timestamp:** 2026-12-20
- **Status:** **100% PASS — HARD STOPPED at `QA Gate HF`** (awaiting architect approval before starting Batch G)
- **Engine / Targets:** Unity `6000.3.30f1`, URP `17.3.0`, NGO `2.2.0` (Meta Quest 3/3S & Valve Index PCVR)

---

## 1. Completed Micro-Tickets

### `HB-F1` — `3x` Plank HP, `0.5x` Zombie Attack Rate & `5.5%/Wave` Spawn Cadence
- **`NailableObject.cs`:** Tripled structural plank durability across all tiers (`PlankHealthMultiplier = 3.0f`: `Pine = 180 HP`, `Oak = 330 HP`, `Reinforced = 540 HP`). Added tier-sync & `ResetHealthToMax()` so `CurrentHealth` always matches the final assigned `materialTier` on `Awake`, `OnNetworkSpawn`, starter plank spawns, and detached `ModularBreakableFurniture` `PART_*` planks while preserving `[0..1]` `WoodDamageCrackVisualizer` ratios.
- **`ZombieBreachAndLimbAI.cs` & `GameTunablesConfig.cs`:** Halved all zombie attack rates (`CanonicalSmashIntervalSeconds = 2.20f`, `CanonicalPlayerAttackIntervalSeconds = 2.70f`, `CanonicalMiniZombieFaceDps = 1.0f` HP/s; kept `squirtsRelatchCooldownSeconds = 2.0f`). Added `ApplyCanonicalCombatCadence()` (called in `OnNetworkSpawn` and `ResetForPoolReuse`, with legacy prefab-value upgrade in `Awake` that preserves custom test overrides) and synced all 5 `Assets/_Project/Prefabs/Zombies/Zombie_*.prefab` assets. Switched smash/attack/bypass cooldowns in `StepFixedUpdate(dt)` to deterministic `dt`-decremented timers.
- **`MainGameplayMatchController.cs`:** Replaced linear wave spawn stepping with pure deterministic helpers `GetEffectiveSpawnIntervalSeconds(int wave)` (`baseSpawnIntervalSeconds = 5.5f`, `spawnRateAccelerationPerWave = 0.055f`, `minSpawnIntervalSeconds = 2.20f`) and `GetEffectiveMaxSimultaneousZombies(int wave)` (`baseMaxSimultaneousZombies = 10` scaling to `absoluteMaxSimultaneousZombies = 16`).

### `HB-F2` — Zero-GC Exterior Tree & Static Object Obstacle Avoidance
- **`ZombieBreachAndLimbAI.cs`:** Implemented strictly zero-GC (`0 B` `FixedUpdate` GC) exterior obstacle whisker steering (`±38°`, `±72°`, and surface tangents with `0.35s` lateral bypass sign latch) using pre-allocated `RaycastHit[24]` / `Collider[24]` buffers + `Physics.SphereCastNonAlloc`, plus post-step `Physics.OverlapSphereNonAlloc` + `Physics.ComputePenetration` XZ depenetration (`ExteriorObstacleAvoidanceSteerCount` exposed for QA). Fixed floor-pivoted window portal height centering in `TryDetectPortalBarricadeStatic` so `MT-15` floor-anchored windows never scan underground.
- **`LobbyExteriorZombieWanderer.cs`:** Added zero-GC `StepWanderUpdate(float dt)` with `SphereCastNonAlloc` tangent whisker steering and `OverlapSphereNonAlloc` XZ depenetration (`bodyRadiusMeters + 0.32f` margin) around exterior pine trees, fences, and cabin walls while grounded and facing the smoothed travel tangent (`ObstacleAvoidanceSteerCount` exposed for QA).

### `HB-F3` — Lockstep Roadmap/Docs Sync & Headless `QA Gate HF`
- **`docs/project-state.json` (UTF-8 without BOM) & `docs/MASTER_GDD.md`:** Updated live tunables (`miniZombieFaceDps = 1`, `zombieBarricadeAttackIntervalSeconds = 2.2`, `zombiePlayerAttackIntervalSeconds = 2.7`, `waveBaseSpawnIntervalSeconds = 5.5`, `waveSpawnAccelerationPercent = 5.5`, `plankHealthMultiplier = 3`, `plankPineHp = 180`, `plankOakHp = 330`, `plankReinforcedHp = 540`), updated `toolbeltSlots[0]` with the left-holster + `LastHolsterSlotIndex` 5s return rule, and inserted **Phase 7 (Batches F–H)** shifting *Polish & Standalone Distribution* cleanly to **Phase 8**.
- **`HardeningBatchFQAVerification.cs`:** Created automated `QA Gate HF` suite (including automated `Zombie_*.prefab` cadence sync) and updated legacy `2 DPS` Squirts assertions in `MT23ArchitectureAndPerformanceGuard.cs` & `MT14ZombieVerification.cs` to the canonical `1 HP/s` cadence.

---

## 2. Headless Verification Results (`4/4` Suites `100% PASS` | `0` CS Errors | `0` Project Warnings)

| Suite | Result | Key Metrics |
| :--- | :--- | :--- |
| **`HardeningBatchFQAVerification.RunAllChecks`** | **4/4 PASS** (`EXIT=0`) | `SyncZombiePrefabCadence: 5/5 synced`; `HBF1`: Pine `180 HP`, Oak `330 HP`, Reinforced `540 HP` (crack stages `1/2/3`); `HBF2`: 5/5 prefabs `(2.20/2.70/1.0)`, `4.5sSmashHits=3` (`72.0/540 dmg`); `HBF3`: `W1=5.500s`, `W5=4.386s`, `W10=3.306s`, `W25=2.20s`, cap `[10..16]`; `HBF4`: `waveSteers=200`, `waveMinSurf=0.414m`, `reachedPortal=True`, `gc60=0B`, `wanderSteers=146`, `wanderMinSurf=0.640m`, `wanderCleared=True` |
| **`MT15ZombieCombatAndCrowdVerification`** | **12/12 PASS** (`EXIT=0`) | `overlappingPairs=0`, `maxPenetration=0.0000m`, `portal=0B`, `barricade=0B`, `step=0B` |
| **`MT23ArchitectureAndPerformanceGuard`** | **6/6 PASS** (`EXIT=0`) | `uncleanedLeaks=0`, `testingImports=0`, `hotPathViolations=0`, `unguardedOVR=0`, `Squirts 1 DPS=2.0HP/2s` |
| **`UnifiedRoadmapFinalQASuite`** | **8/8 PASS** (`EXIT=0`) | `roomsPassed=20/20`, `slotsChecked=120`, `violations=0`, `steadyGC=0B` |

---

## 3. Next Queued Action (Awaiting Approval)
**HARD STOPPED at `QA Gate HF`.** Ready for architect review and approval to proceed to **Batch G** (`HB-G1`–`HB-G3`: Left-holster Nail Gun spawn + `LastHolsterSlotIndex` 5s auto-return, visible hanging belt items with empty-only blue drop spheres, and 19-joint individual finger poses + mirrored wrist alignment).
