# BarricadeGameQuest — QA Gate HG Verification Report (Hardening Batch G: `HB-G1`–`HB-G5`)

**Status:** **HARD STOP AT `QA GATE HG` — `100% PASS` (`34/34` Checks Across `6` Headless Suites, `0` CS Errors, `0` Project CS Warnings)**  
**Date:** `2026-12-20`  
**Engine / Stack:** Unity `6000.3.30f1`, URP `17.3.0`, OpenXR `1.16.1`, `com.unity.xr.hands@1.5.0`, XRI `3.0.7`, NGO `2.2.0`  
**Awaiting:** User / Architect approval before beginning **Hardening Batch H (`HB-H1`–`HB-H3`)**.

---

## 1. Completed Micro-Tickets (`HB-G1`–`HB-G5`)

### `HB-G1` — Left-Holster Starter Nail Gun, `LastHolsterSlotIndex` `5s` Auto-Return, Visible Belt Items & Empty-Only Blue Spheres
- **`VRWaistToolbeltHolsterSystem.cs` (`[DefaultExecutionOrder(20)]`):**
  - Updated waist tracking offset `beltLocalZOffsetMeters = -0.02f` (from `-0.06f`) and spaced the 3 ergonomic front/peripheral hip sockets at `-52°` (Left-Front Holster, `x = -0.152m < -0.13m`, `z = +0.118m >= 0.08m`), `+22°` (Front-Right Holster), and `+84°` (Outer Right Hip) with `+0.055m` hip clearance so all 3 holstered items sit cleanly in downward VR sightlines with zero accidental cross-slot snapping.
  - Added `GetLeftHolsterSlotIndex()` resolving the socket with the most negative `localPosition.x` (automatically honoring left-handed mirroring).
  - Enforced **empty-only** translucent blue/green `HoverZoneRenderers`: `HoverZoneRenderers[i].enabled = false` whenever `IsSlotOccupied(i) == true` across idle, draw-hover, and attach-hover states, reappearing immediately on draw.
  - Updated `HandlePersonalToolGroundReturn` (`5.0s`) to snap the exact existing `VRHolsterableItem` instance back into `item.LastHolsterSlotIndex` if valid and empty (falling back to `GetLeftHolsterSlotIndex()` -> `FindClosestEmptySlot(...)` -> clean slot displacement, never instantiating a duplicate).
- **`VRHolsterableItem.cs` (`[DefaultExecutionOrder(35)]`):**
  - Added `LastHolsterSlotIndex` updated on every `SnapToHolsterSocket(int, Transform)`.
  - Hardened `EnsureVisibleAndUnitScale()` to keep all weapon `MeshRenderer`/`SkinnedMeshRenderer`s enabled while skipping disabled muzzle-flash VFX renderers; cached & set `rb.interpolation = RigidbodyInterpolation.None` while holstered (restoring saved interpolation on `DrawFromHolster()` and `ReleaseToWorld()`); enforced `NetworkObject.ChangeOwnership(...)` parity when server-spawned.
- **`MainGameplayMatchController.cs` & `MainGameplaySceneBuilder.cs`:**
  - Wave 1 Prep spawns **strictly 1** `Weapon_NailGun` per player (`SpawnWithOwnership(clientId)` when networked), registers it as that player's personal return tool, enables free-slot relocation (`canHolsterInAnyEmptySlot = true`), and immediately holsters it directly into `belt.GetLeftHolsterSlotIndex()` (`0` loose floor copies).
  - Removed the loose decorative `LobbyFoldableStations/Cabin_Props_And_Bench/nail_gun` prop from `MainGameplaySceneBuilder.cs` and updated `StaticLobbyProps` collider check (`colCount >= 6`, `9/9 PASS`).

### `HB-G2` — `19`-Joint Per-Bone Finger Pose System & Mirrored Wrist Orientation
- **`VRHandPoseBlender.cs` (`HandPoseDataSO` & `VRHandPoseBlender`):**
  - Added `[Serializable] JointPoseAngles`, `[Serializable] FingerBonePose` (`metacarpal`, `proximal`, `intermediate`, `distal`), and `[Serializable] GraspWristOffset` (automatic X-plane symmetry mirroring for `XRNode.LeftHand` + optional explicit left-hand override) while keeping legacy `thumbCurl..littleCurl` scalars synchronized.
  - Upgraded `EnsureVisualHandAndJoints()` to bind all **`19` finger bones** (`Thumb`: 3; `Index`/`Middle`/`Ring`/`Little`: 4 each including Metacarpals) in zero-allocation fixed arrays (`0 B` GC across `30` `TickPoseBlend` ticks), calibrating per-bone sign-verified flexion (hinge), radial-ulnar abduction (splay), and mirrored axial (twist) axes.
  - Smoothly `Quaternion.Slerp`s every individual bone from live free-hand pose into its `FingerBonePose` target with live analog `SetLiveTriggerValue(trigger01)` driving ONLY Index `Proximal`/`Intermediate`/`Distal` (`0.000°` Middle drift).
- **`VRWeaponGripProfile.cs` & `VRHandGrabber.cs`:**
  - Added `attachLocalEuler`, `leftHandAttachLocalPosOffset`, `leftHandAttachLocalEulerOffset`, `MirrorAttachLocalPoseForHand(...)`, and hand-aware `ComputeHeldWorldPose(Transform, XRNode, ...)`.
  - Wired `VRHandGrabber` so Left and Right hands mirror local X offset & Y/Z Euler across the weapon's symmetry plane while preserving pitch tilt (`minAimDot = 0.961` across Flashlight, Revolver, and Nail Gun on both hands).

### `HB-G3` — Calibrated Flashlight, Revolver & Nail Gun Individual Finger & Wrist Presets
- **`WeaponDefinitionSO.cs`, `WeaponDefinitionAssetGenerator.cs`, `WeaponPrefabBuilder.cs`:**
  - Calibrated **Flashlight** (`5°` wrist tilt, `attachPointLocalPos = (0, -0.006, -0.015)`, `muzzle = (0, 0, 0.145)`, cylindrical `7.2 cm` barrel finger wrap), **Revolver** (`16°` wrist tilt, `attachPointLocalPos = (0, 0.018, -0.034)`, progressive tight Middle/Ring/Little taper + trigger-guard Index clearance), and **Nail Gun** (`13°` wrist tilt, `attachPointLocalPos = (0, -0.022, -0.020)`, wider rubber-handle wrap + power-tool trigger span), plus Shotgun, Flaregun, FireExtinguisher, and Foregrip presets.
  - Re-baked all `WeaponDef_*.asset` and `Weapon_*.prefab` assets on disk via `WeaponPrefabBuilder.BuildAllWeaponPrefabs()` (`0` missing anchors, `0` warnings).

### `HB-G4` — Squirts Face-Latch Stereo Vision Blocking & Headless `QA Gate HG`
- **`VRStereoScreenOverlay.cs`:**
  - Appended `OverlayChannel.FaceLatch = 6` (`ChannelCount = 7`, preserving indices `0..5`) and ordered `ComputeCompositedTint()` via zero-alloc `CompositePriorityOrder` so `FaceLatch` composites underneath `HeadClip` and `GameOver`.
- **`ZombieBreachAndLimbAI.cs` (`[DefaultExecutionOrder(60)]`):**
  - Resolves victim HMD camera with 0-lag local isolation (90 Hz local `Main Camera` for the local victim; `CoLocatedPlayerRig.HeadAnchor` for remote observers).
  - Frames foot-pivoted `Zombie_Squirts` at `headPos + headFwd * 0.22f - headUp * 0.32f` facing `-headFwd`, placing jaws/chest dead-center across both Left (`-0.032m` X) and Right (`+0.032m` X) stereo eye rays outside `0.05m` near-clip (`leftHit=0.096m`, `rightHit=0.096m`, `radialOff=0.065m`).
  - Forces `SkinnedMeshRenderer.updateWhenOffscreen = true` and `LODGroup.ForceLOD(0)` while latched (restored cleanly on detach/despawn/pool reset).
  - Drives victim-isolated peripheral red vision smothering (`OverlayChannel.FaceLatch`, `alpha = 0.62 ± 0.05` chomp pulse) with multi-Squirts safe cleanup across `DetachFromPlayerFace`, `StopAllZombieAudio`, `ResetForPoolReuse`, `OnNetworkDespawn`, `OnDisable`, and `OnDestroy`.

### `HB-G5` — `3x` Intact Furniture Max Health + `1`-Hit Full Break Into Parts on Player Held-Item Smash
- **`ModularBreakableFurniture.cs` & `BreakablePart.cs`:**
  - Added `FurnitureDurabilityMultiplier = 3`, `GetCanonicalHitsPerPart(tier)` (`Pine = 6`, `Oak = 9`, `Reinforced = 12`), `MaxFurnitureHealth` (`Pine = 540 HP`, `Oak = 990 HP`, `Reinforced = 1620 HP`), and `CurrentFurnitureHealth`, automatically upgrading legacy `.prefab` `hitsPerPart <= 4` in `Awake()` and `OnNetworkSpawn()` while preserving explicit `ConfigureProfile` overrides.
  - Added `ShatterAllPartsFromHeldItemSmash(hitPoint, swingSpeedMs, minBreakSpeedMs = 1.75f)` + `[ServerRpc(RequireOwnership = false)] ShatterAllPartsServerRpc` detaching all remaining `PART_*` into grabbable/nailable planks with full `3x` plank HP (`180 / 330 / 540 HP` via `ResetHealthToMax()`), emitting **1** throttled break Foley + **1** splinter burst (`breakAudioCount == 1`), enforcing `LoosePartCapManager` (`45` max), and cleanly despawning/destroying the exhausted frame.
  - Non-held impacts (zombies, gunfire/Nail Gun, unheld drops) remain localized against `3x` durability; player held-item collisions (`VRHolsterableItem.IsHeldInHand` / `NailableObject.IsHeldByPlayer` / active `VRHandGrabber` grip at `>= 1.75 m/s`) trigger 1-hit shatter + immediate `FurnitureDropCrate` open.
- **`VRHandGrabber.cs`:**
  - Added `IsGameObjectCurrentlyHeld(GameObject)` and routed `CheckHeldItemFurnitureSmash()` (`>= 1.75 m/s` while `IsHoldingAnything == true`) directly to `ShatterAllPartsFromHeldItemSmash(...)` and `FurnitureDropCrate.NotifyPanelHit()`.

---

## 2. Headless Verification Results (`34/34 PASS`, `0` CS Errors, `0` Project CS Warnings)

1. **`HardeningBatchGQAVerification.RunAllChecks` (`EXIT=0`) — `4/4 PASS`:**
   - `HBG1_LeftHolsterNailGunAutoReturnAndEmptyOnlySpheres`: `leftSlot=0 pos=(-0.152,0.118), ngCount=1->1, occHidden=True, emptyVis=True, drawReappear=True, movedAlt=True, returnedLastSlot=True`
   - `HBG2_NineteenJointPerBoneGripsAndMirroredWrists`: `joints=(R:19,L:19), distinctDeg=(F-R:44.2,R-N:24.1,F-N:34.3), trigIdx=(R:32.2/28.2,L:32.2/28.2), trigMidDrift=0.000, minAimDot=0.961, gc=0B`
   - `HBG3_SquirtsFaceLatchStereoVisionOcclusion`: `rootZ=0.220m, leftHit=True(0.096m), rightHit=True(0.096m), centerRel=(0.000,-0.065,0.220), radialOff=0.065m, offscreen=True, alphaLocal=0.62->detach=0.00, remoteAlpha=0.00`
   - `HBG4_TripleFurnitureHealthAndOneHitHeldItemSmash`: `tripleStats=True, survived2NonHeld=True, chairShattered1Hit=True (4/4 Pine 180HP=True), tableShatter1Hit=True (4/4 Oak 330HP=True, breakAudioCount=1)`
2. **`MainGameplaySceneBuilder.RebuildAndVerifyMainLobbyConfinement` (`EXIT=0`) — `9/9 PASS`** (`missingScripts=0`, `colliders=6`, `rb=0`, `grab=0`, `wpn=0`, `hol=0`).
3. **`HardeningPlaytestBatchPQAVerification.RunAllChecks` (`EXIT=0`) — `3/3 PASS`**.
4. **`HardeningBatchCQAVerification.RunAllChecks` (`EXIT=0`) — `4/4 PASS`**.
5. **`MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard` (`EXIT=0`) — `6/6 PASS`** (`hoverGC=0B`, `waistZ=True (-0.02m)`).
6. **`UnifiedRoadmapFinalQASuite.RunAllFinalChecks` (`EXIT=0`) — `8/8 PASS`** (`0 B` steady-state GC, `0` Material/Mesh leaks).

---

## 3. Lockstep Docs & Next Queued Batch
- **`docs/project-state.json`:** `JSON_VALID=True`, `HAS_BOM=False`, `http://localhost:8787/` `HTTP 200 OK`, `p7-batch-g` (`hb-g1`..`hb-g5`) marked `"done"` with Batch G tunables added.
- **`docs/MASTER_GDD.md`:** Updated `§3.3`, `§3.4`, `§5.1`, `§10`, and `§11` Change Log in lockstep.
- **Next Queued Roadmap Item (Awaiting Explicit Approval):** **Hardening Batch H (`p7-batch-h` — `HB-H1`..`HB-H3`)** — Multi-Room Full-VR Complex (`3–5` rooms + hallways), Multi-Room Teleportation / Doorway Graph Pathing, and Shared Host Wall/Window-Mounted Game Over Leaderboard + `1 ft` Floor VIP Radio.
