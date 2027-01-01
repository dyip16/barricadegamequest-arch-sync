# Board to Death MR — Annotated Playtest Witness Report (BL-253)

- **Headset:** `Quest 3S - Daniel` | **Wi-Fi IP:** `192.168.1.214:5555` | **Serial:** `3487C10J1V01VB`
- **Session ID:** `3487C10J1V01VB_20270101_032714` | **App Version:** `v0.9.294` | **Device:** `Quest 3S - Daniel` (`3487C10J1V01VB`)
- **Session Start (UTC):** `2027-01-01T03:27:14Z` | **Phase:** `ShoppingBreak` (Wave `3`) | **Bookmarks:** `4`
- **Local Session Folder:** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20270101_032714`
- **Active Live Watchdogs at Pull:** `FrameSpike>25ms`

## Timestamped Witness Bookmarks (User Narrative + Engine Snapshot)

### [00:52] bm-01 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> The Board to Death Title Card is blocking the Survivor login now. Needs to go up.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20270101_032714\bookmark_01_t00m52s.png`
- **Wall Clock (UTC):** `2027-01-01T03:28:06Z` (`+52.3 s`)
- **Perf:** `FPS=72.1` | `avg=13.88 ms` | `1%low=14.88 ms` | `max=15.58 ms` | `Mono=5.9 MB`
```text
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=D366778BEFB6953E-1E548EE9AD287A73 | FloorOff=0m | Portals=10 | Obs=10
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.005, -0.672, 0.066) | waist=42.6in | drop=26.5in | leftHanded=true
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] TitleCard_MRBadge_SecretTrigger | dist=1 ft 9 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Ray] MR_PhysicsFloorSlab | dist=16 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Btn_ToggleControllerHelp | dist=3 ft 5 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_PodNewPlayerPlus | dist=3 ft 4 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Tab_ZTokens | dist=3 ft 7 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Sub_ToggleBeltHand | dist=3 ft 3 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Sub_CycleGrab | dist=3 ft 1 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_RescanSpace | dist=3 ft 11 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
```

### [02:12] bm-02 — `Screenshot:VR_MenuPlusTrigger` (Wave 1 · ActiveWave)

**Playtester Narrative (What was happening & what felt/looked off):**
> Zombies crawling through the wall instead of the window.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20270101_032714\bookmark_02_t02m12s.png`
- **Wall Clock (UTC):** `2027-01-01T03:29:26Z` (`+132.1 s`)
- **Perf:** `FPS=72` | `avg=13.89 ms` | `1%low=14.96 ms` | `max=15.12 ms` | `Mono=7.7 MB`
```text
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=D366778BEFB6953E-1E548EE9AD287A73 | FloorOff=0m | Portals=10 | Obs=10
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.035, -0.672, 0.001) | waist=42.6in | drop=26.5in | leftHanded=true
LeftHand: Flashlight (Starter_Flashlight) | PoseLock=true Curl(idx=0.481, mid=0.505) | Delta(p=-36.54deg, y=-11.6deg) Tilt=38deg Ammo=0/0
RightHand: NailGun (Starter_NailGun) | PoseLock=true Curl(idx=0.147, mid=0.838) | Delta(p=-35.24deg, y=-14.83deg) Tilt=38deg Ammo=19/20
Gaze Scene Dump (up to 8 objects):
  - [Ray] Stylized_Zombie_Spine2 | dist=13 ft 8 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] Wave1_Zombie_Watercooler | dist=14 ft 3 in | layer=Default | col=SphereCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] Stylized_Zombie_Hips | dist=14 ft 4 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] Stylized_Zombie_Spine1 | dist=14 ft 6 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] MR_WallCol_C0_E0_1 | dist=15 ft 1 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/SurfaceDecalAlpha
  - [Ray] Stylized_Zombie_Spine1 | dist=22 ft 11 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] Stylized_Zombie_Spine2 | dist=22 ft 11 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Near] MR_WallCol_C0_E1_6 | dist=6 ft 5 in | layer=Default | col=BoxCollider | shader=None
```

### [03:30] bm-03 — `Screenshot:VR_MenuPlusTrigger` (Wave 1 · ShoppingBreak)

**Playtester Narrative (What was happening & what felt/looked off):**
> Popup station items are covering the buttons. Radio is flipped around. buttons are WAY too small for buttons to be useable for radio.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20270101_032714\bookmark_03_t03m30s.png`
- **Wall Clock (UTC):** `2027-01-01T03:30:44Z` (`+210.5 s`)
- **Perf:** `FPS=72` | `avg=13.93 ms` | `1%low=15.59 ms` | `max=15.64 ms` | `Mono=7.3 MB`
```text
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=D366778BEFB6953E-1E548EE9AD287A73 | FloorOff=0m | Portals=10 | Obs=10
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.069, -0.672, -0.082) | waist=42.6in | drop=26.5in | leftHanded=true
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] HoloMiniVipRadio_P0 | dist=10 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] MR_PhysicsFloorSlab | dist=8 ft 4 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/SurfaceDecalAlpha
  - [Near] ObstacleCrateOBB | dist=14 ft 6 in | layer=Default | col=BoxCollider | shader=None
```

### [03:56] bm-04 — `Screenshot:VR_MenuPlusTrigger` (Wave 1 · ShoppingBreak)

**Playtester Narrative (What was happening & what felt/looked off):**
> I can see through the middle walls, and the furniture box is blocking the buttons during the pop up.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20270101_032714\bookmark_04_t03m56s.png`
- **Wall Clock (UTC):** `2027-01-01T03:31:11Z` (`+236.9 s`)
- **Perf:** `FPS=71.8` | `avg=13.89 ms` | `1%low=14.71 ms` | `max=16.48 ms` | `Mono=7.5 MB`
```text
+-10s Window (4s): AvgFPS=72 | MinFPS=71.8 | MaxFrame=17.35ms | >25ms=0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=D366778BEFB6953E-1E548EE9AD287A73 | FloorOff=0m | Portals=10 | Obs=10
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.060, -0.672, -0.072) | waist=42.6in | drop=26.5in | leftHanded=true
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=10 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=13 ft 7 in | layer=Default | col=BoxCollider | shader=None
```

---

## Raw Flight Recorder Telemetry & Logcat Appendix

<!-- PlaytestReportMeta: deviceLabel=3487C10J1V01VB | deviceSerial=3487C10J1V01VB | appVersion=0.9.294 | pulledAt=2027-01-01T03:45:51Z | sessionId=3487C10J1V01VB_20270101_032714 -->
# Board to Death MR — Live Quest Playtest Flight Recorder

- **App Version:** `v0.9.294` (`com.dyip16.boardtodeathmr`)
- **Device:** `Oculus Quest 3S` | **OS:** `Android OS 14 / API-34 (UP1A.231005.007.A1/4183210034000610)` | **Graphics:** `Adreno (TM) 740`
- **Session Start (UTC):** `2027-01-01T03:27:14Z` | **Uptime:** `544.7 s` | **Flush Trigger:** `OnDestroy`
- **Active Phase:** `ShoppingBreak` (Wave `3`) | **Bug Markers:** `4` | **Origin Shifts:** `0` | **Warn/Err Total:** `1`
- **Spatial Lock:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (invariant=YES)` | `LockedAnchor=None` | `FloorOffset=0.000 m` | `Portals=0` | `ObstacleOccluders=0`
- **Managers Now:** `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`

## 1. Bug Marker Snapshots

### Marker #1 (`bm-01`) — `Screenshot:VR_MenuPlusTrigger` at `00:52` (`+52.3 s`, 2027-01-01T03:28:06Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_01_t00m52s.png`
- **Perf & Phase:** `FPS=72.1` | `avg=13.9 ms` | `1%low=14.9 ms` | `max=15.6 ms` | `Mono=5.9 MB` | `Phase=Lobby (W0, DevRoom=False)`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=D366778BEFB6953E-1E548EE9AD287A73` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=10` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.005, -0.672, 0.066) m` | `waist=43 in` | `drop=26 in` | `leftHanded=True`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(8.4, 191.7, 359.2)` `CtrlWorldEuler=(8.4, 191.7, 359.2)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(12.3, 192.1, 30.1)` `CtrlWorldEuler=(12.3, 192.1, 30.1)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `TitleCard_MRBadge_SecretTrigger` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`1 ft 9 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`16 ft 10 in`)
  - `Btn_ToggleControllerHelp` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 5 in`)
  - `Btn_PodNewPlayerPlus` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 4 in`)
  - `Tab_ZTokens` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 7 in`)
  - `Btn_Sub_ToggleBeltHand` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 3 in`)
  - `Btn_Sub_CycleGrab` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 1 in`)
  - `Btn_RescanSpace` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 11 in`)

### Marker #2 (`bm-02`) — `Screenshot:VR_MenuPlusTrigger` at `02:12` (`+132.1 s`, 2027-01-01T03:29:26Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_02_t02m12s.png`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=15.0 ms` | `max=15.1 ms` | `Mono=7.7 MB` | `Phase=ActiveWave (W1, DevRoom=False)`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=D366778BEFB6953E-1E548EE9AD287A73` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=10` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.035, -0.672, 0.001) m` | `waist=43 in` | `drop=26 in` | `leftHanded=True`
- **LeftHand:** `Held=Flashlight` (`Starter_Flashlight`) | `CtrlLocalEuler=(319.2, 250.7, 341.0)` `CtrlWorldEuler=(319.2, 250.7, 341.0)` | `PoseLock=True` `IndexCurl=0.48` `MidCurl=0.50`
  - Weapon Telemetry: `WepFwdEuler=(355.7, 239.1, 0.0)` | `DeltaVsCtrl(pitch=-36.5deg, yaw=-11.6deg)` | `AttachPos=(0.029, 0.000, -0.040)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=0/0` `Reloading=False`
- **RightHand:** `Held=NailGun` (`Starter_NailGun`) | `CtrlLocalEuler=(330.1, 248.8, 335.5)` `CtrlWorldEuler=(330.1, 248.8, 335.5)` | `PoseLock=True` `IndexCurl=0.15` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(5.3, 233.9, 0.0)` | `DeltaVsCtrl(pitch=-35.2deg, yaw=-14.8deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=19/20` `Reloading=False`
- **Gaze Scene Dump:**
  - `Stylized_Zombie_Spine2` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`13 ft 8 in`)
  - `Wave1_Zombie_Watercooler` (`Ray`, layer=`Default`, col=`SphereCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`14 ft 3 in`)
  - `Stylized_Zombie_Hips` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`14 ft 4 in`)
  - `Stylized_Zombie_Spine1` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`14 ft 6 in`)
  - `MR_WallCol_C0_E0_1` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/SurfaceDecalAlpha`, dist=`15 ft 1 in`)
  - `Stylized_Zombie_Spine1` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`22 ft 11 in`)
  - `Stylized_Zombie_Spine2` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`22 ft 11 in`)
  - `MR_WallCol_C0_E1_6` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 5 in`)

### Marker #3 (`bm-03`) — `Screenshot:VR_MenuPlusTrigger` at `03:30` (`+210.5 s`, 2027-01-01T03:30:44Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_03_t03m30s.png`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=15.6 ms` | `max=15.6 ms` | `Mono=7.3 MB` | `Phase=ShoppingBreak (W1, DevRoom=False)`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=D366778BEFB6953E-1E548EE9AD287A73` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=10` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.069, -0.672, -0.082) m` | `waist=43 in` | `drop=26 in` | `leftHanded=True`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(338.0, 306.5, 359.4)` `CtrlWorldEuler=(338.0, 306.5, 359.4)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(346.5, 240.5, 18.9)` `CtrlWorldEuler=(346.5, 240.5, 18.9)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `HoloMiniVipRadio_P0` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`10 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/SurfaceDecalAlpha`, dist=`8 ft 4 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`14 ft 6 in`)

### Marker #4 (`bm-04`) — `Screenshot:VR_MenuPlusTrigger` at `03:56` (`+236.9 s`, 2027-01-01T03:31:11Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_04_t03m56s.png`
- **Perf & Phase:** `FPS=71.8` | `avg=13.9 ms` | `1%low=14.7 ms` | `max=16.5 ms` | `Mono=7.5 MB` | `Phase=ShoppingBreak (W1, DevRoom=False)`
- **+-10s Local Window (4 s):** `AvgFPS=72.0` | `MinFPS=71.8` | `MaxFrame=17.3 ms` | `Frames>25ms=0` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=D366778BEFB6953E-1E548EE9AD287A73` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=10` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.060, -0.672, -0.072) m` | `waist=43 in` | `drop=26 in` | `leftHanded=True`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(338.9, 313.9, 3.0)` `CtrlWorldEuler=(338.9, 313.9, 3.0)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(330.2, 255.1, 28.7)` `CtrlWorldEuler=(330.2, 255.1, 28.7)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`10 ft 0 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`13 ft 7 in`)

## 2. Performance & Manager Telemetry (1 Hz Rolling Window)

- **Window (300 s):** `AvgFPS=71.5` | `MinFPS=55.3` | `PeakAvgMs=18.1` | `Peak1%LowMs=27.3` | `PeakMaxMs=250.0` | `Frames>16.7ms=240` | `Frames>25ms=43` | `PeakMono=7.7 MB`

| t(s) | FPS | Avg ms | 1%Low ms | Max ms | >16.7 | >25 | Mono MB | Zom | Nail | VFX | 3DAud | Managers |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 515 | 70.0 | 14.3 | 23.4 | 26.8 | 3 | 1 | 7.7 | 0 | 53 | 0 | 14 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 516 | 71.7 | 13.9 | 15.8 | 17.0 | 1 | 0 | 7.1 | 0 | 53 | 0 | 6 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 517 | 72.3 | 13.8 | 14.6 | 14.6 | 0 | 0 | 7.3 | 0 | 53 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 518 | 72.2 | 13.8 | 15.0 | 15.8 | 0 | 0 | 7.5 | 0 | 53 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 519 | 72.0 | 13.9 | 15.1 | 15.5 | 0 | 0 | 7.0 | 0 | 53 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 520 | 71.6 | 14.0 | 15.1 | 15.2 | 0 | 0 | 7.1 | 0 | 53 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 521 | 71.9 | 13.9 | 14.7 | 14.8 | 0 | 0 | 7.3 | 0 | 53 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 522 | 72.2 | 13.9 | 14.5 | 14.6 | 0 | 0 | 7.6 | 0 | 53 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 523 | 72.1 | 13.9 | 15.3 | 16.6 | 0 | 0 | 7.0 | 0 | 53 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 524 | 72.0 | 13.9 | 14.7 | 14.9 | 0 | 0 | 7.1 | 0 | 54 | 1 | 4 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 525 | 72.0 | 13.9 | 15.0 | 15.1 | 0 | 0 | 7.4 | 0 | 54 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 526 | 70.3 | 14.2 | 24.0 | 36.9 | 3 | 1 | 7.6 | 0 | 55 | 0 | 4 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 527 | 71.9 | 13.9 | 15.9 | 16.9 | 1 | 0 | 7.0 | 0 | 55 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 528 | 70.9 | 14.1 | 15.2 | 27.9 | 1 | 1 | 7.2 | 0 | 55 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 529 | 72.0 | 13.9 | 15.1 | 15.1 | 0 | 0 | 7.5 | 0 | 55 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 530 | 72.1 | 13.9 | 15.0 | 19.9 | 1 | 0 | 7.1 | 0 | 55 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 531 | 70.0 | 14.3 | 19.7 | 28.1 | 3 | 1 | 7.2 | 0 | 54 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 532 | 71.9 | 13.9 | 14.8 | 15.5 | 0 | 0 | 7.4 | 0 | 54 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 533 | 72.1 | 13.9 | 15.1 | 15.2 | 0 | 0 | 7.1 | 0 | 53 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 534 | 72.3 | 13.8 | 14.9 | 15.0 | 0 | 0 | 7.2 | 0 | 53 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 535 | 71.9 | 13.9 | 14.8 | 14.9 | 0 | 0 | 7.4 | 0 | 53 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 536 | 71.9 | 13.9 | 15.0 | 15.8 | 0 | 0 | 7.6 | 0 | 53 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 537 | 70.9 | 14.1 | 16.0 | 28.1 | 1 | 1 | 7.1 | 0 | 52 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 538 | 71.9 | 13.9 | 14.8 | 15.0 | 0 | 0 | 7.3 | 0 | 51 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 539 | 72.0 | 13.9 | 14.9 | 15.4 | 0 | 0 | 7.6 | 0 | 51 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 540 | 71.9 | 13.9 | 16.1 | 16.4 | 0 | 0 | 7.1 | 0 | 51 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 541 | 72.0 | 13.9 | 14.7 | 14.7 | 0 | 0 | 7.3 | 0 | 51 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 542 | 71.2 | 14.1 | 16.0 | 29.8 | 1 | 1 | 7.4 | 0 | 51 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 543 | 72.0 | 13.9 | 16.6 | 20.7 | 1 | 0 | 7.1 | 0 | 51 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 544 | 70.0 | 14.3 | 25.5 | 28.5 | 2 | 2 | 7.2 | 0 | 51 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |

## 3. XROrigin Position & Yaw Shifts (>0.01 m or >0.3 deg)

_Zero XROrigin shifts recorded (completely stationary)._

## 4. Discrete Gameplay & Network Events (Last 60)

- `+0.0s` **[Session]** FlightRecorder started (v0.9.294, Oculus Quest 3S, session=session_20270101_032714)
- `+0.0s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+52.3s` **[BugMarker]** #1 (bm-01) [Screenshot:VR_MenuPlusTrigger] t=00:52 FPS=72.1 Photo=bookmark_01_t00m52s.png Flags=0
- `+62.7s` **[Wave]** Phase Lobby (W0) -> PrepWave1 (W0)
- `+107.8s` **[Wave]** Phase PrepWave1 (W0) -> ActiveWave (W1)
- `+132.1s` **[BugMarker]** #2 (bm-02) [Screenshot:VR_MenuPlusTrigger] t=02:12 FPS=72.0 Photo=bookmark_02_t02m12s.png Flags=0
- `+198.5s` **[Wave]** Phase ActiveWave (W1) -> ShoppingBreak (W1)
- `+210.5s` **[BugMarker]** #3 (bm-03) [Screenshot:VR_MenuPlusTrigger] t=03:30 FPS=72.0 Photo=bookmark_03_t03m30s.png Flags=0
- `+236.9s` **[BugMarker]** #4 (bm-04) [Screenshot:VR_MenuPlusTrigger] t=03:56 FPS=71.8 Photo=bookmark_04_t03m56s.png Flags=0
- `+259.3s` **[Wave]** Phase ShoppingBreak (W1) -> ActiveWave (W2)
- `+364.3s` **[Wave]** Phase ActiveWave (W2) -> ShoppingBreak (W2)
- `+394.2s` **[Wave]** Phase ShoppingBreak (W2) -> ActiveWave (W3)
- `+514.2s` **[Wave]** Phase ActiveWave (W3) -> ShoppingBreak (W3)
- `+544.7s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+544.7s` **[Lifecycle]** OnApplicationQuit

## 5. Deduplicated Unity Warnings, Errors & Exceptions

- **[Warning]** (x1, `+4.3s..+4.3s`) `[QuestPerformanceProfilerHUD] FPS below 72 (71.6). Throttling VFX pool to 12.`
