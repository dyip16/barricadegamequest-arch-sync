# BarricadeGameQuest — Active Architectural Audit & Hardening Roadmap (QA Gate HB Report + Batches C–D Queue)

- **Active Roadmap Milestone:** Phase 6 `p6-9` — Post-p6-7 Full Codebase Hardening (`14` Approved `CODE CHECK` Items + `Lobby2.mp3` Audio Handoff across 4 Sequential QA-Gated Batches `A -> B -> C -> D`)
- **Current Checkpoint:** **`QA Gate HB` PASSED (`100%`)** — Hardening Batch B (**High #5–#7** + **`HB-B4` `Lobby2.mp3`**, tickets `HB-B1`, `HB-B2`, `HB-B3`, `HB-B4`) and Hardening Batch A (**High #1–#4**) are implemented, baked, and verified across all 5 headless QA suites (`0` compiler errors/warnings, `0` `Testing` leaks, `0` Material/Mesh leaks). **HARD STOPPED at `QA Gate HB` awaiting user approval to proceed to Hardening Batch C (`HB-C1`–`HB-C4`, Medium #1–#5).**
- **Target Hardware Scope:** Strictly **Meta Quest 3 / 3S** (`72–90 FPS`, `< 120` draw calls, `< 250k` tris) and **Valve Index / Windows PCVR (OpenXR SteamVR)**.

---

## 1. Completed & Verified at `QA Gate HB` — Hardening Batch B (`HB-B1`–`HB-B4`)

### High #5 (`HB-B1`) — `PerPlayerPopUpShopStation` 3D Catalog Buttons, Per-Client Stations & Kill/Wave Cash (`DONE`)
- **`PerPlayerPopUpShopStation.cs` & `RuntimeMaterialCache.cs`:** Added cached shared `RuntimeMaterialCache.UnlitTransparent` (`0` `new Material()` across shop forcefields and `VRWaistToolbeltHolsterSystem` hover spheres) and attached tactile `BarricadeGameQuest.XR.World3DPushButton` catalog boards (`Flashlight $50`, `Pistol $120`, `Shotgun $220`, `Flaregun $380`, `1 Z-Token $150`, Wave 2+ `Drop Crate $60` disabled/labeled `[WAVE 2+]` on Wave 1 Break) plus `"NEXT WAVE / READY"` (`TryPressReadyAtStation` -> `WaveManager.SetPlayerShopReady` / `SetPlayerShopReadyServerRpc` + `TriggerPressReadyAnimation`) and throttled `0.25s` zero-alloc live `balanceSignText` updates.
- **Per-Client Spawning (`EnsureStationsForAllActivePlayers`):** Spawns and positions a collision-free `PerPlayerPopUpShopStation` for **every** active player (`0UL` in Solo, or every active `CoLocatedPlayerRig.OwnerClientId` / connected client in Multiplayer) using `MRPlayspaceStationPlanner` in MR Mode and safe interior player-facing / perimeter slots in Full-VR Mode, enforcing owner-only privacy forcefield repel on cross-station button presses and spoofed `ServerRpc`s.
- **Host-Authoritative Match Cash (`PopUpShopEconomy.cs`, `ZombiePhysicalHitController.cs`, `MainGameplayMatchController.cs`):** Aligned canonical catalog prices with `project-state.json`, wired Host-authoritative archetype kill Cash (`Watercooler $20`, `Tracksuit $25`, `Squirts $30`, `Pinata $45`, `Brutee $60`, plus `+$5` team assist bonus to active teammates) and guaranteed Wave Clear Cash payouts (`$75 + completedWave * $25` to all active survivors), replicating balances to `CoLocatedPlayerRig.Cash`.

### High #6 (`HB-B2`) — Networked Wave 1 Weapons & Planks, NGO World-Pose Holstering & Owner `NetworkTransform` (`DONE`)
- **NGO-Safe Non-Parented Waist Holstering (`VRHolsterableItem.cs`):** When `NetworkObject.IsSpawned`, `SnapToHolsterSocket` never parents under non-networked `XROrigin/VRWaistToolbelt` (`transform.parent == null`, `0` NGO `InvalidParentException`), claiming Owner authority and tracking `_holsteredSocketAnchor` 1:1 in `LateUpdate()`.
- **Owner-Authoritative Weapon `NetworkTransform` & Ownership Lifecycle (`WeaponPrefabBuilder.cs`, `MultiHandPhysicsGrab.cs`):** Rebuilt all 5 `Weapon_*.prefab` assets (`Weapon_NailGun`, `Weapon_Flashlight`, `Weapon_Revolver`, `Weapon_Shotgun`, `Weapon_Flaregun`) with `NetworkTransform.AuthorityMode = NetworkTransform.AuthorityModes.Owner`, `< 6 kg`, and `allowForcedGripSlip = false`. Added `RequestGrabOrHolsterOwnershipServerRpc(RequireOwnership = false)` (`NetworkObject.ChangeOwnership(requesterId)` + kinematic non-owner follower lock so Host gravity never fights client-held/holstered weapons) and `ReleaseOwnershipAndApplyVelocityServerRpc(RequireOwnership = false)` (returning ownership to `ServerClientId` with authoritative throw velocity when dropped loose or displaced from a swapped belt slot).
- **Canonical Networked Plank Prefabs & Per-Player Wave 1 Starter Kit (`WeaponPrefabBuilder.cs`, `MainGameplaySceneBuilder.cs`, `MainGameplayMatchController.cs`):** Built `Plank_Pine.prefab` (`1.4 kg`), `Plank_Oak.prefab` (`1.6 kg`), and `Plank_Reinforced.prefab` (`1.8 kg`) with `NetworkObject`, `NetworkTransform`, fitted `BoxCollider`, zero-slip `MultiHandPhysicsGrab`, `NailableObject`, and `WoodDamageCrackVisualizer`; registered all 3 in `DefaultNetworkPrefabsList.asset` (`23` networked prefabs total) and re-wired `MainGameplayMatchController` to spawn each connected player's starter `Weapon_NailGun` (`ownerClientId = clientId`) + networked starter planks authoritatively on Wave 1 Prep.

### High #7 (`HB-B3`) — Single-Owner Per-Client `PlayerHealthAndRevive`, Solo Fire/Haze Parity & NGO `Squirts` Face-Latch (`DONE`)
- **Victim-Isolated Health, Fire & Piñata Haze (`PlayerHealthAndRevive.cs`, `CoLocatedPlayerRig.cs`, `PlayerFireStatus.cs`, `PinataHallucinationManager.cs`, `VRLeftHandHealthRingHUD.cs`, `XROriginSceneHelper.cs`):**
  - Extracted `PlayerFireStatus` into its own dedicated `PlayerFireStatus.cs` file (fixing Unity `MonoScript` serialization on both `NetworkPlayerRig.prefab` and Solo `XROrigin`) and attached `PlayerFireStatus` + `PinataHallucinationManager` onto Solo `XROrigin`.
  - Bound `CoLocatedPlayerRig`'s `PlayerHealthAndRevive` (`clientId = OwnerClientId`, `enableLocalDamageFeedback = IsOwner`, `LocalInstance` assigned strictly when `IsOwner`) while deferring standalone `XROrigin` health/fire/haze components during active multiplayer sessions; added targeted victim-only `ClientRpc`s for damage haptics/SFX/red overlay, revive feedback, and Piñata explosion haze so hitting Player 2 never flashes Host's screen or wrist HUD; wired `3.0s` VR teammate hand-proximity hold revive (`RequestTeammateReviveTickServerRpc`) and Z-Token self-revive (`RequestSelfReviveWithZTokensServerRpc`).
- **NGO-Safe `Squirts` Face-Latch (`ZombieBreachAndLimbAI.cs`, `VRHandGrabber.cs`):** Replaced `transform.SetParent(playerHead)` on spawned `NetworkObject` `Squirts` with replicated `NetIsLatchedToFace` + `NetLatchedVictimClientId`, world-space head-anchor pose tracking in `FixedUpdate`/`LateUpdate`, automatic detach on victim `Downed`, and `RequestDetachFromFaceServerRpc(RequireOwnership = false)` wired into `VRHandGrabber.TryGrabAndDetachLatchedSquirts()`.

### Audio Handoff (`HB-B4`) — Sequential `Lobby.mp3` -> `Lobby2.mp3` 3D VIP Radio Playlist (`DONE`)
- **`BGMusicManager.cs` & `MainGameplaySceneBuilder.cs`:** Imported `Lobby2.mp3` and wired `BGMusicManager.lobbyTrack2` in `MainGameplay.unity`; advances sequentially `Lobby.mp3 -> Lobby2.mp3 -> Lobby.mp3` through `localizedLobbyRadio` (`VIPRadioAudioProfile` lo-fi bandpass DSP at `0.325` volume + `AudioOcclusionProbe`, zero-alloc `Update` completion polling, and single-track `loop = true` fallback if `lobbyTrack2 == null`).

### `QA Gate HB` Verification Summary (`5/5` Headless Suites `EXIT=0`, `0` Compiler Errors/Warnings)
- `HardeningBatchBQAVerification.RunAllChecks`: **`4/4 PASS`**
  - `HBB1_ShopButtonsOwnershipAndKillCash`: `zeroNewMat=True, cashAccrual=True (p0=$165, p1=$125), stations=2, buttons=True, wave1CrateGated=True, wave2CrateOpen=True, crossBlocked=True, ownBuy=True, ready=True`
  - `HBB2_NetworkedStarterLoadoutHolsterAndOwnerTransform`: `prefabsRegistered=True, weaponsOwnerAuth=True, planksValid=True, sceneWired=True, perPlayerSpawn=True, worldPoseHolster=True`
  - `HBB3_PerClientHealthAndSquirtsFaceLatch`: `soloStatusParity=True, victimIsolated=True, pinataIsolated=True, unparentedLatch=True, worldFollow=True, rpcDetach=True, downedDetach=True, teammateRevive=True`
  - `HBB4_LobbyPlaylistSequentialLoop`: `clipsAndRadioWired=True, Lobby->Lobby2->Lobby=True, singleTrackFallback=True`
- `MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard`: **`6/6 PASS`** (`scanned=102 scripts, managedNewMat=10, uncleanedLeaks=0, testingImports=0, hotPathViolations=0, unguardedOVR=0, hoverGC=0B`).
- `HardeningBatchAQAVerification.RunQAGateHA`: **`5/5 PASS`** (`0` regressions across Always-Included Shaders, ARSession/Passthrough + OpenXR Hands, `ConnectionApproval` parity, `-Z` `WindowSafetyZone`, and MR Lobby pods/cutouts/live edit).
- `MainGameplaySceneBuilder.RebuildAndVerifyMainLobbyConfinement`: **`9/9 PASS`** (`missingScripts=0`, static lobby props, VIP Radio DSP & `Lobby2.mp3` wired).
- `UnifiedRoadmapFinalQASuite.RunAllFinalChecks`: **`8/8 PASS`** (`meshes=5/5, leaks=0, roomsPassed=20/20, steadyGC=0B`).

---

## 2. Previously Completed — Hardening Batch A (`HB-A1`–`HB-A3`, High #1–#4) (`DONE`)
- **`HB-A1` (High #1):** Always-Included Shaders (`MRPassthroughDepthOccluder`, `Occluded3DText`, `ComicHorrorToon`), `PassthroughAndDepthBootstrap`-governed `ARSession`/`ARCameraManager`/`AROcclusionManager`, and OpenXR `HandTracking` on Android & Standalone.
- **`HB-A2` (High #2 & #3):** LAN `ConnectionApproval = true` + 2-byte capability payload parity across Host/Client, and `-Z` inward room axis alignment on `WindowSafetyZone` & `RoomPortalManager`.
- **`HB-A3` (High #4):** Sorted `CoLocatedPlayerRig` MR pod planning, joining-client `MRRoomBoundaryMeshBuilder` wall-cutout sync, Full-VR mesh/collider teardown, and live in-session `EDIT MR SPACE`.

---

## 3. Pending Approved Queue — Hardening Batches C & D (Awaiting User Approval to Start Batch C)

### Hardening Batch C — Medium #1–#5 (`QA Gate HC` Next)
1. **Medium #1 & #2 (`HB-C1`):** Live aiming laser + surface reticle & polygon-clamped toolbar in `MRSpaceSetupWizardController` Steps 1–3; `(0,0,0)` MR `XROrigin` alignment; replicate `NetMatchRoomSeed`, `NetMatchRoomTheme`, and `NetNegotiatedRoomSize` on `WaveManager` for deterministic Full-VR multiplayer `ProceduralVRRoomGenerator` rooms.
2. **Medium #3 (`HB-C2`):** Bind exterior zombies to exterior `PortalEntryAnchor`s until `OnPortalTraversalCompleted`; probe window barricades at `portal.transform.position.y` across `0..0.45m` inward safety depth; set `anchor.isDoor` strictly when `sillHeightMeters <= 0.05f`.
3. **Medium #4 (`HB-C3`):** Co-op detached `BreakablePart` sync + `LoosePartCapManager` reset on `ReturnToLobby`; server-only `FurnitureDropCrate.UnpackRandomFurniture` with `NetworkObject.Spawn`; `IsServer` guard on `SharedZTokenDistributor.HandleWaveCompleted` (fixing `2x` client Z-Tokens) + unified Z-Token persistence; networked match `FireExtinguisherTool` + `NetworkObject.Despawn` on `FlammableSurface` burnout.
4. **Medium #5 (`HB-C4`):** Port `Occluded3DText.shader` to URP `HLSLPROGRAM` with full Single-Pass Instanced stereo macros; pooled Brute hard-hat debris without destroying bone child meshes + `ConfigureArchetype` on dynamic `ZombiePhysicalHitController`; idle-source preference in `ComicAudioManager.PlayOneShot3D`; expanded/staggered `AudioOcclusionProbe` raycast buffer (`48`) skipping stopped sources.

### Hardening Batch D — Low #1–#2 (`QA Gate HD` Final)
1. **Low #1 (`HB-D1`):** VR controller Primary/A-button Point A/B capture during `JoinerTwoPointCalibration` (waiting for `MRRoomLayoutNetworkSync.IsSpawned`); NGO-safe Game Over *Replay* / *Return to Lobby* transitions; 3D VR world-space Game Over leaderboard & live `ArcadeLeaderboardManager` stat hooks.
2. **Low #2 (`HB-D2`):** Pre-allocated mesh buffers (`0 B` GC) in `VRLeftHandHealthRingHUD.BuildArcMesh`; full client disconnect slot/station cleanup; interactive 3D controls on dynamic MR `LobbyFloatingPodManager` sub-tabs (`CONTROLS`, `ACCESS`, `AUDIO`, `Z-TOKENS`) + `CoLocatedPlayerRig.EquipCosmeticCatEars` wiring.
