# BL-298, BL-299 & BL-300 Batch Verification Summary (`App v0.9.300`)

## Status
- **`bl-298`:** `done` (`commit 187ba74`, `appVersion = "0.9.298"`, `0` new `MonoBehaviour`s, `0` `.unity` scene edits)
- **`bl-299`:** `done` (`commit ffad786`, `appVersion = "0.9.299"`, `0` new `MonoBehaviour`s, `0` `.unity` scene edits, live 2-process UDP referee `8/8 PASS` in `64.9 s`)
- **`bl-300`:** `done` (`appVersion = "0.9.300"`, `5` C# runtime files, `1` new URP stereo shader, `ComicHorrorToon.shader` blackout hook, `1` Chaos gate update, `0` new `MonoBehaviour`s, `0` `.unity` scene edits, `builds/BoardToDeathMR.apk` `v0.9.300` compiled & binary-manifest-audited on disk, `0` `adb install` calls)

## BL-300 Deliverables
1. **Stereo-Safe 3D Room-Envelope MR Blackout Shader & Procedural Shroud:**
   - `unity/Assets/_Project/Shaders/MRBlackoutFlashlightShroud.shader` (`BarricadeGameQuest/MRBlackoutFlashlightShroud`, registered in `unity/ProjectSettings/GraphicsSettings.asset` `m_AlwaysIncludedShaders`): URP Single-Pass Instanced Stereo, `Queue = Transparent-25`, `Cull Off`, `ZWrite Off`, `ZTest LEqual`, premultiplied `Blend One OneMinusSrcAlpha`, `ColorMask RGBA`, reading `_BlackoutAlpha` (`0..0.90`, `0.88` full outage) and 6-light `_MRFlashlightCount`/`_MRFlashlightOrigins`/`_MRFlashlightDirs`/`_MRFlashlightParams` globals with `0.18 m` hand proximity safety glow.
   - `PassthroughAndDepthBootstrap.SetRoomDimming` (`unity/Assets/_Project/Scripts/XR/PassthroughAndDepthBootstrap.cs`): lazily builds/updates a `0`-collider procedural 3D room-envelope `MeshFilter`/`MeshRenderer` parented under `roomOriginRoot` (`(0,0,0)` / `Quaternion.identity`) covering mapped floor, ceiling, perimeter walls, `interiorWalls`, and `scannedObstacles` across `C0 + additionalCells` (`7m x 3m x 7m` fallback box when no `RoomAnchorProfile` exists), `.SetActive(false)` whenever `CurrentDimmingAlpha <= 0.001f`.
   - `ComicHorrorToon.shader` & `BonusObjectiveManager.ApplyOutageDimBlend`: drives `SetRoomDimming(0.88f * blend01)`, dims `RenderSettings.ambientLight`/`ambientIntensity` (`0.04f`) + `primaryRoomLight` (`0.03f`), and scales `_AmbientLift` & unlit shadow tint via `_GlobalBlackoutDim01` while `_ADDITIONAL_LIGHTS` illuminates zombies inside the flashlight beam.
2. **Flashlight Auto-On Ergonomics + Unified Blown-Fuse & Waist-High Pedestal VIP Radio:**
   - `unity/Assets/_Project/Scripts/Gameplay/Weapons/VRWeaponInstance.cs`: drawing `Weapon_Flashlight` auto-enables `isFlashlightOn = true` (`LightType.Spot`, `range = 12f`, `spotAngle = 42f`, `innerSpotAngle = 24f`), Primary Trigger toggles ON/OFF with click SFX + haptics, holstering onto Hip Slot 1 sets `isFlashlightOn = false`, remote co-op held Flashlights stay lit, and active beams upload `_MRFlashlight*` globals.
   - `unity/Assets/_Project/Scripts/Gameplay/BonusObjectiveManager.cs`: `IsPowerOutageActive` true for both `FuseboxScramble` and `PowerOutage` (50/50 wave roll between `FuseboxScramble` and `VipRadioDefense`); wall-flush `~1.30 m` `+wallInwardNormal` Fusebox mounting (`>= 0.85 m` clear of portals, localized `<= 0.25 m` blinking red LED + intermittent sparks + 3D electrical buzz, tall beacon pillar suppressed, instant `4.0 s` hold repair light restore + `$150` payout); and waist-high (`~0.82 m`) supply pedestal `VipRadioDefense` (`>= 0.75 m` inside `floorPolygonXZ`, `0` obstacle/portal overlap, `"PROTECT RADIO: 150 / 150 HP"`, zombie aggro + spark damage alerts, `$150` survival payout).
3. **MR Dev Wrist Tablet `[EVENTS]` Tab & Zero Lobby Darkness Leak:**
   - `unity/Assets/_Project/Scripts/Gameplay/MainGameplayMatchController.MRDevWristTablet.cs` & `MainGameplayMatchController.MRDevRoom.cs`: added `DevWristTab.Events = 4` (`[EVENTS]` tab) with `[BLOWN FUSE]`, `[VIP RADIO]` (spawning `2` Dev attackers targeting `ActiveVipRadioTarget`), and `[STOP EVENT]`, plus `BonusObjectiveManager.EnsureZeroBlackoutStatic()` across `ExitMRDevRoomToLobby`, `ReturnToLobby`, `SelectSolo`, `BeginBootGate`, and `OnDisable`/`OnDestroy`.

## BL-300 QA Gate & Binary APK Audit Results
1. `RunBL296ChaosGameplayBlindspotsAndUXBatch` (Direct3D12): **PASS (`findings = 0`, `ExitCode = 0`)**
2. `RunBL297ChaosPlayspaceAndNetworkBatch` (Direct3D12): **PASS (`findings = 0`, `ExitCode = 0`)**
3. `RunQAGateMT178` (Direct3D12 Premultiplied Passthrough Alpha): **PASS (`2/2`, `ExitCode = 0`)**
4. `RunQAGateMT110` (Direct3D12 Level-0 Serialization & 5/5 Humanoid Zombies): **PASS (`5/5`, `ExitCode = 0`)**
5. `scripts/verify-dashboard.ps1`: **PASS (`5/5`, `appVersion = 0.9.300`)**
6. `builds/BoardToDeathMR.apk` Binary Manifest & Config Audit:
   - `package = com.dyip16.boardtodeathmr`, `versionName = 0.9.300`, `versionCode = 300`, `minSdkVersion = 32`, `compileSdkVersion = 36`
   - `com.oculus.feature.PASSTHROUGH` (`required = true`), `com.oculus.feature.BOUNDARYLESS_APP` (`required = true`), `com.oculus.permission.USE_SCENE`, `android.hardware.vr.headtracking` (`required = true`)
   - ARM64 IL2CPP Release + OptimizeSize (`lib/arm64-v8a/libil2cpp.so`), Vulkan-only, `OculusQuestFeature = 0`, `stripEngineCode = false`, `MainGameplay.unity` sole enabled build scene
   - Size: `148,721,342` bytes (`141.83 MiB`) | SHA-256: `AE7D21FB40707BBB64EDB27B021C5B61999240B9B9B9E8C74FEF4560CF12BC3D` | `0` `adb install` / `deploy-quests.ps1` calls (ready for manual Dashboard sideloading).
