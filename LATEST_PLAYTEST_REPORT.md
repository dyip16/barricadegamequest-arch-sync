# Board to Death MR — Annotated Playtest Witness Report (BL-253)

- **Headset:** `Quest 3S - Daniel` | **Wi-Fi IP:** `192.168.1.214:5555` | **Serial:** `3487C10J1V01VB`
- **Session ID:** `3487C10J1V01VB_20261231_215359` | **App Version:** `v0.9.289` | **Device:** `Quest 3S - Daniel` (`3487C10J1V01VB`)
- **Session Start (UTC):** `2026-12-31T21:53:59Z` | **Phase:** `MRDevRoom` (Wave `0`) | **Bookmarks:** `5`
- **Local Session Folder:** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261231_215359`
- **Active Live Watchdogs at Pull:** `BeltDrift>3.5in`

## Overall Playtester Notes

I have somewhat invisible occluders in the middle of my playspace. The solo button at the main menu locked for a few seconds, and then put the new MR space down, but it was not lined up properly. Editing and origin reset seems to have brought back the same issue where the entire space shifts in alignment but rotates all together. I need the ability to change the volumes of all sound producing things in the Tuneables dashboard (radio music, zombie idles, and zombie sound frequency, etc.)

## Timestamped Witness Bookmarks (User Narrative + Engine Snapshot)

### [02:52] bm-01 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> on brutee helmet removed mesh, the head and neck is glitching out.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261231_215359\bookmark_01_t02m52s.png`
- **Wall Clock (UTC):** `2026-12-31T21:56:54Z` (`+172.5 s`)
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf:** `FPS=72` | `avg=13.88 ms` | `1%low=15.01 ms` | `max=15.29 ms` | `Mono=6.6 MB`
```text
+-10s Window (18s): AvgFPS=71.1 | MinFPS=55.9 | MaxFrame=250ms | >25ms=1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=B64E5C6879F45D9B-F3801DFA31E77FBC | FloorOff=0m | Portals=10 | Obs=21
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.013, -0.706, -0.037) | waist=44in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: NailGun (MRDev_Weapon_NailGun) | PoseLock=true Curl(idx=0.147, mid=0.838) | Delta(p=-37.64deg, y=-5.94deg) Tilt=38deg Ammo=16/20
Gaze Scene Dump (up to 8 objects):
  - [Ray] Eye_L | dist=2 ft 2 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] Eye_R | dist=2 ft 3 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] Brute_Head_Unhelmeted | dist=2 ft 4 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] Stylized_Zombie_Head | dist=2 ft 6 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] Stylized_Zombie_Spine2 | dist=3 ft 6 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] SideJamb_L | dist=17 ft 10 in | layer=Default | col=CapsuleCollider | shader=None
  - [Ray] MR_WallCol_C0_E3_16 | dist=18 ft 1 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E4_17 | dist=15 ft 5 in | layer=Default | col=BoxCollider | shader=None
```

### [03:16] bm-02 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Squirts should be fast, but not ice skate. They seem to be "cartoon running" where they are rapidly moving their legs but not making much distance. The speed is okay, but the animation needs to slow to match the pace of their stride.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261231_215359\bookmark_02_t03m16s.png`
- **Wall Clock (UTC):** `2026-12-31T21:57:15Z` (`+196.3 s`)
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf:** `FPS=72` | `avg=13.85 ms` | `1%low=15.07 ms` | `max=16.47 ms` | `Mono=7.3 MB`
```text
+-10s Window (19s): AvgFPS=71.5 | MinFPS=62.2 | MaxFrame=165.52ms | >25ms=2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=B64E5C6879F45D9B-F3801DFA31E77FBC | FloorOff=0m | Portals=10 | Obs=21
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.018, -0.691, -0.051) | waist=44in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_WallCol_C0_E3_14 | dist=15 ft 3 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] MR_PhysicsFloorSlab | dist=20 ft 2 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=10 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Stylized_Zombie_Spine2 | dist=11 ft 6 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Near] Stylized_Zombie_LeftArm | dist=11 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Stylized_Zombie_Head | dist=11 ft 2 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Near] Stylized_Zombie_RightArm | dist=11 ft 3 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Eye_L | dist=10 ft 9 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
```

### [04:57] bm-03 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> All pistol grips seem to have a pinky sticking out.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261231_215359\bookmark_03_t04m57s.png`
- **Wall Clock (UTC):** `2026-12-31T21:58:58Z` (`+297.7 s`)
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf:** `FPS=72.2` | `avg=13.86 ms` | `1%low=14.71 ms` | `max=15.54 ms` | `Mono=6.6 MB`
```text
+-10s Window (19s): AvgFPS=70.2 | MinFPS=54.8 | MaxFrame=250ms | >25ms=3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=B64E5C6879F45D9B-F3801DFA31E77FBC | FloorOff=0m | Portals=10 | Obs=21
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.092, -0.657, -0.064) | waist=44in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: Flashlight (MRDev_Weapon_Flashlight) | PoseLock=true Curl(idx=0.481, mid=0.505) | Delta(p=26.53deg, y=-34.35deg) Tilt=38deg Ammo=1/0
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=7 ft 8 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E4_18 | dist=8 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=6 ft 8 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E4_20 | dist=5 ft 0 in | layer=Default | col=BoxCollider | shader=None
```

### [05:11] bm-04 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> _(No narrative typed for this bookmark)_

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261231_215359\bookmark_04_t05m11s.png`
- **Wall Clock (UTC):** `2026-12-31T21:59:10Z` (`+311.3 s`)
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf:** `FPS=72.2` | `avg=13.89 ms` | `1%low=15.08 ms` | `max=17.02 ms` | `Mono=6.6 MB`
```text
+-10s Window (20s): AvgFPS=71.5 | MinFPS=62.8 | MaxFrame=153.56ms | >25ms=1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=B64E5C6879F45D9B-F3801DFA31E77FBC | FloorOff=0m | Portals=10 | Obs=21
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.095, -0.657, -0.066) | waist=44in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=7 ft 4 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=11 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=9 ft 5 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Btn_ClearCosmetics | dist=5 ft 0 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Col_LensHead | dist=6 ft 5 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Col_Grip | dist=6 ft 3 in | layer=Default | col=BoxCollider | shader=None
```

### [05:44] bm-05 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> same issue with pinky extended on flare gun.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261231_215359\bookmark_05_t05m44s.png`
- **Wall Clock (UTC):** `2026-12-31T21:59:43Z` (`+344.4 s`)
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf:** `FPS=72` | `avg=13.89 ms` | `1%low=14.77 ms` | `max=15.15 ms` | `Mono=6.7 MB`
```text
+-10s Window (20s): AvgFPS=71.4 | MinFPS=61.8 | MaxFrame=169.71ms | >25ms=2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=B64E5C6879F45D9B-F3801DFA31E77FBC | FloorOff=0m | Portals=10 | Obs=21
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.082, -0.672, -0.049) | waist=44in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: Flaregun (MRDev_Weapon_Flaregun) | PoseLock=true Curl(idx=0.333, mid=0.838) | Delta(p=-43.7deg, y=-20.84deg) Tilt=38deg Ammo=1/1
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=9 ft 4 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/SurfaceDecalAlpha
  - [Near] ObstacleCrateOBB | dist=6 ft 11 in | layer=Default | col=BoxCollider | shader=None
```

---

## Raw Flight Recorder Telemetry & Logcat Appendix

<!-- PlaytestReportMeta: deviceLabel=3487C10J1V01VB | deviceSerial=3487C10J1V01VB | appVersion=0.9.289 | pulledAt=2026-12-31T22:00:50Z | sessionId=3487C10J1V01VB_20261231_215359 -->
# Board to Death MR — Live Quest Playtest Flight Recorder

- **App Version:** `v0.9.289` (`com.dyip16.boardtodeathmr`)
- **Device:** `Oculus Quest 3S` | **OS:** `Android OS 14 / API-34 (UP1A.231005.007.A1/4183210034000610)` | **Graphics:** `Adreno (TM) 740`
- **Session Start (UTC):** `2026-12-31T21:53:59Z` | **Uptime:** `367.0 s` | **Flush Trigger:** `OnDestroy`
- **Active Phase:** `MRDevRoom` (Wave `0`) | **Bug Markers:** `5` | **Origin Shifts:** `0` | **Warn/Err Total:** `14`
- **Spatial Lock:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (invariant=YES)` | `LockedAnchor=None` | `FloorOffset=0.000 m` | `Portals=0` | `ObstacleOccluders=0`
- **Managers Now:** `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`

## 1. Bug Marker Snapshots

### Marker #1 (`bm-01`) — `Screenshot:VR_MenuPlusTrigger` at `02:52` (`+172.5 s`, 2026-12-31T21:56:54Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_01_t02m52s.png`
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=15.0 ms` | `max=15.3 ms` | `Mono=6.6 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (18 s):** `AvgFPS=71.1` | `MinFPS=55.9` | `MaxFrame=250.0 ms` | `Frames>25ms=1` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=B64E5C6879F45D9B-F3801DFA31E77FBC` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=21` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.013, -0.706, -0.037) m` | `waist=44 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(359.8, 353.2, 349.3)` `CtrlWorldEuler=(359.8, 353.2, 349.3)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=NailGun` (`MRDev_Weapon_NailGun`) | `CtrlLocalEuler=(316.4, 356.2, 350.4)` `CtrlWorldEuler=(316.4, 356.2, 350.4)` | `PoseLock=True` `IndexCurl=0.15` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(354.0, 350.2, 0.0)` | `DeltaVsCtrl(pitch=-37.6deg, yaw=-5.9deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=16/20` `Reloading=False`
- **Gaze Scene Dump:**
  - `Eye_L` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`2 ft 2 in`)
  - `Eye_R` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`2 ft 3 in`)
  - `Brute_Head_Unhelmeted` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`2 ft 4 in`)
  - `Stylized_Zombie_Head` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`2 ft 6 in`)
  - `Stylized_Zombie_Spine2` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`3 ft 6 in`)
  - `SideJamb_L` (`Ray`, layer=`Default`, col=`CapsuleCollider`, shader=`None`, dist=`17 ft 10 in`)
  - `MR_WallCol_C0_E3_16` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`18 ft 1 in`)
  - `MR_WallCol_C0_E4_17` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`15 ft 5 in`)

### Marker #2 (`bm-02`) — `Screenshot:VR_MenuPlusTrigger` at `03:16` (`+196.3 s`, 2026-12-31T21:57:15Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_02_t03m16s.png`
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=15.1 ms` | `max=16.5 ms` | `Mono=7.3 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (19 s):** `AvgFPS=71.5` | `MinFPS=62.2` | `MaxFrame=165.5 ms` | `Frames>25ms=2` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=B64E5C6879F45D9B-F3801DFA31E77FBC` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=21` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.018, -0.691, -0.051) m` | `waist=44 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(346.3, 19.8, 1.3)` `CtrlWorldEuler=(346.3, 19.8, 1.3)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(335.1, 355.9, 15.6)` `CtrlWorldEuler=(335.1, 355.9, 15.6)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_WallCol_C0_E3_14` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`15 ft 3 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`20 ft 2 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`10 ft 6 in`)
  - `Stylized_Zombie_Spine2` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`11 ft 6 in`)
  - `Stylized_Zombie_LeftArm` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 6 in`)
  - `Stylized_Zombie_Head` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`11 ft 2 in`)
  - `Stylized_Zombie_RightArm` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 3 in`)
  - `Eye_L` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`10 ft 9 in`)

### Marker #3 (`bm-03`) — `Screenshot:VR_MenuPlusTrigger` at `04:57` (`+297.7 s`, 2026-12-31T21:58:58Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_03_t04m57s.png`
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf & Phase:** `FPS=72.2` | `avg=13.9 ms` | `1%low=14.7 ms` | `max=15.5 ms` | `Mono=6.6 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (19 s):** `AvgFPS=70.2` | `MinFPS=54.8` | `MaxFrame=250.0 ms` | `Frames>25ms=3` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=B64E5C6879F45D9B-F3801DFA31E77FBC` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=21` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.092, -0.657, -0.064) m` | `waist=44 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(320.6, 357.3, 5.2)` `CtrlWorldEuler=(320.6, 357.3, 5.2)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=Flashlight` (`MRDev_Weapon_Flashlight`) | `CtrlLocalEuler=(337.9, 24.9, 217.2)` `CtrlWorldEuler=(337.9, 24.9, 217.2)` | `PoseLock=True` `IndexCurl=0.48` `MidCurl=0.50`
  - Weapon Telemetry: `WepFwdEuler=(311.3, 350.5, 0.0)` | `DeltaVsCtrl(pitch=+26.5deg, yaw=-34.4deg)` | `AttachPos=(0.029, 0.000, -0.040)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=1/0` `Reloading=False`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 8 in`)
  - `MR_WallCol_C0_E4_18` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 9 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 8 in`)
  - `MR_WallCol_C0_E4_20` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`5 ft 0 in`)

### Marker #4 (`bm-04`) — `Screenshot:VR_MenuPlusTrigger` at `05:11` (`+311.3 s`, 2026-12-31T21:59:10Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_04_t05m11s.png`
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf & Phase:** `FPS=72.2` | `avg=13.9 ms` | `1%low=15.1 ms` | `max=17.0 ms` | `Mono=6.6 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (20 s):** `AvgFPS=71.5` | `MinFPS=62.8` | `MaxFrame=153.6 ms` | `Frames>25ms=1` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=B64E5C6879F45D9B-F3801DFA31E77FBC` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=21` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.095, -0.657, -0.066) m` | `waist=44 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(344.5, 39.5, 358.4)` `CtrlWorldEuler=(344.5, 39.5, 358.4)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(352.2, 67.5, 24.1)` `CtrlWorldEuler=(352.2, 67.5, 24.1)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 4 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 10 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`9 ft 5 in`)
  - `Btn_ClearCosmetics` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`5 ft 0 in`)
  - `Col_LensHead` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 5 in`)
  - `Col_Grip` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 3 in`)

### Marker #5 (`bm-05`) — `Screenshot:VR_MenuPlusTrigger` at `05:44` (`+344.4 s`, 2026-12-31T21:59:43Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_05_t05m44s.png`
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=14.8 ms` | `max=15.2 ms` | `Mono=6.7 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (20 s):** `AvgFPS=71.4` | `MinFPS=61.8` | `MaxFrame=169.7 ms` | `Frames>25ms=2` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=B64E5C6879F45D9B-F3801DFA31E77FBC` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=21` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.082, -0.672, -0.049) m` | `waist=44 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(348.2, 1.1, 0.9)` `CtrlWorldEuler=(348.2, 1.1, 0.9)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=Flaregun` (`MRDev_Weapon_Flaregun`) | `CtrlLocalEuler=(308.9, 358.1, 305.4)` `CtrlWorldEuler=(308.9, 358.1, 305.4)` | `PoseLock=True` `IndexCurl=0.33` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(352.6, 337.3, 0.0)` | `DeltaVsCtrl(pitch=-43.7deg, yaw=-20.8deg)` | `AttachPos=(0.000, 0.022, -0.024)` `AttachEuler=(316.0, 341.5, 0.0)` | `WristTilt=38.0deg` | `Ammo=1/1` `Reloading=False`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/SurfaceDecalAlpha`, dist=`9 ft 4 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 11 in`)

## 2. Performance & Manager Telemetry (1 Hz Rolling Window)

- **Window (300 s):** `AvgFPS=71.3` | `MinFPS=32.9` | `PeakAvgMs=30.4` | `Peak1%LowMs=250.0` | `PeakMaxMs=250.0` | `Frames>16.7ms=71` | `Frames>25ms=43` | `PeakMono=10.1 MB`

| t(s) | FPS | Avg ms | 1%Low ms | Max ms | >16.7 | >25 | Mono MB | Zom | Nail | VFX | 3DAud | Managers |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 337 | 72.0 | 13.9 | 14.6 | 14.8 | 0 | 0 | 6.5 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 338 | 72.0 | 13.9 | 14.7 | 14.7 | 0 | 0 | 6.8 | 0 | 0 | 0 | 7 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 339 | 72.0 | 13.9 | 15.0 | 15.5 | 0 | 0 | 6.3 | 0 | 0 | 0 | 2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 340 | 72.1 | 13.9 | 14.7 | 14.7 | 0 | 0 | 6.5 | 0 | 0 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 341 | 71.8 | 13.9 | 15.0 | 15.4 | 0 | 0 | 6.7 | 0 | 0 | 3 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 342 | 71.8 | 13.9 | 15.1 | 16.9 | 1 | 0 | 6.3 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 343 | 72.2 | 13.8 | 15.3 | 15.3 | 0 | 0 | 6.4 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 344 | 72.0 | 13.9 | 14.8 | 14.9 | 0 | 0 | 6.6 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 345 | 61.8 | 16.2 | 15.2 | 169.7 | 1 | 1 | 6.9 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 346 | 71.2 | 14.0 | 14.8 | 24.9 | 1 | 0 | 7.0 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 347 | 72.0 | 13.9 | 15.1 | 15.1 | 0 | 0 | 6.8 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 348 | 71.2 | 14.0 | 17.6 | 28.4 | 2 | 1 | 6.9 | 0 | 0 | 1 | 4 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 349 | 72.0 | 13.9 | 14.8 | 15.2 | 0 | 0 | 7.2 | 0 | 0 | 1 | 2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 350 | 72.0 | 13.9 | 14.7 | 14.7 | 0 | 0 | 7.4 | 0 | 0 | 1 | 2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 351 | 72.1 | 13.9 | 14.7 | 15.7 | 0 | 0 | 6.8 | 0 | 0 | 1 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 352 | 72.0 | 13.9 | 14.7 | 15.1 | 0 | 0 | 7.0 | 0 | 0 | 2 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 353 | 72.0 | 13.9 | 14.7 | 15.0 | 0 | 0 | 7.3 | 0 | 0 | 2 | 4 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 354 | 72.0 | 13.9 | 14.8 | 15.7 | 0 | 0 | 6.8 | 0 | 0 | 3 | 7 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 355 | 72.0 | 13.9 | 14.8 | 14.9 | 0 | 0 | 6.9 | 0 | 0 | 3 | 4 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 356 | 72.1 | 13.9 | 14.9 | 15.6 | 0 | 0 | 7.2 | 0 | 0 | 4 | 9 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 357 | 72.0 | 13.9 | 14.8 | 15.0 | 0 | 0 | 7.4 | 0 | 0 | 4 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 358 | 72.1 | 13.9 | 14.9 | 15.0 | 0 | 0 | 6.8 | 0 | 0 | 5 | 9 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 359 | 72.0 | 13.9 | 14.6 | 14.6 | 0 | 0 | 7.1 | 0 | 0 | 5 | 8 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 360 | 72.0 | 13.9 | 15.1 | 15.2 | 0 | 0 | 7.3 | 0 | 0 | 5 | 5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 361 | 72.0 | 13.9 | 14.8 | 15.1 | 0 | 0 | 6.8 | 0 | 0 | 5 | 5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 362 | 72.0 | 13.9 | 14.8 | 14.9 | 0 | 0 | 7.1 | 0 | 0 | 5 | 5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 363 | 72.1 | 13.9 | 14.9 | 14.9 | 0 | 0 | 7.3 | 0 | 0 | 5 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 364 | 72.0 | 13.9 | 14.8 | 14.9 | 0 | 0 | 6.8 | 0 | 0 | 5 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 365 | 72.0 | 13.9 | 14.8 | 14.8 | 0 | 0 | 6.9 | 0 | 0 | 5 | 5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 366 | 72.0 | 13.9 | 14.9 | 17.4 | 1 | 0 | 7.1 | 0 | 0 | 5 | 7 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |

## 3. XROrigin Position & Yaw Shifts (>0.01 m or >0.3 deg)

_Zero XROrigin shifts recorded (completely stationary)._

## 4. Discrete Gameplay & Network Events (Last 60)

- `+0.0s` **[Session]** FlightRecorder started (v0.9.289, Oculus Quest 3S, session=session_20261231_215359)
- `+0.0s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+22.6s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+37.8s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+40.7s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+42.1s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+43.6s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+46.2s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+58.0s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+58.0s` **[Lifecycle]** OnApplicationPause(false) — resumed
- `+62.4s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+62.4s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+76.2s` **[MRDevRoom]** EnterMRDevRoom: Solo sandbox active with Wrist Dev Tablet (LAN discovery stopped)
- `+76.2s` **[Mode]** Entered MR Dev Room
- `+172.5s` **[BugMarker]** #1 (bm-01) [Screenshot:VR_MenuPlusTrigger] t=02:52 FPS=72.0 Photo=bookmark_01_t02m52s.png Flags=1
- `+196.3s` **[BugMarker]** #2 (bm-02) [Screenshot:VR_MenuPlusTrigger] t=03:16 FPS=72.0 Photo=bookmark_02_t03m16s.png Flags=1
- `+297.7s` **[BugMarker]** #3 (bm-03) [Screenshot:VR_MenuPlusTrigger] t=04:57 FPS=72.2 Photo=bookmark_03_t04m57s.png Flags=1
- `+311.3s` **[BugMarker]** #4 (bm-04) [Screenshot:VR_MenuPlusTrigger] t=05:11 FPS=72.2 Photo=bookmark_04_t05m11s.png Flags=1
- `+344.4s` **[BugMarker]** #5 (bm-05) [Screenshot:VR_MenuPlusTrigger] t=05:44 FPS=72.0 Photo=bookmark_05_t05m44s.png Flags=1
- `+367.0s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+367.0s` **[Lifecycle]** OnApplicationQuit

## 5. Deduplicated Unity Warnings, Errors & Exceptions

- **[Warning]** (x1, `+3.7s..+3.7s`) `[QuestPerformanceProfilerHUD] FPS below 72 (71.8). Throttling VFX pool to 12.`
- **[Warning]** (x4, `+201.8s..+219.6s`) `Setting linear velocity of a kinematic body is not supported.`
- **[Warning]** (x4, `+201.8s..+219.6s`) `Setting angular velocity of a kinematic body is not supported.`
- **[Error]** (x5, `+367.0s..+367.0s`) `Cannot set the parent of the GameObject 'PooledComicFlameFX' while activating or deactivating the parent GameObject 'SurfaceFirePatch'.` — `BarricadeGameQuest.Core.VFXAndEntityPoolManager:ReturnFireVisual(GameObject, Int32)`
