# BarricadeGameQuest -- Rolling Commit & QA Gate Feed

- **Generated:** `2027-01-01T16:15:29-05:00`
- **Parent `BarricadeGameQuest` HEAD:** `2f1be236b2ae84078e02caa5209af807436ead95`

## Current Working-Tree Status (`git status -sb`)
```text
## main...origin/main
```

## Last 20 Commits (Newest First)

### `2f1be23` -- BL-301: Consolidate Chaos outcome referees, fix 4 stale findings & declutter 156 QA menus (v0.9.301)
- **Commit SHA:** `2f1be236b2ae84078e02caa5209af807436ead95`
- **Timestamp:** `2027-01-01T16:15:25-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   3 +-
 docs/chaos-catalog.json                            |   2 +-
 docs/project-state.json                            |   4 +-
 unity/Assets/_Project/Editor/ChaosAuditRunner.cs   | 119 +++++++++-
 .../Assets/_Project/Editor/ChaosCatalogExporter.cs |   2 +-
 .../Editor/ChaosCombatPhysicsAndWaveScenarios.cs   | 194 ++++++++++-----
 .../Editor/ChaosEndToEndWaveMatchLeakSoakRunner.cs |  11 +-
 .../ChaosGameplayBlindspotsAndUXScenarios.cs       |  54 +++--
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    |   2 +-
 .../_Project/Editor/DashboardTunableWatcher.cs     |   2 +-
 .../Assets/_Project/Editor/EditorMRPlaytestMenu.cs |   4 +-
 .../Editor/GloveSkinningIsolationQAVerification.cs |   2 +-
 .../Editor/HardeningBatchAQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchBQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchCQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchDQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchEQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchFQAVerification.cs        |   2 +-
 .../Editor/HardeningBatchGQAVerification.cs        |   2 +-
 .../HardeningPlaytestBatchPQAVerification.cs       |   2 +-
 .../MT107SurfaceDecalTransparencyQAVerification.cs |   2 +-
 .../MT110QuestLevel0SerializationQAVerification.cs |   4 +-
 ...17FingerLaserAndPinchMagnetismQAVerification.cs |   2 +-
 ...MT118EditorMRPlaytestSimulatorQAVerification.cs |   2 +-
 ...MT120LobbyPodErgonomicsAndHelpQAVerification.cs |   2 +-
 .../MT122VfxAndBruteeHelmetQAVerification.cs       |   2 +-
 ...hopOwnerCompactKioskAndPhantomQAVerification.cs |   2 +-
 ...eKeyedCareerStatsAndMirrorZoneQAVerification.cs |   2 +-
 ...SelectorAutoGameOverAndVersionQAVerification.cs |   2 +-
 ...8PlayerToolbeltsAndWeaponGripsQAVerification.cs |   2 +-
 ...1SingleLaserAndFloatingHandFixQAVerification.cs |   2 +-
 ...etupZeroOcclusionAndBootOriginQAVerification.cs |   2 +-
 .../Editor/MT133MRPlayspaceChaosBetaTester.cs      |   2 +-
 ...T134QuestScanAndObstacleTracerQAVerification.cs |   2 +-
 .../MT138ChaosCoreAndWatchdogQAVerification.cs     |   2 +-
 .../MT140MetaOpenXR211AndBoundaryQAVerification.cs |   2 +-
 .../MT141MultiRoomAnchorAndBeaconQAVerification.cs |   2 +-
 ...2CalibrationGaugeAndPodRealignQAVerification.cs |   2 +-
 ...mpoundFurnitureAndHeldPushbackQAVerification.cs |   2 +-
 ...MT144ChaosAuditStudioDashboardQAVerification.cs |   2 +-
 ...ltiRoomNativeMeshAndSharedSyncQAVerification.cs |   2 +-
 ...tiveSpaceSetupAndOccluderBoxesQAVerification.cs |   2 +-
 .../MT147DeprecatedMRWizardPurgeQAVerification.cs  |   4 +-
 ...MT149SelectionLaserRestorationQAVerification.cs |   2 +-
 ...50ControllerAndHandLaserAimFixQAVerification.cs |   2 +-
 ...T152OfflineSpaceSetupLifecycleQAVerification.cs |   2 +-
 ...chorResnapFloorLevelAndShimmerQAVerification.cs |   2 +-
 ...erNailGunErgonomicsAndBeltGearQAVerification.cs |   2 +-
 ...ibleNailsCleanupAndGlobalSpawnQAVerification.cs |   2 +-
 ...MT156ZombieLodSpeedAndCooldownQAVerification.cs |   2 +-
 ...serWindowFacesAndDraggablePodsQAVerification.cs |   2 +-
 ...T158PortalExteriorVistasAndFogQAVerification.cs |   2 +-
 ...T159HeadsetVersionAndNamedWifiQAVerification.cs |   2 +-
 ...160PureMRAndMandatoryMetaSpaceQAVerification.cs |   2 +-
 .../MT161OriginResetRoomLockQAVerification.cs      |   2 +-
 ...62ToolbeltGrabAndLobbyTeardownQAVerification.cs |   2 +-
 ...obbyWallNestlingAnd360BackingsQAVerification.cs |   2 +-
 .../MT164TexturedMRPortalFramesQAVerification.cs   |   2 +-
 ...roceduralVRPurgeAndFrameCyclerQAVerification.cs |   2 +-
 .../MT166PureMRSceneAndLocomotionQAVerification.cs |   2 +-
 .../Editor/MT167ValveIndexPurgeQAVerification.cs   |   2 +-
 .../MT16NetworkedWaveAndCombatVerification.cs      |   2 +-
 .../MT171DashboardPureMRCleanupQAVerification.cs   |   2 +-
 .../MT172PureMRFullRegressionQAVerification.cs     |   2 +-
 ...aderFilmicFresnelNoiseCausticsQAVerification.cs |   2 +-
 ...ssthroughSoftShadowsAndFloorAOQAVerification.cs |   2 +-
 ...NormalMapsAndLobbyPlanarMirrorQAVerification.cs |   2 +-
 ...iveAimPalmPoseAndWeaponSightInQAVerification.cs |   6 +-
 ...MT177PureMREditorQAMenuCleanupQAVerification.cs |   2 +-
 ...8PremultipliedPassthroughAlphaQAVerification.cs |   2 +-
 ...ceZombieClipAndHollowOccludersQAVerification.cs |   2 +-
 .../Editor/MT17ShopAndGrabOwnershipVerification.cs |   2 +-
 ...ZombieMeleeLOSWindupAndCrawlerQAVerification.cs |   2 +-
 ...PushbackAndExtinguisherRespawnQAVerification.cs |   2 +-
 ...egeticAmmoWristSOSAndCoinDropsQAVerification.cs |   2 +-
 ...ltModeNormalMapsTangentsAndRimQAVerification.cs |   2 +-
 ...irrorAlignedShopAndLobbyBudgetQAVerification.cs |   2 +-
 ...iedLaserShopHolsterAndNailHaloQAVerification.cs |   2 +-
 ...MT186VisualPolishAndReleaseAPKQAVerification.cs |   2 +-
 ...enuHandTrackingAndPoseFallbackQAVerification.cs |   2 +-
 .../Editor/MT18BonusObjectivesVerification.cs      |   2 +-
 ...setSavedRoomAndHostPodViewConeQAVerification.cs |   2 +-
 ...empotentBuilderAndPrefabWiringQAVerification.cs |   2 +-
 ...nifiedWorldZeroRecenterAndCoOpQAVerification.cs |   2 +-
 ...T193ViewConeAndCleanReleaseAPKQAVerification.cs |   2 +-
 ...VoidVisibilityAndPalmAlignmentQAVerification.cs |   2 +-
 ...ResetBeltReattachAndDropBeaconQAVerification.cs |   2 +-
 ...luderCompactCrestAndFloorVistaQAVerification.cs |   2 +-
 ...tMeshUITextControlsAndMainMenuQAVerification.cs |   2 +-
 .../MT19SpatialAudioAndOcclusionVerification.cs    |   2 +-
 ...rizonOSNativeTrackableRecenterQAVerification.cs |   2 +-
 ...BlackoutAndEditMRAlignmentLockQAVerification.cs |   2 +-
 ...nelGrainAndTouchPopupClearanceQAVerification.cs |   2 +-
 ...istantTreesAndFourSidedZombiesQAVerification.cs |   2 +-
 ...shlightAndFlyingNailProjectileQAVerification.cs |   2 +-
 .../MT206FullRegressionAndBudgetQAVerification.cs  |   2 +-
 ...FullEnvironmentalMeshPlayspaceQAVerification.cs |   2 +-
 ...lusExactButtonCalloutAlignmentQAVerification.cs |   2 +-
 ...ssReleaseManifestAndRegressionQAVerification.cs |   2 +-
 .../_Project/Editor/MT20FoleySfxVerification.cs    |   2 +-
 ...teriorWallPortalDepthOcclusionQAVerification.cs |   2 +-
 ...essionManifestAndReleaseDeployQAVerification.cs |   2 +-
 ...alIPPurgeAndPlainspeakTunablesQAVerification.cs |   2 +-
 ...toOpenWallPodsAndErrorHandlingQAVerification.cs |   2 +-
 ...GroundAccelTurnBoostAndHitStopQAVerification.cs |   2 +-
 ...omotionHitStopReleaseAndBudgetQAVerification.cs |   2 +-
 ...equestConsoleAndUsbWirelessAdbQAVerification.cs |   2 +-
 .../Editor/MT21LobbyFireDevRoomVerification.cs     |   2 +-
 ...eamsSixtyFootVistaAndZeroTwistQAVerification.cs |   2 +-
 ...etupLobbyWanderCratesAnd6PSyncQAVerification.cs |   2 +-
 ...ughAndUnalignedJoinerCleanGateQAVerification.cs |   2 +-
 ...ywaysAndCrateWallBreachPortalsQAVerification.cs |   2 +-
 ...tIncrementalQuestBuildPipelineQAVerification.cs |   2 +-
 ...oskScaleMiddleWallResetAndFontQAVerification.cs |   2 +-
 ...ltDrawAndZeroPistolDuplicationQAVerification.cs |   2 +-
 .../MT22ObjectPoolingAndLightCapVerification.cs    |   2 +-
 ...oopLimpCrawlAndChaosKinematicsQAVerification.cs |   2 +-
 ...1PistolGripAndSubMeshIsolationQAVerification.cs |   2 +-
 ...DurationsDiagnosticDumpAndSoakQAVerification.cs |   2 +-
 ...bsCrateLandingAndHybridNavMeshQAVerification.cs |   2 +-
 ...loorGearAndSoloPlayNonBlockingQAVerification.cs |   2 +-
 .../Editor/MT23ArchitectureAndPerformanceGuard.cs  |   2 +-
 ...5SinglePodLobbyUIDeduplicationQAVerification.cs |   2 +-
 .../MT38VRScreenshotAndReleaseQAVerification.cs    |   2 +-
 .../MT39FurnitureMasterAtlasQAVerification.cs      |   2 +-
 .../MT40ModularTablesAndChairQAVerification.cs     |   2 +-
 .../MT41ModularStorageAndBedQAVerification.cs      |   2 +-
 .../MT42ModularUpholsteredSeatingQAVerification.cs |   2 +-
 .../MT43ModularFurnitureBreakQAVerification.cs     |   2 +-
 ...MT44CleanupAndSecondarySystemsQAVerification.cs |   2 +-
 .../MT45MusicManagerAndPlaylistVerification.cs     |   2 +-
 .../MT46VIPRadioTunerAndLobbyAudioVerification.cs  |   2 +-
 .../MT47ShopAndGameOverVIPRadioVerification.cs     |   2 +-
 .../MT52FlushBarricadeNailsQAVerification.cs       |   2 +-
 .../MT54HolsterBackAlignmentQAVerification.cs      |   2 +-
 .../MT56StarterFurnitureStagingQAVerification.cs   |   2 +-
 ...MT58GameOverBoardWallClearanceQAVerification.cs |   2 +-
 .../Editor/MT59VisualProofScreencapRunner.cs       |   2 +-
 .../MT63LobbyHideAndOccludedTextQAVerification.cs  |   2 +-
 ...4GloveBoundsAndBeltHoverPolishQAVerification.cs |   2 +-
 ...MRHazardBoxAndVisibleRadioTuneQAVerification.cs |   2 +-
 ...ConicalPinesAndTitleCardPolishQAVerification.cs |   2 +-
 ...7IllustratedTitleCardAndRopeMRQAVerification.cs |   2 +-
 .../MT68OfficialControllerMeshesQAVerification.cs  |   2 +-
 .../MT69CustomComicHorrorFontsQAVerification.cs    |   2 +-
 .../MT73MRHolographicHazardTunnelQAVerification.cs |   2 +-
 ...sistentPlayerIdentityAndWalletQAVerification.cs |   2 +-
 .../Editor/MT88DarkOakPlankFramesQAVerification.cs |   2 +-
 ...LobbyLeaderboardBruteeAndCoinsQAVerification.cs |   2 +-
 .../MT90SquirtsWalkAnimationQAVerification.cs      |   2 +-
 ...T92MatchTelemetryAndHighlightsQAVerification.cs |   2 +-
 .../MT96MRMultiRoomWallOcclusionQAVerification.cs  |   2 +-
 ...97MRMultiRoomHallwayNavigationQAVerification.cs |   2 +-
 .../StylizedZombiePrefabRebuilder.HunyuanAudit.cs  |   4 +-
 .../Editor/StylizedZombiePrefabRebuilder.cs        |   2 +-
 .../Editor/TitleCardAndRebrandQAVerification.cs    |   2 +-
 .../Scripts/Testing/ChaosArtifactWatchdog.cs       | 260 +++++++++++++++++++++
 157 files changed, 727 insertions(+), 230 deletions(-)
```

### `869c987` -- BL-300: Blown-Fuse MR blackout flashlight shroud, VIP radio pedestal, Dev EVENTS tab & v0.9.300 APK
- **Commit SHA:** `869c987d674b422ab20e4ed5ffcf07e89040696f`
- **Timestamp:** `2027-01-01T15:48:11-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |    3 +-
 docs/project-state.json                            |   31 +-
 .../ChaosGameplayBlindspotsAndUXScenarios.cs       |  354 +++++-
 .../Scripts/Gameplay/BonusObjectiveManager.cs      | 1212 ++++++++++++++++----
 .../MainGameplayMatchController.MRDevRoom.cs       |  120 ++
 ...MainGameplayMatchController.MRDevWristTablet.cs |   68 +-
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |  318 ++++-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |  570 ++++++++-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |    6 +-
 .../Shaders/MRBlackoutFlashlightShroud.shader      |  118 ++
 .../Shaders/MRBlackoutFlashlightShroud.shader.meta |   10 +
 unity/ProjectSettings/GraphicsSettings.asset       |    1 +
 unity/ProjectSettings/ProjectSettings.asset        |    4 +-
 13 files changed, 2502 insertions(+), 313 deletions(-)
```

### `ffad786` -- BL-299: 2-process UDP co-op referee, PlayMode bootstrap & 2-Quest table autopilot runner (v0.9.299)
- **Commit SHA:** `ffad7862e7445641de2f7f00e1d273d9d5d6359e`
- **Timestamp:** `2027-01-01T15:04:42-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |  40 +++
 dashboard/index.html                               |   1 +
 docs/MASTER_GDD.md                                 |   3 +-
 docs/project-state.json                            |  11 +-
 scripts/run-2process-coop-fuzz.ps1                 | 392 +++++++++++++++++++++
 scripts/run-2quest-autopilot.ps1                   | 373 ++++++++++++++++++++
 scripts/start-dashboard.ps1                        | 118 +++++++
 .../_Project/Editor/CoOpBatchPlayModeBootstrap.cs  |  83 +++++
 .../Editor/CoOpBatchPlayModeBootstrap.cs.meta      |   2 +
 .../QuestPerformanceProfilerHUD.CoOpAutopilot.cs   | 138 ++++++--
 .../QuestPerformanceProfilerHUD.FlightRecorder.cs  |   5 +-
 11 files changed, 1131 insertions(+), 35 deletions(-)
```

### `187ba74` -- BL-298: Adversarial co-location UX/SLAM fuzzer, per-process save isolation & runtime co-op autopilot (v0.9.298)
- **Commit SHA:** `187ba749b16019a86d33e543d9ce3d46233c4c2a`
- **Timestamp:** `2027-01-01T12:42:01-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |    5 +-
 docs/project-state.json                            |  892 ++++++-----
 ...ChaosPeriodicLobbySyncAndOriginResetScenario.cs |  435 ++++-
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    |  301 ++++
 .../QuestPerformanceProfilerHUD.CoOpAutopilot.cs   | 1683 ++++++++++++++++++++
 ...estPerformanceProfilerHUD.CoOpAutopilot.cs.meta |    2 +
 .../QuestPerformanceProfilerHUD.FlightRecorder.cs  |    6 +-
 .../Scripts/Gameplay/PlayerProfilePersistence.cs   |    2 +-
 .../_Project/Scripts/XR/RoomProfilePersistence.cs  |    2 +-
 9 files changed, 2893 insertions(+), 435 deletions(-)
```

### `4e3d699` -- fix(chaos): retry and deduplicate vault/status file writes to prevent Win32 1224 soak crashes
- **Commit SHA:** `4e3d699f9d5be1c0e8612e2bc7c875235076d681`
- **Timestamp:** `2027-01-01T12:12:57-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../ChaosArtifactWatchdog.DiagnosticsAndVault.cs   | 141 ++++++++++++++++++---
 .../Scripts/Testing/ChaosArtifactWatchdog.cs       |   6 +-
 2 files changed, 123 insertions(+), 24 deletions(-)
```

### `71c8992` -- BL-297: Co-op fist-bump head-follow HUD & dual trigger, C0+C1 ghost cell dedupe, item ownership sync & v0.9.297 APK
- **Commit SHA:** `71c89923692356e2a8d440aa479228d4783342f1`
- **Timestamp:** `2027-01-01T10:46:27-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   2 +-
 docs/project-state.json                            |   5 +-
 ...ChaosPeriodicLobbySyncAndOriginResetScenario.cs |   8 +-
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    | 496 +++++++++++++++++++++
 ...toOpenWallPodsAndErrorHandlingQAVerification.cs |  26 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    | 287 ++++++++++--
 .../Gameplay/MainGameplayMatchController.cs        | 280 ++++++++++--
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  | 110 ++++-
 ...ssionLaunchGateController.UnalignedJoinerHud.cs |  58 ++-
 .../Gameplay/SessionLaunchGateController.cs        |  46 +-
 .../Scripts/Gameplay/Weapons/VRHolsterableItem.cs  | 109 +++++
 .../Scripts/Networking/MRRoomLayoutNetworkSync.cs  | 230 ++++++++--
 .../_Project/Scripts/XR/RoomProfilePersistence.cs  | 411 +++++++++++++++++
 unity/ProjectSettings/ProjectSettings.asset        |   4 +-
 14 files changed, 1938 insertions(+), 134 deletions(-)
```

### `1cfbf18` -- BL-296: 3-ft yellow grab laser & WYSIWYG grab, waist belt spine/ceiling fix, compact inward wave board & upper-wrist shop/tablet (v0.9.296)
- **Commit SHA:** `1cfbf189f9fedf126b2807d166056d9688c5983e`
- **Timestamp:** `2027-01-01T00:53:23-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   3 +-
 docs/project-state.json                            |   5 +-
 .../ChaosGameplayBlindspotsAndUXScenarios.cs       | 362 +++++++++
 ...aosSpaceSetupVarietiesAndLobbyWanderScenario.cs |   4 +-
 ...62ToolbeltGrabAndLobbyTeardownQAVerification.cs |  21 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    |   4 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |   4 +-
 ...MainGameplayMatchController.MRDevWristTablet.cs |  93 ++-
 .../Gameplay/MainGameplayMatchController.cs        | 196 ++++-
 .../PerPlayerPopUpShopStation.WristHologram.cs     | 265 +++++--
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |  22 +
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  | 858 +++++++++++++++++----
 .../Scripts/XR/VRWaistToolbeltHolsterSystem.cs     | 233 ++++--
 13 files changed, 1720 insertions(+), 350 deletions(-)
```

### `59a8ff6` -- BL-295: Fix Squirts teleport/blinking, animated opaque hallucinations & interior wall occluders (v0.9.295)
- **Commit SHA:** `59a8ff62380931f5c66d632a3ae949fc4b788ca3`
- **Timestamp:** `2027-01-01T00:18:22-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |    1 +
 docs/project-state.json                            |   40 +-
 ...hopOwnerCompactKioskAndPhantomQAVerification.cs |  129 +-
 .../MT90SquirtsWalkAnimationQAVerification.cs      |  375 +++--
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1778 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 1038 ++++++------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  878 +++++-----
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |  900 +++++-----
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      | 1120 ++++++------
 .../Scripts/AI/ZombieBreachAndLimbAI.Navigation.cs |  521 ++++--
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   98 +-
 .../_Project/Scripts/AI/ZombiePortalTraversal.cs   |   71 +-
 .../Scripts/Gameplay/PinataHallucinationManager.cs |  744 ++++++--
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |   34 +
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |  377 ++++-
 15 files changed, 4845 insertions(+), 3259 deletions(-)
```

### `bbc729e` -- BL-294: Fix Solo live room alignment, wall mirror, dorsal wrist tablet & build v0.9.294 APK
- **Commit SHA:** `bbc729e2fedbbdebb328e16e4902295c928b487f`
- **Timestamp:** `2026-12-31T21:30:23-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |   5 +-
 .../ChaosGameplayBlindspotsAndUXScenarios.cs       |   6 +-
 ...ChaosPeriodicLobbySyncAndOriginResetScenario.cs |   6 +-
 .../Editor/ChaosPlayspaceAndNetworkScenarios.cs    |   8 +-
 ...aosSpaceSetupVarietiesAndLobbyWanderScenario.cs | 546 ++++++++++++++++++++-
 .../MainGameplayMatchController.MRDevRoom.cs       | 230 ++++++---
 ...MainGameplayMatchController.MRDevWristTablet.cs | 144 +++++-
 .../Gameplay/SessionLaunchGateController.cs        | 413 ++++++++++++----
 .../Scripts/XR/MRPlayspaceStationPlanner.cs        | 538 ++++++++++++++++++--
 unity/ProjectSettings/ProjectSettings.asset        |   4 +-
 11 files changed, 1654 insertions(+), 247 deletions(-)
```

### `685cacb` -- BL-293: Restore Humanoid zombie prefab guard, halt ragdoll walk & align Pistol grip (v0.9.293)
- **Commit SHA:** `685cacbfc921b3f7e037bf27fff1ca8c6972c63b`
- **Timestamp:** `2026-12-31T20:54:55-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 docs/project-state.json                            |  881 +++++++-------
 .../_Project/Data/Weapons/WeaponDef_Pistol.asset   |    2 +-
 .../MT110QuestLevel0SerializationQAVerification.cs |  110 ++
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |  218 ++--
 .../Assets/_Project/Editor/WeaponPrefabBuilder.cs  |   78 +-
 .../Prefabs/Weapons/Weapon_FireExtinguisher.prefab |    8 +-
 .../Prefabs/Weapons/Weapon_Flaregun.prefab         |  160 ++-
 .../Prefabs/Weapons/Weapon_Flashlight.prefab       |    4 +-
 .../_Project/Prefabs/Weapons/Weapon_NailGun.prefab |  103 +-
 .../Prefabs/Weapons/Weapon_Revolver.prefab         |  226 ++--
 .../_Project/Prefabs/Weapons/Weapon_Shotgun.prefab |  112 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1248 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  900 +++++++-------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  868 +++++++-------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1068 ++++++++---------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      | 1062 ++++++++---------
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   87 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |   87 +-
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |   39 +-
 .../_Project/Scripts/XR/VRWeaponRecoilSpring.cs    |   18 +-
 20 files changed, 3773 insertions(+), 3506 deletions(-)
```

### `add39c9` -- BL-292: Dashboard 15-slider audio mix, zombie vocal cadence & v0.9.292 Quest 3S APK
- **Commit SHA:** `add39c9a5ae8bbe9137cca553847ef32c323533b`
- **Timestamp:** `2026-12-31T19:23:29-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   | 320 +++++++++++++++++----
 dashboard/index.html                               |  11 +-
 docs/MASTER_GDD.md                                 |   1 +
 docs/project-state.json                            |  35 ++-
 .../_Project/Editor/DashboardTunableWatcher.cs     | 195 ++++++++++++-
 ...alIPPurgeAndPlainspeakTunablesQAVerification.cs |  25 +-
 .../_Project/Resources/GameTunablesConfig.asset    | 107 +++++++
 .../Resources/GameTunablesConfig.asset.meta        |   8 +
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   | 168 +++++++++--
 .../_Project/Scripts/Audio/BGMusicManager.cs       |  95 ++++--
 .../_Project/Scripts/Audio/ComicAudioManager.cs    | 225 ++++++++++++++-
 .../_Project/Scripts/Core/GameTunablesConfig.cs    |  29 +-
 .../_Project/Scripts/Gameplay/FlammableSurface.cs  |  27 +-
 .../PerPlayerPopUpShopStation.WristHologram.cs     |  58 +++-
 .../Scripts/Gameplay/PerPlayerPopUpShopStation.cs  |  45 ++-
 unity/ProjectSettings/ProjectSettings.asset        |   4 +-
 16 files changed, 1201 insertions(+), 152 deletions(-)
```

### `7ec003b` -- BL-291: Shoot/bounce held Squirts, Brutee 0.102 m/s (2.0x Berserk) & Dev Mode injured/crawler spawn selector (v0.9.291)
- **Commit SHA:** `7ec003bdc58cef1673701131a5fa04183a59f92f`
- **Timestamp:** `2026-12-31T19:03:39-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 dashboard/app.js                                   |  14 +-
 docs/MASTER_GDD.md                                 |   3 +-
 docs/project-state.json                            |  22 +-
 .../_Project/Editor/DashboardTunableWatcher.cs     |  12 +-
 .../MT122VfxAndBruteeHelmetQAVerification.cs       |  15 +-
 ...alIPPurgeAndPlainspeakTunablesQAVerification.cs |   4 +-
 ...GroundAccelTurnBoostAndHitStopQAVerification.cs |   2 +-
 ...oopLimpCrawlAndChaosKinematicsQAVerification.cs | 182 +++++++++++-
 .../Scripts/AI/ZombieBreachAndLimbAI.Navigation.cs |  15 +-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   | 317 +++++++++++++++++----
 .../Scripts/AI/ZombiePhysicalHitController.cs      | 106 ++++++-
 .../_Project/Scripts/Core/GameTunablesConfig.cs    |   4 +-
 .../MainGameplayMatchController.MRDevRoom.cs       |  94 ++++--
 ...MainGameplayMatchController.MRDevWristTablet.cs |  50 ++--
 .../Scripts/Gameplay/Weapons/VRWeaponInstance.cs   |  66 +++++
 unity/Assets/_Project/Scripts/XR/VRHandGrabber.cs  |  22 ++
 unity/ProjectSettings/ProjectSettings.asset        |   4 +-
 17 files changed, 791 insertions(+), 141 deletions(-)
```

### `39495eb` -- BL-290: Fix MR recenter Delta^-1, mid-room occluders, hip Host Pod, Brutee skinned neck & pinky grip
- **Commit SHA:** `39495eb96b2b52d46cbdc917ef19258838ff5d71`
- **Timestamp:** `2026-12-31T17:36:56-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |   90 +-
 docs/MASTER_GDD.md                                 |    3 +-
 docs/project-state.json                            |   18 +-
 .../StylizedZombies/Props/bl288_eye_sockets.json   |    2 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx.meta       |    2 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx.meta     |    2 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 ...nifiedWorldZeroRecenterAndCoOpQAVerification.cs |    4 +-
 .../Editor/StylizedZombiePrefabRebuilder.cs        |  305 +++-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1474 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  836 +++++------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  890 ++++++------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1126 +++++++--------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      | 1030 +++++++-------
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |   43 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |   52 +-
 .../QuestPerformanceProfilerHUD.FlightRecorder.cs  |   30 +-
 .../Scripts/Core/VFXAndEntityPoolManager.cs        |   25 +-
 .../Scripts/Gameplay/LobbyFloatingPodManager.cs    |  122 +-
 ...MainGameplayMatchController.MRDevWristTablet.cs |   31 +-
 .../SessionLaunchGateController.InGameQuickMenu.cs |   64 +-
 .../Gameplay/SessionLaunchGateController.cs        |   61 +-
 .../Scripts/XR/MRNativeSpaceSetupController.cs     |   11 +-
 .../Scripts/XR/MRRoomBoundaryMeshBuilder.cs        |  139 +-
 .../Scripts/XR/PassthroughAndDepthBootstrap.cs     |   57 +
 .../_Project/Scripts/XR/SpatialAlignmentManager.cs |  210 ++-
 .../_Project/Scripts/XR/VRHandPoseBlender.cs       |   64 +-
 36 files changed, 3872 insertions(+), 2859 deletions(-)
```

### `c35cca5` -- BL-289: Standalone Zombie_27 Humanoid MoCap suite, MR Lobby wanderers, ComicInkOutline pass strip & v0.9.289 APK
- **Commit SHA:** `c35cca5a769bde69318ecc558148b2ce25566bdb`
- **Timestamp:** `2026-12-31T16:24:56-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../carve_sockets_and_seat_3d_eyes.cpython-313.pyc |    Bin 11605 -> 0 bytes
 .../__pycache__/env_pbr_common.cpython-313.pyc     |    Bin 19437 -> 0 bytes
 .../hunyuan_unity_pipeline.cpython-313.pyc         |    Bin 27504 -> 0 bytes
 .../rig_hunyuan_cosmetics.cpython-313.pyc          |    Bin 22153 -> 0 bytes
 .../upgrade_zombie_eyes_mouths.cpython-313.pyc     |    Bin 23363 -> 0 bytes
 docs/MASTER_GDD.md                                 |      3 +-
 docs/chaos-catalog.json                            |     34 +-
 docs/chaos-regression-seeds.json                   |    176 +-
 docs/project-state.json                            |     14 +-
 unity/Assets/_Project/Art/Animations.meta          |      8 +
 .../_Project/Art/Animations/ZombieMoCap.meta       |      8 +
 .../ZombieMoCap/Brutee_ArmSwingAttack.anim         | 447383 ++++++++++++
 .../ZombieMoCap/Brutee_ArmSwingAttack.anim.meta    |      8 +
 .../Animations/ZombieMoCap/Brutee_BiteAttack.anim  | 446213 ++++++++++++
 .../ZombieMoCap/Brutee_BiteAttack.anim.meta        |      8 +
 .../Animations/ZombieMoCap/Brutee_ClimbWindow.anim | 273053 +++++++
 .../ZombieMoCap/Brutee_ClimbWindow.anim.meta       |      8 +
 .../ZombieMoCap/Brutee_CrawlTwoLegs.anim           | 321023 +++++++++
 .../ZombieMoCap/Brutee_CrawlTwoLegs.anim.meta      |      8 +
 .../ZombieMoCap/Brutee_DeathCollapse.anim          |  75323 ++
 .../ZombieMoCap/Brutee_DeathCollapse.anim.meta     |      8 +
 .../Animations/ZombieMoCap/Brutee_HitFlinch.anim   | 198173 ++++++
 .../ZombieMoCap/Brutee_HitFlinch.anim.meta         |      8 +
 .../Animations/ZombieMoCap/Brutee_HitReact.anim    | 198173 ++++++
 .../ZombieMoCap/Brutee_HitReact.anim.meta          |      8 +
 .../Art/Animations/ZombieMoCap/Brutee_Idle.anim    | 552683 +++++++++++++++
 .../Animations/ZombieMoCap/Brutee_Idle.anim.meta   |      8 +
 .../Animations/ZombieMoCap/Brutee_LimpOneLeg.anim  | 591293 ++++++++++++++++
 .../ZombieMoCap/Brutee_LimpOneLeg.anim.meta        |      8 +
 .../Art/Animations/ZombieMoCap/Brutee_Run.anim     | 112763 +++
 .../Animations/ZombieMoCap/Brutee_Run.anim.meta    |      8 +
 .../Art/Animations/ZombieMoCap/Brutee_Smash.anim   |  85853 +++
 .../Animations/ZombieMoCap/Brutee_Smash.anim.meta  |      8 +
 .../Art/Animations/ZombieMoCap/Brutee_Walk.anim    | 172433 +++++
 .../Animations/ZombieMoCap/Brutee_Walk.anim.meta   |      8 +
 .../ZombieMoCap/Pinata_ArmSwingAttack.anim         |  64793 ++
 .../ZombieMoCap/Pinata_ArmSwingAttack.anim.meta    |      8 +
 .../Animations/ZombieMoCap/Pinata_ClimbWindow.anim | 324533 +++++++++
 .../ZombieMoCap/Pinata_ClimbWindow.anim.meta       |      8 +
 .../ZombieMoCap/Pinata_CrawlTwoLegs.anim           | 220403 ++++++
 .../ZombieMoCap/Pinata_CrawlTwoLegs.anim.meta      |      8 +
 .../ZombieMoCap/Pinata_DeathCollapse.anim          |  95213 +++
 .../ZombieMoCap/Pinata_DeathCollapse.anim.meta     |      8 +
 .../Art/Animations/ZombieMoCap/Pinata_Explode.anim | 113933 +++
 .../ZombieMoCap/Pinata_Explode.anim.meta           |      8 +
 .../Animations/ZombieMoCap/Pinata_HitReact.anim    | 247313 +++++++
 .../ZombieMoCap/Pinata_HitReact.anim.meta          |      8 +
 .../Art/Animations/ZombieMoCap/Pinata_Idle.anim    | 666173 ++++++++++++++++++
 .../Animations/ZombieMoCap/Pinata_Idle.anim.meta   |      8 +
 .../Animations/ZombieMoCap/Pinata_LimpOneLeg.anim  | 288263 ++++++++
 .../ZombieMoCap/Pinata_LimpOneLeg.anim.meta        |      8 +
 .../Art/Animations/ZombieMoCap/Pinata_Run.anim     | 132653 ++++
 .../Animations/ZombieMoCap/Pinata_Run.anim.meta    |      8 +
 .../Art/Animations/ZombieMoCap/Pinata_Walk.anim    | 150203 ++++
 .../Animations/ZombieMoCap/Pinata_Walk.anim.meta   |      8 +
 .../Animations/ZombieMoCap/Squirts_BiteAttack.anim |  85853 +++
 .../ZombieMoCap/Squirts_BiteAttack.anim.meta       |      8 +
 .../ZombieMoCap/Squirts_ClimbWindow.anim           | 324533 +++++++++
 .../ZombieMoCap/Squirts_ClimbWindow.anim.meta      |      8 +
 .../ZombieMoCap/Squirts_CrawlTwoLegs.anim          | 220403 ++++++
 .../ZombieMoCap/Squirts_CrawlTwoLegs.anim.meta     |      8 +
 .../ZombieMoCap/Squirts_DeathCollapse.anim         |  84683 +++
 .../ZombieMoCap/Squirts_DeathCollapse.anim.meta    |      8 +
 .../Animations/ZombieMoCap/Squirts_FaceGrab.anim   | 209873 ++++++
 .../ZombieMoCap/Squirts_FaceGrab.anim.meta         |      8 +
 .../ZombieMoCap/Squirts_FaceGrabBite.anim          |  47243 ++
 .../ZombieMoCap/Squirts_FaceGrabBite.anim.meta     |      8 +
 .../Animations/ZombieMoCap/Squirts_HitReact.anim   | 266033 +++++++
 .../ZombieMoCap/Squirts_HitReact.anim.meta         |      8 +
 .../Art/Animations/ZombieMoCap/Squirts_Idle.anim   | 483653 +++++++++++++
 .../Animations/ZombieMoCap/Squirts_Idle.anim.meta  |      8 +
 .../Animations/ZombieMoCap/Squirts_LimpOneLeg.anim |  81173 +++
 .../ZombieMoCap/Squirts_LimpOneLeg.anim.meta       |      8 +
 .../Art/Animations/ZombieMoCap/Squirts_Run.anim    |  81173 +++
 .../Animations/ZombieMoCap/Squirts_Run.anim.meta   |      8 +
 .../Art/Animations/ZombieMoCap/Squirts_Scurry.anim |  39053 +
 .../ZombieMoCap/Squirts_Scurry.anim.meta           |      8 +
 .../Art/Animations/ZombieMoCap/Squirts_Walk.anim   | 168923 +++++
 .../Animations/ZombieMoCap/Squirts_Walk.anim.meta  |      8 +
 .../ZombieMoCap/Tracksuit_ArmSwingAttack.anim      |  81173 +++
 .../ZombieMoCap/Tracksuit_ArmSwingAttack.anim.meta |      8 +
 .../ZombieMoCap/Tracksuit_BiteAttack.anim          | 120953 ++++
 .../ZombieMoCap/Tracksuit_BiteAttack.anim.meta     |      8 +
 .../ZombieMoCap/Tracksuit_ClimbWindow.anim         |  32033 +
 .../ZombieMoCap/Tracksuit_ClimbWindow.anim.meta    |      8 +
 .../ZombieMoCap/Tracksuit_CrawlTwoLegs.anim        | 220403 ++++++
 .../ZombieMoCap/Tracksuit_CrawlTwoLegs.anim.meta   |      8 +
 .../ZombieMoCap/Tracksuit_DeathCollapse.anim       |  71813 ++
 .../ZombieMoCap/Tracksuit_DeathCollapse.anim.meta  |      8 +
 .../Animations/ZombieMoCap/Tracksuit_HitReact.anim | 202853 ++++++
 .../ZombieMoCap/Tracksuit_HitReact.anim.meta       |      8 +
 .../Art/Animations/ZombieMoCap/Tracksuit_Idle.anim | 483653 +++++++++++++
 .../ZombieMoCap/Tracksuit_Idle.anim.meta           |      8 +
 .../ZombieMoCap/Tracksuit_LimpOneLeg.anim          | 138503 ++++
 .../ZombieMoCap/Tracksuit_LimpOneLeg.anim.meta     |      8 +
 .../Art/Animations/ZombieMoCap/Tracksuit_Run.anim  |  70643 ++
 .../Animations/ZombieMoCap/Tracksuit_Run.anim.meta |      8 +
 .../Animations/ZombieMoCap/Tracksuit_Scream.anim   |  53093 ++
 .../ZombieMoCap/Tracksuit_Scream.anim.meta         |      8 +
 .../Art/Animations/ZombieMoCap/Tracksuit_Walk.anim | 161903 +++++
 .../ZombieMoCap/Tracksuit_Walk.anim.meta           |      8 +
 .../ZombieMoCap/Watercooler_ArmSwingAttack.anim    |  63623 ++
 .../Watercooler_ArmSwingAttack.anim.meta           |      8 +
 .../ZombieMoCap/Watercooler_BiteAttack.anim        | 228593 ++++++
 .../ZombieMoCap/Watercooler_BiteAttack.anim.meta   |      8 +
 .../ZombieMoCap/Watercooler_ClimbWindow.anim       | 273053 +++++++
 .../ZombieMoCap/Watercooler_ClimbWindow.anim.meta  |      8 +
 .../ZombieMoCap/Watercooler_CrawlTwoLegs.anim      | 321023 +++++++++
 .../ZombieMoCap/Watercooler_CrawlTwoLegs.anim.meta |      8 +
 .../ZombieMoCap/Watercooler_DeathCollapse.anim     | 101063 +++
 .../Watercooler_DeathCollapse.anim.meta            |      8 +
 .../ZombieMoCap/Watercooler_HitReact.anim          | 195833 +++++
 .../ZombieMoCap/Watercooler_HitReact.anim.meta     |      8 +
 .../Animations/ZombieMoCap/Watercooler_Idle.anim   | 442703 ++++++++++++
 .../ZombieMoCap/Watercooler_Idle.anim.meta         |      8 +
 .../ZombieMoCap/Watercooler_LimpOneLeg.anim        | 288263 ++++++++
 .../ZombieMoCap/Watercooler_LimpOneLeg.anim.meta   |      8 +
 .../Animations/ZombieMoCap/Watercooler_Run.anim    |  96383 +++
 .../ZombieMoCap/Watercooler_Run.anim.meta          |      8 +
 .../Animations/ZombieMoCap/Watercooler_Walk.anim   | 161903 +++++
 .../ZombieMoCap/Watercooler_Walk.anim.meta         |      8 +
 .../_Project/Editor/MainGameplaySceneBuilder.cs    |     33 +-
 .../StylizedZombiePrefabRebuilder.HunyuanAudit.cs  |     24 +-
 ...lizedZombiePrefabRebuilder.HunyuanAudit.cs.meta |      2 +
 ...zedZombiePrefabRebuilder.ZombieMoCapAndLobby.cs |    798 +
 ...mbiePrefabRebuilder.ZombieMoCapAndLobby.cs.meta |      2 +
 .../Editor/StylizedZombiePrefabRebuilder.cs        |     36 +-
 unity/Assets/_Project/Prefabs/Zombies/Lobby.meta   |      8 +
 .../Zombies/Lobby/LobbyWanderer_Pinata.prefab      |   1209 +
 .../Zombies/Lobby/LobbyWanderer_Pinata.prefab.meta |      7 +
 .../Zombies/Lobby/LobbyWanderer_Squirts.prefab     |   1209 +
 .../Lobby/LobbyWanderer_Squirts.prefab.meta        |      7 +
 .../Zombies/Lobby/LobbyWanderer_Watercooler.prefab |   1209 +
 .../Lobby/LobbyWanderer_Watercooler.prefab.meta    |      7 +
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  |     23 +-
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |     20 +-
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |     24 +-
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |     22 +-
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |     19 +-
 unity/Assets/_Project/Scenes/MainGameplay.unity    |  18868 +-
 .../Scripts/AI/LobbyExteriorZombieWanderer.cs      |     14 +-
 .../_Project/Scripts/AI/ZombieBreachAndLimbAI.cs   |     20 +-
 .../Scripts/AI/ZombiePhysicalHitController.cs      |      3 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |    149 +-
 unity/ProjectSettings/ProjectSettings.asset        |      4 +-
 145 files changed, 11694601 insertions(+), 9704 deletions(-)
```

### `10563b5` -- BL-288 polish: fix Squirts brow/nostril bake alignment, fix Brutee green nose & hard-hat brim isolation, add 3D purple eyelids to Brutee Glam
- **Commit SHA:** `10563b57816dbbfa93d74c7aacdacb762020f021`
- **Timestamp:** `2026-12-31T16:04:51-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |  553 ++++++++--
 .../StylizedZombies/Props/bl288_eye_sockets.json   |    2 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    2 +-
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    2 +-
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    2 +-
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    2 +-
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    2 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    2 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    4 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_albedo.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_normal.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_normal.png |    4 +-
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_tracksuit_normal.png               |    4 +-
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    4 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1062 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  916 ++++++++---------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  872 ++++++++--------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |  998 +++++++++---------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  910 ++++++++---------
 34 files changed, 2901 insertions(+), 2508 deletions(-)
```

### `b4dbcd8` -- BL-288 polish: add Brutee Glam purple eyeshadow & eyeliner, fix Squirts chin UV tear, enlarge Tracksuit mouth & eyes
- **Commit SHA:** `b4dbcd8461c911318b0a6481178c446322ffab81`
- **Timestamp:** `2026-12-31T15:50:01-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |  266 +++-
 .../StylizedZombies/Props/bl288_eye_sockets.json   |   16 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    2 +-
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    2 +-
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    2 +-
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    4 +-
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    2 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    2 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    4 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    4 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    2 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_normal.png |    4 +-
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_tracksuit_normal.png               |    4 +-
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    4 +-
 .../tex_hunyuan_zombie_eyes_atlas.png              |    4 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1488 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  872 ++++++------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab | 1068 +++++++-------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1156 +++++++--------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  936 ++++++------
 33 files changed, 3023 insertions(+), 2871 deletions(-)
```

### `97ac947` -- BL-288 polish: disable cel shading game-wide, raise Brutee Glam eyes, rebuild Tracksuit mouth, add Watercooler 3D eyelids & bloodshot sclera, fix Pinata eye clipping
- **Commit SHA:** `97ac947e3ec1f2bfb87fd3d89d24b2029b57bce3`
- **Timestamp:** `2026-12-31T15:34:56-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |  629 +++++++--
 docs/MASTER_GDD.md                                 |    2 +-
 .../StylizedZombies/Props/bl288_eye_sockets.json   |   40 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    2 +-
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    2 +-
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    2 +-
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    2 +-
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    2 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    4 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    4 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_albedo.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_normal.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_normal.png |    4 +-
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_tracksuit_normal.png               |    4 +-
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    4 +-
 .../tex_hunyuan_zombie_eyes_atlas.png              |    4 +-
 .../StylizedZombiePrefabRebuilder.HunyuanAudit.cs  |  865 +++++++++++++
 .../Editor/StylizedZombiePrefabRebuilder.cs        |    6 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1358 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  |  958 +++++++-------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  946 +++++++-------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1260 +++++++++---------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  972 +++++++-------
 .../Scripts/Core/AccessibilitySettingsManager.cs   |   24 +-
 .../_Project/Scripts/Gameplay/LobbyHubManager.cs   |    6 +-
 .../Assets/_Project/Shaders/ComicHorrorToon.shader |   19 +-
 41 files changed, 4233 insertions(+), 2954 deletions(-)
```

### `6636793` -- BL-288 polish v2: enlarged toon eyes, raised Brutee Glam eyes, balanced Pinata & Watercooler halo cleanup
- **Commit SHA:** `663679371aa11bc2157745e8644c3ae2b5538de5`
- **Timestamp:** `2026-12-31T15:15:52-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |  254 ++--
 .../StylizedZombies/Props/bl288_eye_sockets.json   |   60 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    4 +-
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    4 +-
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    4 +-
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    4 +-
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    4 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    4 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_albedo.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_normal.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_normal.png |    4 +-
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_tracksuit_normal.png               |    4 +-
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    4 +-
 .../tex_hunyuan_zombie_eyes_atlas.png              |    4 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1304 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 1024 +++++++--------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  814 ++++++------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1014 +++++++--------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  944 +++++++-------
 35 files changed, 2818 insertions(+), 2708 deletions(-)
```

### `c5ddf02` -- BL-288 polish: skin-matched eye sockets, Pinata eye alignment & 1:1 Brutee Glam head scale
- **Commit SHA:** `c5ddf02b7805d0f554c121cdfbd31c4b39ab2cf4`
- **Timestamp:** `2026-12-31T15:05:42-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        |  156 +--
 .../StylizedZombies/Props/bl288_eye_sockets.json   |   36 +-
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    4 +-
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    2 +-
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    2 +-
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    2 +-
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    4 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    2 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    4 +-
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    4 +-
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_albedo.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_normal.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    4 +-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1090 ++++++++++----------
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 1032 +++++++++---------
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab | 1072 +++++++++----------
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        | 1030 +++++++++---------
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      | 1062 +++++++++----------
 32 files changed, 2792 insertions(+), 2778 deletions(-)
```

### `559d71d` -- BL-288: Fix Brutee zero-overlap collar split, carve 3D tracking eyes & bake 1K normal maps
- **Commit SHA:** `559d71d4a781457a3529033798ff24a057ec308f`
- **Timestamp:** `2026-12-31T14:56:07-05:00`
- **Author:** `dyip16`
- **Diff Stat (`git diff-tree --stat`):**
```text
 .../build_hunyuan_humanoid_zombies_bl288.py        | 3461 ++++++++++++++++++++
 docs/MASTER_GDD.md                                 |    1 +
 docs/project-state.json                            |   14 +-
 .../StylizedZombies/Mat_Stylized_Brutee.mat        |    4 +-
 .../StylizedZombies/Mat_Stylized_Brutee_Glam.mat   |    4 +-
 .../Mat_Stylized_Brutee_HardHat.mat                |    4 +-
 .../StylizedZombies/Mat_Stylized_Pinata.mat        |    4 +-
 .../StylizedZombies/Mat_Stylized_Squirts.mat       |    4 +-
 .../StylizedZombies/Mat_Stylized_Tracksuit.mat     |    4 +-
 .../StylizedZombies/Mat_Stylized_Watercooler.mat   |    4 +-
 .../StylizedZombies/Mat_Stylized_ZombieEyes.mat    |   95 +
 .../Mat_Stylized_ZombieEyes.mat.meta               |    8 +
 .../StylizedZombies/Mat_Stylized_ZombieProps.mat   |    4 +-
 .../StylizedZombies/Props/bl288_eye_sockets.json   |   83 +
 .../Props/bl288_eye_sockets.json.meta              |    7 +
 .../StylizedZombies/Props/prop_brutee_hardhat.fbx  |    4 +-
 .../Props/prop_brutee_head_helmeted.fbx            |    4 +-
 .../Props/prop_brutee_head_unhelmeted.fbx          |    4 +-
 .../StylizedZombies/Props/prop_eye_brutee_glam.fbx |    3 +
 .../Props/prop_eye_brutee_glam.fbx.meta            |  111 +
 .../StylizedZombies/Props/prop_eye_pinata.fbx      |    3 +
 .../StylizedZombies/Props/prop_eye_pinata.fbx.meta |  111 +
 .../StylizedZombies/Props/prop_eye_squirts.fbx     |    3 +
 .../Props/prop_eye_squirts.fbx.meta                |  111 +
 .../StylizedZombies/Props/prop_eye_tracksuit.fbx   |    3 +
 .../Props/prop_eye_tracksuit.fbx.meta              |  111 +
 .../StylizedZombies/Props/prop_eye_watercooler.fbx |    3 +
 .../Props/prop_eye_watercooler.fbx.meta            |  111 +
 .../Models/StylizedZombies/zom_hunyuan_brutee.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_pinata.fbx  |    4 +-
 .../Models/StylizedZombies/zom_hunyuan_squirts.fbx |    4 +-
 .../StylizedZombies/zom_hunyuan_tracksuit.fbx      |    4 +-
 .../StylizedZombies/zom_hunyuan_watercooler.fbx    |    4 +-
 .../tex_hunyuan_brutee_glam_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_glam_normal.png             |    3 +
 .../tex_hunyuan_brutee_glam_normal.png.meta        |  130 +
 .../tex_hunyuan_brutee_hardhat_albedo.png          |    4 +-
 .../tex_hunyuan_brutee_hardhat_normal.png          |    3 +
 .../tex_hunyuan_brutee_hardhat_normal.png.meta     |  130 +
 .../tex_hunyuan_brutee_helm_albedo.png             |    4 +-
 .../tex_hunyuan_brutee_helm_normal.png             |    3 +
 .../tex_hunyuan_brutee_helm_normal.png.meta        |  130 +
 .../StylizedZombies/tex_hunyuan_pinata_albedo.png  |    4 +-
 .../StylizedZombies/tex_hunyuan_pinata_normal.png  |    3 +
 .../tex_hunyuan_pinata_normal.png.meta             |  130 +
 .../StylizedZombies/tex_hunyuan_squirts_albedo.png |    4 +-
 .../StylizedZombies/tex_hunyuan_squirts_normal.png |    3 +
 .../tex_hunyuan_squirts_normal.png.meta            |  130 +
 .../tex_hunyuan_tracksuit_albedo.png               |    4 +-
 .../tex_hunyuan_tracksuit_normal.png               |    3 +
 .../tex_hunyuan_tracksuit_normal.png.meta          |  130 +
 .../tex_hunyuan_watercooler_albedo.png             |    4 +-
 .../tex_hunyuan_watercooler_normal.png             |    3 +
 .../tex_hunyuan_watercooler_normal.png.meta        |  130 +
 .../tex_hunyuan_zombie_eyes_atlas.png              |    3 +
 .../tex_hunyuan_zombie_eyes_atlas.png.meta         |  130 +
 .../MT122VfxAndBruteeHelmetQAVerification.cs       |   31 +-
 .../Editor/StylizedZombiePrefabRebuilder.cs        |  442 ++-
 .../_Project/Prefabs/Zombies/Zombie_Brutee.prefab  | 1256 ++++---
 .../_Project/Prefabs/Zombies/Zombie_Pinata.prefab  | 1064 +++---
 .../_Project/Prefabs/Zombies/Zombie_Squirts.prefab |  886 +++--
 .../Prefabs/Zombies/Zombie_Tracksuit.prefab        |  856 +++--
 .../Prefabs/Zombies/Zombie_Watercooler.prefab      |  996 +++---
 .../_Project/Scripts/AI/ZombieEyeGazeTracker.cs    |  164 +-
 64 files changed, 8857 insertions(+), 2233 deletions(-)
```

