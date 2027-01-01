# BL-297 Verification Summary — Fix Co-Op Fist-Bump UX, Merged Playspaces, Item Duplication & Build APK (`App v0.9.297`)

## Status
- **Ticket:** `bl-297` (`done`, `appVersion = "0.9.297"`, `0` new `MonoBehaviour`s, `v0.9.297` Quest 3 / 3S APK compiled & audited on disk, `0` `adb` deployments)
- **Modified Runtime C# Files:**
  - `unity/Assets/_Project/Scripts/Gameplay/LobbyFloatingPodManager.cs`
  - `unity/Assets/_Project/Scripts/Networking/MRRoomLayoutNetworkSync.cs`
  - `unity/Assets/_Project/Scripts/Gameplay/SessionLaunchGateController.cs` + `SessionLaunchGateController.UnalignedJoinerHud.cs`
  - `unity/Assets/_Project/Scripts/XR/RoomProfilePersistence.cs`
  - `unity/Assets/_Project/Scripts/Gameplay/Weapons/VRHolsterableItem.cs`
  - `unity/Assets/_Project/Scripts/Gameplay/MainGameplayMatchController.cs`
  - `unity/Assets/_Project/Scripts/Gameplay/PerPlayerPopUpShopStation.cs`

## Direct3D12 & CLI Gate Results
1. `ChaosPlayspaceAndNetworkScenarios` + `ChaosPeriodicLobbySyncAndOriginResetScenario` (`RunBL297ChaosPlayspaceAndNetworkBatch`): **PASS** (`findings = 0`, `ExitCode = 0`)
   - Verified `0` duplicate `C0/C1` overlapping room cells (`> 18%` polygon overlap & centroid-containment discard with valid adjacent 2-room preservation and `0` `MR_WallCol_C1_*` ghost colliders), full guest spatial/portal/boundary wipe on `SelectSolo()`, `BeginBootGate()`, and disconnect, `VRHolsterableItem` `NetworkObject.OwnerClientId` sync, strict per-`clientId` starter NailGun/Flashlight deduplication, `0.35 s` per-`buyerClientId` shop purchase debounce, full weapon/plank teardown sweep, `5/5` Humanoid `Zombie_*.prefab` assets, `psychicRange == 0.9144 m`, `beltWorldY <= headY - 0.40 m`, and `GroupFistBump` Host head-following HUD (`1.16 m / 12 deg / 26 deg / 7.5`), auto-advance chime/haptics, `>= 6.0 ft` green `WALK COMPLETE` acknowledgment, dual Host/Joiner Right Trigger capture, and `2.0 s` `ROOMS SYNCED! READY TO PLAY!` banner.
2. `RunQAGateMT213`: **PASS** (`ExitCode = 0`)
3. `RunQAGateMT235`: **PASS** (`4/4`, `ExitCode = 0`, `< 25 ms` `SOLO PLAY` across saved profiles, 12 multi-room varieties & `[MAIN MENU] -> SOLO PLAY` cycles)
4. `RunQAGateMT110`: **PASS** (`5/5`, `ExitCode = 0`, `0` conditional serialized fields, `0` missing scripts/embedded meshes, `5/5` Humanoid `Zombie_*.prefab` assets)
5. `scripts/verify-dashboard.ps1`: **PASS** (`5/5`, `appVersion = 0.9.297`, UTF-8 no-BOM LF verified)

## Release Binary Manifest Audit (`builds/BoardToDeathMR.apk`)
- **Package / Version:** `com.dyip16.boardtodeathmr` | `versionName = 0.9.297` | `versionCode = 297` | `minSdkVersion = 32` | `targetSdkVersion = 36`
- **Architecture & Engine:** `arm64-v8a` IL2CPP Release + OptimizeSize (`libil2cpp.so`, `libunity.so`, `libopenxr_loader.so`), Vulkan-only, `stripEngineCode = false` (`0`), `OculusQuestFeature = 0`, `com.unity.xr.meta-openxr = 2.1.1`, `MainGameplay.unity` sole enabled build scene
- **Manifest Features & Permissions:** `com.oculus.feature.PASSTHROUGH`, `com.oculus.feature.BOUNDARYLESS_APP`, `com.oculus.permission.USE_SCENE`, `com.oculus.permission.USE_ANCHOR_API`, `android.hardware.vr.headtracking`, `com.oculus.supportedDevices`, `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE`
- **Size & SHA-256:** `148,643,394 bytes` (`141.76 MB`) | `FC930AC5350DF474E0404FCD9D4B1B1CE09CA6A6B15FED736BA9EC2518DC2DF8` (manual Dashboard sideload only)
