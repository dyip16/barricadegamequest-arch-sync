# Board to Death MR — Annotated Playtest Witness Report (BL-253)

- **Headset:** `Quest 3S - Daniel` | **Wi-Fi IP:** `192.168.1.214:5555` | **Serial:** `3487C10J1V01VB`
- **Session ID:** `3487C10J1V01VB_20270102_134938` | **App Version:** `v0.9.310` | **Device:** `Quest 3S - Daniel` (`3487C10J1V01VB`)
- **Session Start (UTC):** `2027-01-02T13:49:38Z` | **Phase:** `MRDevRoom` (Wave `0`) | **Bookmarks:** `5`
- **Local Session Folder:** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20270102_134938`

## Overall Playtester Notes

Rescanned the MR space and got random occlusion triangles all over my vision and in random spots. Middle island is disregarded completely and I can see straight through it still. If I am going to use a furniture item as an occluder, please actually occlude with it.

## Timestamped Witness Bookmarks (User Narrative + Engine Snapshot)

### [00:28] bm-01 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Board to Death title card is now way too high - i just need the bottom to nearly be in alignment with the menu card- and not cover the survivor login.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20270102_134938\bookmark_01_t00m28s.png`
- **Wall Clock (UTC):** `2027-01-02T13:50:06Z` (`+28.3 s`)
- **Perf:** `FPS=72` | `avg=13.87 ms` | `1%low=14.98 ms` | `max=15.05 ms` | `Mono=7 MB`
```text
+-10s Window (20s): AvgFPS=71.3 | MinFPS=63.1 | MaxFrame=143.94ms | >25ms=2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=EE753DB81379D3D6-90C2682C4F9FE968 | FloorOff=0m | Portals=10 | Obs=0
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.205, -0.672, -0.070) | waist=42.6in | drop=26.5in | leftHanded=true
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=12 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Btn_ToggleControllerHelp | dist=3 ft 11 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Tab_Access | dist=3 ft 10 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Tab_Controls | dist=3 ft 11 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Sub_CycleGrab | dist=3 ft 11 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_PodNameChip_SURVIVOR | dist=3 ft 10 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Sub_ToggleBeltHand | dist=4 ft 0 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_MainMenu | dist=4 ft 3 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
```

### [01:04] bm-02 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> the lobby mirror spawned in an inaccessible location behind furniture.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20270102_134938\bookmark_02_t01m04s.png`
- **Wall Clock (UTC):** `2027-01-02T13:50:43Z` (`+65.0 s`)
- **Perf:** `FPS=72.1` | `avg=13.89 ms` | `1%low=14.97 ms` | `max=15.05 ms` | `Mono=7.3 MB`
```text
+-10s Window (20s): AvgFPS=71.2 | MinFPS=62.8 | MaxFrame=151.93ms | >25ms=3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=EE753DB81379D3D6-90C2682C4F9FE968 | FloorOff=0m | Portals=10 | Obs=0
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.078, -0.672, 0.135) | waist=42.6in | drop=26.5in | leftHanded=true
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_WallCol_C0_E5_24 | dist=9 ft 3 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] MR_PhysicsFloorSlab | dist=24 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Btn_Cos_cosmetic_party_hat | dist=9 ft 0 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Cos_cosmetic_pirate_hat | dist=9 ft 3 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Cos_cosmetic_traffic_cone | dist=9 ft 1 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Cos_cosmetic_cat_ears | dist=9 ft 4 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Cos_cosmetic_crown | dist=9 ft 2 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Cos_cosmetic_funny_glasses | dist=9 ft 5 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
```

### [03:49] bm-03 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Furniture occlusion isnt working for any of the furniture. I can see through all of it

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20270102_134938\bookmark_03_t03m49s.png`
- **Wall Clock (UTC):** `2027-01-02T13:53:27Z` (`+229.4 s`)
- **Perf:** `FPS=72.1` | `avg=13.89 ms` | `1%low=14.93 ms` | `max=15.64 ms` | `Mono=7.3 MB`
```text
+-10s Window (19s): AvgFPS=70.6 | MinFPS=55.5 | MaxFrame=250ms | >25ms=3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=EE753DB81379D3D6-90C2682C4F9FE968 | FloorOff=0m | Portals=10 | Obs=0
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.024, -0.672, -0.107) | waist=42.6in | drop=26.5in | leftHanded=true
LeftHand: Flashlight (MRDev_Weapon_Flashlight) | PoseLock=true Curl(idx=0.481, mid=0.505) | Delta(p=-36.47deg, y=-17.59deg) Tilt=38deg Ammo=1/0
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_WallCol_C0_E3_10 | dist=21 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Btn_QM_Difficulty | dist=4 ft 1 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QM_SoloPause | dist=4 ft 0 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QM_DevRoomToggle | dist=4 ft 0 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QM_EndMatchToLobby | dist=4 ft 0 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QM_FriendlyFire | dist=4 ft 1 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QuickMenu_Close | dist=4 ft 4 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QM_QuitToMainMenu | dist=4 ft 3 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
```

### [03:51] bm-04 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> button doesn't seem to do anything with furniture occlusion.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20270102_134938\bookmark_04_t03m51s.png`
- **Wall Clock (UTC):** `2027-01-02T13:53:31Z` (`+231.9 s`)
- **Perf:** `FPS=71.9` | `avg=13.88 ms` | `1%low=14.95 ms` | `max=17.02 ms` | `Mono=7.4 MB`
```text
+-10s Window (19s): AvgFPS=70.6 | MinFPS=55.5 | MaxFrame=250ms | >25ms=3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=EE753DB81379D3D6-90C2682C4F9FE968 | FloorOff=0m | Portals=10 | Obs=0
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.027, -0.672, -0.103) | waist=42.6in | drop=26.5in | leftHanded=true
LeftHand: Flashlight (MRDev_Weapon_Flashlight) | PoseLock=true Curl(idx=0.481, mid=0.505) | Delta(p=-36.78deg, y=-15.88deg) Tilt=38deg Ammo=1/0
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_WallCol_C0_E3_10 | dist=20 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Btn_QM_Difficulty | dist=4 ft 2 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QM_SoloPause | dist=4 ft 1 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QM_DevRoomToggle | dist=4 ft 1 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QM_EndMatchToLobby | dist=4 ft 1 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QM_FriendlyFire | dist=4 ft 1 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QuickMenu_Close | dist=4 ft 4 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_QM_QuitToMainMenu | dist=4 ft 4 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
```

### [04:06] bm-05 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> the dev panel should be on the non dominant hand.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20270102_134938\bookmark_05_t04m06s.png`
- **Wall Clock (UTC):** `2027-01-02T13:53:44Z` (`+246.4 s`)
- **Perf:** `FPS=71.9` | `avg=13.89 ms` | `1%low=15.02 ms` | `max=15.55 ms` | `Mono=7.5 MB`
```text
+-10s Window (14s): AvgFPS=71.1 | MinFPS=60.8 | MaxFrame=160.2ms | >25ms=3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=EE753DB81379D3D6-90C2682C4F9FE968 | FloorOff=0m | Portals=10 | Obs=0
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.049, -0.672, -0.234) | waist=42.6in | drop=26.5in | leftHanded=true
LeftHand: Flashlight (MRDev_Weapon_Flashlight) | PoseLock=true Curl(idx=0.481, mid=0.505) | Delta(p=-17.5deg, y=-42.54deg) Tilt=38deg Ammo=1/0
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_PhysicsFloorSlab | dist=11 ft 0 in | layer=Default | col=BoxCollider | shader=None
```

---

## Raw Flight Recorder Telemetry & Logcat Appendix

<!-- PlaytestReportMeta: deviceLabel=3487C10J1V01VB | deviceSerial=3487C10J1V01VB | appVersion=0.9.310 | pulledAt=2027-01-02T13:54:20Z | sessionId=3487C10J1V01VB_20270102_134938 -->
# Board to Death MR — Live Quest Playtest Flight Recorder

- **App Version:** `v0.9.310` (`com.dyip16.boardtodeathmr`)
- **Device:** `Oculus Quest 3S` | **OS:** `Android OS 14 / API-34 (UP1A.231005.007.A1/4183210034000610)` | **Graphics:** `Adreno (TM) 740`
- **Session Start (UTC):** `2027-01-02T13:49:38Z` | **Uptime:** `250.9 s` | **Flush Trigger:** `OnDestroy`
- **Active Phase:** `MRDevRoom` (Wave `0`) | **Bug Markers:** `5` | **Origin Shifts:** `0` | **Warn/Err Total:** `1`
- **Spatial Lock:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (invariant=YES)` | `LockedAnchor=None` | `FloorOffset=0.000 m` | `Portals=0` | `ObstacleOccluders=0`
- **Managers Now:** `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`

## 1. Bug Marker Snapshots

### Marker #1 (`bm-01`) — `Screenshot:VR_MenuPlusTrigger` at `00:28` (`+28.3 s`, 2027-01-02T13:50:06Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_01_t00m28s.png`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=15.0 ms` | `max=15.0 ms` | `Mono=7.0 MB` | `Phase=Lobby (W0, DevRoom=False)`
- **+-10s Local Window (20 s):** `AvgFPS=71.3` | `MinFPS=63.1` | `MaxFrame=143.9 ms` | `Frames>25ms=2` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=EE753DB81379D3D6-90C2682C4F9FE968` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=0` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.205, -0.672, -0.070) m` | `waist=43 in` | `drop=26 in` | `leftHanded=True`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(358.6, 295.1, 350.8)` `CtrlWorldEuler=(358.6, 295.1, 350.8)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(318.0, 278.4, 12.0)` `CtrlWorldEuler=(318.0, 278.4, 12.0)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`12 ft 10 in`)
  - `Btn_ToggleControllerHelp` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 11 in`)
  - `Tab_Access` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 10 in`)
  - `Tab_Controls` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 11 in`)
  - `Btn_Sub_CycleGrab` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 11 in`)
  - `Btn_PodNameChip_SURVIVOR` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 10 in`)
  - `Btn_Sub_ToggleBeltHand` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 0 in`)
  - `Btn_MainMenu` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 3 in`)

### Marker #2 (`bm-02`) — `Screenshot:VR_MenuPlusTrigger` at `01:04` (`+65.0 s`, 2027-01-02T13:50:43Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_02_t01m04s.png`
- **Perf & Phase:** `FPS=72.1` | `avg=13.9 ms` | `1%low=15.0 ms` | `max=15.1 ms` | `Mono=7.3 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (20 s):** `AvgFPS=71.2` | `MinFPS=62.8` | `MaxFrame=151.9 ms` | `Frames>25ms=3` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=EE753DB81379D3D6-90C2682C4F9FE968` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=0` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.078, -0.672, 0.135) m` | `waist=43 in` | `drop=26 in` | `leftHanded=True`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(16.4, 164.5, 348.4)` `CtrlWorldEuler=(16.4, 164.5, 348.4)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(1.4, 125.9, 26.1)` `CtrlWorldEuler=(1.4, 125.9, 26.1)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_WallCol_C0_E5_24` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`9 ft 3 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`24 ft 0 in`)
  - `Btn_Cos_cosmetic_party_hat` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`9 ft 0 in`)
  - `Btn_Cos_cosmetic_pirate_hat` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`9 ft 3 in`)
  - `Btn_Cos_cosmetic_traffic_cone` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`9 ft 1 in`)
  - `Btn_Cos_cosmetic_cat_ears` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`9 ft 4 in`)
  - `Btn_Cos_cosmetic_crown` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`9 ft 2 in`)
  - `Btn_Cos_cosmetic_funny_glasses` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`9 ft 5 in`)

### Marker #3 (`bm-03`) — `Screenshot:VR_MenuPlusTrigger` at `03:49` (`+229.4 s`, 2027-01-02T13:53:27Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_03_t03m49s.png`
- **Perf & Phase:** `FPS=72.1` | `avg=13.9 ms` | `1%low=14.9 ms` | `max=15.6 ms` | `Mono=7.3 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (19 s):** `AvgFPS=70.6` | `MinFPS=55.5` | `MaxFrame=250.0 ms` | `Frames>25ms=3` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=EE753DB81379D3D6-90C2682C4F9FE968` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=0` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.024, -0.672, -0.107) m` | `waist=43 in` | `drop=26 in` | `leftHanded=True`
- **LeftHand:** `Held=Flashlight` (`MRDev_Weapon_Flashlight`) | `CtrlLocalEuler=(293.5, 0.2, 334.9)` `CtrlWorldEuler=(293.5, 0.2, 334.9)` | `PoseLock=True` `IndexCurl=0.48` `MidCurl=0.50`
  - Weapon Telemetry: `WepFwdEuler=(329.9, 342.6, 0.0)` | `DeltaVsCtrl(pitch=-36.5deg, yaw=-17.6deg)` | `AttachPos=(0.029, 0.000, -0.040)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=1/0` `Reloading=False`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(19.5, 337.3, 32.0)` `CtrlWorldEuler=(19.5, 337.3, 32.0)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_WallCol_C0_E3_10` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`21 ft 6 in`)
  - `Btn_QM_Difficulty` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 1 in`)
  - `Btn_QM_SoloPause` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 0 in`)
  - `Btn_QM_DevRoomToggle` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 0 in`)
  - `Btn_QM_EndMatchToLobby` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 0 in`)
  - `Btn_QM_FriendlyFire` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 1 in`)
  - `Btn_QuickMenu_Close` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 4 in`)
  - `Btn_QM_QuitToMainMenu` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 3 in`)

### Marker #4 (`bm-04`) — `Screenshot:VR_MenuPlusTrigger` at `03:51` (`+231.9 s`, 2027-01-02T13:53:31Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_04_t03m51s.png`
- **Perf & Phase:** `FPS=71.9` | `avg=13.9 ms` | `1%low=15.0 ms` | `max=17.0 ms` | `Mono=7.4 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (19 s):** `AvgFPS=70.6` | `MinFPS=55.5` | `MaxFrame=250.0 ms` | `Frames>25ms=3` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=EE753DB81379D3D6-90C2682C4F9FE968` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=0` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.027, -0.672, -0.103) m` | `waist=43 in` | `drop=26 in` | `leftHanded=True`
- **LeftHand:** `Held=Flashlight` (`MRDev_Weapon_Flashlight`) | `CtrlLocalEuler=(293.1, 356.7, 337.4)` `CtrlWorldEuler=(293.1, 356.7, 337.4)` | `PoseLock=True` `IndexCurl=0.48` `MidCurl=0.50`
  - Weapon Telemetry: `WepFwdEuler=(329.9, 340.9, 0.0)` | `DeltaVsCtrl(pitch=-36.8deg, yaw=-15.9deg)` | `AttachPos=(0.029, 0.000, -0.040)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=1/0` `Reloading=False`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(19.9, 336.7, 32.1)` `CtrlWorldEuler=(19.9, 336.7, 32.1)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_WallCol_C0_E3_10` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`20 ft 9 in`)
  - `Btn_QM_Difficulty` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 2 in`)
  - `Btn_QM_SoloPause` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 1 in`)
  - `Btn_QM_DevRoomToggle` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 1 in`)
  - `Btn_QM_EndMatchToLobby` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 1 in`)
  - `Btn_QM_FriendlyFire` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 1 in`)
  - `Btn_QuickMenu_Close` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 4 in`)
  - `Btn_QM_QuitToMainMenu` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 4 in`)

### Marker #5 (`bm-05`) — `Screenshot:VR_MenuPlusTrigger` at `04:06` (`+246.4 s`, 2027-01-02T13:53:44Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_05_t04m06s.png`
- **Perf & Phase:** `FPS=71.9` | `avg=13.9 ms` | `1%low=15.0 ms` | `max=15.5 ms` | `Mono=7.5 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (14 s):** `AvgFPS=71.1` | `MinFPS=60.8` | `MaxFrame=160.2 ms` | `Frames>25ms=3` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=EE753DB81379D3D6-90C2682C4F9FE968` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=0` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.049, -0.672, -0.234) m` | `waist=43 in` | `drop=26 in` | `leftHanded=True`
- **LeftHand:** `Held=Flashlight` (`MRDev_Weapon_Flashlight`) | `CtrlLocalEuler=(315.1, 56.8, 282.7)` `CtrlWorldEuler=(315.1, 56.8, 282.7)` | `PoseLock=True` `IndexCurl=0.48` `MidCurl=0.50`
  - Weapon Telemetry: `WepFwdEuler=(332.6, 14.3, 0.0)` | `DeltaVsCtrl(pitch=-17.5deg, yaw=-42.5deg)` | `AttachPos=(0.029, 0.000, -0.040)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=1/0` `Reloading=False`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(308.7, 239.6, 97.8)` `CtrlWorldEuler=(308.7, 239.6, 97.8)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 0 in`)

## 2. Performance & Manager Telemetry (1 Hz Rolling Window)

- **Window (245 s):** `AvgFPS=71.5` | `MinFPS=54.9` | `PeakAvgMs=18.2` | `Peak1%LowMs=42.6` | `PeakMaxMs=250.0` | `Frames>16.7ms=39` | `Frames>25ms=19` | `PeakMono=7.6 MB`

| t(s) | FPS | Avg ms | 1%Low ms | Max ms | >16.7 | >25 | Mono MB | Zom | Nail | VFX | 3DAud | Managers |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 220 | 71.9 | 13.9 | 14.8 | 15.1 | 0 | 0 | 6.9 | 0 | 0 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 221 | 72.1 | 13.9 | 14.8 | 14.9 | 0 | 0 | 7.2 | 0 | 0 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 222 | 72.0 | 13.9 | 15.0 | 15.2 | 0 | 0 | 7.5 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 223 | 72.0 | 13.9 | 14.9 | 14.9 | 0 | 0 | 6.9 | 0 | 0 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 224 | 72.0 | 13.9 | 14.9 | 15.0 | 0 | 0 | 7.1 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 225 | 72.1 | 13.9 | 15.0 | 15.0 | 0 | 0 | 7.4 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 226 | 72.0 | 13.9 | 14.9 | 14.9 | 0 | 0 | 6.9 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 227 | 72.0 | 13.9 | 14.9 | 15.2 | 0 | 0 | 7.1 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 228 | 72.1 | 13.9 | 14.9 | 15.8 | 0 | 0 | 7.4 | 0 | 0 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 229 | 72.0 | 13.9 | 14.9 | 15.6 | 0 | 0 | 7.0 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 230 | 61.9 | 16.2 | 24.5 | 153.3 | 2 | 1 | 7.6 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 231 | 72.1 | 13.9 | 15.0 | 17.0 | 1 | 0 | 7.0 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 233 | 55.5 | 18.0 | 16.9 | 250.0 | 2 | 1 | 7.6 | 0 | 0 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 234 | 71.3 | 14.0 | 15.4 | 25.1 | 1 | 1 | 7.1 | 0 | 0 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 235 | 72.1 | 13.9 | 15.6 | 16.1 | 0 | 0 | 7.3 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 236 | 71.9 | 13.9 | 15.3 | 15.4 | 0 | 0 | 7.6 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 237 | 72.0 | 13.9 | 14.9 | 14.9 | 0 | 0 | 7.0 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 238 | 72.0 | 13.9 | 15.0 | 15.5 | 0 | 0 | 7.3 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 239 | 71.9 | 13.9 | 15.1 | 15.4 | 0 | 0 | 7.5 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 240 | 72.0 | 13.9 | 15.0 | 16.3 | 0 | 0 | 7.0 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 241 | 72.2 | 13.8 | 14.7 | 15.3 | 0 | 0 | 7.2 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 242 | 72.0 | 13.9 | 14.9 | 15.0 | 0 | 0 | 7.5 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 243 | 72.0 | 13.9 | 15.3 | 15.6 | 0 | 0 | 7.1 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 244 | 72.0 | 13.9 | 14.9 | 15.1 | 0 | 0 | 7.3 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 245 | 72.0 | 13.9 | 14.7 | 15.4 | 0 | 0 | 7.6 | 0 | 0 | 0 | 2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 246 | 72.0 | 13.9 | 15.0 | 15.5 | 0 | 0 | 7.0 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 247 | 60.8 | 16.4 | 25.3 | 160.2 | 2 | 2 | 7.0 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 248 | 71.0 | 14.1 | 14.8 | 28.3 | 1 | 1 | 7.2 | 0 | 0 | 0 | 3 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 249 | 72.1 | 13.9 | 14.6 | 15.0 | 0 | 0 | 7.5 | 0 | 0 | 0 | 2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 250 | 72.0 | 13.9 | 15.4 | 18.7 | 1 | 0 | 7.6 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |

## 3. XROrigin Position & Yaw Shifts (>0.01 m or >0.3 deg)

_Zero XROrigin shifts recorded (completely stationary)._

## 4. Discrete Gameplay & Network Events (Last 60)

- `+0.0s` **[Session]** FlightRecorder started (v0.9.310, Oculus Quest 3S, gfx=Vulkan, session=session_20270102_134938)
- `+0.0s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+28.3s` **[BugMarker]** #1 (bm-01) [Screenshot:VR_MenuPlusTrigger] t=00:28 FPS=72.0 Photo=bookmark_01_t00m28s.png Flags=0
- `+33.1s` **[MRDevRoom]** EnterMRDevRoom: Solo sandbox active with Wrist Dev Tablet (LAN discovery stopped)
- `+33.1s` **[Mode]** Entered MR Dev Room
- `+65.0s` **[BugMarker]** #2 (bm-02) [Screenshot:VR_MenuPlusTrigger] t=01:04 FPS=72.1 Photo=bookmark_02_t01m04s.png Flags=0
- `+229.4s` **[BugMarker]** #3 (bm-03) [Screenshot:VR_MenuPlusTrigger] t=03:49 FPS=72.1 Photo=bookmark_03_t03m49s.png Flags=0
- `+231.9s` **[BugMarker]** #4 (bm-04) [Screenshot:VR_MenuPlusTrigger] t=03:51 FPS=71.9 Photo=bookmark_04_t03m51s.png Flags=0
- `+246.4s` **[BugMarker]** #5 (bm-05) [Screenshot:VR_MenuPlusTrigger] t=04:06 FPS=71.9 Photo=bookmark_05_t04m06s.png Flags=0
- `+250.9s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+250.9s` **[Lifecycle]** OnApplicationQuit

## 5. Deduplicated Unity Warnings, Errors & Exceptions

- **[Warning]** (x1, `+2.9s..+2.9s`) `[QuestPerformanceProfilerHUD] FPS below 72 (39.9). Throttling VFX pool to 12.`
