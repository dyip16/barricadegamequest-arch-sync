# QA Gate `MT-34` (`bl-34`) — Theatrical Pre-Lobby Overhead Spotlight, Movement/Teleport Lock & Smooth Widening Cabin Reveal

- **Timestamp:** `2026-12-20 20:35 -05:00`
- **Status:** **`32/32 PASS`** (`QA Gate MT-34` `4/4 PASS` + `MT-23` Suite 9 `6/6 PASS` + `Batch 3` `15/15 PASS` + `QA Gate TC-RB05` `7/7 PASS`), `0` CS errors, `0` warnings.

## Changes Implemented
1. **Theatrical Pitch-Dark Cabin & Tight Overhead Spotlight (`SessionLaunchGateController.cs`, `PassthroughAndDepthBootstrap.cs`):**
   - Keeps `CabinLivingRoomLobby` **active** in total pitch darkness during `LaunchGateScreen 0..4` (`Main Camera` `SolidColor #000000`, `RenderSettings.skybox = null`, `ambientIntensity = 0f`, trilight/flat ambient colors `#000000`, `DirectionalLight.intensity = 0f`, Cabin point lights & fireplace VFX muted, stations/pods/toolbelt hidden).
   - Illuminates only the 3D `SPECIAL_TitleCard_BoardToDeathMR`, Launch Gate dialog box, and player standing spot using a shadowless overhead `LightType.Spot` (`GateTheatricalSpotlight`, `spotAngle = 46 deg`, `range = 4.6m`, `1` active dynamic light).
2. **Locomotion & Teleport Lock (`VRDevRoomTeleporter.cs`, `XRFloorHeightGuard.cs`):**
   - `VRDevRoomTeleporter.IsTeleportCurrentlyAllowed()` returns `false` whenever `SessionLaunchGateController.Instance.IsTeleportLockedByLaunchGate` (`!IsGateCompleted || IsCabinRevealAnimating`).
   - `XRFloorHeightGuard.EnforceIndoorBoundsXZ()` clamps horizontal `XROrigin` movement strictly within `0.65m` (`2.1 ft`) around `SpotlightStandAnchorXZ` during Launch Gate setup & reveal (zero GC), while unlocking physical room-scale walking immediately on MR `Screens 5..6` so players can walk to map corners / tap Point A & B.
3. **Smooth `1.8s` Ease-Out Widening Cabin Reveal (`SessionLaunchGateController.cs`):**
   - Completing Full-VR setup (`Screen 7`) animates a `1.80s` cubic ease-out reveal via `AdvanceCabinReveal(dt)`: `GateTheatricalSpotlight` widens (`46 deg -> 155 deg`, `4.6m -> 18.0m`) and fades seamlessly as `Directional Light`, Cabin lights (enforcing the URP `<= 2` active dynamic light cap both mid-reveal and at steady state), ambient bounce, and `mat_evening_sunset_skybox` ramp to full brightness.
   - At `t = 1.80s`, `GateTheatricalSpotlight.enabled = false`, `BonusObjectiveManager.RefreshBaselineLighting()` updates outage baselines, and teleport + full-cabin bounds unlock cleanly.
   - Quest MR `Screens 5..6` immediately disable `GateTheatricalSpotlight`, hide `CabinLivingRoomLobby`, and enable URP alpha-safe `backgroundColor.a == 0.00` Color Passthrough.

## Headless Verification Output (`32/32 PASS`)
- **`QA Gate MT-34` (`MT34_EXIT=0`, `builds/qa_mt34.log`) — `4/4 PASS`:**
  - `[PASS] Test1_Screen0PitchDarkActiveCabinAndSpotlight`: `cabinActive=True, dirIntensity=0.00, ambInt=0.00, skyNull=True, spotOn=True(angle=46.0deg, range=4.6m), stationsBeltHidden=True, activeDynamicLights=1`
  - `[PASS] Test2_TeleportLockAndSpotlightRadiusClamp`: `teleportAllowed=False, pushedDist=2.73m -> clampedDist=0.650m (<= 0.650m)`
  - `[PASS] Test3_Smooth1800msWideningCabinRevealAnd2LightCap`: `started=True, midAngle@0.9s=141.4deg, midDir@0.9s=1.01, monotonicAngle=True, monotonicRange=True, finished=True, spotOffEnd=True, maxDynLights=2(<=2), finalDynLights=2(<=2), dirEnd=1.15, skyRestored=True, teleportUnlocked=True, unlockedDist=1.80m`
  - `[PASS] Test4_MRScreen6PassthroughAlphaZeroAndRoomWalk`: `screen=AwaitingMRSpaceSetup, alpha=0.00, alphaSafe=True, cabinAndSpotOff=True, mrWalkUnlocked=True, teleportLocked=True`
- **`MT-23` Suite 9 (`MT23_EXIT=0`, `builds/qa_mt34_mt23.log`) — `6/6 PASS`**
- **`Batch 3` Launch Gate & Room Schema (`BATCH3_EXIT=0`, `builds/qa_mt34_batch3.log`) — `15/15 PASS`**
- **`QA Gate TC-RB05` (`TC_EXIT=0`, `builds/qa_mt34_tc.log`) — `7/7 PASS`**

## Next Recommended Backlog Items
- `bl-35` (`MT-35`): Single-Pod Lobby UI Deduplication, Single Active Headset Controller Card & High-Contrast Readability *(now unblocked!)*
- `bl-36` (`MT-36`): Tactical Glove Isolated-Finger Vertex Weight Cleanup in Blender 5.3
- `bl-39` (`MT-39`): Shared Blender 5.3 Constructive Carpentry Kit & Cycles 2048px Master Furniture Atlas
