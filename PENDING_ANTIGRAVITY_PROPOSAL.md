# QA Gate HG2 — Tactile & Holster Polish Batch G.1 (`HB-G6`, `HB-G7`) Verification Report

- **Timestamp:** `2026-12-20T21:27:11Z`
- **Status:** **READY FOR ARCHITECT REVIEW — HARD STOPPED AT `QA Gate HG2`**
- **Engine / Baseline:** Unity `6000.3.30f1` (URP `17.3.0`, OpenXR `1.16.1`, `com.unity.xr.hands@1.5.0`, XRI `3.0.7`, NGO `2.2.0`)
- **Targets:** Meta Quest 3 / 3S (ARM64 Vulkan) & Valve Index PCVR (OpenXR SteamVR)

---

## 1. Completed Micro-Tickets (`HB-G6` & `HB-G7`)

### `HB-G6` — Boneworks-Style Critically Damped Velocity-Feedforward PD Grabbing (`3` Authorized Files + Re-Baked Prefabs)
- **`unity/Assets/_Project/Scripts/Gameplay/MultiHandPhysicsGrab.cs`:**
  - Extended `ActiveHandGrip` with zero-alloc `targetLinearVelocity`, `targetAngularVelocity`, finite-difference pose tracking, `handNode`, and `isLocalPlayerHand`.
  - Added `UpdateGripTargetWithVelocity(string handId, Vector3 worldTargetPos, Quaternion worldTargetRot, Vector3 linearVel, Vector3 angularVel)` (blending live 90 Hz XR controller velocities cleanly with finite-difference target velocity while preserving `UpdateGripTarget(...)` backward compatibility for `DesktopFpsSimulator` and remote co-op RPCs).
  - Upgraded `FixedUpdate()` -> `StepPhysicsGrip(float dt)` to an **implicit critically damped ($\zeta = 1.05$) mass-compensated velocity/acceleration-feedforward PD controller** (`0 B` GC):
    - **Handheld items & planks (`mass <= 4.5 kg`):** $\omega_n = 62$ rad/s (1H) / $74$ rad/s (2H), angular $\omega_{\text{rot}} = 58$ rad/s (1H) / $72$ rad/s (2H), primary-to-secondary grip axis alignment when `ActiveGripCount >= 2`, `CollisionDetectionMode.ContinuousDynamic` + `RigidbodyInterpolation.Interpolate` + `maxAngularVelocity = 45` while held (saving/restoring modes cleanly on full release), and applying Boneworks damping *after* `NailableObject.SetHeldByPlayer` so legacy `8.0` world-frame drag never induces viscous hand lag.
    - **Heavy intact furniture (`mass > 4.5 kg`, e.g. `24 kg` Loveseat):** Smooth $1/\sqrt{m}$ natural frequency scaling with $\zeta = 1.05$ critical damping, preserving `SingleHandLiftForceN`, `PlayerStrengthMultiplier`, `2.1x` two-handed leverage, `DevSuperStrength`, `maxGripStretchMeters`, and `allowForcedGripSlip`.
  - Added `ApplyCanonicalBoneworksGripDefaults()` in `Awake()` (and invoked from `WeaponPrefabBuilder`) to automatically upgrade legacy serialized prefabs (`positionSpring <= 500 && rotationSpring <= 35`).
- **`unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs`:**
  - Wired `Update()` to feed live 90 Hz world-space controller linear/angular velocities into `MultiHandPhysicsGrab.UpdateGripTargetWithVelocity(...)` via zero-alloc `ComputeWorldControllerVelocity(...)`.
  - Added an `isActiveAndEnabled` guard in `CheckHeldItemFurnitureSmash()` so disabled `ModularBreakableFurniture` instances are never shattered during co-op physics lifts.
- **`unity/Assets/_Project/Editor/WeaponPrefabBuilder.cs`:**
  - Applied `ApplyCanonicalBoneworksGripDefaults()` across all weapon and plank builders and re-baked `Weapon_*.prefab` and `Plank_*.prefab` on disk.

### `HB-G7` — Boneworks Tactile Carry/Contact/Strain Haptics, Nail Gun Occupied-Slot Rerouting & `QA Gate HG2` (`4` Authorized Files + Lockstep Docs)
- **`unity/Assets/_Project/Scripts/XR/VRHapticsManager.cs`:**
  - Added zero-alloc telemetry (`TotalSentImpulseCount`, `LastImpulseAmplitude`, `LastImpulseHand`, `ResetTelemetry()`) and per-hand cooldown-throttled tactile profiles:
    - Strengthened mass-weighted `PlayItemPickup(XRNode, float)` (`0.32..0.78`, `0.035s..0.065s`) and `PlaySecondaryHandLock(XRNode, float)`.
    - `PlayHeldWorldContact(XRNode, float impactSpeedMs, float massKg)` (`>= 0.30 m/s`, `>= 0.06s` cooldown).
    - `PlayHeldSurfaceScrapeTick(XRNode, float slideSpeedMs)` (`>= 0.35 m/s`, `>= 0.09s` cooldown) and `PlayHeldStrainTick(XRNode, float strain01)` (`>= 0.35`, `>= 0.09s` cooldown).
- **`unity/Assets/_Project/Scripts/XR/VRWaistToolbeltHolsterSystem.cs`:**
  - Added canonical `FindAnyEmptySlotPreferring(int preferredSlotIndex)` (checks `preferredSlotIndex` -> `GetLeftHolsterSlotIndex()` -> scans `0..HolsterSlotCount-1` with **no distance cap**).
  - Updated `HandlePersonalToolGroundReturn` so when `LastHolsterSlotIndex` is occupied by another item, the Nail Gun reroutes cleanly into another empty belt slot at any distance without displacing the current occupant, updating `LastHolsterSlotIndex` to its new slot.
- **`unity/Assets/_Project/Scripts/Gameplay/MultiHandPhysicsGrab.cs`:**
  - Wired `PlaySecondaryHandLock` on 2nd-hand grip, `OnCollisionEnter` -> `PlayHeldWorldContact`, `OnCollisionStay` (zero-alloc `GetContact(0)`) -> `PlayHeldSurfaceScrapeTick`, and `StepPhysicsGrip` obstacle strain (`>= 0.35`) -> `PlayHeldStrainTick`, routed strictly to local holding `XRNode` hand(s).
- **`unity/Assets/_Project/Editor/HardeningBatchGQAVerification.cs`:**
  - Extended suite with `HBG5_NailGunOccupiedLastSlotReroutesToOtherEmptySlotAtAnyDistance` and `HBG6_BoneworksCriticallyDampedZeroOvershootGrabAndContactHaptics`, writing `builds/qa_gate_hg2_summary.txt`.
- **Lockstep Docs:** Updated `docs/project-state.json` (UTF-8 no BOM, `hb-g6`/`hb-g7` = `done`, Boneworks PD tunables) and `docs/MASTER_GDD.md` (`§3.2`, `§3.3`, `§11`).

---

## 2. Headless Verification Results (`35/35 PASS`, `0` CS Errors, `0` Project Warnings)

1. **`HardeningBatchGQAVerification.RunAllChecks` (`EXIT=0`, `0` CS issues): `6/6 PASS`**
   - `HBG1_LeftHolsterNailGunAutoReturnAndEmptyOnlySpheres`: `leftSlot=0 pos=(-0.152,0.118), ngCount=1->1, occHidden=True, emptyVis=True, drawReappear=True, movedAlt=True, returnedLastSlot=True`
   - `HBG2_NineteenJointPerBoneGripsAndMirroredWrists`: `joints=(R:19,L:19), distinctDeg=(F-R:44.2,R-N:24.1,F-N:34.3), trigIdx=(R:32.2/28.2,L:32.2/28.2), trigMidDrift=0.000, minAimDot=0.961, gc=0B`
   - `HBG3_SquirtsFaceLatchStereoVisionOcclusion`: `rootZ=0.220m, leftHit=True(0.096m), rightHit=True(0.096m), centerRel=(0.000,-0.065,0.220), radialOff=0.065m, offscreen=True, alphaLocal=0.62->detach=0.00, remoteAlpha=0.00`
   - `HBG4_TripleFurnitureHealthAndOneHitHeldItemSmash`: `tripleStats=True, survived2NonHeld=True, chairShattered1Hit=True (4/4 Pine 180HP=True), tableShatter1Hit=True (4/4 Oak 330HP=True, breakAudioCount=1)`
   - `HBG5_NailGunOccupiedLastSlotReroutesToOtherEmptySlotAtAnyDistance`: `dropDist=6.00m, altSlot=1, flashRemainedInAlt=True, ngReroutedSlot=0, ngLastSlot=0, ngCount=1`
   - `HBG6_BoneworksCriticallyDampedZeroOvershootGrabAndContactHaptics`: `plank(lag=0.00mm, over=0.00mm, rotErr=0.94deg), rev(lag=0.00mm, over=0.00mm, rotErr=0.95deg), contactImpulses=1, gc=0B`
2. **`MT17ShopAndGrabOwnershipVerification.RunLiveTwoClientVerificationAndExit` (`EXIT=0`, `0` CS issues): `15/15 PASS`**
   - Live 3-endpoint NGO loopback (`Host + Client 1 + Client 2`): exclusive weapon ownership lock, shop privacy forcefield, and `24 kg` Loveseat 2-player co-op lift (`startY=0.45m, peakHostY=0.84m [+0.39m], clientY=0.69m`).
3. **`MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard` (`EXIT=0`, `0` CS issues): `6/6 PASS`**
   - `testingImports=0, hotPathViolations=0, unguardedOVR=0, uncleanedLeaks=0, hoverGC=0B`.
4. **`UnifiedRoadmapFinalQASuite.RunAllFinalChecks` (`EXIT=0`, `0` CS issues): `8/8 PASS`**.

---

## 3. Next Queued Action (Awaiting Explicit User Approval)
- **HARD STOPPED at `QA Gate HG2`**. Awaiting approval before proceeding to **Hardening Batch H (`HB-H1`–`HB-H3`)** (Multi-Room Full-VR Interior Complex, Doorway/Hallway Graph Pathing & Wall-Mounted Game Over Leaderboard).
