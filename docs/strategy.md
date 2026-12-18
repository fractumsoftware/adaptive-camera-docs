# Adaptive Camera: Strategy (UE 5.8 and 5.9)

**Fab Title:** `Adaptive Camera: Strategy - Complete Camera System for Strategy Games`  
**Author:** Fractum Software  
**Support:** `fractumsoftware@gmail.com`  
**Target Engine:** Unreal Engine 5.8 and 5.9  
**Target Platforms:** Windows (`Win64`) and Linux Unreal Engine builds (Editor and packaged desktop builds, SM5 and SM6 renderers, non-VR, SDR output, with automatic 2D marker fallback under Forward MSAA)

Blueprint-ready aerial strategy camera modifier and plug-and-play `AAdaptiveCameraStrategyPawn` supporting perspective and orthographic projections, 3D ground-pivot spherical orbit and tilt, 1:1 ground-grab map panning, exponential diagonal zoom-to-cursor, world XY map bounds, zoom-to-pitch curve, non-invasive overlay mode, altitude-coupled tilt-shift DOF, runtime overrides, accessibility scaling, 6-mode Blueprint-customizable 3D world-space `SceneDepth` tactical scan and gameplay markers with up to 4 concurrent world markers (`TacticalScan`, `UnitSelection`, `AttackOrder`, `DefenseOrder`, `MoveOrder`, `ConstructOrder`), customizable luminous directional edge alerts with built-in symbols or custom textures, distance- and altitude-attenuated explosion shocks, low-altitude battlefield proximity rumble, and a single post-tonemap HLSL shader pass for **real-time strategy, city-building, 4X, and isometric games** in **Unreal Engine 5.8 and 5.9**.

---

## 1. Architecture and Modules

**Adaptive Camera: Strategy** (`Plugins/AdaptiveCamera_Strategy/`) is a standalone C++ plugin with zero external plugin or game-module dependencies. It can be installed on its own or alongside the other plugins in the **Adaptive Camera** suite in the same project.

- **Public Symbol Prefix:** `AAdaptiveCameraStrategy*`, `UAdaptiveCameraStrategy*`, `FAdaptiveCameraStrategy*`, and `EAdaptiveCameraStrategy*`; primary asset type `AdaptiveCameraStrategyProfile`.
- **Feature Scope:**
  1. **3D Ground-Pivot Navigation, Orthographic Projection, Map Bounds, and Plug-and-Play `AAdaptiveCameraStrategyPawn`:** 360-degree yaw orbit and floor-to-horizon pitch tilt (`[-88, +10] deg`) around a 3D ground focus pivot (`bOrbitAroundGroundPivot`) with terrain-aware elevation sampling, floor clearance protection (`MinCameraFloorClearanceCm`, default `95.0 cm`), world XY play-area clamping (`bEnableMapBounds`, `MapBoundsMinXY`, `MapBoundsMaxXY`), 1:1 ground-grab map panning (`BeginCursorGrabPan`, `EndCursorGrabPan`) with release glide inertia, perspective and orthographic projection modes (`bEnableOrthographicProjection`, `MinOrthoWidthCm`, `MaxOrthoWidthCm`, `SetOrthographicProjectionOverride`), exponential altitude and orthographic zoom (`bUseExponentialZoom`), **Zoom-to-Cursor** (`bEnableZoomToCursor`, `AddZoomDeltaAtCursor`, `AddZoomDeltaAtWorldPoint`) keeping hovered landmarks aligned across perspective and orthographic views, configurable `CursorTraceChannel` (default `ECC_Visibility`), non-invasive overlay mode (`bDriveAltitudeAndPitch = false`), owning pawn XY synchronization (`bSyncOwningPawnXY`), optional vertical hover, and a ready-to-use `AAdaptiveCameraStrategyPawn` delivering WASD/Arrow/Edge-Scroll pan, MMB grab-pan (optional LMB grab-pan via `bAllowLeftMouseGrabPan`), cursor wheel zoom, RMB/Q-E/R-F orbit and tilt, and optional click-to-place world markers (`bEnableClickWorldMarker`) using non-consuming low-priority direct input (`Priority = -1000000`) that yields to higher-priority `PlayerController`/`EnhancedInput` bindings and visible non-viewport UI widgets.
  2. **Zoom-to-Pitch Curve and Altitude-Coupled tilt-shift DOF:** Strategic altitude zoom (`300` - `95000 cm` across built-in presets, configurable up to `120000 cm`), near/far pitch and FOV interpolation, optional `UCurveFloat`, altitude-coupled physical aperture (`NearAltitudeFStop`, `FarAltitudeFStop`), ground autofocus trace, and optional screen-space diorama focus band.
  3. **6-Mode Blueprint-Customizable 3D World-Space `SceneDepth` Markers (Up to 4 Concurrent):** Reconstructs `SceneDepthTexture` in world space with LWC support inside the single post-tonemap RDG pass so up to **4 simultaneous world markers** conform to terrain, buildings, and units across perspective and orthographic views:
     - `TacticalScan`: Expanding radial 3D wave (`ScanWorldMaxRadiusCm`), coordinate grid (`WorldGridCellSizeCm`), wall-climbing elevation contours (`ScanFacadeProjection`), and selectable scan styles (`HolographicGrid`, `SonarPulse`, `TacticalContours`) with adjustable luminous glow (`ScanGlowIntensity`).
     - `UnitSelection`: World-anchored selection/regroup ring with 4 inward directional arrows (`UnitSelectionColor`).
     - `AttackOrder`: High-contrast red crosshair marker with diagonal strike ticks (`AttackOrderColor`).
     - `DefenseOrder`: Upright SDF shield emblem inside dual hexagonal/circular bastion rings (`DefenseOrderColor`).
     - `MoveOrder`: Waypoint beacon rings with central directional chevron (`MoveOrderColor`).
     - `ConstructOrder`: Architectural square building plot with corner brackets and interior foundation sub-grid (`ConstructOrderColor`).
     - Trigger any marker with per-command customization (`FAdaptiveCameraStrategyWorldMarkerConfig`: `VisualStyle`, `GameplayActionTag`, `CustomColor`, `WorldRadiusCm`, `DurationSeconds`, `bShowEmblemIcon`) via `TriggerWorldMarker` or `TriggerWorldMarkerAtCursor`, broadcasting `OnWorldMarkerTriggered` (`GameplayActionTag`, `VisualStyle`, `WorldLocation`, `SurfaceNormal`, `HitActor`) directly to Blueprint gameplay mechanics.
  4. **Customizable Luminous Off-Screen Directional Map Alerts (4 Concurrent Channels):** Supports profile-colored (`TriggerMapAlert`), custom-colored (`TriggerMapAlertWithColor`), urgency-styled (`TriggerMapAlertStyled`), and per-alert configured (`TriggerMapAlertCustom` with `FAdaptiveCameraStrategyMapAlertConfig`) off-screen screen-edge alerts (`bDirectionalMapAlertEdge`, up to 4 concurrent channels) with selectable visual styles (`LuminousBadge`, `LuminousEdgeGlow`, `MinimalTacticalBar`), 7 built-in procedural symbols (`Exclamation`, `WarningTriangle`, `Fire`, `Question`, `Explosion`, `CrossedSwords`, `Shield`) or a custom texture (`CustomMapAlertIconTexture`), contained edge glow spread (`MapAlertGlowSpread`), badge scale (`MapAlertBadgeScale`), HUD safe margin (`MapAlertSafeMargin`), and automatic fade once framed.
  5. **Distance- and Altitude-Attenuated Explosion Shocks and Combat Proximity Rumble:** **Trigger Explosion Shock** (C++: `TriggerArtilleryShock`) scales impulse by 3D distance and camera altitude; `UAdaptiveCameraStrategyCombatZoneComponent` and `RegisterOrUpdateCombatZone` drive low-altitude battlefield micro-vibrations and broadcast `OnCombatProximityIntensityChanged` for audio mixing.
- **`MasterIntensity` Scaling:** Every profile asset exposes `MasterIntensity` (default `0.65`) and every feature struct exposes `MasterIntensity` (`[0.0 .. 1.0]`, default `1.0`).
- **Module Breakdown (`AdaptiveCamera_Strategy.uplugin`):**

| Module | Type | `LoadingPhase` | `PlatformAllowList` | Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **`AdaptiveCameraStrategy`** | `Runtime` | `PostConfigInit` | `Win64`, `Linux` | Mounts `/Plugin/AdaptiveCamera_Strategy` (`Shaders/AdaptiveCameraStrategyFX.usf`), registers `r.AdaptiveCameraStrategy.Enable` and `r.AdaptiveCameraStrategy.Debug` CVars, manages `FAdaptiveCameraStrategyViewExtension`, and provides runtime classes (`AAdaptiveCameraStrategyPawn`, `UAdaptiveCameraStrategyProfileDataAsset`, `UAdaptiveCameraStrategyCameraModifier`, `UAdaptiveCameraStrategyComponent`, `UAdaptiveCameraStrategyCombatZoneComponent`, `UAdaptiveCameraStrategyAnimNotify`, and `FAdaptiveCameraStrategy*` structs). Zero editor UI dependencies. |
| **`AdaptiveCameraStrategyEditor`** | `Editor` | `PostEngineInit` | `Win64`, `Linux` | Registers `FAdaptiveCameraStrategyEditorStyle` (`Resources/Icon128.png`, `Resources/IconToolbar.svg`), the dockable Studio panel (`AdaptiveCameraStrategyStudioTab`) via `FGlobalTabmanager`, and the Play toolbar button (`AdaptiveCameraStrategyStudioToolbarButton` under `AdaptiveCameraStrategyToolbar`), supporting **4 feature rack tabs** (`Pan and Zoom`, `Shock and Rumble`, `Post-Process`, `Accessibility`), top profile/preset bar, Live Preview, A/B Split Compare, Save as DataAsset (under `/Game/`), Revert Viewport, and Live PIE Testing. |

---

## 2. Installation and Integration

### Integration Tiers (Automatic vs. Blueprint)
- **Automatic (Zero Blueprint Wiring):** With `AAdaptiveCameraStrategyPawn` (`bAllowZeroBoilerplateDirectInput = true`), `WASD`/Arrow/Edge-Scroll panning, `MMB` 1:1 ground grab-pan, `Mouse Wheel` zoom-to-cursor, `RMB` / `Q`/`E` / `R`/`F` orbit and tilt, terrain floor clearance, altitude-coupled tilt-shift DOF, Sequencer/external camera bypass, and pause freeze run automatically. Attaching `UAdaptiveCameraStrategyCombatZoneComponent` to battle actors also drives proximity rumble automatically.
- **Blueprint / AnimNotify Driven:** Programmatic pan/zoom/orbit (`AddZoomDeltaAtCursor`, `BeginCursorGrabPan`, `FocusMapLocation`, `StepCardinalYaw`), 3D world markers and scans (`TriggerWorldMarker`, `TriggerWorldMarkerAtCursor`, `TriggerTacticalScanAtCursor`, `SetActiveWorldMarkerMode`, `CycleActiveWorldMarkerMode`), directional map alerts (`TriggerMapAlert*`), explosion shocks (`TriggerArtilleryShock`), combat zones (`RegisterOrUpdateCombatZone`, `SetAmbientCombatIntensity`), orthographic/bounds overrides, and comfort toggles.
- **Material Setup:** None required.

### Step 1 - Enable the Plugin and Choose Plug-and-Play Pawn or Component
1. Copy `AdaptiveCamera_Strategy/` into `<PathToProject>/Plugins/` and enable it under **Edit -> Plugins -> Camera -> Adaptive Camera: Strategy**.
2. **Fastest Drop-In (`AAdaptiveCameraStrategyPawn`):** Set your GameMode's `DefaultPawnClass` to `AAdaptiveCameraStrategyPawn` (or a Blueprint subclass) and assign `StrategyCameraComponent->DefaultProfile`.
   - **Active by default (`bAllowZeroBoilerplateDirectInput = true`):** `WASD` / `Arrow Keys` / `Viewport Edge-Scroll` = Pan (`bEnableWASDPan`, `bEnableEdgeScroll`); `MMB Drag` = 1:1 ground grab-pan (`bEnableCursorGrabPan`); `Mouse Wheel` = Zoom-to-Cursor (`bEnableMouseWheelZoom`); `RMB Drag` or `Q`/`E` (yaw) / `R`/`F` (pitch) = 360-degree orbital yaw and pitch tilt (`bEnableRightMouseOrbitAndTilt`, `bEnableKeyboardOrbitAndTilt`).
   - **Disabled by default (opt-in booleans on `AAdaptiveCameraStrategyPawn`):** `LMB Drag` grab-pan requires `bAllowLeftMouseGrabPan = true` (default `false` to preserve unit selection); `LMB Short Click` 3D world marker placement requires `bEnableClickWorldMarker = true` (default `false`); no `G` key binding exists on `AAdaptiveCameraStrategyPawn`.
   - Direct input binds at `Priority = -1000000` with `bConsumeDirectInput = false` and checks `IsPointerOverUI()` / `IsCursorBlockedByNonViewportUI()` so higher-priority `PlayerController`/`EnhancedInput` bindings and interactive UI widgets take precedence; disable `bAllowZeroBoilerplateDirectInput` when binding custom Enhanced Input actions exclusively.
3. **Existing Pawn / Controller Setup (and Overlay Mode):** Alternatively, open your own strategy or city-building `APawn` or `APlayerController`, click **Add Component**, and add **Adaptive Camera: Strategy Component** (`UAdaptiveCameraStrategyComponent`). To use **Overlay Mode** (FX, DOF, markers, and alerts on top of your custom camera altitude, pitch, and FOV), open your profile DataAsset in the **standard Unreal DataAsset Editor** (not the Studio panel) and set **`PanZoomSettings -> bDriveAltitudeAndPitch = false`** (or apply it via C++/Snapshot).
4. *(Optional)* Attach **Adaptive Camera: Strategy Combat Zone** (`UAdaptiveCameraStrategyCombatZoneComponent`) to squads, vehicles, or battle actors to drive low-altitude battlefield proximity rumble automatically.

### Step 2 - Select, Customize, or Save a `UAdaptiveCameraStrategyProfileDataAsset`
1. **Included Adaptable Starter Profiles (`Content/Presets/` - 6 data assets):**
   - `/AdaptiveCamera_Strategy/Presets/DA_Strategy_GrandTacticalRTS` (`Balanced Tactical`)
   - `/AdaptiveCamera_Strategy/Presets/DA_Strategy_DioramaTiltShift4X` (`Miniature Diorama`)
   - `/AdaptiveCamera_Strategy/Presets/DA_Strategy_IsometricSquadCommand` (`Isometric Tactics`)
   - `/AdaptiveCamera_Strategy/Presets/DA_Strategy_CityBuilderMacro` (`Free Camera`)
   - `/AdaptiveCamera_Strategy/Presets/DA_Strategy_GrandMapOverview` (`Realistic Aerial`)
   - `/AdaptiveCamera_Strategy/Presets/DA_Strategy_HeavySiegeBattlefield` (`Siege Battlefield`)
   All 6 starter profiles serve as customizable baselines that can be tuned or duplicated for any strategy, tactics, 4X, or urban planning scale.
2. **Studio panel (`AdaptiveCameraStrategyStudioTab`):** Open from **Tools -> Adaptive Camera: Strategy** or the Level Editor Play toolbar to load any of the 6 starter profiles from the 3x2 **Apply Base Preset** selector in the top profile bar, tune parameters across **4 feature rack tabs** (**Pan and Zoom**, **Shock and Rumble**, **Post-Process**, **Accessibility**), inspect **Live Preview** and **A/B Split Compare**, save new Data Assets under `/Game/`, apply/revert viewport previews (`Ctrl+Z`), or test 3D shader modes, map alerts, explosion shocks, and **`Step 90 deg Yaw`** in **Live PIE Tester**.
   - **Studio Panel vs. Standard Unreal DataAsset Editor:** Technical setup, overlay-mode, trace-channel, and per-mode enable fields hidden from the Studio rack remain editable directly in the standard **Unreal DataAsset Editor** (`UAdaptiveCameraStrategyProfileDataAsset`) and C++:
     - `PanZoomSettings`: `MasterIntensity`, `bDriveAltitudeAndPitch` *(set `false` for Overlay Mode)*, `bUseTerrainElevationReference`, `GroundReferenceZ`, `bSyncOwningPawnXY`, `MinCameraFloorClearanceCm`, `CursorTraceChannel`, `PanMomentumTiltIntensity`, `PanTiltMaxReferenceSpeed`, `ZoomToPitchCurve`.
     - `TiltShiftDOFSettings`: `DiaphragmBladeCount`, `SensorWidthMM`, `DefaultGroundFocusDistance`, `MinFocusDistance`.
     - `TacticalScanSettings`: `bEnableTacticalScanMode`, `bEnableUnitSelectionMode`, `bEnableAttackOrderMode`, `bEnableDefenseOrderMode`, `bEnableMoveOrderMode`, `bEnableConstructOrderMode`, `bUseWorldSpace3DScan`, `GridCellDensity`, `MapAlertBorderIntensity`.

### Step 3 - Connect Blueprint Events, Runtime Overrides, and Animation Notifies

| Blueprint / C++ Function | Signature and Defaults | Gameplay Usage |
| :--- | :--- | :--- |
| **`BeginCursorGrabPan`** / **`EndCursorGrabPan`** | `None -> bool` / `(bool bPreserveMomentumInertia = true)` | Starts/releases 1:1 ray-plane ground-grab map panning anchored beneath the mouse cursor with smooth release glide inertia. |
| **`AddZoomDeltaAtCursor`** | `(float ZoomDelta)` | Zooms diagonally toward/away from the 3D world point currently under the mouse cursor (`bEnableZoomToCursor`), falling back to `AddZoomDelta` if no cursor ray is available. |
| **`AddZoomDeltaAtWorldPoint`** | `(float ZoomDelta, const FVector& AnchorWorldLocation, FVector2D NormalizedCursorUV = FVector2D(-1.0, -1.0), float AspectRatioOverride = 0.0f)` | Zooms while solving closed-form ground-pivot compensation so `AnchorWorldLocation` remains locked at its screen projection. |
| **`SetTargetZoomAlpha`** / **`AddZoomDelta`** | `(float ZoomAlpha01)` / `(float ZoomDelta)` | Sets or increments normalized target altitude `[0..1]` (`0 = MinZoomAltitudeCm`, `1 = MaxZoomAltitudeCm`) and fires `OnZoomAltitudeChanged`. |
| **`SetPanVelocityInput`** / **`AddOrbitalYawInput`** | `(const FVector& WorldPanVelocity)` / `(float DeltaYawDegrees)` | Drives damped horizontal pan inertia/momentum tilt and smoothed 360-degree yaw orbit around the 3D ground pivot. |
| **`AddOrbitalPitchInput`** / **`SetOrbitalPitchTarget`** / **`ResetOrbitalPitch`** | `(float DeltaPitchDegrees)` / `(float TargetAbsolutePitchDegrees)` / `(bool bImmediate = false)` | Drives smoothed floor-to-horizon spherical pitch tilt (`[-88, +10] deg`) around the 3D ground pivot while keeping zoom-to-cursor 1:1 aligned. |
| **`FocusMapLocation`** | `(const FVector& TargetWorldLocation)` | Glides camera ground pivot focus to a 3D world map coordinate (`FocusSnapInterpSpeed`). |
| **`TraceWorldUnderCursor`** | `(FVector& OutWorldLocation, FVector& OutSurfaceNormal, AActor*& OutHitActor, ECollisionChannel TraceChannel = ECC_Visibility) const -> bool` | Traces geometry beneath the cursor (using `PanZoomSettings.CursorTraceChannel` when `TraceChannel` is `ECC_Visibility`) and returns `false` on sky/void misses without fallback plane projection. |
| **`TriggerWorldMarkerAtCursor`** / **`TriggerWorldMarker`** | `(const FAdaptiveCameraStrategyWorldMarkerConfig& MarkerConfig, ...)` | Traces with `PanZoomSettings.CursorTraceChannel`, renders any of the 6 customizable 3D `SceneDepth` markers (including translucent/water surfaces), and broadcasts `OnWorldMarkerTriggered` only on valid surface hits. Aliases `TriggerCustomWorldMarker` / `TriggerCustomWorldMarkerAtCursor` share identical behavior across Component and CameraModifier. |
| **`CycleActiveWorldMarkerMode`** / **`SetActiveWorldMarkerMode`** | `(bool bForward = true)` / `(EAdaptiveCameraStrategyScanMode NewMode)` | Cycles or selects the active default 3D world marker mode at runtime without mutating data assets. |
| **`TriggerTacticalScanAtCursor`** / **`TriggerTacticalScanPulse`** | `(float Intensity = 1.0, float DurationOverride = -1.0)` | Launches an expanding 3D world-space `TacticalScan` wave, reticle, and coordinate grid. |
| **`TriggerWorldShaderMode`** / **`TriggerWorldShaderModeAtCursor`** | `(EAdaptiveCameraStrategyScanMode Mode, ...)` | Launches `TacticalScan`, `UnitSelection`, `AttackOrder`, `DefenseOrder`, `MoveOrder`, or `ConstructOrder` at world or cursor coordinates. |
| **`SetScanModeEnabled`** / **`SetTacticalShaderSystemEnabled`** | `(EAdaptiveCameraStrategyScanMode Mode, bool bEnabled)` / `(bool bEnabled)` | Enables or disables individual or all 6 3D world shader modes at runtime without mutating data assets. |
| **`StepCardinalYaw`** / **`SetCardinalRotationLockOverride`** | `(int32 StepDirection = 1)` / `(bool bLockCardinals)` | Steps yaw by 90 degrees around `CardinalBaseYawDegrees` or switches between 4-cardinal locking and continuous 360-degree rotation without magnet. |
| **`SetManualPitchTiltAllowedOverride`** / **`IsManualPitchTiltAllowed`** | `(bool bAllowManualTilt)` / `None -> bool (const)` | Enables or locks manual pitch tilt relative to the altitude-coupled pitch curve (`bAllowManualPitchTilt`). |
| **`TriggerMapAlert`** / **`TriggerMapAlertWithColor`** / **`TriggerMapAlertStyled`** / **`TriggerMapAlertCustom`** | `(AlertWorldLocation / AlertConfig, ...)` | Triggers contained luminous directional edge alerts (`LuminousBadge`, `LuminousEdgeGlow`, `MinimalTacticalBar`) with customizable symbols (`Exclamation`, `WarningTriangle`, `Fire`, `Question`, `Explosion`, `CrossedSwords`, `Shield`, or `CustomMapAlertIconTexture`), glow spread, badge scale, HUD safe margin, continuous 360-degree projection, and tangential de-clustering (up to 4 concurrent channels). |
| **Trigger Explosion Shock** (`TriggerArtilleryShock`) / **Compute Explosion Shock Attenuation** (`ComputeArtilleryShockAttenuation`) | `(ImpactWorldLocation, Intensity = 1.0)` | Triggers distance- and altitude-attenuated explosion shockwave and additive `SceneFringeIntensity` over scene PostProcessVolume/camera chromatic baseline (**On Explosion Shock Triggered** / `OnArtilleryShockTriggered`). |
| **`RegisterOrUpdateCombatZone`** / **`UnregisterCombatZone`** / **`ClearCombatZones`** / **`SetAmbientCombatIntensity`** | `(FName ZoneId, ...)` / `(float Intensity01)` | Manages battlefield combat zones or sets ambient combat intensity driving low-altitude proximity rumble (`OnCombatProximityIntensityChanged`, `GetCurrentCombatProximityIntensity`). |
| **`SwitchProfile`** / **`ApplyProfileSnapshot`** | `(NewProfile / NewSnapshot, float BlendTime = -1.0)` | Blends between profiles or dynamically modified `FAdaptiveCameraStrategyProfileSnapshot` structs while preserving active runtime overrides. |

- **Runtime Overrides and State Getters (`Category = "Adaptive Camera|Runtime"` / `"Adaptive Camera|Strategy"`):** Matching setters/getters on both Component and CameraModifier (`SetMasterIntensityOverride`, `SetRuntimeMasterIntensityScale`, `SetAccessibilityOverrides`, `SetMotionIntensityScale`, `SetCameraRollScale`, `SetChromaticAberrationScale`, `SetReduceFlashIntensity`, `SetBypassForCineCamera`, `SetBypassForExternalCameraActors`, `SetOrthographicProjectionOverride`, `ClearOrthographicProjectionOverride`, `IsOrthographicProjectionActive`, `GetCurrentOrthoWidthCm`, `SetCardinalRotationLockOverride`, `ClearCardinalRotationLockOverride`, `IsCardinalRotationLocked`, `SetManualPitchTiltAllowedOverride`, `ClearManualPitchTiltAllowedOverride`, `IsManualPitchTiltAllowed`, `SetMapBoundsOverride`, `ClearMapBoundsOverride`, `HasMapBoundsOverride`, `SetZoomAltitudeRangeOverride`, `ClearZoomAltitudeRangeOverride`, `HasZoomAltitudeRangeOverride`, `GetActiveWorldMarkerCount`, `SetGroundReferenceElevation`, `SetActiveWorldMarkerMode`, `CycleActiveWorldMarkerMode`, `SetScanModeEnabled`, `ClearScanModeOverrides`, `SetTacticalShaderSystemEnabled`, `ClearTacticalShaderSystemOverride`, `GetActiveSettings`, `GetCurrentZoomAlpha`, `GetTargetZoomAlpha`, `GetLastGroundAimPoint`).
- **Animation Notify (`UAdaptiveCameraStrategyAnimNotify`):** Supports `TacticalScanPulse`, `UnitSelectionMarker`, `AttackOrderMarker`, `DefenseOrderMarker`, `MoveOrderMarker`, `ConstructOrderMarker`, `MapAlert`, and `ArtilleryShock` (labeled `Explosion Shock` in Editor UI).
- **Shipping, Orthographic, and Asset Manager Notes:**
  - `AdaptiveCameraStrategyFX.usf` targets Unreal Engine desktop SDR post-tonemap output (`r.HDR.EnableHDROutput 0`, SM5 and SM6 renderers, non-VR), automatically bypasses active HDR output views (`FAdaptiveCameraStrategyViewExtension::IsHDROutputActiveForView`), and falls back to camera-projected 2D markers when Forward Shading MSAA (`NumSamples > 1`) is active, with translucent horizontal plane projection for non-depth-writing surfaces and anti-washout compositing on bright snow/sand (`SceneColorRGB > 0.90`).
  - In **orthographic** mode (`bEnableOrthographicProjection = true`), physical `DepthOfFieldFstop` is automatically disabled and only explicit `bEnableTiltShiftEdgeBlur` screen-space edge blur applies (`CameraToViewTarget` uses the resolved ground aim target).
  - `FAdaptiveCameraStrategyModule` registers `AdaptiveCameraStrategyProfile` with `UAssetManager` at initialization (`/AdaptiveCamera_Strategy/Presets`, `Rules=(CookRule=AlwaysCook)`, `bHasBlueprintClasses=False`). To explicitly mirror this in `Config/DefaultGame.ini` under `[/Script/Engine.AssetManagerSettings]`:
    `+PrimaryAssetTypesToScan=(PrimaryAssetType="AdaptiveCameraStrategyProfile",AssetBaseClass="/Script/AdaptiveCameraStrategy.AdaptiveCameraStrategyProfileDataAsset",bHasBlueprintClasses=False,bIsEditorOnly=False,Directories=((Path="/AdaptiveCamera_Strategy/Presets")),Rules=(Priority=-1,ChunkId=-1,bApplyRecursively=True,CookRule=AlwaysCook))`

### Compatibility and Complete Deactivation
- **Temporary Cutscene / External Camera Bypass:** `bBypassForCineCamera = true` (`SetBypassForCineCamera`) and `bBypassForExternalCameraActors = true` (`SetBypassForExternalCameraActors`).
- **Motion-Free / Zero-FX Accessibility:** Call `SetMasterIntensityOverride(0.0f)` or `SetMotionIntensityScale(0.0f)` to preserve manual pan/zoom framing while idling the RDG shader pass.
- **Shader-Only Disable:** Set `r.AdaptiveCameraStrategy.Enable 0`, call `SetTacticalShaderSystemEnabled(false)`, or set `bEnableTacticalShaderPass = false`.
- **Complete Runtime Deactivation:** Call `StrategyComponent->UnregisterComponent()` or `DestroyComponent()` (triggers `CleanupCameraModifier()`), call `GetCameraModifier()->DisableModifier(true)` (and `SetActorTickEnabled(false)` / `bAllowZeroBoilerplateDirectInput = false` on `AAdaptiveCameraStrategyPawn`), or switch `ViewTarget` / `Possess` another Pawn. For multi-plugin setups (such as switching between Shooter 1P and Strategy aerial tactical view), see [Combining Multiple Adaptive Camera Plugins at Runtime](combining-plugins.md).

---

## 3. Adaptable Starter Profiles Summary (6 Built-In data assets)

All 6 starter profiles default to `Profile.MasterIntensity = 0.65` with each category `MasterIntensity = 1.0`.

| Parameter | `Balanced Tactical` | `Miniature Diorama` | `Isometric Tactics` | `Free Camera` | `Realistic Aerial` | `Siege Battlefield` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Projection / `FOV` or `OrthoWidth` | Persp `56 / 51` | Tele `42 / 36` | Ortho `1400 / 19000` | Persp `62 / 58` | Persp `52 / 46` | Persp `64 / 58` |
| `MinZoomAltitudeCm` / `MaxZoomAltitudeCm` | `420` / `28000` | `360` / `20000` | `550` / `14000` | `300` / `38000` | `420` / `34000` | `380` / `30000` |
| `NearZoomPitch` / `FarZoomPitch` (deg) | `-35` / `-66` | `-34` / `-58` | `-35.26` (locked) | `-32` / `-68` (free) | `-26` / `-64` | `-22` / `-54` |
| Yaw / Inertia Mode | `360` damped | `360` smooth | `4` cardinals (`90` deg) | Rigid `1:1` (no inertia) | `360` weighted + bank | `360` combat + bank |
| `PanDamping` / `MomentumTilt` (deg) | `11.2` / `0.68` | `7.8` / `0.45` | `14.0` / `Off` | `Off` (`bRigidNoInertia`) | `3.5` / `2.35` | `6.8` / `1.65` |
| `bEnableAerialHover` (`Amp` / `Drift`) | `false` | `false` | `false` | `false` | `true` (`6.5 cm` / `0.82`) | `false` |
| `DOF` (`Near / Far f-stop`) / Reactive | `true` (`6.3 / 9.0`) | `true` (`2.4 / 2.0`) | `false` | `false` | `true` (`3.2 / 6.3`, `f/2.0`) | `true` (`3.5 / 6.8`, `f/2.4`) |
| `bEnableTiltShiftEdgeBlur` (`Strength`) | `false` | `true` (`0.44`) | `false` | `false` | `false` | `false` |
| `DefaultScanMode` / Alert Style | `MoveOrder` / `Tactical` | `TacticalScan` / `Info` | `MoveOrder` / `Tactical` | `ConstructOrder` / `Info` | `TacticalScan` / `Tactical` | `AttackOrder` / `Critical` |
| `ScanVisualStyle` / Alert Visual (Icon) | `HolographicGrid` / Badge (`Exclamation`) | `TacticalContours` / MinimalBar (`Question`) | `SonarPulse` / Badge (`Exclamation`) | `HolographicGrid` / Badge (`WarningTriangle`) | `HolographicGrid` / Badge (`Exclamation`) | `SonarPulse` / Badge (`CrossedSwords`) |
| `Explosion Shock` (`deg / PosCm`) | `1.6` / `20` | `Off` | `1.1` / `14` | `Off` | `2.2` / `28` | `4.4` / `56` |
| `Combat Proximity Rumble` | `true` (`4.2 cm`) | `false` | `false` | `false` | `true` (`6.0 cm`) | `true` (`12.5 cm`) |

---

## 4. Automation Tests and Packaging

Includes **37** built-in C++ automation tests (`AdaptiveCamera.Strategy.*`: 34 runtime tests and 3 Editor Studio tests) under `WITH_DEV_AUTOMATION_TESTS` covering spring convergence, preset blending, on-disk `.uasset` preset parity, accessibility scaling, orbital input, Pawn edge-scroll and split-screen `ViewRect` bounds, zoom-to-cursor and cliff elevation re-anchoring, low-priority pawn input gating, floor clearance, orthographic mode, HDR output auto-bypass, 3D `SceneDepth` and translucent surface markers, snow/bright-surface compositing, off-screen map alerts, explosion shock border flash and attenuation, additive `SceneFringeIntensity`, `AssetManager` cook rules, combat zone lifecycle and proximity rumble, `UnPossess` cleanup, Blueprint runtime overrides, Studio panel four-tab live inspection, and pause/cutscene bypass:

```powershell
& "<UE_5.8_or_5.9>\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "<PathToProject>.uproject" `
  -unattended -nop4 -nosplash -RenderOffScreen -d3d12 -rdgimmediate -rdgvalidation `
  "-ExecCmds=Automation RunTests AdaptiveCamera.Strategy;Quit" "-TestExit=Automation Test Queue Empty"
```

### Packaging (`BuildPlugin`)
`Config/FilterPlugin.ini` includes `/Config/...`, `/Content/...`, `/Resources/...`, `/Shaders/...`, `/Source/...`, and `/README.md` under `[FilterPlugin]` so `BuildPlugin` packages source, all 6 starter profiles, icon resources, and `Shaders/AdaptiveCameraStrategyFX.usf` without `Binaries/` or `Intermediate/`:

```powershell
# Ensure LINUX_MULTIARCH_ROOT points to Unreal Engine 5.8 and 5.9's v26_clang-20.1.8-rockylinux8 toolchain when compiling Linux targets
& "<UE_5.8_or_5.9>\Engine\Build\BatchFiles\RunUAT.bat" BuildPlugin `
  -Plugin="<PathToProject>\Plugins\AdaptiveCamera_Strategy\AdaptiveCamera_Strategy.uplugin" `
  -Package="<OutputDir>\AdaptiveCamera_Strategy" `
  -TargetPlatforms=Win64+Linux -Rocket -StrictIncludes
```

---

## 5. License and Support

- **Documentation:** [https://fractumsoftware.github.io/adaptive-camera-docs/](https://fractumsoftware.github.io/adaptive-camera-docs/)
- **Discord Support:** [https://discord.gg/94QrNEA7Gb](https://discord.gg/94QrNEA7Gb)
- **Email Support:** `fractumsoftware@gmail.com`
- **Fab Storefront:** [https://www.fab.com/sellers/Fractum%20Software](https://www.fab.com/sellers/Fractum%20Software)
- **Target Platforms:** Windows (`Win64`) and Linux Unreal Engine builds (Editor and packaged desktop builds, SM5 and SM6 renderers, non-VR, SDR output, with automatic 2D marker fallback under Forward MSAA).
- **Origin and Licensing:** All C++ source code, HLSL shaders, and data asset presets included in this plugin are original Fractum Software assets.
