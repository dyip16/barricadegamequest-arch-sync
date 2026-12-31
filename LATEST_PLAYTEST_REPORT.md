# Board to Death MR — Annotated Playtest Witness Report (BL-253)

- **Headset:** `Quest 3S - Daniel` | **Wi-Fi IP:** `192.168.1.214:5555` | **Serial:** `3487C10J1V01VB`
- **Session ID:** `Quest_3S_-_Daniel_20261231_012530` | **App Version:** `v0.9.275` | **Device:** `Quest 3S - Daniel` (`3487C10J1V01VB`)
- **Session Start (UTC):** `2026-12-31T01:25:30Z` | **Phase:** `MRDevRoom` (Wave `0`) | **Bookmarks:** `13`
- **Local Session Folder:** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530`

## Overall Playtester Notes

volume of Tracksuit zombie, Squirts, and Brutee needs to be louder  (especially tracksuit zombie). The zombie freeze hit reactions are still too long. Let's try this-- zombie hit, jerk back reaction with red blinking at the same time with small relative knockback to the weapon (need to add Gameplay Balance tuner to set knockback of weapons), freeze 0.2 seconds at end of hit jerk animation.

## Timestamped Witness Bookmarks (User Narrative + Engine Snapshot)

### [00:35] bm-01 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> MR doesn't load the scanned Quest space after hitting solo. I have to go into solo, then edit MR, then cancel - then it spawns somewhat properly.  There looks to be invisible occluded furniture that is getting shifted. and partially blocking the view. The blank spot has no furniture and no walls, but for some reason it is cut off.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_01_t00m35s.png`
- **Wall Clock (UTC):** `2026-12-31T01:26:06Z` (`+35.5 s`)
- **Perf:** `FPS=72.3` | `avg=13.89 ms` | `1%low=15.44 ms` | `max=16.12 ms` | `Mono=6 MB`
```text
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.013, -0.599, -0.091) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Near] WindowOutlineBottom | dist=12 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E4_18 | dist=13 ft 3 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Btn_CloseControllerHelp | dist=7 ft 4 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_PodNewPlayerPlus | dist=7 ft 8 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_PodNameChip_SURVIVOR | dist=7 ft 10 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] TitleCard_MRBadge_SecretTrigger | dist=7 ft 5 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_ToggleControllerHelp | dist=7 ft 6 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Tab_Audio | dist=7 ft 6 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
```

### [01:08] bm-02 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> The frames of doors and windows don't register hits. The nails that are shot and decals should all expire and be removed as an instance after 60 seconds.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_02_t01m08s.png`
- **Wall Clock (UTC):** `2026-12-31T01:26:39Z` (`+68.4 s`)
- **Perf:** `FPS=72.1` | `avg=13.88 ms` | `1%low=14.74 ms` | `max=15.04 ms` | `Mono=6.3 MB`
```text
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.041, -0.561, -0.193) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
RightHand: NailGun (MRDev_Weapon_NailGun) | PoseLock=true Curl(idx=0.696, mid=0.838) | Delta(p=-32.81deg, y=-13.51deg) Tilt=38deg Ammo=15/20
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=19 ft 2 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SideJamb_L | dist=7 ft 10 in | layer=Default | col=CapsuleCollider | shader=None
  - [Near] MR_WallCol_C0_E3_14 | dist=6 ft 8 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E3_15 | dist=5 ft 11 in | layer=Default | col=BoxCollider | shader=None
  - [Near] TopJamb | dist=5 ft 8 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterHeader | dist=5 ft 7 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterJamb_R | dist=5 ft 8 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SideJamb_R | dist=5 ft 9 in | layer=Default | col=CapsuleCollider | shader=None
```

### [01:29] bm-03 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Pistol grip is still a bit off. My wrist is holding naturally here, but the hands don't align with the gun.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_03_t01m29s.png`
- **Wall Clock (UTC):** `2026-12-31T01:27:00Z` (`+89.7 s`)
- **Perf:** `FPS=72` | `avg=13.88 ms` | `1%low=15.11 ms` | `max=15.17 ms` | `Mono=6.1 MB`
```text
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.146, -0.523, -0.273) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: Pistol (MRDev_Weapon_Pistol) | PoseLock=true Curl(idx=0.251, mid=0.9) | Delta(p=-37.87deg, y=-3.28deg) Tilt=38deg Ammo=6/6
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=10 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=8 ft 6 in | layer=Default | col=BoxCollider | shader=None
```

### [01:44] bm-04 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Flaregun grip is also angled way up. Though I am holding naturally here.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_04_t01m44s.png`
- **Wall Clock (UTC):** `2026-12-31T01:27:15Z` (`+104.4 s`)
- **Perf:** `FPS=71.7` | `avg=13.87 ms` | `1%low=15 ms` | `max=15.07 ms` | `Mono=6.5 MB`
```text
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.136, -0.531, -0.250) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: Flaregun (MRDev_Weapon_Flaregun) | PoseLock=true Curl(idx=0.333, mid=0.838) | Delta(p=-33.7deg, y=-18.53deg) Tilt=38deg Ammo=1/1
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=11 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=8 ft 9 in | layer=Default | col=BoxCollider | shader=None
```

### [02:08] bm-05 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Fire extinguisher grip is way off. I am holding natural vertical grip here. pistol grip would be more appropriate, but it is turning the extinguisher sideways and clipping my hand.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_05_t02m08s.png`
- **Wall Clock (UTC):** `2026-12-31T01:27:38Z` (`+128.1 s`)
- **Perf:** `FPS=71.8` | `avg=13.9 ms` | `1%low=15.1 ms` | `max=15.52 ms` | `Mono=6.3 MB`
```text
+-10s Window (5s): AvgFPS=72 | MinFPS=72 | MaxFrame=15.84ms | >25ms=0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.278, -0.520, -0.154) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: FireExtinguisher (MRDev_FireExtinguisher) | PoseLock=true Curl(idx=0.426, mid=0.75) | Delta(p=43.79deg, y=-7.27deg) Tilt=-44deg Ammo=0/0
Gaze Scene Dump (up to 8 objects):
  - [Ray] ObstacleCrateOBB | dist=6 ft 4 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] MR_PhysicsFloorSlab | dist=10 ft 1 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SurfaceFirePatch | dist=7 ft 10 in | layer=Default | col=SphereCollider | shader=Universal Render Pipeline/Unlit
  - [Near] SurfaceFirePatch | dist=11 ft 2 in | layer=Default | col=SphereCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Col_Barrel | dist=5 ft 6 in | layer=Default | col=BoxCollider | shader=None
```

### [02:32] bm-06 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Fire extinguisher blinds me when I am not even aiming at myself. Also I cannot see where the extinguisher smoke is going and need some kind of particles to exit the front of the extinguisher.. Decals should also disappear after 60 seconds.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_06_t02m32s.png`
- **Wall Clock (UTC):** `2026-12-31T01:28:03Z` (`+152.9 s`)
- **Perf:** `FPS=71.7` | `avg=13.89 ms` | `1%low=15.07 ms` | `max=15.55 ms` | `Mono=6.6 MB`
```text
+-10s Window (20s): AvgFPS=70.7 | MinFPS=55.2 | MaxFrame=250ms | >25ms=2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.083, -0.573, -0.144) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
RightHand: FireExtinguisher (MRDev_FireExtinguisher) | PoseLock=true Curl(idx=0.845, mid=0.75) | Delta(p=26.37deg, y=-53.26deg) Tilt=-44deg Ammo=0/0
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=25 ft 3 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=8 ft 10 in | layer=Default | col=BoxCollider | shader=None
```

### [02:45] bm-07 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> shotgun grip is wrong. I am holding it naturally, but the virtual hand is angled in properly.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_07_t02m45s.png`
- **Wall Clock (UTC):** `2026-12-31T01:28:16Z` (`+165.8 s`)
- **Perf:** `FPS=71.7` | `avg=13.89 ms` | `1%low=14.82 ms` | `max=14.91 ms` | `Mono=6.4 MB`
```text
+-10s Window (20s): AvgFPS=71.4 | MinFPS=59.9 | MaxFrame=174.25ms | >25ms=2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.101, -0.517, -0.308) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: Shotgun (MRDev_Weapon_Shotgun) | PoseLock=true Curl(idx=0.347, mid=0.821) | Delta(p=-25.04deg, y=-30.76deg) Tilt=38deg Ammo=1/6
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=9 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=9 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Col_TankBody | dist=5 ft 8 in | layer=Default | col=BoxCollider | shader=None
```

### [04:30] bm-08 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> This zombie was a crawler, but after taking damage, it stood up and registered as a head hit. Zombies on the ground should stay on the ground. We need a crawling damaged pose and they should ragdoll from the damaged pose.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_08_t04m30s.png`
- **Wall Clock (UTC):** `2026-12-31T01:30:01Z` (`+270.7 s`)
- **Perf:** `FPS=72` | `avg=13.9 ms` | `1%low=14.72 ms` | `max=14.95 ms` | `Mono=6.4 MB`
```text
+-10s Window (20s): AvgFPS=71.4 | MinFPS=60 | MaxFrame=173.1ms | >25ms=1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.111, -0.588, 0.040) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0.148)
RightHand: NailGun (MRDev_Weapon_NailGun) | PoseLock=true Curl(idx=0.147, mid=0.838) | Delta(p=-37.99deg, y=-1.02deg) Tilt=38deg Ammo=7/20
Gaze Scene Dump (up to 8 objects):
  - [Ray] Spine | dist=16 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] Chest | dist=16 ft 1 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] Head | dist=16 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] MR_WallCol_C0_E10_33 | dist=17 ft 8 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E1_5 | dist=12 ft 3 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterHeader | dist=12 ft 3 in | layer=Default | col=BoxCollider | shader=None
  - [Near] TopJamb | dist=12 ft 3 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E1_6 | dist=8 ft 7 in | layer=Default | col=BoxCollider | shader=None
```

### [05:04] bm-09 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Belt is going wacky and out of alignment when i look down. It's also way too small for my real waist. Please reference this https://www.youtube.com/watch?v=kiUpIDfv3dE for holster development planning.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_09_t05m04s.png`
- **Wall Clock (UTC):** `2026-12-31T01:30:34Z` (`+304.1 s`)
- **Perf:** `FPS=72.2` | `avg=13.89 ms` | `1%low=14.8 ms` | `max=15.24 ms` | `Mono=6.5 MB`
```text
+-10s Window (20s): AvgFPS=71.4 | MinFPS=60.2 | MaxFrame=180.12ms | >25ms=1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.182, -0.445, -0.378) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=4 ft 6 in | layer=Default | col=BoxCollider | shader=None
```

### [05:42] bm-10 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> when shooting the helmet off of brutees, a giant yellow ball appears and i hear no ding from the helmet being shot off. The helmet should appear as a mesh on the floor, wobble around based on physics, and then disappear after 60 seconds. Brutee should also be a bit faster, and run towards the player.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_10_t05m42s.png`
- **Wall Clock (UTC):** `2026-12-31T01:31:13Z` (`+342.4 s`)
- **Perf:** `FPS=72` | `avg=13.89 ms` | `1%low=15.45 ms` | `max=15.54 ms` | `Mono=7 MB`
```text
+-10s Window (20s): AvgFPS=71.4 | MinFPS=60 | MaxFrame=172.27ms | >25ms=1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.073, -0.602, 0.017) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0.133)
RightHand: NailGun (Starter_NailGun) | PoseLock=true Curl(idx=0.147, mid=0.838) | Delta(p=-37.42deg, y=-7.32deg) Tilt=38deg Ammo=13/20
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_WallCol_C0_E0_1 | dist=18 ft 8 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E1_5 | dist=12 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterHeader | dist=12 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Near] TopJamb | dist=12 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E1_6 | dist=9 ft 1 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterJamb_L | dist=11 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SideJamb_L | dist=11 ft 7 in | layer=Default | col=CapsuleCollider | shader=None
  - [Near] SideJamb_L | dist=7 ft 6 in | layer=Default | col=CapsuleCollider | shader=None
```

### [06:19] bm-11 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Ragdoll physics acts very odd when shooting brutee.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_11_t06m19s.png`
- **Wall Clock (UTC):** `2026-12-31T01:31:50Z` (`+379.5 s`)
- **Perf:** `FPS=72.2` | `avg=13.88 ms` | `1%low=14.73 ms` | `max=16.23 ms` | `Mono=6.5 MB`
```text
+-10s Window (19s): AvgFPS=71.4 | MinFPS=61.9 | MaxFrame=171.95ms | >25ms=1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.073, -0.603, -0.020) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0.166)
RightHand: NailGun (Starter_NailGun) | PoseLock=true Curl(idx=0.147, mid=0.838) | Delta(p=-37.53deg, y=-6.39deg) Tilt=38deg Ammo=11/20
Gaze Scene Dump (up to 8 objects):
  - [Near] MR_WallCol_C0_E1_5 | dist=11 ft 7 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterHeader | dist=11 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Near] TopJamb | dist=11 ft 7 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E1_6 | dist=7 ft 11 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterJamb_L | dist=10 ft 7 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SideJamb_L | dist=10 ft 4 in | layer=Default | col=CapsuleCollider | shader=None
  - [Near] SideJamb_R | dist=7 ft 7 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E3_11 | dist=7 ft 1 in | layer=Default | col=BoxCollider | shader=None
```

### [06:53] bm-12 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Squirts seem to be stuck and not able to pathfinder into the house.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_12_t06m53s.png`
- **Wall Clock (UTC):** `2026-12-31T01:32:24Z` (`+413.5 s`)
- **Perf:** `FPS=72.1` | `avg=13.88 ms` | `1%low=15.35 ms` | `max=16.67 ms` | `Mono=6.6 MB`
```text
+-10s Window (20s): AvgFPS=71.4 | MinFPS=60.8 | MaxFrame=167.13ms | >25ms=2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.124, -0.586, -0.020) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] Chest | dist=7 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] Spine | dist=7 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] Hips | dist=7 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] RightUpperArm | dist=16 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] LeftUpperLeg | dist=18 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] LeftUpperArm | dist=19 ft 4 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] RightUpperLeg | dist=19 ft 4 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=13 ft 2 in | layer=Default | col=BoxCollider | shader=None
```

### [07:05] bm-13 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Another angle- They should be able to hop or jump to get to the player. They also seem to move quite slowly compared to what their speed should be.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Daniel_20261231_012530\bookmark_13_t07m05s.png`
- **Wall Clock (UTC):** `2026-12-31T01:32:36Z` (`+425.8 s`)
- **Perf:** `FPS=72.1` | `avg=13.91 ms` | `1%low=14.94 ms` | `max=16.7 ms` | `Mono=7.6 MB`
```text
+-10s Window (20s): AvgFPS=71.3 | MinFPS=59.9 | MaxFrame=190.43ms | >25ms=3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=CA2EB25B452C33AE-1DBB57A428B5A886 | FloorOff=0m | Portals=10 | Obs=18
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.223, -0.506, -0.292) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] Head | dist=8 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] MR_PhysicsFloorSlab | dist=8 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] Chest | dist=28 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] Spine | dist=38 ft 1 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E3_14 | dist=6 ft 11 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterJamb_R | dist=4 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SideJamb_R | dist=5 ft 0 in | layer=Default | col=CapsuleCollider | shader=None
  - [Near] MR_WallCol_C0_E3_16 | dist=3 ft 7 in | layer=Default | col=BoxCollider | shader=None
```

---

## Raw Flight Recorder Telemetry & Logcat Appendix

<!-- PlaytestReportMeta: deviceLabel=Quest 3S - Daniel | deviceSerial=192.168.1.214:5555 | appVersion=0.9.275 | pulledAt=2026-12-31T01:33:27Z | sessionId=Quest_3S_-_Daniel_20261231_012530 -->
# Board to Death MR — Live Quest Playtest Flight Recorder

- **App Version:** `v0.9.275` (`com.dyip16.boardtodeathmr`)
- **Device:** `Oculus Quest 3S` | **OS:** `Android OS 14 / API-34 (UP1A.231005.007.A1/4183210031400610)` | **Graphics:** `Adreno (TM) 740`
- **Session Start (UTC):** `2026-12-31T01:25:30Z` | **Uptime:** `436.5 s` | **Flush Trigger:** `OnDestroy`
- **Active Phase:** `MRDevRoom` (Wave `0`) | **Bug Markers:** `13` | **Origin Shifts:** `0` | **Warn/Err Total:** `7`
- **Spatial Lock:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (invariant=YES)` | `LockedAnchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOffset=0.000 m` | `Portals=10` | `ObstacleOccluders=18`
- **Managers Now:** `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`

## 1. Bug Marker Snapshots

### Marker #1 (`bm-01`) — `Screenshot:VR_MenuPlusTrigger` at `00:35` (`+35.5 s`, 2026-12-31T01:26:06Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_01_t00m35s.png`
- **Perf & Phase:** `FPS=72.3` | `avg=13.9 ms` | `1%low=15.4 ms` | `max=16.1 ms` | `Mono=6.0 MB` | `Phase=Lobby (W0, DevRoom=False)`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.013, -0.599, -0.091) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(353.8, 14.4, 334.6)` `CtrlWorldEuler=(353.8, 14.4, 334.6)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(10.8, 24.7, 10.1)` `CtrlWorldEuler=(10.8, 24.7, 10.1)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `WindowOutlineBottom` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`12 ft 10 in`)
  - `MR_WallCol_C0_E4_18` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`13 ft 3 in`)
  - `Btn_CloseControllerHelp` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`7 ft 4 in`)
  - `Btn_PodNewPlayerPlus` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`7 ft 8 in`)
  - `Btn_PodNameChip_SURVIVOR` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`7 ft 10 in`)
  - `TitleCard_MRBadge_SecretTrigger` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`7 ft 5 in`)
  - `Btn_ToggleControllerHelp` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`7 ft 6 in`)
  - `Tab_Audio` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`7 ft 6 in`)

### Marker #2 (`bm-02`) — `Screenshot:VR_MenuPlusTrigger` at `01:08` (`+68.4 s`, 2026-12-31T01:26:39Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_02_t01m08s.png`
- **Perf & Phase:** `FPS=72.1` | `avg=13.9 ms` | `1%low=14.7 ms` | `max=15.0 ms` | `Mono=6.3 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.041, -0.561, -0.193) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(323.5, 351.8, 1.6)` `CtrlWorldEuler=(323.5, 351.8, 1.6)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **RightHand:** `Held=NailGun` (`MRDev_Weapon_NailGun`) | `CtrlLocalEuler=(327.7, 26.8, 336.1)` `CtrlWorldEuler=(327.7, 26.8, 336.1)` | `PoseLock=True` `IndexCurl=0.70` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(0.5, 13.3, 0.0)` | `DeltaVsCtrl(pitch=-32.8deg, yaw=-13.5deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=15/20` `Reloading=False`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`19 ft 2 in`)
  - `SideJamb_L` (`Near`, layer=`Default`, col=`CapsuleCollider`, shader=`None`, dist=`7 ft 10 in`)
  - `MR_WallCol_C0_E3_14` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 8 in`)
  - `MR_WallCol_C0_E3_15` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`5 ft 11 in`)
  - `TopJamb` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`5 ft 8 in`)
  - `SplinterHeader` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`5 ft 7 in`)
  - `SplinterJamb_R` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`5 ft 8 in`)
  - `SideJamb_R` (`Near`, layer=`Default`, col=`CapsuleCollider`, shader=`None`, dist=`5 ft 9 in`)

### Marker #3 (`bm-03`) — `Screenshot:VR_MenuPlusTrigger` at `01:29` (`+89.7 s`, 2026-12-31T01:27:00Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_03_t01m29s.png`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=15.1 ms` | `max=15.2 ms` | `Mono=6.1 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.146, -0.523, -0.273) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(338.9, 6.9, 357.9)` `CtrlWorldEuler=(338.9, 6.9, 357.9)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=Pistol` (`MRDev_Weapon_Pistol`) | `CtrlLocalEuler=(327.4, 1.3, 354.7)` `CtrlWorldEuler=(327.4, 1.3, 354.7)` | `PoseLock=True` `IndexCurl=0.25` `MidCurl=0.90`
  - Weapon Telemetry: `WepFwdEuler=(5.3, 358.0, 0.0)` | `DeltaVsCtrl(pitch=-37.9deg, yaw=-3.3deg)` | `AttachPos=(0.000, 0.014, -0.036)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=6/6` `Reloading=False`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`10 ft 6 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 6 in`)

### Marker #4 (`bm-04`) — `Screenshot:VR_MenuPlusTrigger` at `01:44` (`+104.4 s`, 2026-12-31T01:27:15Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_04_t01m44s.png`
- **Perf & Phase:** `FPS=71.7` | `avg=13.9 ms` | `1%low=15.0 ms` | `max=15.1 ms` | `Mono=6.5 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.136, -0.531, -0.250) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(1.4, 4.8, 356.4)` `CtrlWorldEuler=(1.4, 4.8, 356.4)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=Flaregun` (`MRDev_Weapon_Flaregun`) | `CtrlLocalEuler=(328.0, 348.8, 328.9)` `CtrlWorldEuler=(328.0, 348.8, 328.9)` | `PoseLock=True` `IndexCurl=0.33` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(1.7, 330.2, 0.0)` | `DeltaVsCtrl(pitch=-33.7deg, yaw=-18.5deg)` | `AttachPos=(0.000, 0.047, -0.032)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=1/1` `Reloading=False`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 6 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 9 in`)

### Marker #5 (`bm-05`) — `Screenshot:VR_MenuPlusTrigger` at `02:08` (`+128.1 s`, 2026-12-31T01:27:38Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_05_t02m08s.png`
- **Perf & Phase:** `FPS=71.8` | `avg=13.9 ms` | `1%low=15.1 ms` | `max=15.5 ms` | `Mono=6.3 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (5 s):** `AvgFPS=72.0` | `MinFPS=72.0` | `MaxFrame=15.8 ms` | `Frames>25ms=0` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.278, -0.520, -0.154) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(11.1, 35.6, 356.5)` `CtrlWorldEuler=(11.1, 35.6, 356.5)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=FireExtinguisher` (`MRDev_FireExtinguisher`) | `CtrlLocalEuler=(333.9, 45.1, 3.6)` `CtrlWorldEuler=(333.9, 45.1, 3.6)` | `PoseLock=True` `IndexCurl=0.43` `MidCurl=0.75`
  - Weapon Telemetry: `WepFwdEuler=(290.2, 37.9, 0.0)` | `DeltaVsCtrl(pitch=+43.8deg, yaw=-7.3deg)` | `AttachPos=(0.000, 0.432, -0.008)` `AttachEuler=(44.0, 0.0, 0.0)` | `WristTilt=-44.0deg` | `Ammo=0/0` `Reloading=False`
- **Gaze Scene Dump:**
  - `ObstacleCrateOBB` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 4 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`10 ft 1 in`)
  - `SurfaceFirePatch` (`Near`, layer=`Default`, col=`SphereCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`7 ft 10 in`)
  - `SurfaceFirePatch` (`Near`, layer=`Default`, col=`SphereCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`11 ft 2 in`)
  - `Col_Barrel` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`5 ft 6 in`)

### Marker #6 (`bm-06`) — `Screenshot:VR_MenuPlusTrigger` at `02:32` (`+152.9 s`, 2026-12-31T01:28:03Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_06_t02m32s.png`
- **Perf & Phase:** `FPS=71.7` | `avg=13.9 ms` | `1%low=15.1 ms` | `max=15.5 ms` | `Mono=6.6 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (20 s):** `AvgFPS=70.7` | `MinFPS=55.2` | `MaxFrame=250.0 ms` | `Frames>25ms=2` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.083, -0.573, -0.144) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(328.6, 9.7, 358.9)` `CtrlWorldEuler=(328.6, 9.7, 358.9)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **RightHand:** `Held=FireExtinguisher` (`MRDev_FireExtinguisher`) | `CtrlLocalEuler=(327.7, 348.6, 36.9)` `CtrlWorldEuler=(327.7, 348.6, 36.9)` | `PoseLock=True` `IndexCurl=0.85` `MidCurl=0.75`
  - Weapon Telemetry: `WepFwdEuler=(301.3, 295.4, 0.0)` | `DeltaVsCtrl(pitch=+26.4deg, yaw=-53.3deg)` | `AttachPos=(0.000, 0.432, -0.008)` `AttachEuler=(44.0, 0.0, 0.0)` | `WristTilt=-44.0deg` | `Ammo=0/0` `Reloading=False`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`25 ft 3 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 10 in`)

### Marker #7 (`bm-07`) — `Screenshot:VR_MenuPlusTrigger` at `02:45` (`+165.8 s`, 2026-12-31T01:28:16Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_07_t02m45s.png`
- **Perf & Phase:** `FPS=71.7` | `avg=13.9 ms` | `1%low=14.8 ms` | `max=14.9 ms` | `Mono=6.4 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (20 s):** `AvgFPS=71.4` | `MinFPS=59.9` | `MaxFrame=174.3 ms` | `Frames>25ms=2` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.101, -0.517, -0.308) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(338.4, 5.1, 359.9)` `CtrlWorldEuler=(338.4, 5.1, 359.9)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=Shotgun` (`MRDev_Weapon_Shotgun`) | `CtrlLocalEuler=(327.7, 350.8, 304.5)` `CtrlWorldEuler=(327.7, 350.8, 304.5)` | `PoseLock=True` `IndexCurl=0.35` `MidCurl=0.82`
  - Weapon Telemetry: `WepFwdEuler=(352.7, 320.0, 0.0)` | `DeltaVsCtrl(pitch=-25.0deg, yaw=-30.8deg)` | `AttachPos=(0.000, 0.039, -0.030)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=1/6` `Reloading=False`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`9 ft 9 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`9 ft 0 in`)
  - `Col_TankBody` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`5 ft 8 in`)

### Marker #8 (`bm-08`) — `Screenshot:VR_MenuPlusTrigger` at `04:30` (`+270.7 s`, 2026-12-31T01:30:01Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_08_t04m30s.png`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=14.7 ms` | `max=14.9 ms` | `Mono=6.4 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (20 s):** `AvgFPS=71.4` | `MinFPS=60.0` | `MaxFrame=173.1 ms` | `Frames>25ms=1` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.111, -0.588, 0.040) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(337.8, 112.2, 352.4)` `CtrlWorldEuler=(337.8, 112.2, 352.4)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.15`
- **RightHand:** `Held=NailGun` (`MRDev_Weapon_NailGun`) | `CtrlLocalEuler=(329.6, 110.8, 358.4)` `CtrlWorldEuler=(329.6, 110.8, 358.4)` | `PoseLock=True` `IndexCurl=0.15` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(7.6, 109.8, 0.0)` | `DeltaVsCtrl(pitch=-38.0deg, yaw=-1.0deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=7/20` `Reloading=False`
- **Gaze Scene Dump:**
  - `Spine` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`16 ft 0 in`)
  - `Chest` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`16 ft 1 in`)
  - `Head` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`16 ft 9 in`)
  - `MR_WallCol_C0_E10_33` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`17 ft 8 in`)
  - `MR_WallCol_C0_E1_5` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`12 ft 3 in`)
  - `SplinterHeader` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`12 ft 3 in`)
  - `TopJamb` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`12 ft 3 in`)
  - `MR_WallCol_C0_E1_6` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 7 in`)

### Marker #9 (`bm-09`) — `Screenshot:VR_MenuPlusTrigger` at `05:04` (`+304.1 s`, 2026-12-31T01:30:34Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_09_t05m04s.png`
- **Perf & Phase:** `FPS=72.2` | `avg=13.9 ms` | `1%low=14.8 ms` | `max=15.2 ms` | `Mono=6.5 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (20 s):** `AvgFPS=71.4` | `MinFPS=60.2` | `MaxFrame=180.1 ms` | `Frames>25ms=1` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.182, -0.445, -0.378) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(1.7, 142.1, 347.3)` `CtrlWorldEuler=(1.7, 142.1, 347.3)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(303.4, 113.5, 331.3)` `CtrlWorldEuler=(303.4, 113.5, 331.3)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`4 ft 6 in`)

### Marker #10 (`bm-10`) — `Screenshot:VR_MenuPlusTrigger` at `05:42` (`+342.4 s`, 2026-12-31T01:31:13Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_10_t05m42s.png`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=15.5 ms` | `max=15.5 ms` | `Mono=7.0 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (20 s):** `AvgFPS=71.4` | `MinFPS=60.0` | `MaxFrame=172.3 ms` | `Frames>25ms=1` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.073, -0.602, 0.017) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(345.9, 131.8, 343.3)` `CtrlWorldEuler=(345.9, 131.8, 343.3)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.13`
- **RightHand:** `Held=NailGun` (`Starter_NailGun`) | `CtrlLocalEuler=(319.2, 111.0, 348.1)` `CtrlWorldEuler=(319.2, 111.0, 348.1)` | `PoseLock=True` `IndexCurl=0.15` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(356.6, 103.7, 0.0)` | `DeltaVsCtrl(pitch=-37.4deg, yaw=-7.3deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=13/20` `Reloading=False`
- **Gaze Scene Dump:**
  - `MR_WallCol_C0_E0_1` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`18 ft 8 in`)
  - `MR_WallCol_C0_E1_5` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`12 ft 10 in`)
  - `SplinterHeader` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`12 ft 9 in`)
  - `TopJamb` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`12 ft 9 in`)
  - `MR_WallCol_C0_E1_6` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`9 ft 1 in`)
  - `SplinterJamb_L` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 9 in`)
  - `SideJamb_L` (`Near`, layer=`Default`, col=`CapsuleCollider`, shader=`None`, dist=`11 ft 7 in`)
  - `SideJamb_L` (`Near`, layer=`Default`, col=`CapsuleCollider`, shader=`None`, dist=`7 ft 6 in`)

### Marker #11 (`bm-11`) — `Screenshot:VR_MenuPlusTrigger` at `06:19` (`+379.5 s`, 2026-12-31T01:31:50Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_11_t06m19s.png`
- **Perf & Phase:** `FPS=72.2` | `avg=13.9 ms` | `1%low=14.7 ms` | `max=16.2 ms` | `Mono=6.5 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (19 s):** `AvgFPS=71.4` | `MinFPS=61.9` | `MaxFrame=171.9 ms` | `Frames>25ms=1` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.073, -0.603, -0.020) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(21.5, 83.9, 342.4)` `CtrlWorldEuler=(21.5, 83.9, 342.4)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.17`
- **RightHand:** `Held=NailGun` (`Starter_NailGun`) | `CtrlLocalEuler=(324.5, 78.6, 349.6)` `CtrlWorldEuler=(324.5, 78.6, 349.6)` | `PoseLock=True` `IndexCurl=0.15` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(2.0, 72.3, 0.0)` | `DeltaVsCtrl(pitch=-37.5deg, yaw=-6.4deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=11/20` `Reloading=False`
- **Gaze Scene Dump:**
  - `MR_WallCol_C0_E1_5` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 7 in`)
  - `SplinterHeader` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 6 in`)
  - `TopJamb` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 7 in`)
  - `MR_WallCol_C0_E1_6` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 11 in`)
  - `SplinterJamb_L` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`10 ft 7 in`)
  - `SideJamb_L` (`Near`, layer=`Default`, col=`CapsuleCollider`, shader=`None`, dist=`10 ft 4 in`)
  - `SideJamb_R` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 7 in`)
  - `MR_WallCol_C0_E3_11` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 1 in`)

### Marker #12 (`bm-12`) — `Screenshot:VR_MenuPlusTrigger` at `06:53` (`+413.5 s`, 2026-12-31T01:32:24Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_12_t06m53s.png`
- **Perf & Phase:** `FPS=72.1` | `avg=13.9 ms` | `1%low=15.3 ms` | `max=16.7 ms` | `Mono=6.6 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (20 s):** `AvgFPS=71.4` | `MinFPS=60.8` | `MaxFrame=167.1 ms` | `Frames>25ms=2` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.124, -0.586, -0.020) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(18.5, 47.7, 356.0)` `CtrlWorldEuler=(18.5, 47.7, 356.0)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(38.3, 13.1, 39.0)` `CtrlWorldEuler=(38.3, 13.1, 39.0)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `Chest` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 6 in`)
  - `Spine` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 9 in`)
  - `Hips` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 9 in`)
  - `RightUpperArm` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`16 ft 6 in`)
  - `LeftUpperLeg` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`18 ft 10 in`)
  - `LeftUpperArm` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`19 ft 4 in`)
  - `RightUpperLeg` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`19 ft 4 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`13 ft 2 in`)

### Marker #13 (`bm-13`) — `Screenshot:VR_MenuPlusTrigger` at `07:05` (`+425.8 s`, 2026-12-31T01:32:36Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_13_t07m05s.png`
- **Perf & Phase:** `FPS=72.1` | `avg=13.9 ms` | `1%low=14.9 ms` | `max=16.7 ms` | `Mono=7.6 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (20 s):** `AvgFPS=71.3` | `MinFPS=59.9` | `MaxFrame=190.4 ms` | `Frames>25ms=3` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=CA2EB25B452C33AE-1DBB57A428B5A886` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=18` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.223, -0.506, -0.292) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(20.8, 60.8, 1.6)` `CtrlWorldEuler=(20.8, 60.8, 1.6)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(29.8, 20.2, 47.3)` `CtrlWorldEuler=(29.8, 20.2, 47.3)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `Head` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 0 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 6 in`)
  - `Chest` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`28 ft 9 in`)
  - `Spine` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`38 ft 1 in`)
  - `MR_WallCol_C0_E3_14` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 11 in`)
  - `SplinterJamb_R` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`4 ft 10 in`)
  - `SideJamb_R` (`Near`, layer=`Default`, col=`CapsuleCollider`, shader=`None`, dist=`5 ft 0 in`)
  - `MR_WallCol_C0_E3_16` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`3 ft 7 in`)

## 2. Performance & Manager Telemetry (1 Hz Rolling Window)

- **Window (300 s):** `AvgFPS=71.5` | `MinFPS=55.2` | `PeakAvgMs=18.1` | `Peak1%LowMs=28.5` | `PeakMaxMs=250.0` | `Frames>16.7ms=43` | `Frames>25ms=20` | `PeakMono=8.0 MB`

| t(s) | FPS | Avg ms | 1%Low ms | Max ms | >16.7 | >25 | Mono MB | Zom | Nail | VFX | 3DAud | Managers |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 407 | 71.8 | 13.9 | 14.9 | 15.3 | 0 | 0 | 6.1 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 408 | 71.9 | 13.9 | 14.9 | 15.2 | 0 | 0 | 6.3 | 3 | 54 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 409 | 72.0 | 13.9 | 15.4 | 15.5 | 0 | 0 | 6.1 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 410 | 72.1 | 13.9 | 15.0 | 15.1 | 0 | 0 | 6.3 | 3 | 54 | 0 | 5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 411 | 72.0 | 13.9 | 14.9 | 15.1 | 0 | 0 | 6.6 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 412 | 72.1 | 13.9 | 15.0 | 15.1 | 0 | 0 | 6.2 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 413 | 72.1 | 13.9 | 15.3 | 15.7 | 0 | 0 | 6.6 | 3 | 54 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 414 | 60.8 | 16.5 | 18.0 | 167.1 | 2 | 1 | 6.6 | 3 | 54 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 415 | 71.1 | 14.1 | 15.0 | 24.7 | 1 | 0 | 6.8 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 416 | 72.1 | 13.9 | 14.9 | 15.2 | 0 | 0 | 6.6 | 3 | 54 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 417 | 72.0 | 13.9 | 14.9 | 15.5 | 0 | 0 | 6.8 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 418 | 70.9 | 14.1 | 15.2 | 27.6 | 1 | 1 | 6.9 | 3 | 54 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 419 | 72.1 | 13.9 | 15.1 | 15.5 | 0 | 0 | 7.2 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 420 | 72.1 | 13.9 | 15.2 | 15.5 | 0 | 0 | 6.9 | 3 | 54 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 421 | 72.2 | 13.9 | 14.9 | 15.0 | 0 | 0 | 7.0 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 422 | 71.9 | 13.9 | 14.8 | 15.0 | 0 | 0 | 7.4 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 423 | 72.0 | 13.9 | 15.2 | 16.1 | 0 | 0 | 6.9 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 424 | 72.0 | 13.9 | 15.3 | 15.9 | 0 | 0 | 7.2 | 3 | 54 | 0 | 5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 425 | 71.9 | 13.9 | 14.9 | 16.7 | 1 | 0 | 6.9 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 426 | 59.9 | 16.7 | 16.8 | 190.4 | 2 | 1 | 7.9 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 427 | 71.3 | 14.0 | 15.7 | 24.9 | 1 | 0 | 8.0 | 3 | 54 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 428 | 71.9 | 13.9 | 15.6 | 16.5 | 0 | 0 | 6.1 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 429 | 72.0 | 13.9 | 15.0 | 15.2 | 0 | 0 | 6.4 | 3 | 54 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 430 | 71.9 | 13.9 | 14.9 | 15.6 | 0 | 0 | 6.1 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 431 | 72.0 | 13.9 | 14.7 | 15.0 | 0 | 0 | 6.2 | 3 | 54 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 432 | 71.2 | 14.1 | 16.3 | 30.1 | 1 | 1 | 6.5 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 433 | 72.0 | 13.9 | 15.1 | 15.5 | 0 | 0 | 6.4 | 3 | 54 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 434 | 72.0 | 13.9 | 15.9 | 17.1 | 1 | 0 | 6.7 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 435 | 72.0 | 13.9 | 15.4 | 16.6 | 0 | 0 | 6.2 | 3 | 54 | 0 | 5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 436 | 72.1 | 13.9 | 15.1 | 15.1 | 0 | 0 | 6.3 | 3 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |

## 3. XROrigin Position & Yaw Shifts (>0.01 m or >0.3 deg)

_Zero XROrigin shifts recorded (completely stationary)._

## 4. Discrete Gameplay & Network Events (Last 60)

- `+0.0s` **[Session]** FlightRecorder started (v0.9.275, Oculus Quest 3S, session=session_20261231_012530)
- `+0.0s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+12.1s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+12.1s` **[Lifecycle]** OnApplicationPause(false) — resumed
- `+16.0s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+16.0s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+35.5s` **[BugMarker]** #1 (bm-01) [Screenshot:VR_MenuPlusTrigger] t=00:35 FPS=72.3 Photo=bookmark_01_t00m35s.png Flags=0
- `+42.2s` **[MRDevRoom]** EnterMRDevRoom: Solo sandbox active with Wrist Dev Tablet (LAN discovery stopped)
- `+42.2s` **[Mode]** Entered MR Dev Room
- `+68.4s` **[BugMarker]** #2 (bm-02) [Screenshot:VR_MenuPlusTrigger] t=01:08 FPS=72.1 Photo=bookmark_02_t01m08s.png Flags=0
- `+89.7s` **[BugMarker]** #3 (bm-03) [Screenshot:VR_MenuPlusTrigger] t=01:29 FPS=72.0 Photo=bookmark_03_t01m29s.png Flags=0
- `+104.4s` **[BugMarker]** #4 (bm-04) [Screenshot:VR_MenuPlusTrigger] t=01:44 FPS=71.7 Photo=bookmark_04_t01m44s.png Flags=0
- `+128.1s` **[BugMarker]** #5 (bm-05) [Screenshot:VR_MenuPlusTrigger] t=02:08 FPS=71.8 Photo=bookmark_05_t02m08s.png Flags=0
- `+152.9s` **[BugMarker]** #6 (bm-06) [Screenshot:VR_MenuPlusTrigger] t=02:32 FPS=71.7 Photo=bookmark_06_t02m32s.png Flags=0
- `+165.8s` **[BugMarker]** #7 (bm-07) [Screenshot:VR_MenuPlusTrigger] t=02:45 FPS=71.7 Photo=bookmark_07_t02m45s.png Flags=0
- `+270.7s` **[BugMarker]** #8 (bm-08) [Screenshot:VR_MenuPlusTrigger] t=04:30 FPS=72.0 Photo=bookmark_08_t04m30s.png Flags=0
- `+304.1s` **[BugMarker]** #9 (bm-09) [Screenshot:VR_MenuPlusTrigger] t=05:04 FPS=72.2 Photo=bookmark_09_t05m04s.png Flags=0
- `+342.4s` **[BugMarker]** #10 (bm-10) [Screenshot:VR_MenuPlusTrigger] t=05:42 FPS=72.0 Photo=bookmark_10_t05m42s.png Flags=0
- `+379.5s` **[BugMarker]** #11 (bm-11) [Screenshot:VR_MenuPlusTrigger] t=06:19 FPS=72.2 Photo=bookmark_11_t06m19s.png Flags=0
- `+413.5s` **[BugMarker]** #12 (bm-12) [Screenshot:VR_MenuPlusTrigger] t=06:53 FPS=72.1 Photo=bookmark_12_t06m53s.png Flags=0
- `+425.8s` **[BugMarker]** #13 (bm-13) [Screenshot:VR_MenuPlusTrigger] t=07:05 FPS=72.1 Photo=bookmark_13_t07m05s.png Flags=0
- `+436.5s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+436.5s` **[Lifecycle]** OnApplicationQuit

## 5. Deduplicated Unity Warnings, Errors & Exceptions

- **[Warning]** (x1, `+3.2s..+3.2s`) `[QuestPerformanceProfilerHUD] FPS below 72 (71.9). Throttling VFX pool to 12.`
- **[Warning]** (x1, `+121.4s..+121.4s`) `Setting linear velocity of a kinematic body is not supported.`
- **[Warning]** (x5, `+121.4s..+153.7s`) `Setting angular velocity of a kinematic body is not supported.`
