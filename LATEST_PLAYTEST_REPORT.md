# Board to Death MR — Annotated Playtest Witness Report (BL-253)

- **Headset:** `Quest 3S - Hunter` | **Wi-Fi IP:** `192.168.1.216:5555` | **Serial:** `3487C10J1V02GM`
- **Session ID:** `Quest_3S_-_Hunter_20270101_042409` | **App Version:** `v0.9.294` | **Device:** `Quest 3S - Hunter` (`3487C10J1V02GM`)
- **Session Start (UTC):** `2027-01-01T04:24:09Z` | **Phase:** `ShoppingBreak` (Wave `1`) | **Bookmarks:** `3`
- **Local Session Folder:** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Hunter_20270101_042409`
- **Active Live Watchdogs at Pull:** `FrameSpike>25ms`

## Timestamped Witness Bookmarks (User Narrative + Engine Snapshot)

### [02:43] bm-01 — `Screenshot:VR_MenuPlusTrigger` (Wave 1 · ActiveWave)

**Playtester Narrative (What was happening & what felt/looked off):**
> squirt is teleporting here-

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Hunter_20270101_042409\bookmark_01_t02m43s.png`
- **Wall Clock (UTC):** `2027-01-01T04:26:53Z` (`+163.1 s`)
- **Perf:** `FPS=71.8` | `avg=13.89 ms` | `1%low=15.03 ms` | `max=16.07 ms` | `Mono=7 MB`
```text
+-10s Window (18s): AvgFPS=70.8 | MinFPS=54.6 | MaxFrame=250ms | >25ms=5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.017, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=83E91240A181F87A-37F9B1A7D41B0180 | FloorOff=0.017m | Portals=8 | Obs=8
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.029, -0.709, -0.016) | waist=44in | drop=24in | leftHanded=false
LeftHand: NailGun (Starter_NailGun) | PoseLock=true Curl(idx=0.696, mid=0.838) | Delta(p=-34.54deg, y=-10.39deg) Tilt=38deg Ammo=16/20
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Near] MR_WallCol_C0_E9_26 | dist=13 ft 11 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E10_29 | dist=11 ft 11 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E11_30 | dist=8 ft 3 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E10_28 | dist=11 ft 5 in | layer=Default | col=BoxCollider | shader=None
  - [Near] TopJamb | dist=11 ft 1 in | layer=Default | col=BoxCollider | shader=None
  - [Near] TopCrownCasing | dist=11 ft 2 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterHeader | dist=11 ft 1 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E10_27 | dist=11 ft 6 in | layer=Default | col=BoxCollider | shader=None
```

### [03:29] bm-02 — `Screenshot:VR_MenuPlusTrigger` (Wave 1 · ActiveWave)

**Playtester Narrative (What was happening & what felt/looked off):**
> turned one of the zombies into crawlers and he was teleporting and clipping into the floor, flipping around wildly.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Hunter_20270101_042409\bookmark_02_t03m29s.png`
- **Wall Clock (UTC):** `2027-01-01T04:27:38Z` (`+209.3 s`)
- **Watchdog Warnings:** `FrameSpike>25ms`
- **Perf:** `FPS=66.4` | `avg=13.91 ms` | `1%low=15.49 ms` | `max=27.27 ms` | `Mono=7.3 MB`
```text
+-10s Window (20s): AvgFPS=69.5 | MinFPS=57 | MaxFrame=209.1ms | >25ms=11 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.017, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=83E91240A181F87A-37F9B1A7D41B0180 | FloorOff=0.017m | Portals=8 | Obs=8
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.085, -0.687, -0.028) | waist=44in | drop=24in | leftHanded=false
LeftHand: NailGun (Starter_NailGun) | PoseLock=true Curl(idx=0.696, mid=0.838) | Delta(p=-35.7deg, y=-4.54deg) Tilt=38deg Ammo=17/20
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] Stylized_Zombie_Spine2 | dist=10 ft 1 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] Stylized_Zombie_Spine1 | dist=10 ft 1 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] Stylized_Zombie_Spine | dist=10 ft 7 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] MR_PhysicsFloorSlab | dist=10 ft 8 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/SurfaceDecalAlpha
  - [Ray] Stylized_Zombie_Hips | dist=11 ft 0 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Near] MR_WallCol_C0_E9_26 | dist=14 ft 1 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/SurfaceDecalAlpha
  - [Near] MR_WallCol_C0_E10_27 | dist=11 ft 7 in | layer=Default | col=BoxCollider | shader=None
  - [Near] DoorSill_Threshold | dist=12 ft 3 in | layer=Default | col=BoxCollider | shader=None
```

### [03:33] bm-03 — `Screenshot:VR_MenuPlusTrigger` (Wave 1 · ActiveWave)

**Playtester Narrative (What was happening & what felt/looked off):**
> more watercooler crawler clipping into floor.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\Quest_3S_-_Hunter_20270101_042409\bookmark_03_t03m33s.png`
- **Wall Clock (UTC):** `2027-01-01T04:27:43Z` (`+213.5 s`)
- **Watchdog Warnings:** `FrameSpike>25ms`
- **Perf:** `FPS=72.3` | `avg=14.07 ms` | `1%low=17.51 ms` | `max=27.2 ms` | `Mono=7.9 MB`
```text
+-10s Window (20s): AvgFPS=69.5 | MinFPS=57 | MaxFrame=209.1ms | >25ms=10 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.017, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=83E91240A181F87A-37F9B1A7D41B0180 | FloorOff=0.017m | Portals=8 | Obs=8
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.076, -0.694, -0.025) | waist=44in | drop=24in | leftHanded=false
LeftHand: NailGun (Starter_NailGun) | PoseLock=true Curl(idx=0.696, mid=0.838) | Delta(p=-35.9deg, y=-2.4deg) Tilt=38deg Ammo=16/20
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] Wave1_Zombie_Watercooler | dist=10 ft 2 in | layer=Default | col=SphereCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] Stylized_Zombie_Hips | dist=10 ft 7 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] MR_PhysicsFloorSlab | dist=12 ft 5 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/SurfaceDecalAlpha
  - [Near] MR_WallCol_C0_E9_26 | dist=14 ft 1 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/SurfaceDecalAlpha
  - [Near] MR_WallCol_C0_E10_27 | dist=11 ft 8 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SideJamb_L | dist=11 ft 7 in | layer=Default | col=CapsuleCollider | shader=None
  - [Near] DoorSill_Threshold | dist=12 ft 4 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterJamb_L | dist=11 ft 5 in | layer=Default | col=BoxCollider | shader=None
```

---

## Raw Flight Recorder Telemetry & Logcat Appendix

<!-- PlaytestReportMeta: deviceLabel=Quest 3S - Hunter | deviceSerial=192.168.1.216:5555 | appVersion=0.9.294 | pulledAt=2027-01-01T04:28:42Z | sessionId=Quest_3S_-_Hunter_20270101_042409 -->
# Board to Death MR — Live Quest Playtest Flight Recorder

- **App Version:** `v0.9.294` (`com.dyip16.boardtodeathmr`)
- **Device:** `Oculus Quest 3S` | **OS:** `Android OS 14 / API-34 (UP1A.231005.007.A1/4183210034000610)` | **Graphics:** `Adreno (TM) 740`
- **Session Start (UTC):** `2027-01-01T04:24:09Z` | **Uptime:** `238.1 s` | **Flush Trigger:** `OnDestroy`
- **Active Phase:** `ShoppingBreak` (Wave `1`) | **Bug Markers:** `3` | **Origin Shifts:** `6` | **Warn/Err Total:** `1`
- **Spatial Lock:** `XROrigin=(0.000, 0.017, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (invariant=YES)` | `LockedAnchor=None` | `FloorOffset=0.000 m` | `Portals=0` | `ObstacleOccluders=0`
- **Managers Now:** `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`

## 1. Bug Marker Snapshots

### Marker #1 (`bm-01`) — `Screenshot:VR_MenuPlusTrigger` at `02:43` (`+163.1 s`, 2027-01-01T04:26:53Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_01_t02m43s.png`
- **Perf & Phase:** `FPS=71.8` | `avg=13.9 ms` | `1%low=15.0 ms` | `max=16.1 ms` | `Mono=7.0 MB` | `Phase=ActiveWave (W1, DevRoom=False)`
- **+-10s Local Window (18 s):** `AvgFPS=70.8` | `MinFPS=54.6` | `MaxFrame=250.0 ms` | `Frames>25ms=5` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.017, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=83E91240A181F87A-37F9B1A7D41B0180` | `FloorOff=0.017 m` | `Portals=8` | `ObsOcc=8` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.029, -0.709, -0.016) m` | `waist=44 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=NailGun` (`Starter_NailGun`) | `CtrlLocalEuler=(333.2, 101.9, 342.3)` `CtrlWorldEuler=(333.2, 101.9, 342.3)` | `PoseLock=True` `IndexCurl=0.70` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(7.7, 91.5, 0.0)` | `DeltaVsCtrl(pitch=-34.5deg, yaw=-10.4deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=16/20` `Reloading=False`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(356.9, 92.9, 20.1)` `CtrlWorldEuler=(356.9, 92.9, 20.1)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_WallCol_C0_E9_26` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`13 ft 11 in`)
  - `MR_WallCol_C0_E10_29` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 11 in`)
  - `MR_WallCol_C0_E11_30` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 3 in`)
  - `MR_WallCol_C0_E10_28` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 5 in`)
  - `TopJamb` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 1 in`)
  - `TopCrownCasing` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 2 in`)
  - `SplinterHeader` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 1 in`)
  - `MR_WallCol_C0_E10_27` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 6 in`)

### Marker #2 (`bm-02`) — `Screenshot:VR_MenuPlusTrigger` at `03:29` (`+209.3 s`, 2027-01-01T04:27:38Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_02_t03m29s.png`
- **Watchdog Warnings:** `FrameSpike>25ms`
- **Perf & Phase:** `FPS=66.4` | `avg=13.9 ms` | `1%low=15.5 ms` | `max=27.3 ms` | `Mono=7.3 MB` | `Phase=ActiveWave (W1, DevRoom=False)`
- **+-10s Local Window (20 s):** `AvgFPS=69.5` | `MinFPS=57.0` | `MaxFrame=209.1 ms` | `Frames>25ms=11` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.017, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=83E91240A181F87A-37F9B1A7D41B0180` | `FloorOff=0.017 m` | `Portals=8` | `ObsOcc=8` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.085, -0.687, -0.028) m` | `waist=44 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=NailGun` (`Starter_NailGun`) | `CtrlLocalEuler=(347.7, 106.2, 352.9)` `CtrlWorldEuler=(347.7, 106.2, 352.9)` | `PoseLock=True` `IndexCurl=0.70` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(23.4, 101.6, 0.0)` | `DeltaVsCtrl(pitch=-35.7deg, yaw=-4.5deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=17/20` `Reloading=False`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(353.9, 83.9, 22.7)` `CtrlWorldEuler=(353.9, 83.9, 22.7)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `Stylized_Zombie_Spine2` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`10 ft 1 in`)
  - `Stylized_Zombie_Spine1` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`10 ft 1 in`)
  - `Stylized_Zombie_Spine` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`10 ft 7 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/SurfaceDecalAlpha`, dist=`10 ft 8 in`)
  - `Stylized_Zombie_Hips` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`11 ft 0 in`)
  - `MR_WallCol_C0_E9_26` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/SurfaceDecalAlpha`, dist=`14 ft 1 in`)
  - `MR_WallCol_C0_E10_27` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 7 in`)
  - `DoorSill_Threshold` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`12 ft 3 in`)

### Marker #3 (`bm-03`) — `Screenshot:VR_MenuPlusTrigger` at `03:33` (`+213.5 s`, 2027-01-01T04:27:43Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_03_t03m33s.png`
- **Watchdog Warnings:** `FrameSpike>25ms`
- **Perf & Phase:** `FPS=72.3` | `avg=14.1 ms` | `1%low=17.5 ms` | `max=27.2 ms` | `Mono=7.9 MB` | `Phase=ActiveWave (W1, DevRoom=False)`
- **+-10s Local Window (20 s):** `AvgFPS=69.5` | `MinFPS=57.0` | `MaxFrame=209.1 ms` | `Frames>25ms=10` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.017, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=83E91240A181F87A-37F9B1A7D41B0180` | `FloorOff=0.017 m` | `Portals=8` | `ObsOcc=8` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.076, -0.694, -0.025) m` | `waist=44 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=NailGun` (`Starter_NailGun`) | `CtrlLocalEuler=(346.8, 104.8, 356.2)` `CtrlWorldEuler=(346.8, 104.8, 356.2)` | `PoseLock=True` `IndexCurl=0.70` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(22.7, 102.4, 0.0)` | `DeltaVsCtrl(pitch=-35.9deg, yaw=-2.4deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=16/20` `Reloading=False`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(352.6, 84.0, 24.0)` `CtrlWorldEuler=(352.6, 84.0, 24.0)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `Wave1_Zombie_Watercooler` (`Ray`, layer=`Default`, col=`SphereCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`10 ft 2 in`)
  - `Stylized_Zombie_Hips` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`10 ft 7 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/SurfaceDecalAlpha`, dist=`12 ft 5 in`)
  - `MR_WallCol_C0_E9_26` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/SurfaceDecalAlpha`, dist=`14 ft 1 in`)
  - `MR_WallCol_C0_E10_27` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 8 in`)
  - `SideJamb_L` (`Near`, layer=`Default`, col=`CapsuleCollider`, shader=`None`, dist=`11 ft 7 in`)
  - `DoorSill_Threshold` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`12 ft 4 in`)
  - `SplinterJamb_L` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 5 in`)

## 2. Performance & Manager Telemetry (1 Hz Rolling Window)

- **Window (230 s):** `AvgFPS=71.2` | `MinFPS=33.1` | `PeakAvgMs=30.3` | `Peak1%LowMs=166.7` | `PeakMaxMs=250.0` | `Frames>16.7ms=110` | `Frames>25ms=46` | `PeakMono=8.4 MB`

| t(s) | FPS | Avg ms | 1%Low ms | Max ms | >16.7 | >25 | Mono MB | Zom | Nail | VFX | 3DAud | Managers |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 208 | 72.1 | 13.9 | 15.8 | 19.8 | 1 | 0 | 6.7 | 5 | 44 | 0 | 8 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 209 | 71.9 | 13.9 | 15.5 | 16.1 | 0 | 0 | 6.7 | 5 | 44 | 0 | 4 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 210 | 57.8 | 17.3 | 27.3 | 195.9 | 3 | 2 | 7.4 | 5 | 45 | 1 | 5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 211 | 71.3 | 14.0 | 15.7 | 24.6 | 1 | 0 | 7.5 | 5 | 44 | 3 | 13 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 212 | 72.0 | 13.9 | 19.6 | 19.9 | 2 | 0 | 7.8 | 5 | 44 | 0 | 7 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 213 | 71.1 | 14.1 | 17.5 | 27.2 | 2 | 1 | 7.3 | 6 | 44 | 0 | 5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 214 | 59.5 | 16.8 | 24.4 | 187.0 | 2 | 1 | 8.0 | 6 | 45 | 1 | 10 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 215 | 70.8 | 14.1 | 25.0 | 26.3 | 2 | 1 | 8.1 | 6 | 46 | 1 | 7 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 216 | 72.1 | 13.9 | 15.2 | 15.3 | 0 | 0 | 8.4 | 6 | 46 | 0 | 7 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 217 | 67.9 | 14.7 | 25.6 | 28.9 | 8 | 2 | 6.7 | 5 | 40 | 0 | 7 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 218 | 72.0 | 13.9 | 15.3 | 15.5 | 0 | 0 | 7.0 | 5 | 43 | 2 | 8 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 219 | 71.1 | 14.1 | 17.0 | 27.1 | 2 | 1 | 7.4 | 5 | 47 | 2 | 10 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 220 | 72.0 | 13.9 | 15.7 | 16.0 | 0 | 0 | 6.8 | 5 | 49 | 2 | 10 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 221 | 72.0 | 13.9 | 15.2 | 15.3 | 0 | 0 | 7.1 | 5 | 52 | 0 | 5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 222 | 72.0 | 13.9 | 15.0 | 15.3 | 0 | 0 | 6.7 | 5 | 52 | 0 | 7 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 223 | 72.1 | 13.9 | 15.5 | 15.5 | 0 | 0 | 6.9 | 5 | 52 | 1 | 7 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 224 | 69.3 | 14.4 | 20.3 | 44.1 | 5 | 1 | 7.2 | 5 | 56 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 225 | 71.9 | 13.9 | 15.4 | 17.3 | 1 | 0 | 6.7 | 3 | 54 | 3 | 7 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 226 | 72.1 | 13.9 | 15.3 | 15.7 | 0 | 0 | 6.9 | 3 | 50 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 227 | 71.8 | 13.9 | 15.1 | 15.3 | 0 | 0 | 7.1 | 2 | 47 | 1 | 4 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 228 | 71.9 | 13.9 | 15.1 | 15.2 | 0 | 0 | 7.4 | 2 | 51 | 2 | 8 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 229 | 72.0 | 13.9 | 15.3 | 16.8 | 1 | 0 | 6.8 | 2 | 54 | 1 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 230 | 71.9 | 13.9 | 14.8 | 15.2 | 0 | 0 | 7.0 | 1 | 49 | 1 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 231 | 72.0 | 13.9 | 15.1 | 15.5 | 0 | 0 | 7.3 | 2 | 54 | 0 | 4 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 232 | 72.0 | 13.9 | 14.9 | 14.9 | 0 | 0 | 6.7 | 2 | 51 | 1 | 2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 233 | 72.0 | 13.9 | 14.8 | 14.9 | 0 | 0 | 6.9 | 1 | 47 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 234 | 72.1 | 13.9 | 15.2 | 15.2 | 0 | 0 | 7.1 | 1 | 46 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 235 | 70.1 | 14.3 | 23.5 | 27.5 | 3 | 1 | 7.4 | 1 | 46 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 236 | 71.9 | 13.9 | 15.6 | 15.6 | 0 | 0 | 6.9 | 1 | 46 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 237 | 56.8 | 17.6 | 22.5 | 250.0 | 3 | 1 | 7.1 | 0 | 46 | 0 | 2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |

## 3. XROrigin Position & Yaw Shifts (>0.01 m or >0.3 deg)

| t(s) | dPos(m) | dYaw(deg) | New XROrigin | Reason | roomOriginRoot Inv | Anchor | FloorOff | Portals/Obs |
|---:|---:|---:|---|---|---|---|---:|---|
| 75.0 | 0.997 | 30.11 | (0.849, 0.007, -0.522) yaw=30.1 | `RoomOriginRealigned` | YES | `1BD1F878E776EA7D-C45013F3E2D5C4C3` | 0.007 | 8/7 |
| 83.1 | 0.999 | 30.06 | (-0.005, 0.007, -0.004) yaw=0.0 | `OpenXROriginReset` | YES | `1BD1F878E776EA7D-C45013F3E2D5C4C3` | 0.007 | 8/7 |
| 83.2 | 2.221 | 15.44 | (-0.629, 0.007, -2.135) yaw=15.5 | `RoomOriginRealigned` | YES | `1BD1F878E776EA7D-C45013F3E2D5C4C3` | 0.007 | 8/7 |
| 86.5 | 0.014 | 2.49 | (-0.639, 0.017, -2.134) yaw=13.0 | `RoomOriginRealigned` | YES | `1BD1F878E776EA7D-C45013F3E2D5C4C3` | 0.017 | 8/7 |
| 92.6 | 2.228 | 13.00 | (0.000, 0.000, 0.000) yaw=0.0 | `OriginResetRealignment` | YES | `Invalid` | 0.017 | 8/8 |
| 94.1 | 0.017 | 0.00 | (0.000, 0.017, 0.000) yaw=0.0 | `AutoSnapRecovery` | YES | `83E91240A181F87A-37F9B1A7D41B0180` | 0.017 | 8/8 |

## 4. Discrete Gameplay & Network Events (Last 60)

- `+0.0s` **[Session]** FlightRecorder started (v0.9.294, Oculus Quest 3S, session=session_20270101_042409)
- `+0.0s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+75.0s` **[Spatial]** SpatialAlignmentManager.OnRoomOriginRealigned
- `+75.0s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+75.0s` **[Spatial]** SpatialAlignmentManager.OnRoomOriginRealigned
- `+83.1s` **[Spatial]** SpatialAlignmentManager.OnRoomOriginRealigned
- `+83.1s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+83.1s` **[MRDevRoom]** EnterMRDevRoom: Solo sandbox active with Wrist Dev Tablet (LAN discovery stopped)
- `+83.1s` **[Spatial]** SpatialAlignmentManager.OnRoomOriginRealigned
- `+83.2s` **[Mode]** Entered MR Dev Room
- `+83.7s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+83.7s` **[Lifecycle]** OnApplicationPause(false) — resumed
- `+86.5s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+86.5s` **[Spatial]** SpatialAlignmentManager.OnRoomOriginRealigned
- `+92.6s` **[Mode]** Exited MR Dev Room
- `+99.8s` **[Wave]** Phase Lobby (W0) -> PrepWave1 (W0)
- `+144.9s` **[Wave]** Phase PrepWave1 (W0) -> ActiveWave (W1)
- `+163.1s` **[BugMarker]** #1 (bm-01) [Screenshot:VR_MenuPlusTrigger] t=02:43 FPS=71.8 Photo=bookmark_01_t02m43s.png Flags=0
- `+209.3s` **[BugMarker]** #2 (bm-02) [Screenshot:VR_MenuPlusTrigger] t=03:29 FPS=66.4 Photo=bookmark_02_t03m29s.png Flags=1
- `+213.5s` **[BugMarker]** #3 (bm-03) [Screenshot:VR_MenuPlusTrigger] t=03:33 FPS=72.3 Photo=bookmark_03_t03m33s.png Flags=1
- `+237.1s` **[Wave]** Phase ActiveWave (W1) -> ShoppingBreak (W1)
- `+238.1s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+238.1s` **[Lifecycle]** OnApplicationQuit

## 5. Deduplicated Unity Warnings, Errors & Exceptions

- **[Warning]** (x1, `+3.1s..+3.1s`) `[QuestPerformanceProfilerHUD] FPS below 72 (41.7). Throttling VFX pool to 12.`
