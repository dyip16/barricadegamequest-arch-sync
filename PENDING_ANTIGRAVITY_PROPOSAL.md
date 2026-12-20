# BarricadeGameQuest — Active Architectural Audit & Hardening Roadmap (QA Gate HA Report + Batches B–D Queue)

- **Active Roadmap Milestone:** Phase 6 `p6-9` — Post-p6-7 Full Codebase Hardening (`14` Approved `CODE CHECK` Items across 4 Sequential QA-Gated Batches `A -> B -> C -> D`)
- **Current Checkpoint:** **`QA Gate HA` PASSED (`100%`)** — Hardening Batch A (**High #1–#4**, tickets `HB-A1`, `HB-A2`, `HB-A3`) is implemented and verified. Holding before code edits/builds; **`HB-B-Audio` (`Lobby2.mp3` sequential Lobby playlist)** is queued immediately after **Hardening Batch B (`HB-B1`–`HB-B3`, High #5–#7)**.
- **Target Hardware Scope:** Strictly **Meta Quest 3 / 3S** (`72–90 FPS`, `< 120` draw calls, `< 250k` tris) and **Valve Index / Windows PCVR (OpenXR SteamVR)**.

---

## 1. Completed & Verified at `QA Gate HA` — Hardening Batch A (High #1–#4)

### High #1 (`HB-A1`) — Quest 3 APK Passthrough, Always-Included Shaders & OpenXR Hands (`DONE`)
- **`ProjectSettings/GraphicsSettings.asset`:** Added `MRPassthroughDepthOccluder.shader`, `Occluded3DText.shader`, and `ComicHorrorToon.shader` to `m_AlwaysIncludedShaders` (`10` shaders total; `0` stripped runtime shaders in standalone Quest 3 APK builds).
- **`PassthroughAndDepthBootstrap.cs` & `MainGameplaySceneBuilder.cs`:** Baked disabled-by-default `ARSession`, `ARCameraManager`, and `AROcclusionManager` wired exclusively through `PassthroughAndDepthBootstrap` (`[DefaultExecutionOrder(-90)]`). Enforced hard desktop standalone guard (`WindowsPlayer`/`LinuxPlayer`/`OSXPlayer`) and Full-VR disablement so Valve Index and Quest Full-VR never initialize AR subsystems; added non-blocking Android `com.oculus.permission.USE_SCENE` check for `AROcclusionManager`.
- **`OpenXR Package Settings.asset`:** Enabled `HandTracking Android`, `HandTracking Standalone`, and `DisplayUtilitiesFeature Android` while keeping `OculusTouchControllerProfile`, `MetaQuestTouchPlusControllerProfile`, and `ValveIndexControllerProfile` active and Standalone Meta AR features strictly disabled (`m_enabled: 0`).

### High #2 (`HB-A2`) — LAN `ConnectionApproval` Parity & Headset Policy Handshake (`DONE`)
- **`DualModeNetworkManager.cs` & `MainGameplaySceneBuilder.cs`:** Enabled `ConnectionApproval = true` across baked `NetworkManager`, `Awake()`, `StartHosting()`, and `JoinLanHost()` (prior to `StartClient()`), transmitting a 2-byte capability payload (`supportsPassthrough`, `activeMode`) in `NetworkConfig.ConnectionData` so `MultiplayerMROnly` rejects non-MR headsets cleanly and `MultiplayerMixedFullVR` forces Full-VR without NGO config-hash disconnects.

### High #3 (`HB-A2`) — Canonical `-Z` Inward `WindowSafetyZone` & `RoomPortalManager` Frame (`DONE`)
- **`WindowSafetyZone.cs` & `RoomPortalManager.cs`:** Unified portal coordinate convention to **`-Z` (`-transform.forward`) = interior room** and **`+Z` (`+transform.forward`) = exterior outdoors**. Positioned `16 in` (`0.40m`) inward nailing stand-off rails (`MR_InwardSafetyNailingFrame`), inward proximity/gentle-tap trigger checks (`inwardDistanceMeters = -localPos.z`), and room-facing `"GLASS!\nSTEP BACK"` warning overlay along `-Z`.

### High #4 (`HB-A3`) — MR Lobby Pod Registration, Joining-Client Wall Cutouts & Live `EDIT MR SPACE` (`DONE`)
- **`MRRoomLayoutNetworkSync.cs`, `LobbyFloatingPodManager.cs`, `SessionLaunchGateController.cs`, `MainGameplayMatchController.cs`:**
  - Deterministically sorted active `CoLocatedPlayerRig` client IDs before `MRPlayspaceStationPlanner.PlanSlotsForPlayers` and preserved `SessionForcedFullVR` across player registration.
  - Invoked `MRRoomBoundaryMeshBuilder.BuildFromProfile` on joining MR clients inside `ReceiveRoomLayoutClientRpc` and explicitly tore down MR wall/floor colliders + procedural `_generatedMeshes` whenever switching to Full-VR.
  - Wired `EDIT MR SPACE` (`ReopenMRSpaceSetupFromLobby()`) to pre-seed `MRSpaceSetupWizardController.BeginWizard(seedProfile)` and update `RoomProfilePersistence`, `MRRoomBoundaryMeshBuilder`, `MRRoomLayoutNetworkSync`, and pod slots live in-session without calling `StartHost()` twice.

### `QA Gate HA` Verification Summary (`6/6` Headless Suites `EXIT=0`, `0` Compiler Errors/Warnings)
- `HardeningBatchAQAVerification.RunAllChecks`: **`5/5 PASS`** (`HBA1_AlwaysIncludedShaders`, `HBA1_PassthroughAndOpenXRHands`, `HBA2_ConnectionApprovalParity`, `HBA2_WindowSafetyZoneMinusZ`, `HBA3_MRLobbyPodsClientSyncAndLiveEdit` — `meshesCreated=3, meshesDestroyed=3`).
- `MainGameplaySceneBuilder.RebuildAndVerifyMainLobbyConfinement`: **`9/9 PASS`**.
- `MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard`: **`6/6 PASS`** (`testingImports=0`, `hotPathViolations=0`, `unguardedOVR=0`, `uncleanedLeaks=0`).
- `UnifiedRoadmapFinalQASuite.RunAllFinalChecks`: **`8/8 PASS`** (`mixedForcedVR=True`, `meshes=5/5`, `leaks=0`, `steadyGC=0B`).
- `Batch2AlignmentPassthroughZTokenVerification` & `Batch3LaunchGateAndRoomSchemaVerification`: **`100% PASS`**.

---

## 2. Pending Approved Queue — Hardening Batches B, C & D (Awaiting Batch-by-Batch Execution)

### Hardening Batch B — High #5, #6, #7 (`QA Gate HB` Next)
1. **High #5 (`HB-B1` — `PerPlayerPopUpShopStation` 3D Catalog Buttons, Per-Client Spawning & Kill/Wave Cash Economy):**
   - Attach tactile `World3DPushButton` catalog buttons onto each spawned `PerPlayerPopUpShopStation` (`Flashlight $50`, `Pistol $120`, `Shotgun $220`, `Flaregun $380`, `Drop Crate $60`, `1 Z-Token $150`, plus `"NEXT WAVE / READY"`) wired to `TryPurchaseAtStation` / `RequestShopPurchaseServerRpc` (`0` `new Material()`).
   - Fix `MainGameplayMatchController.HandleShoppingBreakStarted` to spawn/position a `PerPlayerPopUpShopStation` for every active player (`0UL` + connected `CoLocatedPlayerRig` client IDs) at their `MRPlayspaceStationPlanner` slot in MR Mode.
   - Award Host-authoritative match Cash via `PopUpShopEconomy` on zombie kills (scaled by archetype) and wave completion.
2. **High #6 (`HB-B2` — Multiplayer Wave 1 Starter Weapons/Planks, NGO-Safe World-Pose Belt Holstering & Owner `NetworkTransform`):**
   - Fix `VRHolsterableItem.SnapToHolsterSocket` to track `_holsteredSocketAnchor` in world space via `LateUpdate` when `NetworkObject.IsSpawned` instead of `transform.SetParent(socketAnchor)` under non-networked `XROrigin/VRWaistToolbelt` (avoiding NGO `InvalidParentException`), and release ownership cleanly when displacing swapped items.
   - Configure `WeaponPrefabBuilder.cs` + all 5 weapon prefabs for Owner-authoritative pose sync when held (`ChangeOwnership(clientId)`) instead of Server-only `NetworkTransform` fighting client hand tracking.
   - Wire `MainGameplaySceneBuilder` & `MainGameplayMatchController.HandleSpawnWave1StarterKit` to spawn canonical networked weapon prefabs (`Weapon_NailGun.prefab`, `Weapon_Flashlight.prefab`, `Weapon_Revolver.prefab`) and networked planks per active player.
3. **High #7 (`HB-B3` — Unified `PlayerHealthAndRevive`, Victim-Only Damage Feedback, Solo Fire/Piñata Status & NGO Squirts Face-Latch):**
   - Bind `NetworkPlayerRig`'s `PlayerHealthAndRevive.clientId = OwnerClientId` in `OnNetworkSpawn()`, gate `enableLocalDamageFeedback` (haptics + `VRStereoScreenOverlay` red flash) and Piñata haze strictly to the affected local victim, attach `PlayerFireStatus` + `PinataHallucinationManager` to Solo `XROrigin`, and wire VR teammate hand-proximity revive + Z-Token self-revive.
   - Replace `transform.SetParent(playerHead)` on networked `Squirts` face-latch in `ZombieBreachAndLimbAI` with world-space head-anchor follow + replicated latch state + `RequestDetachFromFaceServerRpc(RequireOwnership = false)` so joining clients can rip Squirts off their own faces.

### Post-Batch B Audio Handoff (`HB-B-Audio` — Scheduled Immediately After Hardening Batch B)
1. **Lobby Track #2 (`Lobby2.mp3` -> `BGMusicManager.lobbyTrack2` + `MainGameplaySceneBuilder`):**
   - Audio assets staged on disk (`music/Lobby2.mp3`, `unity/Assets/_Project/Audio/Music/Lobby2.mp3`, `dashboard/previews/audio/Lobby2.mp3`).
   - Scheduled immediately after `HB-B1`–`HB-B3` (`QA Gate HB`): wire `public AudioClip lobbyTrack2;` in `BGMusicManager.cs` for sequential `Lobby.mp3` -> `Lobby2.mp3` -> `Lobby.mp3` Lobby playlist advancement (preserving `VIPRadioAudioProfile` + `AudioOcclusionProbe` single-owner 3D routing in Full-VR Cabin Lobby and 2D fallback deck routing in wallless MR Lobby), assign `Assets/_Project/Audio/Music/Lobby2.mp3` in `MainGameplaySceneBuilder.cs`, and hold off on standalone APK/PCVR builds until requested.

### Hardening Batch C — Medium #1–#5 (`QA Gate HC`)
1. **Medium #1 & #2 (`HB-C1`):** Live aiming laser + surface reticle & polygon-clamped toolbar in `MRSpaceSetupWizardController` Steps 1–3; `(0,0,0)` MR `XROrigin` alignment; replicate `NetMatchRoomSeed`, `NetMatchRoomTheme`, and `NetNegotiatedRoomSize` on `WaveManager` for deterministic Full-VR multiplayer `ProceduralVRRoomGenerator` rooms.
2. **Medium #3 (`HB-C2`):** Bind exterior zombies to exterior `PortalEntryAnchor`s until `OnPortalTraversalCompleted`; probe window barricades at `portal.transform.position.y` across `0..0.45m` inward safety depth; set `anchor.isDoor` strictly when `sillHeightMeters <= 0.05f`.
3. **Medium #4 (`HB-C3`):** Co-op detached `BreakablePart` sync + `LoosePartCapManager` reset on `ReturnToLobby`; server-only `FurnitureDropCrate.UnpackRandomFurniture` with `NetworkObject.Spawn`; `IsServer` guard on `SharedZTokenDistributor.HandleWaveCompleted` (fixing `2x` client Z-Tokens) + unified Z-Token persistence; networked match `FireExtinguisherTool` + `NetworkObject.Despawn` on `FlammableSurface` burnout.
4. **Medium #5 (`HB-C4`):** Port `Occluded3DText.shader` to URP `HLSLPROGRAM` with full Single-Pass Instanced stereo macros; pooled Brute hard-hat debris without destroying bone child meshes + `ConfigureArchetype` on dynamic `ZombiePhysicalHitController`; idle-source preference in `ComicAudioManager.PlayOneShot3D`; expanded/staggered `AudioOcclusionProbe` raycast buffer (`48`) skipping stopped sources.

### Hardening Batch D — Low #1–#2 (`QA Gate HD`)
1. **Low #1 (`HB-D1`):** VR controller Primary/A-button Point A/B capture during `JoinerTwoPointCalibration` (waiting for `MRRoomLayoutNetworkSync.IsSpawned`); NGO-safe Game Over *Replay* / *Return to Lobby* transitions; 3D VR world-space Game Over leaderboard & live `ArcadeLeaderboardManager` stat hooks.
2. **Low #2 (`HB-D2`):** Pre-allocated mesh buffers (`0 B` GC) in `VRLeftHandHealthRingHUD.BuildArcMesh`; full client disconnect slot/station cleanup; interactive 3D controls on dynamic MR `LobbyFloatingPodManager` sub-tabs (`CONTROLS`, `ACCESS`, `AUDIO`, `Z-TOKENS`) + `CoLocatedPlayerRig.EquipCosmeticCatEars` wiring.
