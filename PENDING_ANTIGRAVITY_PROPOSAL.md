# QA Gate HG3 — Worn Squirts Proxy Batch G.2 (`HB-G8`, `HB-G9`) Verification Report

- **Timestamp:** `2026-12-20T21:44:37Z`
- **Status:** **READY FOR ARCHITECT REVIEW — HARD STOPPED AT `QA Gate HG3`**
- **Engine / Baseline:** Unity `6000.3.30f1` (URP `17.3.0`, OpenXR `1.16.1`, `com.unity.xr.hands@1.5.0`, XRI `3.0.7`, NGO `2.2.0`)
- **Targets:** Meta Quest 3 / 3S (ARM64 Vulkan) & Valve Index PCVR (OpenXR SteamVR)

---

## 1. Completed Micro-Tickets (`HB-G8` & `HB-G9`)

### `HB-G8` — Dormant-In-Place Squirts Brain + Rig-Mounted `SquirtsWornFaceProxy`, Shared HP, `Downed` Hop-Off & Skill-Shot Hitbox Absorption (`4` Authorized Files)
- **`unity/Assets/_Project/Scripts/AI/SquirtsWornFaceProxy.cs` *(NEW)*:**
  - Head-mounted visual & skill-shot hitbox proxy cloned strictly from `Zombie_Squirts`'s `mini_zombie.fbx` visual hierarchy (stripping `NetworkObject`, `NetworkBehaviour`, `Joint`, `Rigidbody`, `Collider`, `AudioSource`, and duplicate `ZombieHitZone` so it never bumps held physics weapons).
  - Mounts directly as a child of the victim's head transform:
    - **1st-person local victim:** local `XROrigin` `Main Camera` at `localPosition = (0, -0.32, 0.22)`, `localRotation = Euler(0, 180, 0)` (`0.00 ms` HMD latency, `updateWhenOffscreen = true`, blocking both left/right stereo eye rays at `0.096 m` outside `0.05 m` near-clip).
    - **3rd-person co-op teammates:** `CoLocatedPlayerRig.HeadAnchor` at `localPosition = (0, -0.28, 0.19)`, `localRotation = Euler(0, 180, 0)` (`0` `NetworkTransform` rubber-banding).
  - Drives a dedicated `PlayableGraph` (`FaceGrabBite` loop + `HitReact` flinch on non-lethal hit) with strict `DestroyAnimGraph()` in `DeactivateProxy()`, `OnDisable()`, and `OnDestroy()` (`0` native handle leaks).
  - Attaches a trigger-only (`isTrigger = true`, zero `Rigidbody`) skill-shot `BoxCollider` (`0.24 x 0.34 x 0.20 m` centered on Squirts' torso/head in front of the victim's face) with a `ZombieHitZone` bound directly to the dormant `Zombie_Squirts`'s single `ZombiePhysicalHitController` (`35 HP` shared pool), tracked in `SquirtsWornFaceProxy.ActiveProxies`.
- **`unity/Assets/_Project/Scripts/AI/ZombieBreachAndLimbAI.cs`:**
  - Added `IsDormantLatched`, `ActiveWornFaceProxy`, and `<= 0.45 m` pre-capsule intercept during Squirts' face-latch leap.
  - Parks the unparented authoritative floor `Zombie_Squirts` dormant at the victim's floor XZ (`detectCollisions = false`, `isKinematic = true`, floor renderers & colliders disabled, `0` pit-teleport streaks) while activating `SquirtsWornFaceProxy` on the victim's head and `OverlayChannel.FaceLatch` (`0.62` alpha) for the local victim only.
  - Non-lethal hits on the worn proxy damage shared HP and play `HitReact` flinch while staying latched; lethal hits (`CurrentHealth <= 0f`) immediately deactivate the worn proxy, clear `OverlayChannel.FaceLatch`, spawn a green slime burst at the proxy world position, and run the single death/reward/pool-despawn lifecycle (`1x` `$30` cash).
  - Instant `Downed` (`0 HP`) or disconnect hop-off: hides `SquirtsWornFaceProxy`, clears `OverlayChannel.FaceLatch`, re-materializes the floor `Zombie_Squirts` upright `0.60 m` horizontally forward (`GroundFeetOntoCurrentFloor()` + `NetworkTransform.Teleport` on server-spawned instances) preserving exact remaining `CurrentHealth`, applies `2.0 s` relatch cooldown, and retargets living teammates.
- **`unity/Assets/_Project/Scripts/XR/CoLocatedPlayerRig.cs`:**
  - Added `PlayerFriendlyFireHitTarget` (trigger-only `0.14 m` `SphereCollider` on `HeadAnchor` + `CapsuleCollider` on upper torso sitting behind the `+0.19 m` worn Squirts hitbox, zero `Rigidbody`) wired in `Awake()` / `OnNetworkSpawn()` and usable on standalone/test rigs via `EnsureOnPlayerHeadAndTorso(...)`, plus `RequestFriendlyFireDamageServerRpc` routing through `PlayerHealthAndRevive.TakeDamage(dmg, isFriendlyFire: true)` honoring `LobbyHubManager.FriendlyFireMode`.
- **`unity/Assets/_Project/Scripts/Gameplay/Weapons/VRWeaponInstance.cs` *(canonical owner of hitscan/pellet raycasting)*:**
  - Upgraded `TryRaycastClosestIgnoringSelf` to `Physics.RaycastNonAlloc(..., QueryTriggerInteraction.Collide)` (`32`-hit pre-allocated buffer, `0 B` GC) filtering strictly to combat triggers (`SquirtsWornFaceProxy` / `ZombieHitZone` and non-self `PlayerFriendlyFireHitTarget`) while ignoring non-combat triggers (`WindowSafetyZone`, hover spheres, shop zones).
  - First valid hit on `SquirtsWornFaceProxy` stops the ray/pellet `100%` (`0` damage to victim behind), damages shared `ZombiePhysicalHitController`, and triggers `PlayHitFlinch()`; missed shots hitting `PlayerFriendlyFireHitTarget` apply friendly fire according to `LobbyHubManager.FriendlyFireMode`.

### `HB-G9` — Empty-Hand Rip + Held-Item Whack Off Face & Headless `QA Gate HG3`
- **`unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs`:**
  - Empty-hand grab/rip (`!IsHoldingAnything`, `grabRadius + 0.14 m`) scans `SquirtsWornFaceProxy.ActiveProxies` and detaches the linked dormant Squirts with throw velocity at its exact remaining shared HP.
  - Added `TryWhackWornFaceProxy(Vector3 handWorldPos, Vector3 swingVelocity)` (invoked live from `CheckHeldItemFurnitureSmash()` whenever `IsHoldingAnything` and swing speed `>= 1.55 m/s` within `0.34 m` of an active `SquirtsWornFaceProxy`): plays bash SFX + haptics, applies `14` melee bash damage to shared HP, kills cleanly if `<= 0 HP`, or immediately unlatches and knocks the re-materialized floor Squirts away along the swing vector at reduced shared HP.
- **`unity/Assets/_Project/Editor/HardeningBatchGQAVerification.cs` (+ `MT14ZombieVerification.cs` & `MT23ArchitectureAndPerformanceGuard.cs` legacy worn-proxy updates):**
  - Updated `HBG3`, `MT14`, and `MT23` to verify the canonical head-mounted `SquirtsWornFaceProxy` architecture and added `HBG7_WornSquirtsProxySharedHealthWhackAndDownedHopOff` and `HBG8_SkillShotHitboxAbsorbsFriendlyFireWhileMissedShotHitsVictim` writing `builds/qa_gate_hg3_summary.txt`.
- **Lockstep Docs:** Updated `docs/project-state.json` (UTF-8 no BOM, `hb-g8`/`hb-g9` = `done`) and `docs/MASTER_GDD.md` (`§5.1`, `§11`).

---

## 2. Headless Verification Results (`50/50 PASS`, `0` CS Errors, `0` Project Warnings)

1. **`HardeningBatchGQAVerification.RunAllChecks` (`EXIT=0`, `0` CS issues): `8/8 PASS`**
   - `HBG1`–`HBG6`: All `6/6 PASS` (zero regressions).
   - `HBG7_WornSquirtsProxySharedHealthWhackAndDownedHopOff`: `dormant=True, stereoBlock=True(L:0.096m,R:0.096m), dmg15To20=True, downedHop=True(dist=0.60m,hp=20), whackTo6=True, lethalDead=True(graphLeaks=0)`
   - `HBG8_SkillShotHitboxAbsorbsFriendlyFireWhileMissedShotHitsVictim`: `skillShotKilledSquirts=True, victimHpAfterSkillShot=100.0, victimHpAfterMiss=62.0, missedSquirtsHp=35.0`
2. **`MT14ZombieVerification.VerifyMT14LimbCrippleAndSquirtsFaceLatch` (`EXIT=0`, `0` CS issues): `13/13 PASS`** (`0 B` GC across 60 steady-state face-latch ticks).
3. **`MT17ShopAndGrabOwnershipVerification.RunLiveTwoClientVerificationAndExit` (`EXIT=0`, `0` CS issues): `15/15 PASS`** (live 3-endpoint NGO loopback Host + Client 1 + Client 2).
4. **`MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard` (`EXIT=0`, `0` CS issues): `6/6 PASS`** (`prodScripts=93, testingImports=0, hotPathViolations=0, unguardedOVR=0, uncleanedLeaks=0`).
5. **`UnifiedRoadmapFinalQASuite.RunAllFinalChecks` (`EXIT=0`, `0` CS issues): `8/8 PASS`**.

---

## 3. Next Queued Action (Awaiting Explicit User Approval)
- **HARD STOPPED at `QA Gate HG3`**. Awaiting approval before starting **Multi-Room Batch H (`HB-H1`–`HB-H3`)**.
