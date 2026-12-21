# QA Gate MT-54 — Waist Toolbelt Outer-Hip Holster Alignment (`bl-54`)

- **Status:** **PASS (`14/14` Checks Passed, `0` Failed, `0` CS Errors/Warnings)**
- **Backlog Item:** `bl-54` (`MT-54`) — marked `"done"` in `docs/project-state.json` (`UTF-8 BOM = False`)
- **Single Source of Truth Owners Updated:**
  - `unity/Assets/_Project/Scripts/XR/VRWaistToolbeltHolsterSystem.cs`
  - `unity/Assets/_Project/Scripts/Gameplay/Weapons/VRHolsterableItem.cs`
  - `unity/Assets/_Project/Editor/WeaponPrefabBuilder.cs`
  - Rebuilt prefabs & scene (GUIDs preserved): `Weapon_NailGun.prefab`, `Weapon_Revolver.prefab`, `Weapon_Shotgun.prefab`, `Weapon_Flaregun.prefab`, `Weapon_Flashlight.prefab`, `NetworkPlayerRig.prefab`, `MainGameplay.unity`
  - New QA suite: `unity/Assets/_Project/Editor/MT54HolsterBackAlignmentQAVerification.cs` (`RunQAGateMT54`)

## Root Cause Fixed
Previously, `VRWaistToolbeltHolsterSystem.ApplyBeltAndHeightSizing()` oriented `HolsterSockets` radially outward (`Euler(0, angleDeg, 0)`), so combining that with `VRHolsterableItem.holsteredSocketLocalEuler = (76, 0, 0)` pitched barrels (`+Z`) down while sending pistol/nailgun handles (`-Y`) along socket `-Z` straight radially inward into the player's stomach/pelvis.

## Key Changes
1. **Sagittal-Tangent Outer-Hip Sockets (`VRWaistToolbeltHolsterSystem.cs`):**
   - `Slot 0` (`NailGun`) and `Slot 2` (`Ranged`) now sit outside the lateral hip tangent at `|localPos.x| = waistRadiusMeters + 0.055f` (`>= waistHalfWidth + 0.035f`) and `localPos.z = +0.015f` (within `-0.01m..+0.03m`), with sagittal-tangent orientation and a `±10°` outward hip-clearance yaw cant (`Euler(0, -sideSign * 10, 0)`), mirrored cleanly when `isLeftHanded == true`.
   - `Slot 1` (`Flashlight`) sits on the off-center front utility clip (`x = mirror * waistRadius * 0.45f`, `z = waistRadius + 0.055f`, `yaw = -mirror * 10°`) strictly outside the front waist with zero inward protrusion.
   - `ApplyBeltAndHeightSizing()` now immediately re-synchronizes any already-holstered items via `SyncHolsteredPoseImmediate()` when waist size (`24–56 in`) or `isLeftHanded` changes.
2. **Downward-Barrel / Rearward-Handle Hang Pitch (`VRHolsterableItem.cs` + `WeaponPrefabBuilder.cs`):**
   - Updated canonical `DefaultHolsteredSocketLocalEuler` / serialized `holsteredSocketLocalEuler` to `(86, 0, 0)` across all 5 holsterable weapon prefabs so barrels (`+Z`) hang cleanly down the outer thigh and handles (`-Y` / `Col_Grip`) align rearward toward the player's back (`-beltRoot.forward`).

## Verification Gate Results (`14/14 PASS`)
1. **`RunQAGateMT54` (`4/4 PASS`):**
   - `MT54_1_PrefabEulerAndWaistSizing24To56`: All 5 prefabs serialized `(86.0, 0.0, 0.0)`; `24 in` (`s0x=-0.152`), `34 in` (`s0x=-0.192`), `56 in` (`s0x=-0.281`), all `s0z=0.015`, `s1z=0.152..0.281`.
   - `MT54_2_RightHandedAllFiveWeaponsAlignment` (`leftSlot=0`):
     - `Weapon_NailGun [s0]`: `bDown=0.998`, `hBack=0.982`, `gBack=0.970`, `rDelta=+33.2mm`
     - `Weapon_Flashlight [s1]`: `bDown=0.998`, `hBack=0.982`, `gBack=0.982`, `rDelta=+0.0mm`
     - `Weapon_Revolver [s2]`: `bDown=0.998`, `hBack=0.982`, `gBack=0.963`, `rDelta=+10.4mm`
     - `Weapon_Shotgun [s2]`: `bDown=0.998`, `hBack=0.982`, `gBack=0.970`, `rDelta=+5.8mm`
     - `Weapon_Flaregun [s2]`: `bDown=0.998`, `hBack=0.982`, `gBack=0.963`, `rDelta=+11.6mm`
   - `MT54_3_LeftHandedMirroredAllFiveWeaponsAlignment` (`leftSlot=2`): Identical passing vector/radial margins across all 5 weapons mirrored.
   - `MT54_4_RemoteNetworkPlayerRigAndLiveMirrorSync`: `isRemote=True`; both RH and live `isLeftHanded` toggle pass `100%`.
2. **`HardeningBatchBQAVerification.RunQAGateHB` (`4/4 PASS`)**
3. **`MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard` (`6/6 PASS`, `0` material leaks, `0 B` hover GC, `0` Testing imports, `0` hot-path violations)**

## Next Queued Task
- `bl-55` (`MT-55`): Flat Loose Floor Starter Planks & Sill-Free 4-Sided Window Outline Framing.
