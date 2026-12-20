# BarricadeGameQuest — Active Architectural Audit & Hardening Roadmap (QA Gate HP Report + Batches C–D Queue)

- **Active Roadmap Milestone:** Phase 6 `p6-9` — Post-`p6-7` Full Codebase Hardening & Playtest Blocker Remediation (`Batches A -> B -> P -> C -> D`)
- **Current Checkpoint:** **`QA Gate HP` PASSED (`100%` across all 6 Headless Suites)** — Playtest Blocker Batch P (`HB-P1`, `HB-P2`, `HB-P3`), Hardening Batch B (`HB-B1`–`HB-B4`), and Hardening Batch A (`HB-A1`–`HB-A3`) are implemented, baked, and verified (`0` compiler errors/warnings, `0` `Testing` leaks, `0` Material/Mesh leaks). **HARD STOPPED at `QA Gate HP` awaiting user approval to proceed to Hardening Batch C (`HB-C1`–`HB-C4`, Medium #1–#5).**
- **Target Hardware Scope:** Strictly **Meta Quest 3 / 3S** (`72–90 FPS`, `< 120` draw calls, `< 250k` tris) and **Valve Index / Windows PCVR (OpenXR SteamVR)**.

---

## 1. Completed & Verified at `QA Gate HP` — Playtest Blocker Batch P (`HB-P1`–`HB-P3`)

### Playtest Blocker #1 (`HB-P1`) — World-Space Held Item/Hand Pose, Distinct `(1,1,1)` Weapon Anchors, Single Active Local Waist Belt & Visible Hanging Holstered Weapons (`DONE`)
- **Distinct `(1,1,1)` Child Weapon Anchors & Clean Prefab Roots (`WeaponPrefabBuilder.cs`, `VRWeaponInstance.cs`, `VRWeaponRecoilSpring.cs`):**
  - Rebuilt all 5 `Weapon_*.prefab` assets (`Weapon_NailGun`, `Weapon_Flashlight`, `Weapon_Revolver`, `Weapon_Shotgun`, `Weapon_Flaregun`) with clean `(1,1,1)` `Quaternion.identity` roots and distinct Unity child `Transform` anchors (`AttachPoint`, `MuzzlePoint`, `EjectionPort`, `ForegripPoint`) directly under `WeaponVisualRecoilPivot` (never pointing anchors or `triggerMesh`/`slideMesh`/`hammerMesh`/`cylinderMesh` at `Model` or FBX Empties).
  - Wrapped `Plank_Pine.prefab`, `Plank_Oak.prefab`, and `Plank_Reinforced.prefab` in clean `(1,1,1)` roots with `NetworkTransform.AuthorityMode = NetworkTransform.AuthorityModes.Owner` (`1`) and `MultiHandPhysicsGrab` Owner handoff so held planks never snap away from the hand.
- **Zero-Lag World-Space Held Pose & Non-Reparented `TacticalGloveVisual` (`VRHandGrabber.cs`, `VRHandPoseBlender.cs`, `VRWeaponGripProfile.cs`):**
  - Computed and applied held weapon/item poses strictly in **world space** from `handController.transform.position` and `handController.transform.rotation` in both `Update()` (immediately after `UpdateHandPose()` and inside `TryReturnToHolster()`) and `LateUpdate()`.
  - Eliminated re-parenting `VRHandPoseBlender.visualHandRoot` (`TacticalGloveVisual`) under weapon hierarchies; `visualHandRoot` stays parented under the controller at `(1,1,1)` scale and tracks `_lockedAnchor` 1:1 in world space (`maxGrabDist = 0.140m <= 0.25m` across all 5 weapons + `Plank_Pine` even when `XROrigin` is offset at `(0, 0, -2.5)`).
- **Single Active Local Waist Belt, Direct Slot-1 Starter Nail Gun Holstering & Translucent Hover Spheres (`VRWaistToolbeltHolsterSystem.cs`, `CoLocatedPlayerRig.cs`, `VRHolsterableItem.cs`, `RuntimeMaterialCache.cs`, `MainGameplayMatchController.cs`, `XROriginSceneHelper.cs`):**
  - Wired `LeftHand Controller` and `RightHand Controller` `VRHandGrabber.waistHolsterSystem` directly to `XROrigin`'s `VRWaistToolbeltHolsterSystem` (`ActiveLocalBelt`), keeping `CoLocatedPlayerRig`'s remote avatar belt and gloves strictly disabled unless `IsSpawned && !IsOwner` (`activeBelts = 1`).
  - Wave 1 Prep snaps each player's personal starter `Weapon_NailGun` directly into `Slot 1` (`index 0`) with all `Renderer`s enabled (`nailGuns = 1`, `0` loose ground duplicate) hanging naturally at `(76°, 0°, 0°)` hip pitch.
  - Fixed `VRWaistToolbeltHolsterSystem.OnDestroy()` destroying shared `RuntimeMaterialCache.UnlitTransparent`, hardened alpha blend states (`_ZWrite = 0`, `_SrcBlendAlpha = One`, `_DstBlendAlpha = OneMinusSrcAlpha`), and clamped occupied/idle hover sphere alpha to `0.055 <= 0.08` (eliminating the darkened halo bug).

### Playtest Blocker #2 (`HB-P2`) — `Squirts` Foot-Sole Floor Grounding (`0.0000m`), `Scurry` Locomotion Clip & Approved 5-Archetype Speed Ladder (`DONE`)
- **Zero-Sink Deformed Foot-Sole Calibration (`ZombiePortalTraversal.cs`, `ZombiePhysicalHitController.cs`, `ZombieBreachAndLimbAI.cs`, `LobbyExteriorZombieWanderer.cs`):**
  - Added leak-free `ZombieGroundProbe.MeasureFootSoleToRootOffsetY` (baking upright `SkinnedMeshRenderer` bounds once at spawn and immediately destroying the temporary probe `Mesh`) plus `SyncRootSupportColliderToFootSole`, grounding `Squirts`'s deformed lowest foot vertex squarely onto `floorY` (`lowestVertexY = 0.0000m` on `floorY = 0.00m`, `0` subterranean floor clipping).
  - Prioritized `Rig_mini_zombie|Scurry` (`Scurry`) before generic `"Walk"` lookup in both `ZombieBreachAndLimbAI` and `LobbyExteriorZombieWanderer`, locked `_animator.applyRootMotion = false`, and scaled `_clipPlayable.SetSpeed` proportionally to `baseMoveSpeed`.
- **Canonical 5-Archetype Speed Ladder Baked Everywhere (`ZombieBreachAndLimbAI.cs`, `VFXAndEntityPoolManager.cs`, `MainGameplaySceneBuilder.cs`, `Zombie_*.prefab`, `project-state.json`, `MASTER_GDD.md`):**
  - **Brutee (`Zombie_Brutee`):** `0.42 m/s` (`1.38 ft/s`)
  - **Watercooler (`Zombie_Watercooler`):** `0.58 m/s` (`1.90 ft/s`)
  - **Piñata (`Zombie_Pinata`):** `0.68 m/s` (`2.23 ft/s`)
  - **Tracksuit (`Zombie_Tracksuit`):** `1.15 m/s` (`3.77 ft/s`)
  - **Squirts (`Zombie_Squirts`):** `1.35 m/s` (`4.43 ft/s`)

### Playtest Blocker #3 (`HB-P3`) — Visible/Physical Breach Rift Nailing Frames & Wave 1 Rushed Odd-Angle Pre-Nailed Starter Barricades (`2–6` Destructible Planks) (`DONE`)
- **Splintered Inward Nailing Casing on Breach Rifts & MR Doors (`RoomPortalManager.cs`, `MRRoomBoundaryMeshBuilder.cs`):**
  - Added `RoomPortalManager.BuildSplinteredInwardNailingCasing` constructing `MR_SplinteredNailingFrame` (left/right vertical jambs + top header static `BoxCollider`s + jagged splinter trim accents using cached `RuntimeMaterialCache` materials, `0` `new Material()`, proud `-0.085m` inward along `-Z`) on every Breach Rift and MR Door while preserving MR Windows' `16 in` (`0.40m`) `MR_InwardSafetyNailingFrame`.
- **Wave 1 Rushed Odd-Angle Pre-Nailed Starter Planks (`MainGameplayMatchController.cs`, `NailableObject.cs`):**
  - Added `SpawnWave1RushedStarterBarricades(int matchSeed)` spawning `2..6` networked `Plank_Pine.prefab` boards across every active Window, Door, and Breach Rift on Wave 1 Prep, flush against each portal's inward nailing frame (against the `0.40m` safety frame on MR Windows) at hastily boarded odd angles (`±6.8°..±20.8°` tilt + staggered depth) with `2` real static-anchored `NailableObject` nails (`DriveStarterNailIntoBackingAuthoritative`, `IsAnchoredToStatic == true`, pooled `barricade_nail.fbx` visuals) per board.
- **Full-Opening Zero-Alloc Zombie Barricade Detection (`ZombieBreachAndLimbAI.cs`, `BarricadeGapAnalyzer.cs`):**
  - Upgraded portal barricade & gap probes to `Physics.OverlapBoxNonAlloc` (`0 B` GC) spanning `[sillY .. sillY + openingHeight]` and `[0m .. 0.54m]` inward `-Z` depth so `Watercooler`, `Brutee`, `Pinata`, and fallback `Tracksuit` immediately detect, crack (`WoodDamageCrackVisualizer`), and shatter pre-nailed starter boards while `Squirts` evaluates actual board gaps above `sillY`.

### `QA Gate HP` Verification Summary (`6/6` Headless Suites `EXIT=0`, `0` Compiler Errors/Warnings)
- `HardeningPlaytestBatchPQAVerification.RunAllChecks`: **`3/3 PASS`**
  - `HBP1_VisibleGrabHandAndSingleBeltHangingHolster`: `distinctAnchors=True, planksOwner=True, handsWired=True, maxGrabDist=0.140m, activeBelts=1, slot1Holstered=True (nailGuns=1), hoverAlpha=0.055`
  - `HBP2_SquirtsFloorSoleOffsetScurryAndSpeedLadder`: `prefabSpeeds=True (0.42<0.58<0.68<1.15<1.35), runtimeSpeeds=True, clip=Rig_mini_zombie|Scurry (scurry=True), lowestVertexY=0.0000m (target 0.00+/-0.03m, grounded=True)`
  - `HBP3_BreachRiftFramesAndOddAngleDestructibleStarterPlanks`: `portalsFramed=True, riftFrame=True, perPortal2To6=True (total=13), anchoredAndTilted=True (minTilt=7.7deg), detected=True, damaged=True, shattered=True`
- `MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard`: **`6/6 PASS`** (`scanned=102 scripts, managedNewMat=10, uncleanedLeaks=0, testingImports=0, hotPathViolations=0, unguardedOVR=0, freeSlot2=True, freeSlot3=True, hoverGC=0B`).
- `HardeningBatchAQAVerification.RunQAGateHA`: **`5/5 PASS`**.
- `HardeningBatchBQAVerification.RunQAGateHB`: **`4/4 PASS`**.
- `MainGameplaySceneBuilder.RebuildAndVerifyMainLobbyConfinement`: **`9/9 PASS`** (`Failures=0`).
- `UnifiedRoadmapFinalQASuite.RunAllFinalChecks`: **`8/8 PASS`** (`meshes=5/5, leaks=0, roomsPassed=20/20, steadyGC=0B`).

---

## 2. Previously Completed Hardening Batches (`DONE`)
- **Hardening Batch A (`HB-A1`–`HB-A3`, `QA Gate HA` `5/5 PASS`):** Always-Included Shaders, `PassthroughAndDepthBootstrap`-governed `ARSession`/`ARCameraManager`, OpenXR `HandTracking`, LAN `ConnectionApproval = true` parity, `-Z` inward `WindowSafetyZone`, MR Lobby pod registration, joining-client `MRRoomBoundaryMeshBuilder` sync, Full-VR mesh teardown, and live `EDIT MR SPACE`.
- **Hardening Batch B (`HB-B1`–`HB-B4`, `QA Gate HB` `4/4 PASS`):** `PerPlayerPopUpShopStation` `World3DPushButton` catalog & per-client spawning + Host-authoritative kill/wave Cash, NGO world-pose waist holstering + Owner `NetworkTransform` weapons & networked planks, victim-isolated per-client `PlayerHealthAndRevive` + unparented NGO `Squirts` face-latch, and sequential `Lobby.mp3 -> Lobby2.mp3` 3D VIP Radio playlist.

---

## 3. Pending Approved Queue — Hardening Batches C & D (Awaiting User Approval to Start Batch C)

### Hardening Batch C — Medium #1–#5 (`QA Gate HC` Next)
1. **`HB-C1` (Medium #1 & #2):** Live continuous aiming laser + surface reticle & polygon-clamped toolbar in `MRSpaceSetupWizardController` Steps 1–3; `(0,0,0)` MR `XROrigin` alignment; replicate `NetMatchRoomSeed`, `NetMatchRoomTheme`, and `NetNegotiatedRoomSize` on `WaveManager` for deterministic Full-VR multiplayer `ProceduralVRRoomGenerator` rooms.
2. **`HB-C2` (Medium #3):** Bind exterior zombies to exterior opposite-wall `PortalEntryAnchor`s until `OnPortalTraversalCompleted`; set `anchor.isDoor` strictly when `sillHeightMeters <= 0.05f`.
3. **`HB-C3` (Medium #4):** Co-op detached `PART_*` `BreakablePart` sync + `LoosePartCapManager` reset on `ReturnToLobby`; server-only `FurnitureDropCrate.UnpackRandomFurniture` with `NetworkObject.Spawn`; `IsServer` guard on `SharedZTokenDistributor.HandleWaveCompleted` (`1x` client Z-Tokens) + unified Z-Token persistence; networked match `FireExtinguisherTool` + `NetworkObject.Despawn` on `FlammableSurface` burnout.
4. **`HB-C4` (Medium #5):** Port `Occluded3DText.shader` to URP `HLSLPROGRAM` with full Single-Pass Instanced stereo macros; pooled Brutee hard-hat debris reset without destroying bone child meshes + `ConfigureArchetype` on dynamic `ZombiePhysicalHitController`; idle-source preference in `ComicAudioManager.PlayOneShot3D`; expanded/staggered `AudioOcclusionProbe` raycast buffer (`48`) skipping stopped sources.

### Hardening Batch D — Game Over Audio/Radio + Low #1–#2 (`QA Gate HD` Final)
1. **`HB-D0` (Game Over Audio & Universal VIP Radio Animation):** Restore `event_gameover_sting.wav` in-place from `ai/event_gameover_sting.wav` (`.wav.meta`-safe), import `music/Zombie Game Over.wav` as the Game Over radio track, attach universal `VIPRadioPlaybackAnimator` (`vip_radio.fbx` `Transmit` `PlayableGraph` active whenever any VIP Radio is playing audio across Lobby, Pop-Up Shop, Bonus Objective, and Game Over), and spawn the static non-grabbable Game Over VIP Radio prop.
2. **`HB-D1` (Low #1):** Replace desktop `OnGUI` `GameOverLeaderboardUI` with a 3D VR Game Over Scoreboard + **per-player compact 3D VR `World3DPushButton` Keyboard** (`A–Z`, `0–9`, `BKSP`, `CLEAR`, `SUBMIT`) so all players enter leaderboard names inside VR + NGO-safe networked `REPLAY` / `RETURN TO LOBBY` + VR Primary/A-button Point A/B capture during `JoinerTwoPointCalibration`.
3. **`HB-D2` (Low #2):** Pre-allocated mesh buffers (`0 B` GC) in `VRLeftHandHealthRingHUD.BuildArcMesh`; full client disconnect pod/station cleanup; interactive 3D controls on dynamic MR `LobbyFloatingPodManager` sub-tabs (`CONTROLS`, `ACCESS`, `AUDIO`, `Z-TOKENS`) + `CoLocatedPlayerRig.EquipCosmeticCatEars` wiring.
