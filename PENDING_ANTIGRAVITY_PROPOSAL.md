# QA Gate HC — Hardening Batch C Verification Report (`HB-C1`..`HB-C4`)

**Status:** **HARD STOP — PAUSED AT QA GATE HC (Awaiting User Approval for Hardening Batch D)**
**Date:** `2026-12-20`
**Scope Completed:** `HB-C1` (Medium #1 & #2 + 5 SFX), `HB-C2` (Medium #3 + 3 SFX), `HB-C3a` (Medium #4 Part 1 + 7 Furniture Foley), `HB-C3b` (Medium #4 Part 2 + 3 Tool/Fire SFX), `HB-C4` (Medium #5)

---

## 1. Summary of Changes Implemented

### `HB-C1` — MR Wizard Continuous Aiming Laser/Polygon Clamping + Synced Full-VR Multiplayer Room Blueprint
* **`MRSpaceSetupWizardController.cs` + `DevRoomVRPointerInteractor.cs`:**
  * Added zero-allocation continuous aiming laser (`MRWizard_ContinuousAimLaser`) + surface hit dot (`MRWizard_SurfaceHitReticle`) using `RuntimeMaterialCache.SpritesDefault` / `UnlitOpaque` + `MaterialPropertyBlock` (`0` `new Material()`) onto floor planes (`Y = floorY`) and mapped vertical wall planes while yielding cleanly whenever aimed at a `World3DPushButton`.
  * Aligned `XROrigin` to `(0, 0, 0)` on MR entry (`RecenterXROriginForMR()` + `MainGameplayMatchController.SyncEnvironmentForCurrentState`) and transformed OpenXR Guardian boundary vertices through `XROrigin` world space via `ConvertGuardianBoundaryToFloorPolygonXZ`.
  * Clamped the floating Wizard toolbar strictly inside `WorkingProfile.floorPolygonXZ` (`ComputeClampedToolbarPosition`, inset with clear HMD line-of-sight across convex and L-shaped polygons).
  * Wired `xr_portal_stamp_window`, `xr_portal_stamp_door`, and `xr_portal_clear` via `ComicAudioManager`.
* **`WaveManager.cs` + `MainGameplayMatchController.cs`:**
  * Added `NetMatchRoomSeed`, `NetMatchRoomTheme`, and `NetNegotiatedRoomSize` `NetworkVariable`s on `WaveManager`, configured authoritatively on the Host before Wave 1 Prep so Host and all Clients build bit-identical `ProceduralVRRoomGenerator` rooms (`0` local `Environment.TickCount` divergence).
  * Wired `event_ready_countdown_tick` (once per integer second during final `5s` of Prep/Shop countdowns) and `event_wave_clear_jingle` on wave completion.

### `HB-C2` — Opposite-Wall Exterior Portal Binding, `<= 0.05m` Sill Rule & Zombie/Profile SFX
* **`ZombiePortalTraversal.cs` + `ZombieBreachAndLimbAI.cs`:**
  * Added dynamic `PortalEntryAnchor.WorldInwardDirection` derived from `RoomPortalManager.GetInwardWorldDirection(transform)` (`-Z` = interior room, `+Z` = exterior outdoors).
  * Fixed opposite-wall exterior portal binding (`ComputeExteriorPortalGoal` exterior apron flank routing + `OnPortalTraversalCompleted` callback binding): exterior zombies (`HasEnteredCabin == false`) never prematurely flip `HasEnteredCabin = true` from a single portal half-space `Dot` check or ram solid exterior walls, while keeping `HB-P3`'s `[sillY .. sillY + openingHeight]` and `[0 .. 0.54m]` `OverlapBoxNonAlloc` portal barricade probe intact.
  * Wired throttled `shambler_groan` on `Watercooler` attacks/smashes (`0.55s` global cooldown) and `mini_chomp` on `Squirts` `2 DPS` face-latch bite ticks.
* **`RoomPortalManager.cs` + `ProceduralVRRoomGenerator.cs`:**
  * Enforced strict `anchor.isDoor = (effectiveSill <= 0.05f)` so `FloorToCeiling` windows (`0.15m` curb) execute climb/step traversal cleanly instead of snagging walking zombies.
  * Wired `lobby_profile_swap` in `RoomPortalManager.ApplyProfile` when swapping active room profiles.

### `HB-C3a` — Co-Op Networked Detached `PART_*` Planks, `LoosePartCapManager` Reset & Server `FurnitureDropCrate`
* **`ModularBreakableFurniture.cs` + `LoosePartCapManager.cs` + `StaticRegistryResetter.cs` + `MainGameplayMatchController.cs`:**
  * In NGO multiplayer, detached `PART_*` children hide across all peers via `DetachedPartMask` and the Server spawns an authoritative networked nailable plank (`NetworkObject.Spawn`, Owner `NetworkTransform`, `< 6 kg` zero-slip `MultiHandPhysicsGrab`, replicated `PART_*` `sharedMesh`/bounds via `SyncDetachedPartVisualClientRpc`).
  * Hardened `LoosePartCapManager` (`MaxLooseParts = 45`, Server `NetworkObject.Despawn`, `ClearAll()` wired into `MainGameplayMatchController.ClearMatchObjects()` and `StaticRegistryResetter`).
  * Wired archetype-matched furniture Foley (`bed_spring_creak`, `chair_clatter`, `couch_cushion_thud`, `dresser_drawer_rattle`, `shelf_wood_clatter`) + throttled (`>= 0.45s`) `furniture_heavy_drag` for intact `>= 8 kg` furniture sliding at `>= 0.55 m/s` on floors.
* **`FurnitureDropCrate.cs`:**
  * Upgraded to `NetworkBehaviour` (`RequestUnpackServerRpc(RequireOwnership = false)` -> server-only `UnpackRandomFurniture()` spawning `4..7` `FURN_*` + `3..6` `Plank_*` via `NetworkObject.Spawn()` -> `OnCrateUnpackedClientRpc` break VFX + `furniture_drop_spawn` SFX -> `NetworkObject.Despawn()`).

### `HB-C3b` — `1x` Client Wave Z-Tokens & Networked Match `FireExtinguisherTool`
* **`SharedZTokenDistributor.cs`:**
  * Added `IsServer` guard in `HandleWaveCompleted` and `AwardSharedZTokens` so non-host clients receive an exact `1x` (`+2`) wave-complete payout via `AwardSharedZTokensClientRpc` persisted to `PlayerProfilePersistence`.
* **`WeaponPrefabBuilder.cs` + `MainGameplaySceneBuilder.cs` + `MainGameplayMatchController.cs` + `FireExtinguisherTool.cs` + `FlammableSurface.cs`:**
  * Built canonical `Weapon_FireExtinguisher.prefab` (`fire_extinguisher.fbx` + `WeaponDef_FireExtinguisher.asset` + `NetworkObject` + `NetworkTransform(Owner)` + `MultiHandPhysicsGrab` + `FireExtinguisherTool` `30s` wall-mount auto-return), registered in **both** `Assets/_Project/Data/DefaultNetworkPrefabsList.asset` and `Assets/DefaultNetworkPrefabs.asset`, and mounted in Full-VR & MR match rooms via `SpawnMatchWallMountedFireExtinguisher`.
  * Added Server `NetworkObject.Despawn` cleanup on `FlammableSurface` burnout (`0` leaks).
  * Wired `extinguisher_pin_pull` (unmount), `wall_mount_latch` (remount), and `flare_sizzle` (ignition).

### `HB-C4` — URP Stereo `Occluded3DText.shader`, Pooled Brutee Hard-Hat Reset & Spatial Audio / Occlusion Hardening
* **`Occluded3DText.shader`:** Converted to URP `HLSLPROGRAM` (`Core.hlsl`, `CBUFFER_START(UnityPerMaterial)`, all 4 Single-Pass Instanced stereo macros).
* **`ZombiePhysicalHitController.cs`:** Converted Brutee hard-hat pop-off to non-destructive `SetActive(false)` + pooled temporary debris (`<= 1.5s`, `0` `new Material()`), restored visible hard-hat + `2` armor hits on `ResetForPoolReuse`, and added `ConfigureArchetype`.
* **`ComicAudioManager.cs` + `AudioOcclusionProbe.cs`:** Preferred idle (`!isPlaying`) voices in `PlayOneShot3D`; skipped raycasts on stopped `AudioSource`s, staggered initial probe timers, expanded static `RaycastHit[]` buffer to `48` (`0 B` GC), and filtered `Zombie`/`Player`/ragdoll (`CharacterJoint`) colliders.

---

## 2. Automated Headless QA Gate HC Verification Results (`7/7 Suites PASS`, `0` Compiler Errors/Warnings)

| Suite | Result | Key Metrics |
| :--- | :--- | :--- |
| **`HardeningBatchCQAVerification.RunAllChecks`** | **`4/4 PASS` (`EXIT=0`)** | `HBC1`: `xrRecentered=True, guardianWorld=True, floorLaser=True, wallLaser=True, toolbarInsideLPoly=True, stampSfx=True, zeroNewMats=True (5->5), syncedVRBlueprint=True, countdownTick=True, waveClear=True`<br>`HBC2`: `profileSwapSfx=True, sillRuleOk=True, oppositeWallExterior=True, barricadeProbeIntact=True, shamblerGroan=True, miniChomp=True`<br>`HBC3`: `foleyMap=True, drag=True, bedFoley=True, detachedReg=True, cap45=True, capClear=True, crateNet=True, crateUnpack=True, zToken1x=True, extPrefab=True, regBothLists=True, mounted=True, pinPull=True, flareSizzle=True, exting=True, latch=True`<br>`HBC4`: `shaderMacros=True, shaderCompiled=True, hatPopNonDestructive=True, hatRestored=True, idleVoice=True, skippedSilent=True, buf48=True (48), wallBehind32Zombies=True, probeGC=0B` |
| **`MT23ArchitectureAndPerformanceGuard`** | **`6/6 PASS` (`EXIT=0`)** | `0` Testing imports in production assemblies, `0` Material leaks, `0` hot-path violations, `0 B` hover GC |
| **`HardeningBatchAQAVerification`** | **`5/5 PASS` (`EXIT=0`)** | Always-Included Shaders, OpenXR Hands, LAN `ConnectionApproval`, `-Z` `WindowSafetyZone`, MR client cutout sync (`3/3` meshes destroyed) |
| **`HardeningBatchBQAVerification`** | **`4/4 PASS` (`EXIT=0`)** | Shop buttons/forcefield/kill cash, Owner `NetworkTransform` & unparented holstering, victim-isolated health & NGO `Squirts` face-latch, `Lobby -> Lobby2 -> Lobby` playlist |
| **`HardeningPlaytestBatchPQAVerification`** | **`3/3 PASS` (`EXIT=0`)** | World-space grab/gloves/single belt, `Squirts` `0.0000m` sole & 5-archetype speed ladder, Breach Rift frames & Wave 1 odd-angle pre-nailed starter planks |
| **`MainGameplaySceneBuilder.RebuildAndVerifyMainLobbyConfinement`** | **`9/9 PASS` (`EXIT=0`)** | `Failures=0` |
| **`UnifiedRoadmapFinalQASuite`** | **`8/8 PASS` (`EXIT=0`)** | `20/20` convex & L-shaped 6-player MR rooms, `120` slots, `0` violations, `0 B` steady GC |
| **Compiler Warnings (`Assets/_Project`)** | **`0`** | `PROJECT_CS_WARNINGS=0` |

---

## 3. Queued Next Batch — Awaiting Approval at QA Gate HC

### Hardening Batch D (`HB-D0`–`HB-D2` -> **HARD STOP at `QA Gate HD`**)
1. **`HB-D0` (Game Over Audio & Universal VIP Radio Animation):** Restore `event_gameover_sting.wav` in-place (`.wav.meta`-safe), import `music/Zombie Game Over.wav` as the Game Over radio track, attach a universal `VIPRadioPlaybackAnimator` (`vip_radio.fbx` `Transmit` `PlayableGraph` active whenever any VIP Radio plays audio across Lobby, Pop-Up Shop, Bonus Objective, and Game Over), and spawn the static non-grabbable Game Over VIP Radio prop.
2. **`HB-D1` (Low #1 — 3D VR Game Over Scoreboard + Per-Player 3D Keyboard & Calibration UX):** Replace desktop `OnGUI` `GameOverLeaderboardUI` with a 3D VR Game Over Scoreboard + per-player compact 3D VR `World3DPushButton` Keyboard (`A–Z`, `0–9`, `BKSP`, `CLEAR`, `SUBMIT`), live `ArcadeLeaderboardManager` stat hooks, NGO-safe networked `REPLAY` / `RETURN TO LOBBY`, and Primary-button Point A/B capture during `JoinerTwoPointCalibration`.
3. **`HB-D2` (Low #2 — Zero-Alloc Health Ring, Disconnect Cleanup & MR Pod Sub-Tabs):** Pre-allocate mesh buffers (`0 B` GC) in `VRLeftHandHealthRingHUD.BuildArcMesh`, add full client disconnect pod/station cleanup, and wire interactive 3D `World3DPushButton` controls on dynamic MR `LobbyFloatingPodManager` sub-tabs (`CONTROLS`, `ACCESS`, `AUDIO`, `Z-TOKENS`) + `CoLocatedPlayerRig.EquipCosmeticCatEars`.
