# BL-224 (`MT-224`) — Direct3D12 QA Gate Verification Report

- **Ticket:** `bl-224` (`MT-224`) — Progressive Per-Wave Entryway Ramp (`1..N` Natural Windows/Doors -> Fitted Solid-Wall & Immovable-Crate Non-Euclidean Purple-Haze Breach Portals)
- **Status:** `done` (`17/17` Direct3D12 QA assertions passed across `MT-224`, `MT-220`, `MT-158`, and `MT-155`; `0` APK compile, `0` sideloading, `0` extra `MonoBehaviour`s, `0` scene GUID changes, `0` disk mutation of saved `RoomAnchorProfile`)

## Verbatim Filtered Direct3D12 QA Gate Output

```text
[QA BATCH MT-224] Starting 4-Gate Direct3D12 Verification Batch (MT-224, MT-220, MT-158, MT-155)...
[QA GATE MT-224] PASS [MT224-T1-NaturalEntrywayRamp1To3Wave1StrictTargetingAndZeroEarlyBreach]: partialMainCtrl=True, partialBoundary=True, zeroNewMonoScriptGuidClass=True | w1=1(dyn=0, allSpawnsUseE1=True, dormantIntact=True, starterBoards=12), w2=2(dyn=0), w3=3(dyn=0)
[QA GATE MT-224] PASS [MT224-T2-PostDepletionWaves4To6WallAndCratePurpleBreachCutoutsTraversalPlankNailingAndWipe]: w4..6=(4/5/6, stepOk=True), wallBreach=True, couchVault=True(marginsAndLanding=True), crateBatches=2<=2, stencils49_64=True, wallPurple=True, cratePurple=True, zeroFgBleed=True, crateTrav=True, wallTrav=True, throatClear=True, plankNailed=True, clientSync=True, postWipeClean=True, crateRestoredSolid=True, zeroDiskMut=True, batches=28/120, tris=23631/250000, proofs=(True,True)
[QA GATE MT-224] PASS [MT224-T3-WindowlessBasementWave1BreachFallbackAndTinyRoomCollisionFreeCap]: wave1ZeroNatActive=1(ok=True), wave10TinyCap=3(flag=True, capOk=True, zeroOverlap=True)
[QA GATE MT-224] === SUMMARY: 3/3 PASSED ===
[QA GATE MT-220] PASS [MT220-T1-ImmovableHeavyGameCratesBatched2DrawCallsWorldUVsVisionAndPhysicsBlock]: built=True, crateBatches=2/2 (ComicToon2000=True, zeroUvStretch=True), wallOcc1980=True, couch3BayFlush=True, table2BayFlush=True, storage2TierFlush=True, tvWallLocker=True, zeroBreakableRb=True, physics=(bullet:True, lowTable:True, pushback:True, zombieBlock:True, tvUnder:True), vision=(opaqueCratePx:48386, greenLeak:0), renderers=21/120, tris=12417/250k
[QA GATE MT-220] PASS [MT220-T2-FragileBoxInwardReadableAcrossNormalAndFlippedWindows]: inwardReadableZones=6/6 (including 180-deg inward-normal ARPlane window), proof='E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\MT220_01_FragileBoxInwardAndCrossBeams6Styles.png'
[QA GATE MT-220] PASS [MT220-T5-All6WindowStylesHaveUnclippedInwardHorizontalAndVerticalCrossBeams]: stylesWithCrossBeams=6/6 (Portrait, DoubleWide, BasementCrawl 1.25ft hopper, FloorToCeiling, MultiPane, BayWindow @ z=-0.024m Queue=2000)
[QA GATE MT-220] PASS [MT220-T6-ThirtyFootPinesAndTenToHundredPercentAtSixtyFeetDarkFog]: pocketDepth=66.3ft, fog(0ft)=0.100, fog(30ft)=0.550, fog(60ft)=1.000, vistaBreach=False, proof='E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\MT220_06_ThirtyFootPinesAndSixtyFootDarkFog.png'
[QA GATE MT-220] PASS [MT220-T3-PostGeometryQueue2460ZeroObjectBleedUniqueStencilsAndLCornerDrywallOcclusion]: maskQueue=2460, vistaQueue=2462, tcBleed=False, kioskBleed=False, wallOrStencilBreach=False
[QA GATE MT-220] PASS [MT220-T4-TitleCard65DegSideRimUniformWoodZeroBlackSlabAndAlphaCutout]: blackSlabOrRimBreach=False, rearCabinetAbsent=True, transparentCutoutSamples=29, proof='E:\Antigravity Projects\BarricadeGameQuest\builds\VisualProofs\MT220_05_TitleCard65DegSideRim_ZeroBandingNoBlackSlab.png'
[QA GATE MT-220] PASS [MT220-T7-ZeroTwistBasementWallExtractionSub0p25DegAndSavedRoomPlaneTwistRejection]: basementTwist=0.0000 deg (<0.25 deg on +17.5 deg twisted floor OBB), coldBootSkewRejected=True, fallbackTwist=0.0000 deg
=== QA GATE MT-220 RESULT: 7/7 PASSED ===
[MT-158] PASS | MT158-T1-ShaderCompileZeroErrorsAndStereoInstancing | found=True, zeroErrors=True, stereoMacros=True, alwaysIncluded=True
[MT-158] PASS | MT158-T2-StencilRefs10FtFogInteriorSkipAndBudget | win17=True (fog10ft=1.000), door17=True, rift18=True (fog10ft=1.000), passageZeroPocket=True, activeRenderers=72 (<120)
[MT-158] PASS | MT158-T3-D3D12WitnessChromaticSignatureAndZeroIndoorLeak | gpu=Direct3D12, winCenter=(0.08,0.11,0.11) [greyOk=True], riftCenter=(0.51,0.19,0.68) riftSky=(0.45,0.11,0.67) [breachOk=True], winIndoorBeside=(0.000,0.000,0.000,0.000), riftIndoorBeside=(0.000,0.000,0.000,0.000) [zeroLeak=True]
[MT-158] === QA GATE MT-158 SUMMARY: 3/3 PASSED ===
=== [QA Gate MT-155] Visible 3D Nails, 96-Nail Cap, Pre-Game Purge & Global Spawn Cadence START ===
[MT-155 T1] PASS: 3D BarricadeNails protrude >=0.9in (plank=0.98in, wall=1.65in, zombie=1.65in, boneTrackErr=0.00000m).
[MT-155 T2] PASS: Fired 130 non-barricade nails -> capped at 96 (target 96) with 3/3 structural plank nails 100% intact.
[MT-155 T3] PASS: PurgeAllArenaDecalsDebrisAndNails() cleared ActiveDecalCount=0, LooseParts=0, ActiveNonBarricadeImpactNailCount=0, CountActive=0.
[MT-155 T4] PASS: 18.0s active wave @ 6.0s interval spawned 3 zombies with 2 doors and 3 zombies with 4 doors (100% portal-count-independent).
=== [QA Gate MT-155] RESULT: PASS (4/4) ===
```
