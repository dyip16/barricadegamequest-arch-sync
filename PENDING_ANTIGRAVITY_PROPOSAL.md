# 12-Shot Headless URP GPU Visual QA Audit Findings (BGQ Beta Tester)

## 12-Shot Suite Summary (11/12 Quantitative Pass + 2 Visual Defects Caught)
- `01_Boot_Spotlight_And_TitleCard` (`MT-34`, `TC-01/02`): **PASS** (`spotAngle = 46.0 deg`, `ambient = 0.00`, 3D Squirts neon sign + Solo/MP dialog lit).
- `02_Lobby_SinglePod_And_IndexCard` (`MT-35`): **PASS** (`activePods = 1`, `knucklesCards = 1`, `questCards = 0`, `0` legacy pods).
- `03_Lobby_3D_Timber_Frames_Mirror_And_Board` (`MT-37`): **PASS** (carved timber frames, iron corner brackets, feet, header plaque, unobstructed mirror glass + Host Board + Hero Title Card).
- `04_Lobby_NorthWindows_Unstuck_YardZombies` (`MT-37`): **PASS** (`4/4` yard zombies unstuck in `[6.2-9.2 m]` lane clear of `z >= 11.0 m` pine trees).
- `05_Lobby_VIPRadio_TuneButton_And_Ticker` (`MT-45`, `MT-46`): **PASS** (3D `TUNE` push-button + `Occluded3DText` `A Zombie's Heart` ticker).
- `06_Gloves_Tactical_And_Hazmat_IsolatedIndex_85Curl` (`MT-36`, `MT-49`): **FAIL on Hazmat (`MT-49` Pending)** — Tactical Gloves have `0` cross-finger vertices and `0.000 mm` Index drift, whereas Hazard/Hazmat Gloves (`player_gloves_hazard_*.fbx`) still have `1,034` cross-finger weighted vertices causing visible orange skin webbing across the palm/cleft under `85 deg` Middle/Ring/Pinky curl.
- `07_FullVR_MultiRoom_Lit_Interiors_4Themes` (`MT-31`): **PASS** (`2x2` contact sheet across Cabin, Suburban House, Warehouse, Basement; `0` black walls or ceiling shadows).
- `08_Flush_Wave1_Door_And_Window_Barricades` (`MT-32`): **PASS** (`maxAbsOffset = 0.0305 m <= 0.040 m`, `0` 16-inch air gap).
- `09_MR_Fragile_Glass_Caution_With_Flush_Plank` (`MT-32`): **PASS** (`FRAGILE - REAL GLASS (GENTLE TAP)` active at `0.28 m` hand distance above `0.020 m` flush-nailed plank).
- `10_Interior_Archway_Barricade_And_Zombie_Breach` (`MT-33`): **PASS** (`4` archway planks + floor-nailed diagonal brace anchored, Watercooler breaching, `PopUpShop` `1.59 m >= 1.10 m` clear of archway).
- `11_Modular_Furniture_Localized_LegBreak_And_NailedLeg` (`MT-39..44`): **PASS** (`FURN_Dining_Table` `8/9` parts with `PART_Leg_FL` detached, `LOD1` synced hidden, sealed end-grain wood cap visible, and exact detached leg nailed to doorframe).
- `12_GameOver_Locked_FloorRadio_And_WallScoreboard` (`MT-47`, `HB-H4`): **PASS on Radio / Visual Bug Caught on Wall Board Offset** — Floor VIP Radio sits at exact `0.3048 m` (`1.0 ft`) standoff with `0` `TUNE` buttons, but `GameOverLeaderboardUI.BoardWallMountOffsetMeters` (`0.045 m`) is smaller than `ProceduralVRRoomGenerator`'s `0.070 m` half-wall thickness (`0.14 m` total), recessing the dark scoreboard backing and text `2.5 cm` inside the wall while only the raised 3D keyboard keys protrude.

## Pending Approval — Recommended Fixes
1. **Hazmat Glove Isolated-Finger Re-Skinning (`High` / `MT-49`):** Re-weight `player_gloves_hazard_left.fbx` and `player_gloves_hazard_right.fbx` with strict per-digit bone partitioning (`0` cross-finger vertex weights, matching `MT-36` Tactical Gloves).
2. **Game Over Wall Scoreboard Surface Offset (`High`):** Increase `GameOverLeaderboardUI.BoardWallMountOffsetMeters` from `0.045f` to `0.095f` (or offset from interior wall face thickness) so the scoreboard backing slab and header/leaderboard text render cleanly proud of `0.14 m`-thick Full-VR walls.
3. **Starter Plank Floor Orientation & Window SillLedge Ignore (`Medium/Low`):** Pitch loose floor starter planks `90 deg` flat onto the floor and ignore `SillLedge_*` colliders on pre-nailed window starter boards in `MainGameplayMatchController`.
