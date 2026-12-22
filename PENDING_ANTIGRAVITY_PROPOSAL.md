# QA Gate MT-122 Verification Report (`bl-122`)

- **Ticket:** `bl-122` (`MT-122`) — Eliminate Floating Green Slime Particles, Fix Brutee Exclusive Helmet-On -> Unhelmeted Head Swap & Play `brute_hardhat_ding` SFX
- **Status:** **PASSED (4/4)** (`EXIT_CODE=0`, `0` errors/warnings)

## Changes Summary
- `unity/Assets/_Project/Scripts/Core/VFXAndEntityPoolManager.cs`:
  - Enforced `loop = false`, `playOnAwake = false`, `duration = effectiveLifetime`, short `HitBurst` lifetime (`0.30..0.42 s`), and downward `gravityModifier >= 1.45f` in `SpawnPooledBurst`.
  - Added explicit `Stop(true, ParticleSystemStopBehavior.StopEmittingAndClear)` + `Clear(true)` on prewarm, rent, and timed return (`ReturnTimedVfxAtIndex`), plus `TickTimedVfxAtTime`, `ClearAllActiveTimedVfx`, and `CountAliveTimedVfxParticles`.
- `unity/Assets/_Project/Scripts/Gameplay/DualModeVFXManager.cs`:
  - Updated `SpawnZombieHitGreenSpray` (`lifetime: 0.34f / 0.40f`, `gravity: 1.45f`) and `SpawnHitBurst` (`lifetime: 0.36f`, `gravity: 1.45f`).
  - Set `AttachPinataHeadCloud` to `loop = false`, tracked active clouds in `_activePinataClouds`, added `StopAndClearPinataHeadCloud` / `ClearAllPinataHeadClouds` / `ClearAllActiveVfx`, and subscribed to `WaveManager` phase transitions (`OnWaveStarted`, `OnShoppingBreakStarted`, `OnGameOver`) to clear all active VFX.
- `unity/Assets/_Project/Scripts/AI/ZombiePhysicalHitController.cs`:
  - Fixed LOD0+LOD1 dual-head overwrite bug by tracking all helmeted (`_bruteHeadHelmetedMeshes`) and unhelmeted (`_bruteHeadUnhelmetedMeshes`) head meshes via `ApplyBruteHelmetMeshState(bool helmetIntact)` across spawn, deflect, pop-off, network sync, and `ResetForPoolReuse`.
  - Added `EnforceExclusiveBruteHelmetedVisuals(Transform, bool)` static helper, `BruteHardHatDingPlayCount` telemetry on both `HardHatDeflect` and `HardHatPopOff` (Server + ClientRpc), and `"limbs_broken"` stat recording (`MatchPlayerStatsTracker.Instance?.RecordStat(shooterClientId, "limbs_broken", 1)`) when a limb bit transitions `0 -> 1`.
- `unity/Assets/_Project/Scripts/AI/LobbyExteriorZombieWanderer.cs` & `unity/Assets/_Project/Prefabs/Zombies/Zombie_Brutee.prefab`:
  - Set `LOD1_Brute_Head_Unhelmeted` inactive (`m_IsActive: 0`) in `Zombie_Brutee.prefab` and enforced exclusive helmeted visuals in `LobbyExteriorZombieWanderer.Awake()` for `LobbyYard_Zombie_Brutee`.
- `unity/Assets/_Project/Editor/MT122VfxAndBruteeHelmetQAVerification.cs`:
  - Added `BarricadeGameQuest.EditorTools.MT122VfxAndBruteeHelmetQAVerification.RunQAGateMT122`.

## Headless QA Gate Output
- **`RunQAGateMT122` (`EXIT_CODE=0`, `0` errors/warnings):**
  - `[PASS] T1 ZeroLingeringGreenParticles20Bursts: paramsValid=True, cloudNoLoop=True, activeTimed=0, aliveParticlesAt0.60s=0`
  - `[PASS] T2 BruteeExclusiveSingleHeadSwap: spawn=(2/0), deflect=(2/0), popOff=(0/2), poolReuse=(2/0)`
  - `[PASS] T3 BruteHardHatDingSfx: clipPresent=True, dingPlayCount=2 (expected 2)`
  - `[PASS] T4 LimbsBrokenStatHook: crippledArm=True, limbs_broken=0->1 (expected +1)`
  - `RESULT: 4/4 PASS`
