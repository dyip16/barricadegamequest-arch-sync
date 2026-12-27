# BL-223 (`MT-223`) — Direct3D12 QA Gate Verification Report

- **Ticket:** `bl-223` (`MT-223`) — Frame-1 Cold-Boot Full-Color Passthrough (`Screen 0`), Unaligned-Joiner Clean Passthrough Gate (`partial class` Lazy-Follow Sync HUD), `12`-Frame Fist-Bump Filter & Close-Range Teammate Safety
- **Status:** `done` (`14/14` Direct3D12 QA assertions passed across `MT-223`, `MT-213`, `MT-202`, and `MT-194`; `0` APK compile, `0` sideloading, `0` extra `MonoBehaviour`s, `0` scene GUID changes)

## Verbatim Filtered Direct3D12 QA Gate Output

```text
[QA Gate MT-223] PASS | MT223-T1-Frame1BootPassthroughWifiLanPillAndPartialCompanionAudit | partialOk=True, urpAlpha0=True, screen0PT=True, pill='Wi-Fi LAN: 192.168.1.48 | Offline Ready'/'Wi-Fi LAN: Offline | Offline Ready' (ok=True), preLobbyRenderers=0, lobbyRenderers=258, mainMenuReturn=True (renderers=0), originZero=True, png=True
[QA Gate MT-223] PASS | MT223-T2-UnalignedJoinerCleanPassthroughHudSimultaneousRevealAndRealign | caches=True, cleanSuppress=True (renderers=0), hudPose=True (dist=3.80ft, pitch=11.0deg, yaw20=0.0, yaw44=44.0), cyanTip=True, diagram=True, req=True, h2=True, gauge=True, reveal=True (guestPods=5/5, shimmer=1.80s), realignSuppress=True, originZero=True, pngs=True
[QA Gate MT-223] PASS | MT223-T3-TwelveFrameOutlierTrimmedNoseTipFilterAndSingleSampleFallback | fallback(<3)=True, buffered=12/12, trimmed12=True (err=0.04mm <= 2.50mm), triggerLoopUsedFilter=True
[QA Gate MT-223] PASS | MT223-T4-CloseRangeTeammateTorsoSafetyAndQuestRenderBudgets | farVisible=True, at2p75ft=True, at1p85ft=True, restoredAt3p6ft=True, drawCalls=46/120, tris=36768/250000, png=True
=== QA GATE MT-223 SUMMARY: 4/4 PASSED ===
[QA GATE MT-213] PASS [MT213-T1-AndroidWifiPermissionsSubnetBroadcastAutoOpenAndDirectIpKeypad]: wifiPerms=(1,1,1,1), subnetMath=(192.168.1.255,10.20.255.255,172.16.31.255, targets=3), autoOpen=(inLobby=True, bcast=False, line='LAN OPEN: 192.168.0.117:7777 (1/6 Players)'), keypad=(openBtn=True, prefill=True, typed='192.168.1.214', connect=True)
[QA GATE MT-213] PASS [MT213-T2-SixPlayerPassthroughQueueInAndReplicatedOpenWallGuestPods]: passthroughQueueIn=True (bootPassthrough=True, voidAfter=False, camAlpha=0.000), activePods=6/6, wallStations=8/8, guestWallPods=5/5, wallDist=[0.160..0.160m], minInwardDot=1.0000, overlaps=0, namesOk=True
[QA GATE MT-213] PASS [MT213-T3-SixPlayerSimultaneousGroupFistBumpSyncAndSub1p8In30FtAccuracy]: ringHits=0 (must be 0), hostBtn=True, h1Start=True, diagram=(True, tipGap=5.8mm), saw3of5=True, autoH2=True, redRejected=True, prompts=(True), locked=True, all5Aligned=True, max30FtDrift=0.41 in (< 1.80 in), afkSkip=True
[QA GATE MT-213] PASS [MT213-T4-SixCategorizedErrorBannersWatchdogDiagnosticsAndRetryRecovery]: stillConnAt3s=True, timeout=True, version=True, full=True, wave=True, incompat=True, dropped=True, retry=(True), diagLog=True
=== QA GATE MT-213 SUMMARY: 4/4 PASSED ===
[QA GATE MT-202] PASS [MT202-T1-BootPassthroughAndMainMenuReturnZeroPortalRenderers]: coldBootPassthrough=True, coldBootPortalRenderers=0, lobbyPortalRenderers=41, returnMenuPassthrough=True, returnMenuPortalRenderers=0
[QA GATE MT-202] PASS [MT202-T2-EditMRAndRealignNoOpUnderShiftedXROriginAndSecondRecenterLock]: burst1(+125deg)=(0.000in,0.0000deg), editDelta=(0.000in,0.0000deg), anchorLockDelta=(0.000in,0.0000deg), burst2(-80deg)=(0.000in,0.0000deg), roomZeroErr=0.00000
=== QA GATE MT-202 RESULT: 2/2 PASSED ===
[QA Gate MT-194] PASS | MT194-T1-BootVoidGloveVisibilityAndSpotlightCoverage | bootPassthrough=True (void=False), leftPx=40908, rightPx=41406, liftedLuma=0.597, baseLuma=0.0001, lift=298.4x, maxRim=0.859, png=E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\MT194_BootVoid_GloveVisibility_Front.png
[QA Gate MT-194] PASS | MT194-T2-OpenXRPalmPoseAndBareHandWristAlignment | CtrlPalmErr=(L:0.0000m,R:0.0000m), CtrlAxisErr=(L:0.00deg,R:0.00deg), BarePalmErr=(L:0.0000m,R:0.0000m), BareAxisErr=(L:0.00deg,R:0.00deg), png=E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\MT194_PalmPose_And_WristAxis_Overlay.png
[QA Gate MT-194] PASS | MT194-T3-GhostSkin45PctCalibrationRoundTrip | button=True, ghostAlpha=0.45, restoredComic=True, reticlesHidden=True, leakedMats=0, activeRenderers=(ghost:42, restored:36)<120, png=E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\MT194_GhostSkin_45Pct_Calibration.png
[QA Gate MT-194] PASS | MT194-T4-IdempotentSceneRebuildGloveParity | sceneGlovesAligned=True, sceneOffscreenOk=True, matsOk=True, rigGlovesAligned=True
[QA Gate MT-194] SUMMARY: 4/4 PASSED (ALL PASS)
[QA Gate MT-223 BATCH] PASS | ALL 4 DIRECT3D12 QA GATES PASSED (MT-223, MT-213, MT-202, MT-194).
```
