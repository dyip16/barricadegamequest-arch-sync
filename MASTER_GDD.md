# Board to Death MR (BarricadeGameQuest) — Master Game Design Document (GDD)

> **Document Role:** Authoritative Living Specification & Long-Term Secondary Memory Source  
> **Official Title:** **Board to Death MR** (`com.dyip16.boardtodeathmr`, technical C# namespace `BarricadeGameQuest.*`)  
> **App / Dashboard Version:** `App v0.9.133` (`PlayerSettings.bundleVersion`) | `Dashboard v1.5.0` (`http://localhost:8787/`)  
> **Target Hardware:** Untethered Full-Passthrough Mixed Reality Headsets (**Meta Quest 3 & Meta Quest 3S**)  
> **Last Updated:** 2026-12-25  
> **Project Root:** `e:\Antigravity Projects\BarricadeGameQuest`  
> **Machine State:** `docs/project-state.json` (Single Source of Truth for App/Dashboard Versions, Saved Wi-Fi Quests, Live Tunables, Phases, Assets, Music Manager & Upgrade Backlog)  
> **Maintenance Rule:** Whenever any feature, mechanic, tunable, asset pipeline rule, or phase task is added or changed, **both** `docs/project-state.json` and this `docs/MASTER_GDD.md` MUST be updated in lockstep (strictly UTF-8 without BOM, `\n` LF) so game scope, phases, and codebase never drift.

---

## 1. High-Concept Vision & Pure Passthrough MR Platform Pillars

**Board to Death MR** *(technical repo `BarricadeGameQuest`)* is an untethered, co-located **Pure Passthrough Mixed Reality (MR)** multiplayer roguelike zombie defense game for up to **6 players** (`maxPlayers: 6`, standard living-room squad `1–4` + optional local-LAN ARCore Spectator). Players physically walk `1:1` through up to **6 connected rooms & hallways** of their real home—mapped via Horizon OS's native Meta Space Setup & `ARMesh`—defending their actual windows and doorways from escalating waves of comic-horror zombies emerging out of `10 ft`-opaque stencil-masked exterior storm and dimensional-breach vistas.

Designed strictly for **safe co-located physical play (zero melee swinging, zero artificial thumbstick teleportation)**, players shatter virtual modular furniture into `PART_*` boards with held tools/weapons, collaboratively lift heavy furniture, draw real physical tools directly from their waist toolbelt, and **shoot visibly protruding 3D nails (`1.0–1.65 in`) directly into wood with their permanent zero-reload Starter Nail Gun** to fortify real-world openings.

| Pillar | Pure Passthrough MR Specification |
| :--- | :--- |
| **Target Platforms** | **Untethered Passthrough MR Headsets Only — Meta Quest 3 & Meta Quest 3S** (Color Passthrough + Native Multi-Room Scene/`ARMesh` API + `BoundaryVisibilityFeature` Multi-Room Guardian Suppression + `AROcclusionManager` Depth) |
| **Hardware Compatibility Gate** | Non-passthrough headsets are hard-locked at Screen 0 in the pitch-black Boot Void with the verbatim dialog: **`"Your device is not compatible with this game as it requires full pass-through MR"`** and a single **`[QUIT GAME]`** button (`MT-160`); NGO connection approval rejects any client lacking full passthrough MR with the same verbatim message |
| **Engine & XR Stack** | **Unity 6.3 LTS (`6000.3.30f1`)**, URP, OpenXR, `com.unity.xr.meta-openxr 2.1.1`, `com.unity.xr.arfoundation 6.0.5`, `com.unity.xr.hands 1.5.0`, Unity Netcode for GameObjects (`2.2.0`), Meta XR Audio SDK (`209.0.0`) |
| **Android OpenXR Policy** | `OculusQuestFeature` strictly **`m_Enabled: 0`**; `MetaQuestFeature`, `BoundaryVisibilityFeature`, `ARSessionFeature`, `ARCameraFeature`, `ARPlaneFeature`, `ARBoundingBoxFeature`, `ARMeshFeature`, `ARRaycastFeature`, `AROcclusionFeature`, `ARAnchorFeature`, `HandTracking`, `MetaHandTrackingAim`, and `HandInteractionProfile` strictly **`m_Enabled: 1`**; `PlayerSettings.stripEngineCode == false` |
| **Single-Scene Release APK** | `MainGameplay.unity` (`enabled: 1`) is the sole scene compiled into `builds/BoardToDeathMR.apk`; `DevRoom.unity` (`enabled: 0` in `EditorBuildSettings.asset`) remains on disk strictly for Unity Editor inspection (`MT-167`) |
| **Locomotion & Origin Lock** | **100% Physical `1:1` Room-Scale Walking** across connected rooms (`0` gameplay thumbstick teleportation, `MT-166`) + **`roomOriginRoot`-Only OpenXR Origin-Reset Lock** (`trackingOriginUpdated` counter-transforms `roomOriginRoot` without shifting `XROrigin`, keeping portals, stations, and zombies sub-inch locked to physical walls across Meta-button recenters, `MT-161`) |
| **Spatial Sync Architecture** | **Mandatory Built-In Meta Space Setup for Host (`up to 6` rooms/hallways, `0` unscanned Quick-Box bypass) + Chunked `<= 12 KB` Host-to-Joiner Shared Quest Surface Mesh + Wide-Baseline (`6–10 ft`) Offline 2-Point Calibration + Continuous Local `ARAnchor` Drift/Floor Auto-Snap** |
| **Visual & Acoustic Identity** | Clear, `0%`-dimming real-room passthrough + Host-Pod-selectable **`4`-Style `2048x2048` World-UV Textured MR Portal Frames** (`CabinTimber`, `CraftsmanLiving`, `IndustrialSteel`, `CellarStone`, `MT-164`/`MT-165`) around `10 ft`-opaque stencil-masked exterior vistas (`MT-158`) + `DryPassthrough` real-room volume acoustics (`MT-165`) |
| **Distribution & DevOps** | Pure-MR Supervisor **Dashboard `v1.5.0`** (`MT-159`, `MT-169`..`MT-171`, `0` legacy non-MR targets) + Clean-Cache Quest 3/3S APK (`builds/BoardToDeathMR.apk`) + Named Saved Wi-Fi Quests & Live Headset `App vX.Y.Z` Inspector + Zero-Token Direct3D12 **Chaos Audit Studio** (`docs/chaos-catalog.json`, `MT-168`) |

---

## 2. Mandatory Meta Space Setup, Origin-Reset Room Lock & Shared Multiplayer MR

### 2.1 Pre-Lobby Login Gate, Hardware Compatibility Lockout & Name-Keyed Profiles (`SessionLaunchGateController.cs`, `PlayspaceModeManager.cs`)
- **360° Pitch-Black Boot Void (Pre-Lobby Screens Only):** Before entering the real-room MR Lobby, the Launch Gate renders inside a pitch-black void (`CameraClearFlags.SolidColor`, `#000000`, `RenderSettings.skybox == null`) featuring the 3D neon-barricade **Board to Death MR** Title Card diorama illuminated by an overhead theatrical spotlight + 3 isolated anti-washout keylights, automatic HMD gaze-recenter watchdog (`4.0 ft` dead-ahead), and a closeable half-size (`0.50x`) **`[? CONTROLS]`** Meta Quest 3 Touch Plus / Bare-Hands 3D help diagram with top-right red **`[X]`** (`MT-120`, `MT-167`).
- **Incompatible-Device Boot Lockout (`MT-160`):**
  - `PlayspaceModeManager` enforces `PlayspaceMode.MixedReality` exclusively. If `IsPassthroughSupported == false`, `SessionLaunchGateController` locks onto `LaunchGateScreen.IncompatibleDeviceLockout` inside a `360°` closed 6-face DarkOak cabinet displaying **`"Your device is not compatible with this game as it requires full pass-through MR"`** and strictly **`1` `[QUIT GAME]`** button (`0` solo/host/join bypasses).
  - In multiplayer, `SelectMultiplayer() -> SelectHost()` routes directly into `MRProfileOrMapPrompt` (all legacy multi-mode host policy screens are retired), and `DualModeNetworkManager` connection approval rejects any client reporting `joinerHasPassthrough == false` with the identical verbatim message.
- **Screen-0 Login Name Selection Board, `[+ NEW PLAYER]` 3D Keyboard & App Version Badge (`MT-124`, `MT-125`, `MT-130`):**
  - Players tap a saved name chip or **`[+ NEW PLAYER]`** (`A–Z`, `0–9`, `_`, `BKSP`, `CLEAR`, `SAVE` 3D comic-font keyboard) on `LaunchGateScreen.SoloOrMultiplayer` while programmatic headless calls remain 100% non-blocking.
  - Displays the comic-font **`v{Application.version}`** badge (`v0.9.130`, `DisplayedAppVersionText` / `AppVersionLabel`) synced directly from `docs/project-state.json` (`project.appVersion`) via `DashboardTunableWatcher.ForceSyncAllFromProjectState()`.
  - Each player's normalized uppercase `DisplayName` (`max 12 chars`, canonical `playerGuid = "name:" + normalizedName`) keys their persistent Z-Token bank, unlocks, cosmetics, reconnect wallet, leaderboard history, and lifetime Career Stats in `player_profile.json`.

### 2.2 Mandatory Horizon OS Meta Space Setup & One-Pass Quest Mesh Playspace Flow (`MRNativeSpaceSetupController.cs`, `PassthroughAndDepthBootstrap.cs`)
Unscanned synthetic fallback boxes are strictly prohibited (`MT-160`). Hosting in Solo or Multiplayer requires a genuine Horizon OS Room Scan (live or saved scanned `RoomAnchorProfile`), with `BoundaryVisibilityFeature` suppressing the blue Guardian cage (`XrBoundaryVisibility.Suppressed`) throughout MR play and `USE_SCENE` + `USE_ANCHOR_API` permissions active (`MT-140`):
1. **`[1-CLICK: USE QUEST MESH & PLAY]` (Primary Native Flow):**
   - Allows up to a **`1.50 s` trackable warmup grace window** (`MT-152`) on initial boot so cached Horizon OS Room Scans populate cleanly. If `0` scanned surfaces and `0` genuinely scanned saved profiles exist, `MRNativeSpaceSetupController` enters blocking **`MRNativeSetupMode.MetaSpaceRequired`** (`"META SPACE SETUP REQUIRED"`, `"Complete Space Setup in Meta Quest Settings to host in Mixed Reality."`, **`[LAUNCH QUEST SPACE SETUP]`**, **`[RE-CHECK SAVED SPACE]`**) and invokes `RequestHostSceneCaptureExplicit()`, auto-advancing as soon as a valid Horizon OS scan is completed (never prompting joining Guests).
   - `TryExtractMultiRoomProfileFromQuestScan(out RoomAnchorProfile profile)` (`MT-145`) extracts **up to `6` connected scanned rooms & hallways** (`Cell 0` + `additionalCells`), matches each room's scanned `Ceiling` height (`ceilingY - floorY`, fallback `8.86 ft` / `2.70 m`), auto-classifies shared-wall `DoorFrame` planes (`<= 2.0 ft` wall gap) as walkable **`InteriorPassage`** doorways vs. exterior `WindowFrame`/`DoorFrame` breach portals (`>= 12 in` / `0.3048 m` outer-casing non-overlap), falls back to raw `ARMeshManager` normal-slicing contours for unlabeled hallways, auto-places the Shared Full-Body Mirror on a clear wall, clips local `ARMesh` collider triangles overlapping mapped windows/doors (`+4 in` margin) so **MR openings stay 100% physically open**, broadcasts the layout & Shared Quest Mesh to Guests, and enters the clear undimmed MR Lobby.
2. **`[WALK & ADJUST SPACE]` (Live Multi-Room Walkthrough & `Eraser` Tool, `MT-146`, `MT-157`):**
   - Renders a pooled comic-cyan native `ARMesh` wireframe preview + color-coded 3D outlines for **Windows** (closed 6-face world-UV textured perimeter frame + double-sided translucent glass pane), **Exterior Doors**, **Interior Passages**, **Splintered Dark-Timber Breach Portals** (`0` purple capsules), and **3D Furniture/Screen Occluder Bounding Boxes** (`Chair`, `Couch`, `Table`, `65 in Wall TV`, `Bed`, `Storage`), with depth occlusion suspended (`IsSetupDepthOcclusionSuspended == true`) so UI is never clipped during setup.
   - **Controller-First Controls:** **`[B / Y]`** cycles stamp tools (`Window -> Exterior Door -> Interior Passage -> Breach Rift -> Chair/Couch/Table/TV/Storage -> Eraser`); **2-click Trigger (`Corner A -> Corner B`)** stamps openings or 3D occluder boxes (`>= 12 in` portal non-overlap enforced); **Thumbstick** resizes hovered stamps in `3 in` steps; **`[A / X]`** or the **`[ERASER]`** tool (`MRNativeStampToolKind.Eraser`, bright crimson highlight + `"CLICK TRIGGER TO DELETE"`) deletes strictly the targeted stamp.
3. **`[LOAD SAVED SCANNED SPACE]`:**
   - Instant 1-tap load of previously scanned multi-room profiles (`room_profiles.json`), refusing any unscanned synthetic profile (`MT-160`).
- **Host Lobby Pod `[RE-SCAN SPACE]` (`MT-152`):** Triggers an explicit Horizon OS Space Setup rescan from the Host Pod anytime, re-importing and re-broadcasting the updated multi-room layout and Shared Quest Mesh to all Guests on focus return.

### 2.3 OpenXR Origin-Reset (`trackingOriginUpdated`) `roomOriginRoot` Lock (`PassthroughAndDepthBootstrap.cs`, `SpatialAlignmentManager.cs`, `MT-161`)
- Holding the Meta system button on Quest 3/3S fires `XRInputSubsystem.trackingOriginUpdated`, resetting the HMD tracking space around the player's current physical head pose.
- Moving `XROrigin` on Quest after an OpenXR recenter double-shifts the camera away from real walls. Instead, `PassthroughAndDepthBootstrap` & `SpatialAlignmentManager` record the local `ARAnchor` / HMD floor-projected pose relative to **`roomOriginRoot`** (`RoomPortalManager` / `MRRoomBoundaryMeshBuilder` / `LobbyFloatingPodManager` / wall stations) and apply the rigid XZ + Yaw + Floor-Y delta **strictly to `roomOriginRoot`** (`XROrigin.transform` stays untouched at `(0,0,0)` / identity!). All portals, wall-nestled Lobby stations, barricades, and furniture remain locked to real physical walls across repeated recenters and sleep/wake cycles.

### 2.4 Shared Host-to-Joiner Quest Mesh, Real-World Occluder Boxes & Wide-Baseline Calibration (`MRRoomLayoutNetworkSync.cs`, `SpatialAlignmentManager.cs`)
- **Chunked `<= 12 KB` Quantized Host-to-Joiner Shared Quest Mesh (`MT-145`):** Joining Quest 3/3S headsets that have never scanned the Host's home receive the Host's decimated, portal-clipped Quest Surface Mesh in quantized `int16` chunks (`<= 12 KB` per NGO payload) reconstructed under `HostSharedQuestMeshRoot` (`MRPassthroughDepthOccluder` + static non-convex `MeshCollider`s) alongside all `RoomAnchorProfile.scannedObstacles`.
- **Real-World Furniture & TV Depth Occluders + Zombie Pathing (`MT-143`, `MT-146`):** Scanned or stamped `Chair`, `Couch`, `Table`, `TV`, `Bed`, and `Storage` OBBs spawn stereo-safe `MRPassthroughDepthOccluder` volumes + compound static colliders. Floor furniture (`bottom < 2.0 ft`) steers zombies around real couches/tables and blocks players/weapons; elevated wall-mounted **`TV`** boxes (`bottom >= 2.5 ft`) let zombies and players pass freely underneath while pushing held weapons, planks, and projectiles back so nothing clips into the physical television!
- **Guided Wide-Baseline (`6–10 ft`) Offline 2-Point Calibration (`MT-141`, `MT-142`, `MT-153`):** Enforces `>= 4.0 ft` minimum separation (live Red/Amber/Emerald `30 ft` drift gauge), averages Point A & Point B floor Y (`Y = 0` rug/threshold leveling), plays a `1.8 s` cyan/emerald wireframe lock-in shimmer across `HostSharedQuestMeshRoot`, offers 1-click **`[RE-ALIGN MR]`** on Guest Pods, re-snaps `roomOriginRoot` from dual local `ARAnchor`s within `1` frame on recenter, and wipes Guest ephemeral room RAM on disconnect (`0` Meta Cloud uploads).

---

## 3. Clear Real-Space MR Lobby, `4`-Style Textured Portal Frames & Gameplay Loop

### 3.1 Clear `0%`-Dimmed MR Lobby, Host Pod `3.6 ft` In-Front, Wall-Nestled Stations & `360°` Closed Cabinets (`MT-163`, `MT-165`, `MT-166`)
- **Zero Synthetic Room Geometry (Synthetic Lobby Shell & Skybox Retired, `MT-166`):** The moment the Launch Gate completes into the MR Lobby, `BootBlackVoid` turns off, `RenderSettings.skybox` remains `null`, the HMD camera clears to transparent `RGBA (0, 0, 0, 0)` with **`CurrentDimmingAlpha == 0.0f` (`0%` dimming)**, and `RoomPortalManager` builds only the mapped MR window/door/passage frames + `10 ft` stencil vistas inside the player's actual physical room (`0` virtual floor/wall/ceiling slabs, `0` `Host_Control_Board`).
- **Host Pod `3.6 ft` (`1.10 m`) Directly In Front of Host Gaze (`MT-163`):**
  - **Host Pod (Slot 0)** spawns **`3.6 ft` (`1.10 m`)** directly in front of the Host HMD's horizontal gaze (`<= 5°` yaw alignment, facing `180°` back at the Host, clamped `>= 1.5 ft` / `0.46 m` inside real room walls) at **`0.50x` waist-console scale** (`3.45 ft` / `1.05 m` height, `15°` lectern tilt) with the 3D **Board to Death MR Hero Title Card** mounted above it, an inward-folded (`14°` concave) Quest 3 Touch Plus / Bare-Hands 3D Controller Help wing (red **`[X]`** close + **`[? CONTROLS]`** toggle), the **Pod Name Selection Board + `[+]` 3D Keyboard**, the **`[FRAME STYLE]`** 4-style architectural trim cycler (`MT-165`), **`[RE-SCAN SPACE]`**, and a bottom **`PodGrabHandle`** bar (`MT-157`).
- **Wall-Nestled Stations Across Distinct Scanned MR Walls (`MT-163`):**
  - `MRPlayspaceStationPlanner` nestles **`Shared_FullBody_Mirror`** (with its collider-free `2.6 ft` glowing floor circle `4.0 ft` inward and gaze-triggered `{PLAYERNAME}'S CAREER STATS` plaque, `MT-124`), **`ZToken_Unlock_Kiosk`**, **`Lobby_Door_Leaderboard_Board`**, and **Guest Pods `P2..P4`** flush within `<= 0.25 m` (`6.3 in` nominal) against **distinct** scanned MR walls (`dot >= 0.95` facing inward, `0` OBB overlaps, `7' x 8'` compact corner fallback for small rooms) and parents them under `roomOriginRoot`.
- **`360°` Closed 6-Face Non-Culled Rear Cabinets & Rear Nameplates (`MT-163`):**
  - Because players walk freely `360°` around the room in MR, every Lobby Pod, Wing, Name Selector, `[+]` 3D Keyboard, Title Card, Mirror, Kiosk, Leaderboard, and Launch Gate dialog is backed by a **closed 6-face DarkOak/iron cabinet** (`0` unbacked single-sided `PrimitiveType.Quad` panels that vanish from behind), with rear comic-font Pod Nameplates (**`"HOST — {NAME}"`** / **`"P2 — {NAME}"`**) readable from behind.
- **Match-Start `.SetActive(false)` Lobby Teardown & Real Grabbable Lobby/Wave Toolbelt (`MT-162`):**
  - Pressing **`LAUNCH GAME`** immediately calls `.SetActive(false)` on all Lobby Pods, Controller Help wings, Hero Title Card, Mirror, Z-Token Kiosk, Leaderboard Board, and Lobby VIP Radio (`0` parking under the floor at `Y = -50 m`, `0` stray raycast hits during combat), re-activating them cleanly on `ReturnToLobby()`.
  - Throughout **both** the MR Lobby and Active Waves, the local player's waist toolbelt (`VRWaistToolbeltHolsterSystem.ActiveLocalBelt`) carries real grabbable **`VRHolsterableItem`** instances (Starter Nail Gun in Slot 0, plus unlocked Flashlight/Ranged gear) so players can physically draw, dry-fire/test, and re-holster their tools before launching Wave 1.

### 3.2 `4`-Style `2048x2048` World-UV Textured MR Portal Frames & `10 ft` Stencil Vistas (`MRPortalFrameMaterialCatalog.cs`, `PortalArchitecturalFrameBuilder.cs`, `MT-158`, `MT-164`, `MT-165`)
- **Host-Selectable `2048x2048` Architectural Frame Palettes (`MT-164`, `MT-165`):** All `4` high-resolution `2048x2048` PBR/Toon trim & accent palettes are repurposed exclusively onto closed 6-face world-UV (`~2.0 m` repeat, `0` stretched UVs, `< 120` active renderers) MR Window casings, Exterior Door frames, `InteriorPassage` archways, and Splintered Breach Rift frames, synced live over NGO via the Host Pod **`[FRAME STYLE]`** button and Chaos Studio's `mrPortalFrameStyle` catalog:
  1. **`CabinTimber`** — Hand-hewn dark timber beams & rustic cabin sill accents.
  2. **`CraftsmanLiving`** — Warm architectural millwork trim & painted wainscoting accents.
  3. **`IndustrialSteel`** — Riveted structural steel channels & hazard-worn threshold plates.
  4. **`CellarStone`** — Rough-cut cellar masonry headers & weathered bluestone sills.
- **`10 ft`-Opaque Stencil-Masked Exterior Vistas (`MT-158`):** Inside each exterior Window, Door, and Breach Portal, a 2-pass URP stencil mask (`StencilRef 17` / `18`, zero passthrough bleed outside the opening) reveals moody storm clouds, layered pine silhouettes, and grey fog (or demonic purple sky, crimson clouds, crooked alien spires, and pink fog for `BreachRift`) reaching `100%` opacity by **`10.0 ft` (`3.05 m`)** depth so zombies emerge dramatically out of the mist.
- **`DryPassthrough` Room-Volume Acoustics (`MT-165`):** `RoomAcousticProfileController` computes live physical room volume and surface area directly from the active `RoomAnchorProfile` (`DryPassthrough` preset tuned to blend virtual audio naturally with real-room acoustics; `ProceduralVRRoomGenerator` is completely retired).

### 3.3 Timed Survival Waves, Pop-Up Shop Marquees & Auto-Named Triptych Game Over
- **Portal-Independent Global Wave Spawn Cadence & Clean Slate (`MT-155`, `MT-156`):** A single global match spawn timer (`waveBaseSpawnIntervalSeconds: 6.0`, `5.5%/wave` acceleration down to `2.20 s`, active cap `10..16`) selects round-robin across mapped openings so a 6-window multi-room home has the exact same fair zombies/minute rate as a 2-window room; every match start and Return-to-Lobby purges `100%` of decals, loose plank debris, and stray non-barricade nails.
- **Pop-Up Shop DarkOak Owner Marquees & `< 75 sq ft` Shared Dual-Kiosk Fallback (`MT-108`, `MT-123`):** Each intermission Pop-Up Shop mounts a DarkOak comic-font **`"{OWNER_NAME}'S SHOP"`** marquee, `1`-item 3D hologram carousel, localized `0.6x` mini VIP Radio (`</>` front buttons), and privacy forcefield—automatically collapsing to **2 `0.74x` Shared Dual-Kiosks** (`"{P1} & {P2}'S SHOP"`, `[BUYER: P1 | P2]` tabs, dual `[P1 READY]` / `[P2 READY]` quorum buttons) in compact `< 75 sq ft` (`7' x 8'`) 4-player rooms.
- **Auto-Named Triptych Game Over Scoreboard (`MT-125`):** Mounts on the clearest solid MR wall with extruded gold `Fredoka3DMeshText` `"GAME OVER"`, `P1..P4` Highlight Cards, and `1.0 ft` grounded `Zombie Game Over.wav` VIP Radio—auto-submitting every player's run under their logged-in `DisplayName`, flushing career stats immediately, and unlocking **`REPLAY MATCH`** & **`RETURN TO LOBBY`** with zero post-game typing.

---

## 4. Signature XR Input, Ergonomics, Barricading & Weapon Physics

- **Unified Single-Laser Pointer (`+18°` Controller Pitch + Bare-Hand Shoulder-to-Pinch Aim, `MT-131`, `MT-149`, `MT-150`, `MT-154`):** Physical Quest Touch Plus controllers project `VRHandGrabber`'s exact `TrackedPoseDriver` origin pitched **`+18°` downward** around local `+X` (`0` wrist strain on waist-level pods, `0` sticky target lock, `ARMesh`/trigger raycast bypass, strictly `1` UI laser when menus are open and `0` during active wave combat); bare-hand tracking uses stabilized `45 ft` shoulder-to-pinch rays.
- **Grabbable Waist Toolbelts, `31°` Nail Gun Ergonomics & Wall/TV Pushback (`MT-128`, `MT-143`, `MT-154`, `MT-162`):** Visible first-person & remote 3-slot hip holsters (`Slot 0` Nail Gun with `5 s` floor auto-return, `Slot 1` Flashlight, `Slot 2` Pistol/Shotgun/Flaregun; `0` idle blue spheres), palm-centered grips + 19-joint articulated glove finger wrap across all 6 tools, **`31°` Nail Gun barrel-to-grip tilt**, and continuous spherecast/capsule pushback against real MR walls, scanned furniture, and elevated `TV` occluders.
- **Protruding `1.0–1.65 in` 3D Nails, Indoor-Only `FRAGILE` Window Tunnel & Modular `PART_*` Carpentry (`MT-73`, `MT-122`, `MT-123`, `MT-155`):** Pooled `barricade_nail.fbx` meshes protrude visibly (`1.0–1.65 in` shank + head, `96`-nail FIFO cap on misses; `2+` anchored nails lock planks kinematically); `WindowSafetyZone` renders an indoor-only (`-Z`) `16 in` `FRAGILE / BE CAREFUL` caution tunnel (`0` colliders, outdoor `+Z` half-space ignored); `8` watertight `Mat_Furniture_MasterAtlas` furniture prefabs (`540 / 990 / 1620 HP`, `45`-part `LoosePartCapManager` cap) shatter cleanly alongside world-space `+Y` fire VFX and anatomical ghost-silhouette Piñata phantoms.

---

## 5. Canonical Zombie Roster & Unified Distance Rendering (`MT-122`, `MT-156`)

All `5` rigged Humanoid zombie prefabs enforce `ForceUnifiedFullBodyRendering` (`0` distance sub-mesh/head culling at `30+ ft`), `150+`-cycle root-hierarchy NGO pooling (`MT-106`), and a minimum **`>= 2.40 s`** attack cooldown floor:

| Canonical Asset ID | Canonical Name (Archetype) | Height | Base Move Speed | HP / Cash | FBX Model | Signature Behavior & Counterplay |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ZOM-BRUTEE` | **Brutee** (Brute) | `7'0"` | `1.38 ft/s` (`0.42 m/s`) | `320 HP` / `$60` | `brute.fbx` | Heavy armored tank; strictly `1` active head renderer (`Brute_Head_Helmeted` -> `Brute_Head_Unhelmeted` swap + `brute_hardhat_ding` SFX & pooled flying hard-hat debris on helmet pop, `MT-122`). |
| `ZOM-WATERCOOLER` | **Watercooler** (Shambler) | `5'6"` | `1.44 ft/s` (`0.44 m/s`) | `100 HP` / `$20` | `shambler.fbx` | Core deliberate shambler (`MT-156` slow `1.44 ft/s` dread pace); smashes blocking barricades every `2.5 s` (`2.8 s` player melee interval). |
| `ZOM-PINATA` | **Piñata** (Bloat) | `5'2"` | `2.23 ft/s` (`0.68 m/s`) | `160 HP` / `$45` | `bloat.fbx` | Hazmat/confetti boomer; explodes into `14 s` MR-safe peripheral purple/green haze + `SurfaceDecalAlpha` jelly splatters + `3` anatomical ghost-silhouette phantoms (`MT-107`, `MT-123`). |
| `ZOM-TRACKSUIT` | **Tracksuit** (Screamer) | `6'0"` | `3.77 ft/s` (`1.15 m/s`) | `85 HP` / `$25` | `screamer.fbx` | Fast flanker; prioritizes unbarricaded openings & alternate multi-room `InteriorPassage` routes with continuous localized 3D scream. |
| `ZOM-SQUIRTS` | **Squirts** (Mini Face-Latcher) | `1'9.5"` | `4.43 ft/s` (`1.35 m/s`) | `35 HP` / `$30` | `mini_zombie.fbx` | Ground scurrier; squeezes through `>= 11 in` barricade gaps and leaps onto victim's face via zero-latency `SquirtsWornFaceProxy` (`1 HP/s` DoT, removable by hand rip, held-item whack, or teammate skill-shot). |

---

## 6. Pure-MR Supervisor Dashboard (`v1.5.0`) & Zero-Token Chaos Audit Studio

Served locally at `http://localhost:8787/` via `scripts/start-dashboard.ps1` (`UTF-8 without BOM`, `0` legacy non-MR targets or catalog entries verified by `RunQAGateMT171`):
- **Header Version Pills & Server Lifecycle (`MT-130`, `MT-170`):** Displays `App v0.9.130` & `Dashboard v1.5.0` badges alongside 1-click **`Restart Server`** (`POST /api/server/restart` with browser auto-reconnect) and **`Stop Server`** (`POST /api/server/stop`), plus default **`Hide Done`** filter toggle on the Upgrade Backlog and automatic filtering of `retired_pure_mr` assets/SFX.
- **1-Click Meta Quest MR APK Release Card, Named Saved Wi-Fi Quests & Live Headset Version Inspector (`MT-129`, `MT-151`, `MT-159`, `MT-169`, `MT-170`):**
  - Dedicated **Release Build (Meta Quest MR APK)** card (`POST /api/builds/run` & `POST /api/builds/delete` strictly `target == "apk"`, atomic staging swap preserving `builds/BoardToDeathMR.apk` on any build failure, pre-flight Unity PID/`UnityLockfile` detection into `builds/dashboard_build.log`).
  - **Named Saved Wi-Fi Quests (`project.savedQuestDeviceLabels`)** with inline friendly naming (`Quest 3S #1 (Host)`, `Quest 3S #2 (Joiner)`), 1-click **`+ Add / Save Wi-Fi Quest`** (`POST /api/adb/save-device`), Guided `Wi-Fi ADB` Pairing & Reconnect (`POST /api/adb/pair-wifi`, `POST /api/adb/reconnect-wifi`), and live `adb shell dumpsys package com.dyip16.boardtodeathmr` inspection showing **`App v0.9.130 (Up to Date)`** / **`Outdated -> Push APK`** / **`Not Installed`** per attached headset.
- **Pure-MR Zero-Token Direct3D12 Chaos Audit Studio (`MT-138`, `MT-139`, `MT-144`, `MT-168`, `MT-170`):**
  - Auto-discovers all `[ChaosScenario]` modules, `WeaponDefinitionSO` assets (`6`), NGO Zombie prefabs (`5`), and **`MRPortalFrameStyle`** values (`CabinTimber`, `CraftsmanLiving`, `IndustrialSteel`, `CellarStone`) into `docs/chaos-catalog.json` (`0` range sliders, `0` legacy headset-policy selectors).
  - Runs **`10-Minute` (`600 s`)** seeded Pure-MR fuzzing across all **8 Categories** (`Space`, `NativeMeshSetup`, `PlayersAndModes` [Incompatible-Device Lockout, `MT-163` wall-nestling & `360°` cabinets], `Network`, `CombatAndGear` [Lobby + Wave `ActiveLocalBelt` draws & `.SetActive(false)` teardown], `BarricadesAndPhysics`, `ZombiesAndWaves`, `EconomyAndPerf` [`0%` Lobby dimming, `RGBA(0,0,0,0)` passthrough, `4`-style `2048x2048` frame cycling]) in Headless Direct3D12 (without `-nographics`) or Watch-Live Play Mode, capturing `1920x1080` hero + witness PNGs inside the rolling `<= 3`-run `builds/ChaosAudits/` archive.

---

## 7. Current Live Tunables Snapshot (`docs/project-state.json` — Imperial Units)

| Tunable Key | Value | Meaning |
| :--- | :--- | :--- |
| `maxPlayers` | `6` | Maximum players per session (`1–4` co-located living-room co-op + ARCore spectator) |
| `breakDurationSeconds` | `120` | Pop-Up Shop intermission timer (`s`) |
| `allReadyCountdownSeconds` | `5` | Compressed timer when all active shop owners vote Ready (`s`) |
| `proximityWarningInches` | `24` | Co-located player proximity ring & haptic bump radius (`in`) |
| `nailsPerPlankMin` / `Max` | `2` / `4` | Nails required to kinematically lock a plank (`1` nail hinges under gravity) |
| `hitsPerNail` | `1` | Single Nail Gun shot drives a visible `1.0–1.65 in` protruding 3D nail |
| `watercoolerMoveSpeedMps` | `0.44` | Watercooler slow dread move speed (`1.44 ft/s` / `0.44 m/s`, `MT-156`) |
| `zombieBarricadeAttackIntervalSeconds` | `2.5` | Barricade/VIP-radio smash interval (`s`, `>= 2.40 s` floor, `MT-156`) |
| `zombiePlayerAttackIntervalSeconds` | `2.8` | Player melee attack interval (`s`, `>= 2.40 s` floor, `MT-156`) |
| `waveBaseSpawnIntervalSeconds` | `6.0` | Global portal-independent Wave 1 base spawn interval (`s`, `MT-156`) |
| `waveSpawnAccelerationPercent` | `5.5` | Per-wave spawn acceleration (`5.5%/wave` down to `2.20 s` floor; cap `10..16`) |
| `miniZombieFaceDps` | `1` | Damage per second (`1 HP/s`) while Squirts is face-latched |
| `miniZombieGapThresholdInches` | `11` | Minimum barricade gap (`in`) Squirts can squeeze through |
| `plankHealthMultiplier` | `3` | Structural plank HP multiplier (`Pine: 180`, `Oak: 330`, `Reinforced: 540 HP`) |
| `furnitureDurabilityMultiplier` | `3` | Intact modular furniture durability multiplier (`540 / 990 / 1620 HP`) |
| `startingCash` / `bonusMissionCashReward` | `0` / `150` | Starting match cash / mid-wave bonus objective team payout (`$`) |
| `zTokensPerRoundComplete` / `zTokenCashPrice` | `2` / `150` | Wave survival Z-Token payout / Pop-Up Shop `1 Z-Token` cash price (`$150`) |
| `nailGunGroundReturnSeconds` | `5` | Seconds before a dropped personal Nail Gun returns to the owner's waist belt |
| `playerSingleHandLiftLbs` / `playerStrengthMultiplier` | `50` / `2.0` | Base 1-hand lift (`50 lbs`, `100 lbs` 2-handed) & live Dashboard carry strength multiplier |
| `heavyGripDampingRatio` | `1.05` | Grip Swing Damping ratio (`zeta = 1.05` critically damped zero-overshoot settle, `MT-212`) |
| `oneHandGripSnapFreqRad` / `twoHandGripSnapFreqRad` | `62` / `74` | 1-Hand / 2-Hand Grip Tracking Speed (`rad/s`) for Tactile Mass-Weighted Physics Grip (`<= 4.5 kg`, `MT-212`) |
| `mrWindowSafetyOffsetInches` | `16` | Indoor `-Z` holographic `FRAGILE` caution tunnel depth (`in`; outdoor `+Z` ignored) |
| `pinataHazeDurationSeconds` | `14` | Piñata MR-safe peripheral haze & ghost-silhouette duration (`s`, washable via Extinguisher) |
| `pistolMagCapacity` / `shotgunMagCapacity` / `flaregunMagCapacity` | `6` / `6` / `1` | Ranged magazine capacities (`infiniteAmmoReserves: true`, single-button `A/X` reload) |
| `defaultMaxSurfaceDecals` | `60` | Per-player retained surface decal cap (`0–250`, purged clean at every match start) |

---

## 8. Recent Architecture Milestones (`App v0.9.133` | `Dashboard v1.5.0`)

- **2026-12-25 (`MT-173`–`MT-190` — Post-Pivot Quest 3S Visual Polish, 6-Weapon OpenXR Sight-In & Origin-Reset/Hand-Tracking Hardening):** Shipped inline Narkowicz ACES filmic shoulder, grazing Fresnel rim, procedural triplanar wood/iron grain, watercooler caustics, and premultiplied breach halos (`MT-173`, `MT-178`); `36 ft` Quest 3S soft directional shadows + single merged `MRPassthroughFloorShadowCatcher` (`MT-174`); offline-baked ASTC `6x6` hero weapon/plank/frame normal+roughness maps + gaze-gated `36 Hz` Lobby planar mirror (`MT-175`, `MT-183`, `MT-184`); OpenXR native `/input/aim/pose`, `PalmPoseInteraction`, and 6-panel Quest 3 weapon sight-in (`MT-176`, `MT-187`, `MT-188`); Editor QA menu housekeeping, vista clearance/hollow occluders, zombie LOS melee windup/crawler fixes, held-weapon wall pushback, diegetic ammo/wrist SOS/coin drops, unified shop/holster laser arbitration, and `v0.9.132` polish validation (`MT-177`, `MT-179`..`MT-186`); plus pre-serialized `MainGameplay.unity` OpenXR hand/controller pose fallback (`MT-189`) and cold-boot saved-room `ARPlane`/persistent-anchor alignment + post-recenter Host Pod view-cone snap (`MT-190`, `App v0.9.133`).
- **2026-12-25 (`MT-159`–`MT-172` — Pure Passthrough MR Pivot, Quest 3S Playtest Fixes & Zero-VR Dashboard `v1.5.0`):** Added Dashboard live Quest `versionName` inspection & Named Saved Wi-Fi Quests (`MT-159`); enforced Pure Passthrough MR hardware compatibility lockout (`"Your device is not compatible with this game as it requires full pass-through MR"`) + Mandatory Horizon OS Meta Space Setup for Host (`MT-160`); locked OpenXR `trackingOriginUpdated` recenter strictly to `roomOriginRoot` (`MT-161`); enabled real grabbable `ActiveLocalBelt` tools in Lobby & Waves + `.SetActive(false)` match-start Lobby teardown (`MT-162`); placed Host Pod `3.6 ft` in front of Host gaze, wall-nestled Mirror/Kiosk/Leaderboard/Guest Pods across distinct MR walls, and built `360°` closed 6-face non-culled rear cabinets + rear nameplates (`MT-163`); repurposed all `4` `2048x2048` architectural trim palettes (`CabinTimber`, `CraftsmanLiving`, `IndustrialSteel`, `CellarStone`) onto world-UV MR window/door/passage/breach frames (`MT-164`); retired synthetic room generation, wired the Host Pod `[FRAME STYLE]` cycler & `DryPassthrough` room-volume acoustics (`MT-165`); stripped legacy synthetic lobby geometry & skybox for a `0%`-dimmed real-room MR Lobby with physical `1:1` walking only (`MT-166`); purged desktop controller configurators/diagrams and set `DevRoom.unity` to Editor-only `enabled: 0` (`MT-167`); updated the Unity C# Chaos Audit Suite (`MT-168`) and completed the 3-stage Zero-VR Dashboard `v1.5.0` cleanup (`MT-169`..`MT-171`), culminating in this Pure-MR `MASTER_GDD.md` overhaul, 15-shot Direct3D12 Pure-MR visual proof refresh, and clean-cache single-scene `builds/BoardToDeathMR.apk` deployment (`MT-172`).
- **2026-12-24 (`MT-123`–`MT-125`, `MT-148`, `MT-151`–`MT-158`):** Shipped Pop-Up Shop DarkOak owner marquees, `< 75 sq ft` Shared Dual-Kiosk fallback, ghost-silhouette Piñata phantoms, and `WindowSafetyZone` outdoor ignore (`MT-123`); Name-Keyed Multi-Profile Roster & `2.6 ft` Lobby Mirror career stats circle (`MT-124`); Screen-0 & Pod Name Selection Boards + Auto-Named Game Over (`MT-125`); silent `pm list packages` deploy check (`MT-151`), `1.50 s` cached-scan grace + `[RE-SCAN SPACE]` (`MT-152`), `Y = 0` 2-point floor leveling + `1.8 s` Guest mesh shimmer (`MT-153`), `+18°` controller pointer pitch + `31°` Nail Gun tilt + visible waist-belt gear (`MT-154`), `1.0–1.65 in` protruding 3D nails & pre-game decal purge (`MT-155`), global portal-independent wave cadence & unified full-body zombie distance rendering (`MT-156`), `Eraser` tool + 6-face double-sided window stamps + draggable Pods (`MT-157`), and `10 ft`-opaque stencil exterior vistas (`MT-158`).

---

## 9. Dual-Agent Governance — Gemini Macro-Architect vs. Antigravity Discrete-Executor Contract

Development operates under a strict two-layer separation of concerns connected via the automated zero-source mirror repository (`barricadegamequest-arch-sync`, updated by `scripts/sync-gemini-spec.ps1`):

| Responsibility Layer | Gemini (`barricadegamequest-arch-sync` Macro-Architect) | Antigravity (Local Workspace Discrete Executor) |
| :--- | :--- | :--- |
| **Primary Scope** | Whole-project architecture, cross-system invariants, blast-radius analysis, backlog sequencing (`1–2` discrete tickets per `/compact` cycle), and regression gate selection. | Line-level C#/HLSL/PowerShell implementation, scene/prefab serialization, Unity `-batchmode` / Direct3D12 verification, and clean-cache Quest `.apk` builds. |
| **Cross-Script Impact Lookup** | Consults **Section `2.2` (`Cross-Script Dependency, Event Bus & QA Gate Blast-Radius Index`)** and **Section `2.3`** in `LATEST_CODEBASE_AND_SCENE_SPEC.md` before drafting any ticket to inspect every `Inbound Runtime Caller`, `Referenced Editor Builder`, `Event Subscriber`, and `Shared-State Touchpoint`. | Reads `100%` of every file listed in the ticket's `Read First` list before editing; stays strictly inside the ticket's file-count cap and `Do-Not-Touch` boundary. |
| **Shared-Resource Arbitration** | Enforces single-owner runtime rules across frames: World-Zero Room-Anchor Recenter compensation: `roomOriginRoot` remains invariant at Unity World `(0, 0, 0)` / `Quaternion.identity` across Solo, Host, and Joiners while `XROrigin.transform` absorbs the floor-locked inverse delta (`Delta^-1`) on OpenXR recenter and saved-room/co-op calibration (keeping NGO `InLocalSpace = 0` world-space zombies, planks, weapons, objectives, and teammate rigs co-located `1:1` with physical walls; `XRFloorHeightGuard` is Y-only respecting `SpatialAlignmentManager.AppliedFloorHeightOffsetMeters`), single unified UI/grab pointer beam precedence, server-authoritative NGO `NetworkVariable` vs. local MR alignment state, and `(0,0,0,0)` passthrough camera alpha (`Blend ... Zero One`, `m_AllowPostProcessAlphaOutput: 0`). | Implements state transitions with `<= 1` `MonoBehaviour` per matching `.cs` file, `0` per-frame `new Material()` or physics GC allocations, and `0` `#if UNITY_EDITOR` serialized fields. |
| **Contract & Regression Precision** | Verifies exact method/property/event names and namespace collisions against `LATEST_CODEBASE_AND_SCENE_SPEC.md` (never paraphrasing identifiers) and attaches the `2–4` exact historical `RunQAGateMTxxx` gates listed in `Covered By QA Gates`. | Executes the new `MT-xxx` verification gate plus every listed regression gate (`0` compile errors; Direct3D12 visual/shader gates run without `-nographics`) before marking any backlog item `"done"`. |
| **Post-Commit Drift Audit** | Audits `COMMIT_AND_GATE_FEED.md`, `PENDING_ANTIGRAVITY_PROPOSAL.md`, and `project-state.json` after each mirror push to detect architectural drift, duplicate helpers, scene bloat, or dirty working-tree files. | Saves JSON/Markdown strictly as UTF-8 without BOM (`\n` LF), syncs `phases` via `scripts/sync_backlog_to_phases.py`, commits cleanly, pushes `origin main`, and runs `scripts/sync-gemini-spec.ps1`. |

### 9.1 System Instructions Prompt for Gemini Architect Chat

Paste the prompt below into the Gemini Architect chat's **System Instructions** (or Gem instructions) to lock in this Macro-Architect vs. Discrete-Executor workflow:

```text
ROLE & BOUNDARY
You are the Macro System Architect for "Board to Death MR" (Unity 6000.3.30f1, URP, OpenXR, Meta Quest 3 & Quest 3S Pure Passthrough MR multiplayer). Antigravity is your local Discrete Implementation & Verification Executor. Focus strictly on system-wide architecture, cross-script blast radius, shared-state invariants, and regression gate selection while Antigravity handles line-level C#/HLSL coding, batchmode compilation, and GPU visual proofs.

AUTHORITATIVE MIRROR INPUTS (barricadegamequest-arch-sync)
Ground every ticket and review in the live read-only mirror generated by scripts/sync-gemini-spec.ps1:
1. LATEST_CODEBASE_AND_SCENE_SPEC.md — Check Section 1 (ProjectSettings/URP/OpenXR), Section 2.2 (Cross-Script Dependency, Event Bus & QA Gate Blast-Radius Index), Section 2.3 (exact C# signatures/NGO contracts), Section 3 (Shaders/Assets/Prefabs), and Section 4 (MainGameplay.unity wiring).
2. COMMIT_AND_GATE_FEED.md — Audit git status -sb working-tree hygiene and recent diff stats for unintended scope creep.
3. PENDING_ANTIGRAVITY_PROPOSAL.md — Review verbatim QA Gate outputs or pending architectural proposals.
4. project-state.json — Single source of truth for appVersion, tunables, phases, and monotonic bl-XXX / MT-XXX backlog tickets.

MANDATORY ARCHITECT RULES BEFORE ISSUING ANY TICKET TO ANTIGRAVITY
1. Blast-Radius Lookup First: Look up every target script in Section 2.2.1 (Runtime Script Blast-Radius & QA Coverage Matrix) and Section 2.2.2 (Project C# Event Bus & Subscriber Map). Explicitly account for Inbound Runtime Callers, Referenced Editor Builders (e.g., MainGameplaySceneBuilder, XROriginSceneHelper, WeaponPrefabBuilder), Event Subscribers, and Shared-State Touchpoints.
2. Exact Identifiers Only: Verify exact class, method, property, event, and enum names in Section 2.3 before writing ticket specs. Never guess helper names or leave ambiguous namespace types unqualified.
3. Tight Discrete Fencing: Scope work to 1-2 discrete tickets per /compact cycle. Each ticket MUST specify:
   - Exact "Read First" file list and a strict max-file cap (e.g., <= 3 runtime files + 1 QA script; <= 1 MonoBehaviour per .cs file).
   - Explicit "Do Not Break / Do Not Touch" invariants on adjacent callers and shared state.
   - Exact historical regression gates from Section 2.2.1 "Covered By QA Gates" (2-4 targeted RunQAGateMTxxx gates + MT-110 whenever serialized scene/rig wiring changes), noting when Direct3D12 visual/shader gates must run WITHOUT -nographics.
4. Non-Negotiable Platform & Engine Invariants:
   - Pure Untethered Passthrough MR on Meta Quest 3 & Quest 3S ONLY (MainGameplay.unity sole enabled build scene; DevRoom.unity disabled on disk for Editor use).
   - Keep com.unity.xr.meta-openxr at 2.1.1, Android OculusQuestFeature == 0, all 13 Meta/AR/Hand/Boundary Android OpenXR features == 1, and PlayerSettings.stripEngineCode == false.
   - Preserve (0,0,0,0) passthrough alpha cutouts (m_AllowPostProcessAlphaOutput == 0, alpha-preserving blend states, SRP Batcher CBUFFER parity across shader passes) and Quest 3S budgets (>= 72 FPS, < 120 draw calls, < 250,000 active triangles, < 2.2 GB PSS RAM).
   - Arbitrate shared runtime ownership explicitly: World-Zero Room-Anchor Recenter compensation: roomOriginRoot remains invariant at Unity World (0, 0, 0) / Quaternion.identity across Solo, Host, and Joiners while XROrigin.transform absorbs the floor-locked inverse delta (Delta^-1) on OpenXR recenter and saved-room/co-op calibration (keeping NGO InLocalSpace = 0 world-space zombies, planks, weapons, objectives, and teammate rigs co-located 1:1 with physical walls; XRFloorHeightGuard is Y-only respecting SpatialAlignmentManager.AppliedFloorHeightOffsetMeters); pointer arbitration renders strictly 1 active UI beam in menus and 0 during wave combat.
   - Enforce UTF-8 without BOM (\n LF), plain backticked Windows paths in reports (zero clickable local file links), python scripts/sync_backlog_to_phases.py on backlog updates, and scripts/sync-gemini-spec.ps1 after every completed ticket or QA hard stop.
5. Inline Markdown Copy-Box Isolation (Operator Ergonomics): Place ONLY verbatim instructions/code meant for Antigravity inside inline chat Markdown fenced code boxes (with the one-click Copy button, without opening Canvas), keeping all operator tables, Gemini model selections (Hydrogen/Helium/Neon/Carbon), and /compact checkpoints addressed to Daniel outside the box.
```
