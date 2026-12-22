# QA Gate Report — `MT-128` (`bl-128`)

- **Date:** 2026-12-22
- **Ticket:** `bl-128` — Per-Player Torso-Fitted Toolbelts (Unheld Tools/Weapons Visible on Every Player), All-6-Weapon Grip Alignment Fix (Shotgun & Flaregun) & Comic-Font Player Nametags
- **Status:** **PASS (`4/4`) + All Regression Gates PASS**

## Summary of Changes
1. **Per-Player Torso-Fitted Toolbelts (`VRWaistToolbeltHolsterSystem.cs`, `CoLocatedPlayerRig.cs`):**
   - Added explicit `ownerPlayerRig` tracking and `ResolveTorsoHeadAnchor()` / `SyncBeltPoseToTorsoImmediate()` on `VRWaistToolbeltHolsterSystem` so remote teammate and simulator bot belts never fall back to `Camera.main` or strand at `(0, 1.04, 0)`.
   - Locked `isRemoteRigBelt` belts onto each owning `CoLocatedPlayerRig`'s torso XZ, calibrated waist Y, and torso yaw every `LateUpdate`, preserving `MT-131` local-owner duplicate hand/belt culling (`0` visible duplicate local renderers).
   - Added `NetBeltUnheldMask`, `NetSlot2WeaponKind`, `SetBeltSlotHeldState(...)`, `IsBeltSlotVisiblyMounted(...)`, and `RefreshBeltHolsterGearVisuals()` so Slot 0 (Nail Gun), Slot 1 (Flashlight), and Slot 2 (owned Pistol / Shotgun / Flaregun) visibly render on every player/bot toolbelt when unheld and hide the instant drawn/held.
2. **Comic-Font Overhead Player Nametags (`CoLocatedPlayerRig.cs`):**
   - Added `EnsureOverheadNametag()` / `RefreshOverheadNametagText()` / `BillboardOverheadNametag()` routed through `RuntimeMaterialCache.ApplyOccludedTextMaterial(tm, useDisplayFont: true)` so every remote/bot overhead nametag renders in `BoardToDeath_Display` (Fredoka comic font) with `BarricadeGameQuest/Occluded3DText`, never stock `Arial`.
3. **All-6-Weapon Vertex-Verified Grip Alignment (`WeaponDefinitionAssetGenerator.cs`, `WeaponPrefabBuilder.cs`, regenerated `WeaponDef_*.asset` & `Weapon_*.prefab`):**
   - Measured exact Unity-space handle/grip vertex centroids for all 6 weapon FBXs relative to `StandardTacGlove` `R_Palm`/`L_Palm` bone midpoint (`(0, 0, 0.0735)`):
     - `Weapon_NailGun`: `(0, -0.0310, -0.0054)`
     - `Weapon_Revolver`: `(0, 0.0157, -0.0342)`
     - `Weapon_Shotgun`: rear grip `(0, 0.0148, -0.0581)`, `Mesh_Pump` `ForegripPoint` `(0, 0.0901, 0.3056)`
     - `Weapon_Flaregun`: `(0, -0.0061, -0.0397)` (fixes 2.06 cm / 0.81 in forward grip error)
     - `Weapon_Flashlight`: `(0, 0.0037, -0.0290)`
     - `Weapon_FireExtinguisher`: `(0, 0.4045, 0.0067)`
   - Added `CoLocatedPlayerRig.AttachWeaponToHandAnchor(...)` using canonical inverse-attach math (`ComputeHeldWorldPose`) onto `CanonicalGlovePalmLocalOffset`.
   - Regenerated all 6 `WeaponDef_*.asset` and `Weapon_*.prefab` assets.

## Headless Verification Gates
- **`QA Gate MT-128` (`MT128PlayerToolbeltsAndWeaponGripsQAVerification.RunQAGateMT128`):** **PASS (4/4)**
  - `T1`: 4 players at distinct positions/yaws all have active belts locked at `0.79 in` XZ (`<= 1.6 in`), `0.0°` yaw error, `0` belts stranded at origin.
  - `T2`: Unheld Slot 0/1/2 gear visible on all 4 players, hides immediately on draw, restores on re-holster.
  - `T3`: All 4 overhead nametags use `BoardToDeath_Display` + `BarricadeGameQuest/Occluded3DText`.
  - `T4`: All 6 weapons align `0.000 in` palm-to-grip (`<= 0.47 in`), `0.000 in` grip centroid, `0.00°` barrel skew (`<= 2.0°`), and `0.000 in` Shotgun pump foregrip error.
- **Regression Gates:**
  - `MT-54` (`RunQAGateMT54`): **PASS (4/4)**
  - `MT-131` (`RunQAGateMT131`): **PASS (4/4)**
  - `MT-11` (`VerifyMT11SplitWeaponsAndAnchors`): **PASS (24/24)**
  - `MT-110` (`RunQAGateMT110`): **PASS (4/4)**
