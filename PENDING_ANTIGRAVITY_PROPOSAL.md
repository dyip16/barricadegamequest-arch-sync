# Pending Architectural & Backlog Proposal — AAA VR/MR Graphics & Gameplay Glitch Beta Audit (`v0.9.131`)

- **Audit Target:** *Board to Death MR* (`v0.9.131`, commit `ac2e2d0`) benchmarked against *Half-Life: Alyx* and *Spatial Ops* via headless Unity `6000.3.30f1` Direct3D12 (`15` `1920x1080` visual proof renders + pixel/physics telemetry).
- **Consolidated AAA VR/MR Score:** **4.9 / 10** (*Half-Life: Alyx* Visual/Interaction + *Spatial Ops* MR Spatial Presence).
- **Working Tree Status:** `100%` clean (`0` modified or untracked tracked-repo files; zero C# method bodies, HLSL bodies, or binaries included in this sync document).

---

## 1. Graphics Upgrades In-Action Audit Summary (`MT-164`, `MT-173`, `MT-174`, `MT-175`)

1. **`MT-164` (`4`-Style `2048x2048` World-UV MR Portal Frames):**
   - **Verified Working:** `CabinTimber`, `CraftsmanLiving`, `IndustrialSteel`, and `CellarStone` batch into `47 < 120` active renderers (`3,140` tris) with `0` runtime material leaks.
   - **Measured Glitches:** `PortalArchitecturalFrameBuilder.EmitCombinedFrameBatch` emits `0` vertex tangents (collapsing Mode `2` tangent-space normal mapping); legacy `mat_cabin_trim_wood.mat` `(2, 1)` and `mat_cabin_wall_logs_dark.mat` `(3, 1.2)` texture scales distort `CabinTimber` world UVs; `RoomPortalManager` spawns wooden breach board stubs inside stone/steel `BreachRift` frames.
2. **`MT-173` (Inline Narkowicz ACES Shoulder, Fresnel Rim, Triplanar Grain, Watercooler Caustics & Breach Halos):**
   - **Verified Working:** Preserves `m_UseNativeRenderPass: 1` and `m_AllowPostProcessAlphaOutput: 0`; ACES shoulder rolls off `2.8x` flashlight/muzzle highlights smoothly; triplanar `DarkOakWood`/`WroughtIron` and `BreachDimension` halos render cleanly.
   - **Measured Glitches:** `312 / 332` (`94.0%`) serialized `.mat` assets retain `_RimStrength: 0`; `RuntimeMaterialCache.ConfigureWatercoolerJugMaterial` has `0` runtime/prefab callers (`Zombie_Watercooler.prefab` binds shared `Mat_Zom_shambler.mat` with `_ProceduralDetailMode: 0`, `_SubsurfaceWrap: 0`); `PortalVistaStencilFog` `VistaLayeredMistCurtains` omits separate alpha blend factors, dropping doorway framebuffer alpha to `0.5686` (`43.14%` real-wall passthrough bleed).
3. **`MT-174` (`36.1 ft` Soft PCF Shadows & Merged `MRPassthroughFloorShadowCatcher`):**
   - **Verified Working:** `11.0 m` `1024x1024` soft directional shadows and `1` merged `MR_Floor_ShadowAndAOCatcher` renderer keep active combat at `41..101 < 120` renderers (`23.7k..27.6k < 250k` tris).
   - **Measured Glitch (`CRITICAL`):** `MRPassthroughFloorShadowCatcher.shader` uses `Zero One` destination-alpha preservation, leaving `Eye.a == 0.0` across `321,504` shadowed/AO pixels over a `(0,0,0,0)`-cleared Quest OpenXR eye buffer and yielding `-3.86%` darkening (`0%` shadow attenuation + faint blue additive tint) under Meta Quest OpenXR Premultiplied Underlay.
4. **`MT-175` (ASTC `6x6` Hero `_BumpMap` + `_GrungeMap` Baker & `36 Hz` Gaze-Gated Lobby Planar Mirror):**
   - **Verified Working:** `17 / 17` hero materials bind `512x512` ASTC `6x6` detail maps (`5.14 MB < 14 MB` VRAM); `LobbyMirrorPlanarCamera` runs strictly at `36 Hz` within `3.50 m` gaze in Lobby and releases its `512x768` RT on look-away and Wave start.
   - **Measured Glitches (`HIGH`):** `ComicHorrorToon.shader` gates `_BumpMap` and `_GrungeMap` behind `_GlobalVisualMode >= 1.5`, making all `34` baked maps `100%` inert (`0.000000` RMS pixel diff) in default Mode `0`/`1` and `1.62x` UV-desynced in Mode `2`; `LobbyMirrorCalibrationStation` renders the planar mirror vertically inverted (upside-down) with symmetric `LookRotation` instead of off-axis portal frustum projection.

---

## 2. Additional Verified MR Spatial & Gameplay Glitches

- **Validated Existing `bl-176` (`MT-176` — Deduplicated):** Pre-`bl-176` weapon `AttachPoint` vs `Col_Grip` offsets (`FireExtinguisher = 36.46 cm`, `Flashlight = 6.91 cm`, `Shotgun = 6.36 cm`), `+18 deg` controller pitch offset, and bare-hand pinch-curl ray shift are already covered by `bl-176` (note for `bl-176`: anchor `FireExtinguisher` to its top valve handle rather than `Col_TankBody` and shift `Flashlight` grip behind the front red lens cone).
- **Portal Vista Zombie Decapitation & Jamb/Sill Clipping (`HIGH`):** `VistaCombinedPocket` slopes its `ZWrite=1` sky canopy down to world `Y = 1.31 m` at `z = 3.35 m` (slicing tall `Brutee`/`Watercooler` heads and clipping `3.50 m` spawns), while exterior zombies lack portal stencil/fog clipping (`0.517 m` door-jamb penetration and window-climber legs dangling over real drywall).
- **Solid-Cube Furniture Depth Occluders (`HIGH`):** `MRRoomBoundaryMeshBuilder.BuildScannedObstacleDepthOccluders` uses uncarved `100%` `PrimitiveType.Cube` depth occluders (`Queue=1980, ZWrite On`), erasing items resting on `45%`-height couch `SeatSlab` colliders (`0` visible pixels) and Squirts/coins beneath open-underside tables (`0` vs `7,179` pixels), while `AROcclusionManager` runs at `72 Hz` with `0` shader consumers.
- **Unfair Through-Obstacle Frame-0 Zombie Melee & Prone Floor Sink (`CRITICAL`):** `ZombieBreachAndLimbAI` deals Frame-0 (`0.00 s` windup) melee damage (`100 -> 73 HP`) at `1.15 m` right through solid couches and interior barricades (`0` LOS check), stacks zombie capsules by `19.7 cm` in portals, and sinks crippled floor-crawlers `-286.7 mm` underground.
- **Held-Weapon Solid-Wall Barrel Poke & Missing Extinguisher Respawn (`CRITICAL`):** `VRHandGrabber` disables `MultiHandPhysicsGrab` while holding weapons, allowing a `0.609 m` Shotgun barrel to poke `0.416 m` outside a `0.14 m` solid MR wall, and never invokes `FireExtinguisherTool.TryPickUp`/`Drop` (breaking its `30 s` wall respawn timer).
- **Missing Diegetic Weapon Ammo/Reload UI, Co-Op 3D SOS Ring & Zombie Coin Drops (`CRITICAL`):** Empty/reloading weapons have `0` on-gun ammo or reload indicators; `PlayerLifeState.Downed` teammates have `0` 3D SOS or revive-progress rings; `SharedZTokenDistributor.TryRollZombieDrop` has `0` callers.
- **Pop-Up Shop Origin Skew, Duplicate Ghost Hip Gun & Dual-Laser V-Fork (`HIGH`):** `PerPlayerPopUpShopStation` ignores realigned `roomOriginRoot` (`MT-161` / 2-point calibration) and `scannedObstacles`; buying a ranged weapon drops the real gun on the shop table while `VRWaistToolbeltHolsterSystem` simultaneously enables an un-grabbable `Layer 2` duplicate ghost gun on the player's hip; `B/Y` cycles grab schemes in live gameplay creating an `18.0–22.3 deg` dual-laser V-fork; `#if UNITY_EDITOR` strips the tactical belt strap mesh in Quest APK builds; VR runtime has `0` nail-placement anchor halos.
- **Lobby `486`-Renderer Overload, `8'x10'` Out-of-Bounds Mirror & Opaque Muzzle/Plank Primitives (`MEDIUM`/`HIGH`):** Furnished `8'x10'` Lobby hits `486 > 120` active renderers and pushes `Shared_FullBody_Mirror` outside the north wall (`Z = 2.10 m > 1.525 m`) with permanently `98%`-opaque `16-in` `FRAGILE` window boxes; `VRWeaponRecoilSpring` uses an `UnlitOpaque` `PrimitiveType.Sphere` muzzle ball; hard-edged weapon outlines split into `1.1 cm` floating black shards; `ApplyHitFlashMpb` outputs `0.0` emission luma; `5/5` zombie prefabs have null `damagedLimbMaterial`; `Plank_*.prefab` serializes null `crackStageTextures` and spawns `6` unpooled protruding `PrimitiveType.Cube` crack sticks.

---

## 3. Proposed Dependency-Ordered Backlog Additions (`bl-178` – `bl-186`, Awaiting User Approval)

1. **`bl-178` (`MT-178`, `CRITICAL`, Depends On: `MT-174`)** — Premultiplied OpenXR Passthrough Floor Shadow-Catcher Alpha Fix (`One OneMinusSrcAlpha`) & Transparent Framebuffer Alpha Hole-Punch Elimination (`, One OneMinusSrcAlpha`).
2. **`bl-179` (`MT-179`, `CRITICAL`, Depends On: `MT-178`)** — `4.20 m` High-Clearance Portal Vista Canopy, Approach-Zombie Stencil/Depth-Fog Clipping & Batched Compound-Hollow Furniture Depth Occluders.
3. **`bl-180` (`MT-180`, `CRITICAL`, Depends On: `MT-156`)** — Zombie Melee LOS Obstruction Gate, `0.38 s` Interruptible Windup Telegraph, Single-Occupant Portal Queueing & Prone Crawler Floor-Height Calibration.
4. **`bl-181` (`MT-181`, `CRITICAL`, Depends On: `MT-176`)** — Held-Weapon Solid-Wall Pushback (`0` Wall-Poke Exploit), `FireExtinguisherTool` `30 s` Wall-Respawn Wiring & Smooth 2H Foregrip Stabilization.
5. **`bl-182` (`MT-182`, `CRITICAL`, Depends On: `MT-176`)** — Diegetic Back-of-Weapon Ammo/Reload Arc, Glanceable Wrist Economy/Timer, Downed Co-Op 3D SOS/Revive Ring, Spatial Breach Alerts & Server-Synced Zombie Z-Coin Drops.
6. **`bl-183` (`MT-183`, `HIGH`, Depends On: `MT-175`)** — Activate `MT-175` Hero `_BumpMap`/`_GrungeMap` in Default Mode `0`/`1`, Emit Procedural Portal Tangents, Fix `1.62x` Sobel UV Desync & Batch-Migrate `_RimStrength`.
7. **`bl-184` (`MT-184`, `HIGH`, Depends On: `MT-175`, `MT-178`)** — Upright Off-Axis Lobby Planar Mirror Fix, `roomOriginRoot` + `scannedObstacles` Shop/Pod Alignment & `< 120`-Renderer Compact Living-Room De-Cluttering + Proximity-Gated `WindowSafetyZone`.
8. **`bl-185` (`MT-185`, `HIGH`, Depends On: `MT-176`, `MT-184`)** — Aim-Aligned Gravity-Glove Laser (`0` V-Fork), Shop Auto-Holster (`0` Duplicate Hip Ghost), VR Nail-Target Anchor Halo & Quest APK Waist-Belt Ergonomics.
9. **`bl-186` (`MT-186`, `HIGH`, Depends On: `MT-178`, `MT-183`)** — Smooth-Normal Weapon `ComicInkOutline` Extrusion, Premultiplied Starburst Muzzle Flash, Watercooler Jug Sub-Material, Shader Hit-Flash, Crippled-Limb Visuals, APK Plank `_CrackTex` & Tile-Native `2x MSAA`.
