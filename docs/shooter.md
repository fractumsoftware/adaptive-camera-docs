# Adaptive Camera: Shooter - First-Person and Third-Person Camera and Optical FX (UE 5.8 and 5.9)

**Fab Title:** `Adaptive Camera: Shooter - Complete Camera System for FPS and TPS`  
**Author:** Fractum Software  
**Support:** `fractumsoftware@gmail.com`  
**Target Engine:** Unreal Engine 5.8 and 5.9  
**Target Platforms:** Windows (`Win64`) and Linux Unreal Engine builds (Editor and packaged desktop builds, SM5 and SM6 renderers, non-VR, SDR output)

Blueprint-ready first-person and third-person shooter camera modifier, raycast autofocus DOF, accessibility scaling, animation notifies, and post-tonemap optical shader pass with 6 adaptable starter `UDataAsset` profiles (`Modern FPS`, `Classic FPS`, `Sniper Optics`, `Tactical TPS`, `Modern TPS`, `Hero Shooter`) in **Unreal Engine 5.8 and 5.9**.

---

## 1. Architecture and Modules

**Adaptive Camera: Shooter** (`Plugins/AdaptiveCamera_Shooter/`) is a standalone C++ plugin with no external plugin or game-module dependencies. It can be installed on its own or alongside the other plugins in the **Adaptive Camera** suite (`Adaptive Camera: Horror`, `Adaptive Camera: Action-Adventure`, `Adaptive Camera: Strategy`) in the same project.

- **Public Symbol Prefix:** `UAdaptiveCameraShooter*`, `FAdaptiveCameraShooter*`, and `EAdaptiveCameraShooter*`; primary asset type `AdaptiveCameraShooterProfile`.
- **Feature Scope:**
  - **First-person and third-person support:** Profile-level `EAdaptiveCameraShooterPerspectiveMode` (`FirstPerson`, `ThirdPerson`) with optional first-person mode lock (`bLockThirdPersonPerspective` and `bLockThirdPersonWhileScoped`), optional incoming FOV preservation (`bUseIncomingBaseFOV`), and runtime overrides (`SetPerspectiveMode`, `SetShoulderSide`, `ToggleShoulderSide`, `SetCrouchState`, `IsThirdPersonPerspectiveLocked`). Third-person mode provides configurable over-the-shoulder framing, crosshair-aligned shoulder swaps (`bEnableThirdPersonShoulderConvergence`, `ThirdPersonConvergenceDistance`), vertical crouch transitions (`ThirdPersonCrouchVerticalOffset`), ADS tightening, automatic `USpringArmComponent` camera collision and predictive corner avoidance, automatic close-range character fade (`DitherSettings` + `/AdaptiveCamera_Shooter/Materials/MF_AdaptiveCameraShooter_Dither`), continuous lateral movement anticipation (`bEnableMovementAnticipation`), world-space pivot lag (`bEnableAnisotropicLocationLag`, with horizontal follow controls and automatic stair/fall vertical smoothing), pitch distance framing (`PitchUpDistancePercent`, `PitchDownDistancePercent`), `ECC_Camera` collision sweeps, `bDrawCameraDebugShapes` 3D visualization, and independent 3P scaling for stride, breathing, recoil, reload, and grenade motion.
  - **Sniper scope mode, variable ADS zoom, and long-range autofocus (`Sniper Optics`):** High-magnification scope FOV (`88 / 16 deg`, DataAsset `ADSFOV` range `[5..95 deg]`) with runtime variable zoom overrides (`[5..115 deg]` via `SetADSZoomFOVOverride`, `SetWeaponZoomMagnification`, `AdjustADSZoomFOV`, `ClearADSZoomFOVOverride`, `GetEffectiveADSFOV`), FOV-scaled look sensitivity query (`GetRecommendedLookSensitivityScale`), camera-forward raycast autofocus up to `1000 m` (`MaxFocusTraceDistance`, ignoring owner pawn and attached weapons), telephoto diaphragm DOF (`ADSApertureFStop = 1.8`), and a reactive shader ocular mask (`bEnableSniperScope`) combining circular lens defocus, eye-relief shadow, and reticle parallax driven by turn inertia, breathing, stride, and recoil. The built-in mil-dot reticle and circular mask are included as a replaceable sample; assign any custom `1:1` or `16:9` RGBA `UTexture2D` reticle (`SniperScopeCustomTexture`, resolved via `FRHITextureReference`) or use your own UMG widget or material overlay.
  - **Locomotion, lean and ADS weapon sync, and combat kinematics:** Procedural damped-spring weapon recoil, variable ADS zoom and dual hip/ADS aperture DOF with optional near-weapon ADS depth blur (`bEnableADSNearWeaponBlur`), lateral strafe roll (`MaxStrafeRollDegrees`), sprint camera motion (`bEnableSprintCameraMotion`), crouch transitions, corner lean (`LeanInterpSpeed`, `LeanHorizontalOffset`, `LeanForwardPeekOffset` in 1P and lateral-only in 3P) coupled to the 1P weapon (`GetFirstPersonLeanWeaponTransform`, `GetFirstPersonADSWeaponMicroMotion`, `GetFirstPersonViewmodelSyncTransform`, `SetLeanWeaponComponent`), jump and landing camera motion (`TriggerJump`, `LandingImpactMaxDropCm`), synchronized reload camera motion (`TriggerReloadCameraMotion`), quick and held grenade throw motion (`StartGrenadeWindup`, `ReleaseGrenadeThrow`, `GetGrenadeCookAlpha`), and explosion shockwaves (`TriggerExplosionShock`).
  - **Passive temporal suppression and directional damage mask:** `SetSuppressionLevel` and `TriggerSuppression` drive a non-vibrating passive incoming-fire state (`SuppressionSustainDuration` + progressive decay) with peripheral tunnel vignette, progressive desaturation, and world blur. `TriggerDamageImpact` applies directional camera impulse and a 360-degree victim-centric edge-anchored directional damage indicator with customizable arc width (`DamageArcWidthDegrees`), border depth (`DamageEdgeDepth`), falloff softness (`DamageEdgeSoftness`), and secondary hit pulse (`DamageHitPulseStrength`).
  - **Flashbang blindness and visual recovery:** `TriggerFlashbang` holds opaque white or dark slate blindness (`bUseDarkFlashbang` and `bReduceFlashIntensity` supported) followed by an extended stuck-frame and ghost shadow-frame recovery trail.
- **`MasterIntensity` Scaling:** The profile asset (`UAdaptiveCameraShooterProfileDataAsset::MasterIntensity`, default `0.65`) and every category struct (`MasterIntensity`, default `1.0`, range `[0.0 .. 1.0]`) expose independent intensity scalars, where `0.0` disables involuntary procedural output and `1.0` applies full configured values without compounding attenuation. Exact user framing and optical settings (`BaseFOV` when `!bUseIncomingBaseFOV`, `ADSFOV`, `SprintFOVOffset`, corner lean translation, 3P shoulder/crouch/ADS framing offsets, `bManageSpringArmCollisionAndSmoothing`, and close-range character fade) remain active regardless of `MasterIntensity`, category `Mix`, or `MotionIntensityScale`.
- **Module Breakdown (`AdaptiveCamera_Shooter.uplugin`):**

| Module | Type | `LoadingPhase` | `PlatformAllowList` | Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **`AdaptiveCameraShooter`** | `Runtime` | `PostConfigInit` | `Win64`, `Linux` | Mounts `/Plugin/AdaptiveCamera_Shooter` (`Shaders/AdaptiveCameraShooterFX.usf`), registers CVars `r.AdaptiveCameraShooter.Enable` and `r.AdaptiveCameraShooter.Debug`, registers `FAdaptiveCameraShooterViewExtension` after `FCoreDelegates::OnPostEngineInit`, and provides `UAdaptiveCameraShooterProfileDataAsset`, `UAdaptiveCameraShooterCameraModifier`, `UAdaptiveCameraShooterComponent`, `UAdaptiveCameraShooterAnimNotify`, and `FAdaptiveCameraShooter*` structs. Zero editor dependencies. |
| **`AdaptiveCameraShooterEditor`** | `Editor` | `PostEngineInit` | `Win64`, `Linux` | Registers `FAdaptiveCameraShooterEditorStyle` (`Resources/Icon128.png`, `Resources/IconToolbar.svg`), the dockable **Adaptive Camera: Shooter** panel (Tab ID: `AdaptiveCameraShooterStudioTab`) via `FGlobalTabmanager`, **Tools -> Adaptive Camera: Shooter**, and the Play toolbar button (`AdaptiveCameraShooterStudioToolbarButton`) in `LevelEditor.LevelEditorToolBar.PlayToolBar` (`AdaptiveCameraShooterToolbar`). Provides 4 feature rack tabs (**Movement**, **Combat and ADS**, **Post-Process**, **Accessibility**), top-bar preset selector and Save as DataAsset (under `/Game/`), Live Preview (ADS, Suppression, Damage, Flashbang), A/B Split Compare, **Scene Camera Sync -> Apply to Viewport Camera** / **Revert Viewport** (`Ctrl+Z`), and Live PIE Impulse Testing. |

- **Render Thread, Isolation, and Shader Pipeline (`/Plugin/AdaptiveCamera_Shooter`):**
  - The global pixel shader `FAdaptiveCameraShooterFXPS` (`Shaders/AdaptiveCameraShooterFX.usf`) runs at `EPostProcessingPass::Tonemap` via RDG (`AddDrawScreenPass`), capturing and sampling per-slot `IPooledRenderTarget` stuck-frames during active flashbang recovery and releasing pooled targets when inactive.
  - **Per-Viewport and Split-Screen Isolation:** `FAdaptiveCameraShooterViewExtension` isolates runtime slots keyed by `(Scene, LocalPlayerIndex)` (`MaxSupportedLocalPlayers = 4`, `MaxRuntimeShaderSlots = 16`) via `SetRuntimePassParameters_GameThread` from the editor viewport preview slot (`SetEditorPreviewPassParameters_GameThread`), skipping scene/reflection/planar captures.
  - **ViewRect Handling:** Maps `UVAndScreenPos.xy` through `Input_UVViewportMin` and `Input_UVViewportSizeInverse` and clamps all sample UVs (including suppression blur taps, stuck-frame/shadow-frame UVs, and chromatic shift taps) to `[Input_UVViewportBilinearMin, Input_UVViewportBilinearMax]` for screen percentage, split-screen, and Movie Render Queue compatibility.
  - **Console Variables:**
    - `r.AdaptiveCameraShooter.Enable` (default `1`, `ECVF_RenderThreadSafe`): globally enables or disables the post-tonemap HLSL shader pass (`0` disables the shader pass while keeping `UAdaptiveCameraShooterCameraModifier` camera offsets and DOF active).
    - `r.AdaptiveCameraShooter.Debug` (default `0`, `ECVF_RenderThreadSafe`): `0` = off; `1` = draws a top diagnostic telemetry bar inside the active `ViewRect` showing MasterIntensity, Optics, Suppression, Damage Impact, and Flashbang levels; `2` = enables both the shader diagnostic bar and real-time 3D spatial camera debug shapes (`FAdaptiveCameraShooterModule::GetDebugLevel() >= 2`).

---

## 2. Installation and Integration

### Integration Tiers (Automatic vs. Blueprint vs. Material)
- **Automatic (Zero Blueprint Wiring):** Passive breathing, stride, idle drift, 3P `USpringArmComponent` smoothing and predictive corner feelers, `ACharacter` crouch/jump/landing detection, raycast autofocus DOF, Sequencer/external camera bypass, and pause freeze run automatically once `UAdaptiveCameraShooterComponent` is attached.
- **Blueprint / AnimNotify Driven:** Fire recoil (`TriggerRecoil`), ADS/Sniper Scope (`SetAimingState`, `SetWeaponZoomMagnification`), manual sprint (`SetSprintState`), corner lean (`SetLeanInput`), reload/grenade motion, incoming-fire suppression (`TriggerSuppression`), directional damage (`TriggerDamageImpact`), explosion shocks, flashbangs, 1P/3P and shoulder switching (`SetPerspectiveMode`, `ToggleShoulderSide`), and runtime/accessibility overrides.
- **Material Setup (Optional, 3P Only):** Close-range character and attached weapon fade requires assigning a **Masked** material wired with `/AdaptiveCamera_Shooter/Materials/MF_AdaptiveCameraShooter_Dither` (writes fade alpha to Custom Primitive Data index `0` by default).

### Step 1 - Enable the Plugin and Add `UAdaptiveCameraShooterComponent`
1. Copy `AdaptiveCamera_Shooter/` into `<PathToProject>/Plugins/` and enable it under **Edit -> Plugins -> Camera -> Adaptive Camera: Shooter** or in `<PathToProject>.uproject`:
   ```json
   "Plugins": [
     { "Name": "AdaptiveCamera_Shooter", "Enabled": true }
   ]
   ```
2. Open your local player `APlayerController`, `ACharacter`, or `APawn` Blueprint/C++ class, click **Add Component**, and add **Adaptive Camera: Shooter Component** (`UAdaptiveCameraShooterComponent`).
3. The component guards against dedicated servers and non-local pawns, registering `UAdaptiveCameraShooterCameraModifier` on the owning local player's `APlayerCameraManager` during `BeginPlay` (and across possession/respawn transitions), auto-sampling `ACharacter` crouch, jump/fall, and landing states, and optionally driving an attached 1P weapon `USceneComponent` during corner lean (`SetLeanWeaponComponent`).
4. **Additive `USpringArmComponent` Baseline and 1P/3P Switching Requirements:**
   - **3P Additive Framing:** Third-person mode preserves your existing `CameraBoom` (`USpringArmComponent`) and adds preset distance and shoulder offsets on top of it. Factory 3P presets use a **`TargetArmLength = 215 cm`**, **`SocketOffset.Z = 44 cm`** baseline (`85 deg` 3P `FieldOfView`). On the standard UE Third Person Template (`TargetArmLength = 400 cm`, `SocketOffset = (0, 0, 0)`), presets keep that longer, lower arm until you match your `CameraBoom` (`215 cm` / `SocketOffset.Z = 44 cm`) or tune `ThirdPersonCameraPullbackCm` and vertical offset in the preset or Studio panel.
   - **1P <-> 3P Switching:** Direct switching assumes a character with a `USpringArmComponent` (`TargetArmLength >= 45 cm`) and a visible body mesh (`FirstPerson` moves the camera to `GetPawnViewLocation` eye height; `ThirdPerson` restores the boom plus the preset pullback and shoulder offset: `Tactical TPS` `-20 cm`, `Modern TPS` `-16 cm`, `Hero Shooter` `+108 cm`). On pure **First-Person templates without a `SpringArm`** (e.g., the UE First Person Template), only positive-pullback values (`Hero Shooter`, or raising `ThirdPersonCameraPullbackCm` up to `+150 cm`) push the camera backward, `Tactical TPS` / `Modern TPS` use negative pullback sized for an existing `SpringArm`, and full-body visibility depends on your character meshes' `OwnerNoSee` / `OnlyOwnerSee` flags.

### Step 2 - Select, Customize, or Save a `UAdaptiveCameraShooterProfileDataAsset`
1. **Included Adaptable Starter Profiles (`Content/Presets/` - 6 data assets):**
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_TacticalMilSim` (`Modern FPS` - `FirstPerson` locked, `98 / 70 deg` FOV)
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_ClassicFPS` (`Classic FPS` - `FirstPerson` locked, `104 / 84 deg` FOV, zero roll/yaw drift, zero DOF/suppression/distortion)
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_SniperADS` (`Sniper Optics` - `FirstPerson` default with 3P-compatible scope entry and scoped 3P lock, `88 / 16 deg` FOV, reactive Sniper Scope)
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_TacticalTPS` (`Tactical TPS` - `ThirdPerson`, `-20 cm` pullback, `72 / 50 deg` FOV, crosshair-aligned shoulder convergence enabled)
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_ModernActionTPS` (`Modern TPS` - `ThirdPerson`, `-16 cm` pullback, `+64 cm` right / `+31 cm` up framing, `93 / 64 deg` FOV)
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_HeroShooter` (`Hero Shooter` - `ThirdPerson`, `+108 cm` pullback, `96 / 74 deg` FOV, DOF disabled)
   All built-in profiles serve as adaptable starting baselines that you can duplicate, customize, or save as new `UDataAsset` profiles for each weapon or stance.
2. **Adaptive Camera: Shooter Panel:** Open from **Tools -> Adaptive Camera: Shooter** or the Level Editor Play toolbar (`AdaptiveCameraShooterStudioTab`):
   - Switch presets from the top header bar (`3x2` **Apply Base Preset** selector, **Profile Info**, **Save as DataAsset...**, **Master Intensity**, and **Bypass**) and edit artistic camera parameters across the **4 feature rack tabs** (**Movement**, **Combat and ADS**, **Post-Process**, **Accessibility**), including perspective-aware 3P cards (**3P pivot lag**, **3P movement anticipation**, and **3P pitch framing**) and **Reactive sniper scope** inside **Combat and ADS** (while 3P camera collision, vertical stair/fall smoothing, and close-range character fade operate automatically under the hood).
   - Use **Live Preview**, **A/B Split Compare**, **Scene Camera Sync -> Apply to Viewport Camera** / **Revert Viewport** (`Ctrl+Z`), and **Live PIE Tester** (**Recoil**, **Suppression**, **Damage** cycling Front/Right/Back/Left, **Explosion**, **Grenade**, **Reload**, **Flashbang**, **Landing**, **Jump**, **Toggle ADS**, **Lean: Center/Left/Right**, **3D Debug**).
   - **Studio Panel vs. Standard Unreal DataAsset Editor:** The Studio panel curates creative camera controls; technical setup, collision feeler, spring stiffness, and dithering parameters are hidden from the Studio rack and remain editable directly in the standard **Unreal DataAsset Editor** (`UAdaptiveCameraShooterProfileDataAsset`) and C++:
     - `MovementSettings`: `bUseIncomingBaseFOV`, `bEnableThirdPersonShoulderConvergence`, `ThirdPersonConvergenceDistance`, `AutoSprintSpeedThreshold` *(set to `0.0` to disable speed-based auto-sprint and drive sprint exclusively via `SetSprintState`)*, `MaxReferenceSpeed`, `AnticipationFullSpeedCmPerSec`, `TurnInertiaSensitivity`, `bManageSpringArmCollisionAndSmoothing`, `ThirdPersonCollisionProbeRadius`, `CollisionCompressionSpeed`, `CollisionDistanceSmoothingSpeed`, `CollisionRecoverySpeed`, `MinDistanceFromPivotCm`, `bEnablePredictiveAvoidance`, `PredictiveAvoidanceIntensity`, `FeelerPairs`, `FeelerYawSpreadDeg`, `FeelerProbeRadius`, `bIgnoreCharacterPawns`, `CollisionIgnoreActorTags`, `VerticalGroundLagSpeed`, `MaxVerticalGroundLagCm`, `VerticalFallingLagSpeed`, `MaxVerticalFallingLagCm`, `PitchNeutralDeadzoneDeg`, `PitchMaxReferenceAngleDeg`, `PitchFramingCurve`, `bEnableSlopePitchSupport`, `MaxSlopePitchUpDeg`, `MaxSlopePitchDownDeg`, `SlopePitchInterpSpeed`, `bEnableCeilingAnticipation`, `MaxCeilingPitchDownDeg`, `CeilingCheckForwardDistanceCm`, `CeilingCheckHeightCm`, `CeilingPitchInterpSpeed`, `bEnableMovementAutoFollow` *(and follow thresholds/rates)*, `LandingImpactThresholdSpeed`, `LandingImpactMaxDropCm`, `LandingImpactSpringStiffness`, `LandingImpactSpringDamping`, `ThirdPersonRecoilKickbackScale`, `FirstPersonLeanCameraSyncFactor`, `FirstPersonLeanWeapon*` offsets, `JumpAnticipationDuration`, `JumpTakeoffDuration`, and category sub-multipliers (`SprintFOVIntensity`, `SprintCameraMotionIntensity`, `TacticalLeanIntensity`, `SlopePitchIntensity`, `CeilingAnticipationIntensity`, `FirstPersonADSWeaponMicroMotionIntensity`).
     - `CombatSettings`: `ADSZoomIntensity`, `bAutoScaleLookSensitivityByFOV`, `ADSLookSensitivityScale`, `ADSTransitionCurve`, `RecoilSpringStiffness`, `RecoilSpringDamping`, `SuppressionMicroShakeFrequency`, `ExplosionShockVibrationFrequency`, `ExplosionShockSpringStiffness`, `ExplosionShockSpringDamping`, `DamageImpactSpringStiffness`, `DamageImpactSpringDamping`, `bAllowGrenadeThrowInThirdPerson`, `GrenadeWindupDuration`, `GrenadeMaxCookDuration`, `GrenadeQuickThrowScale`, `GrenadeCookedThrowMaxScale`, `GrenadeWindupYawDegrees`, `GrenadeThrowSpringStiffness`, `GrenadeThrowSpringDamping`, `ReloadMotionDefaultDuration`.
     - `DOFSettings`: `AutofocusTraceChannel`, `MinFocusDistance`, `MaxFocusTraceDistance`, `ADSFocusDistanceOffset`, `DiaphragmBladeCount`, `SensorWidthMM`.
     - `PostProcessSettings`: `SniperScopeActivationThreshold`, `LensCubicDistortion`, `FlashbangDecayCurve`.
     - `DitherSettings`: Full struct (`DitheringIntensity`, `bEnableDithering`, `bEnableOwnerDithering`, `OwnerDitherStartDistanceCm`, `OwnerDitherFullDistanceCm`, `OwnerDitherMinOpacity`, `DitherFadeInSpeed`, `DitherFadeOutSpeed`, `bDitherAttachedActors`, `bWriteCustomPrimitiveData`, `CustomPrimitiveDataIndex`, `bUseDynamicMaterialParameter`, `DitherMaterialParameterName`, `OwnerDitherIgnoreActorClasses`, `OwnerDitherIgnoreComponentClasses`, `OwnerCloseClipHideDistanceCm`).
3. **3P Close-Range Character Fade Mini-Guide (`MF_AdaptiveCameraShooter_Dither`):**
   - Set character and attached weapon Materials to **Blend Mode = Masked**.
   - Place **`/AdaptiveCamera_Shooter/Materials/MF_AdaptiveCameraShooter_Dither`** (`Adaptive Camera Shooter Dither`) in the Material Graph and wire its **`OpacityMask`** output (and optional **`BaseOpacityMask`** scalar input, default `1.0`) to the Material's **Opacity Mask** pin.
   - By default (`bWriteCustomPrimitiveData = true`, `CustomPrimitiveDataIndex = 0`), fade alpha (`1.0 - Opacity`) is written to **Custom Primitive Data index `0`**, avoiding dynamic material instance allocations on Skeletal, Nanite, and Instanced meshes. Optionally set `bUseDynamicMaterialParameter = true` to drive the **`CameraDitherOpacity`** scalar parameter, configure `OwnerCloseClipHideDistanceCm` for hard `OwnerNoSee` hiding at ultra-close range, and exclude mounts or vehicles via `OwnerDitherIgnoreActorClasses` / `OwnerDitherIgnoreComponentClasses`. Close-range 3P characters fade smoothly between `OwnerDitherStartDistanceCm` and `OwnerDitherFullDistanceCm` down to `OwnerDitherMinOpacity` while surrounding walls and cover stay opaque.

### Step 3 - Connect Blueprint Events, Delegates, and Animation Notifies

| Blueprint / C++ API | Signature and Defaults | Gameplay Usage |
| :--- | :--- | :--- |
| **`TriggerRecoil`** | `(float Intensity = 1.0, float HorizontalBias = 0.0)` | Damped-spring weapon recoil impulse on fire (scaled in 3P by `ThirdPersonHipRecoilScale` / `ThirdPersonADSRecoilScale`). |
| **`TriggerReloadCameraMotion`** | `(float DurationOverride = -1.0, float Intensity = 1.0)` | Synchronized reload camera motion, scaled in 3P by `ThirdPersonReloadMotionScale`. |
| **`CancelReloadCameraMotion`** | `None` | Smoothly cancels an active reload camera motion sequence. |
| **`SetSuppressionLevel`** | `(float NewSuppression01)` | Sets passive incoming-fire suppression state (`[0..1]`), sustaining across `SuppressionSustainDuration` before decaying with peripheral world blur, desaturation, and tunnel vignette. |
| **`TriggerSuppression`** | `(FVector ThreatOrigin, float Intensity = 1.0)` | Accumulates passive incoming-fire suppression (and optional directional flinch) from `ThreatOrigin`. |
| **`TriggerDamageImpact`** | `(FVector DamageOrigin, float Intensity = 1.0)` | Directional spring impulse and shader damage indicator pointing toward `DamageOrigin`. |
| **`TriggerExplosionShock`** | `(FVector ExplosionOrigin, float Intensity = 1.0)` | Blast shockwave vibration plus directional impulse rotating Yaw/Roll away from `ExplosionOrigin`. |
| **`TriggerFlashbang`** | `(FVector FlashOrigin, float Intensity = 1.0, float DurationOverride = -1.0)` | Opaque white or dark-slate blindness hold (`FlashbangBlindnessHoldRatio`) with look-away angular attenuation and visual recovery trail. |
| **`TriggerJump`** | `(float Intensity = 1.0)` | Triggers jump camera motion (auto-detected on `ACharacter`). |
| **`TriggerLandingImpact`** | `(float ImpactSpeedZ = 600.0)` | Fall-speed-scaled landing absorption and micro-vibration up to `LandingImpactMaxScale`. |
| **`TriggerGrenadeThrow`** | `(float Intensity = 1.0)` | Quick grenade throw motion (full scale in 1P; scaled by `ThirdPersonGrenadeThrowScale` in 3P when `bAllowGrenadeThrowInThirdPerson = true`). |
| **`StartGrenadeWindup`** | `None` | Enters a static grenade cook hold, accumulating charge up to `GrenadeMaxCookDuration`. |
| **`ReleaseGrenadeThrow`** | `(float Intensity = 1.0)` | Releases a held grenade throw, scaling camera impulse between `GrenadeQuickThrowScale` and `GrenadeCookedThrowMaxScale` by cook duration. |
| **`CancelGrenadeWindup`** | `None` | Smoothly relaxes an active grenade wind-up back to neutral. |
| **`SetAimingState`** | `(bool bNewAiming)` | Enables/disables **ADS**: zoom transition, `ADSApertureFStop`, optional near-weapon blur (`bEnableADSNearWeaponBlur`), reactive Sniper Scope (`bEnableSniperScope`), optic curvature, 1P ADS weapon micro-motion, and 3P ADS framing. |
| **`SetSprintState`** / **`IsSprinting`** | `(bool bNewSprinting)` / `None -> bool (const)` | Sets or queries sprint state (`SprintFOVOffset` and sprint camera motion). `MovementSettings.AutoSprintSpeedThreshold` auto-activates sprint when `Speed2D >= threshold`; set **`AutoSprintSpeedThreshold = 0.0`** in the DataAsset Editor to disable speed-based auto-sprint and drive sprint exclusively via `SetSprintState`. |
| **`SetADSZoomFOVOverride`** / **`SetWeaponZoomMagnification`** / **`AdjustADSZoomFOV`** / **`ClearADSZoomFOVOverride`** | `(float TargetADSFOV)` / `(float Magnification)` / `(float DeltaFOV)` / `None` | Non-mutating runtime variable ADS/scope zoom overrides (`[5..115 deg]`) for variable-optic scopes and weapon attachments (`GetEffectiveADSFOV`, `HasADSZoomFOVOverride`). |
| **`GetRecommendedLookSensitivityScale`** *(pure)* | `None -> float` | Returns a look sensitivity multiplier `[0.06..1.5]` scaled to live ADS and Sniper Scope FOV. |
| **`IsAiming`** / **`GetLeanInput`** / **`GetCurrentProfile`** *(pure)* | `None (const)` | Reads current component ADS aim state, normalized lean input `[-1..+1]`, and active `UAdaptiveCameraShooterProfileDataAsset`. |
| **`IsSniperScopeActive`** / **`GetSniperScopeAlpha`** / **`GetCurrentFocusDistance`** *(pure)* | `None (const)` | Queries active Sniper Scope state, normalized `[0..1]` scope weight, and current raycast autofocus focal distance (`cm`). |
| **`SetCrouchState`** / **`ClearCrouchStateOverride`** | `(bool bNewCrouched)` / `None` | Sets explicit crouch override or clears it to resume automatic `ACharacter` / `UPawnMovementComponent` detection for 1P/3P crouch transitions. |
| **`SetLeanInput`** | `(float NewLeanInput)` | Normalized lean input `[-1..+1]` driving lateral/forward corner peeking (`LeanHorizontalOffset`, `LeanForwardPeekOffset`) with 1P weapon sync or `ECC_Camera`-swept 3P peeking. |
| **`SetLeanWeaponComponent`** / **`ClearLeanWeaponComponent`** | `(USceneComponent* InWeaponOrArmsComponent)` / `None` | Couples a 1P weapon/arms component so `UAdaptiveCameraShooterComponent` applies synchronized lean and ADS micro-motion automatically. |
| **`GetFirstPersonLeanWeaponTransform`** / **`GetFirstPersonADSWeaponMicroMotion`** / **`GetFirstPersonViewmodelSyncTransform`** *(pure)* | `(FVector& OutLocalOffset, FRotator& OutLocalRotation) const` | Computes additive local-space 1P weapon lean transform, ADS recoil/breathing micro-motion, or combined viewmodel sync transform for Blueprint or AnimGraph use. |
| **`SwitchProfile`** | `(UAdaptiveCameraShooterProfileDataAsset* NewProfile, float BlendTime = -1.0)` | Blends between two profiles at runtime while preserving active runtime overrides (ignores invalid/null profiles). |
| **`IsCameraCompressedByCollision`** / **`GetCurrentCollisionCompressionRatio`** *(pure)* | `None -> bool / float (const)` | Queries active third-person collision/feeler arm compression and distance ratio `[0..1]`. |
| **`GetActiveDitheredActorCount`** / **`GetCurrentOwnerDitherOpacity`** *(pure)* | `None -> int32 / float (const)` | Queries the count of currently faded character/equipment actors and close-range 3P owner fade opacity `[0..1]`. |
| **`SetDrawCameraDebugShapes`** / **`GetDrawCameraDebugShapes`** | `(bool bEnable)` / `None -> bool (const)` | Toggles real-time 3D debug shapes for pivot smoothing, collision feelers, and character fade bounds in non-Shipping builds. |

- **BlueprintAssignable Delegates:** `OnRecoilTriggered`, `OnSuppressionTriggered`, `OnDamageImpactTriggered`, `OnExplosionShockTriggered`, `OnFlashbangTriggered`, `OnLandingImpactTriggered`, `OnGrenadeThrowTriggered`, `OnReloadCameraMotionTriggered`, `OnJumpTriggered`, `OnShoulderSideChanged`.
- **Animation Notify (`UAdaptiveCameraShooterAnimNotify`):** Supports `Recoil`, `Suppression`, `DamageImpact`, `ExplosionShock`, `Flashbang`, `LandingImpact`, `GrenadeThrow`, `ReloadCameraMotion`, and `JumpTakeoff`.

### Runtime Overrides and Perspective API (`Category = "Adaptive Camera|Runtime"`)
Exposed identically on **`UAdaptiveCameraShooterComponent`** and **`UAdaptiveCameraShooterCameraModifier`**: `SetPerspectiveMode`, `ClearPerspectiveModeOverride`, `GetPerspectiveMode`, `HasPerspectiveModeOverride`, `IsThirdPersonPerspectiveLocked`, `SetShoulderSide`, `ToggleShoulderSide`, `GetShoulderSide`, `GetCurrentShoulderSide`, `SetCrouchState`, `ClearCrouchStateOverride`, `IsCrouchedState`, `SetMasterIntensityOverride`, `ClearMasterIntensityOverride`, `SetRuntimeMasterIntensityScale`, `ClearRuntimeMasterIntensityScale`, `GetEffectiveMasterIntensity`, `SetAccessibilityOverrides`, `ClearAccessibilityOverrides`, `SetMotionIntensityScale`, `SetCameraRollScale`, `SetChromaticAberrationScale`, `SetReduceFlashIntensity`, `SetUseDarkFlashbang`, `SetBypassForCineCamera`, and `SetBypassForExternalCameraActors`.

### Compatibility and Complete Deactivation
- **Temporary Cutscene / External Camera Bypass:** `bBypassForCineCamera = true` (`SetBypassForCineCamera`) and `bBypassForExternalCameraActors = true` (`SetBypassForExternalCameraActors`).
- **Motion-Free / Zero-FX Accessibility:** Call `SetMasterIntensityOverride(0.0f)` or `SetMotionIntensityScale(0.0f)` to retain voluntary framing, ADS zoom, and lean while idling the RDG shader pass.
- **Shader-Only Disable:** Set `r.AdaptiveCameraShooter.Enable 0` or disable individual shader cards in the profile.
- **Complete Runtime Deactivation:** Call `ShooterComponent->Deactivate()` (sets `bExplicitlyDeactivated = true`, unregisters the camera modifier, clears its shader slot, and disables component tick). Call `ShooterComponent->Activate(true)` to re-enable. For multi-plugin setups, see [Combining Multiple Adaptive Camera Plugins at Runtime](combining-plugins.md).

### Shipping, Renderer, and Asset Manager Notes
- **SDR Post-Tonemap, HDR Auto-Bypass, and Forward MSAA:** `AdaptiveCameraShooterFX.usf` targets Unreal Engine desktop SDR post-tonemap output (`r.HDR.EnableHDROutput 0`, SM5 and SM6 renderers, non-VR) and automatically bypasses the post-tonemap pass when HDR display output is active (`bIsHDR`, HDR render target format, or `r.HDR.EnableHDROutput != 0`). Depth-gated 1P near blur is bypassed automatically when Forward Shading MSAA (`NumSamples > 1`) is active.
- **Asset Manager Cooking (`UPrimaryDataAsset`):** Direct `DefaultProfile` or Blueprint `SoftObjectPtr` references cook automatically. When loading `AdaptiveCameraShooterProfile` assets dynamically by `FPrimaryAssetId` in a packaged **Shipping** build, register **`AdaptiveCameraShooterProfile`** under **Project Settings -> Asset Manager -> Primary Asset Types to Scan**, include directory **`/AdaptiveCamera_Shooter/Presets`**, and set **`CookRule = AlwaysCook`**.

---

## 3. Adaptable Starter Profiles Summary (6 Built-In data assets)

All 6 starter profiles default to `Profile.MasterIntensity = 0.65` with each category `MasterIntensity = 1.0`, and remain open for per-project tuning in the Studio panel or DataAsset editor.

| Parameter | `Modern FPS` (1P) | `Classic FPS` (1P) | `Sniper Optics` (1P/3P) | `Tactical TPS` (3P) | `Modern TPS` (3P) | `Hero Shooter` (3P) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `PerspectiveMode` / `bLockThirdPersonPerspective` | `FirstPerson` / `true` | `FirstPerson` / `true` | `FirstPerson` / `false` (`Scoped`) | `ThirdPerson` / `false` | `ThirdPerson` / `false` | `ThirdPerson` / `false` |
| `ThirdPersonCameraPullbackCm` (cm) | `0.0` | `0.0` | `0.0` | `-20.0` | `-16.0` | `+108.0` |
| `bEnableThirdPersonShoulderConvergence` | `false` | `false` | `false` | `true` | `false` | `false` |
| `BaseFOV` / `ADSFOV` (deg) | `98.0` / `70.0` | `104.0` / `84.0` | `88.0` / `16.0` | `72.0` / `50.0` | `93.0` / `64.0` | `96.0` / `74.0` |
| `SprintFOVOffset` (deg) | `4.6` | `off (3.2)` | `2.2` | `2.1` | `4.4` | `4.8` |
| `MaxStrafeRollDegrees` (deg) | `2.35` | `0.00` (off) | `2.10` | `1.45` | `2.25` | `2.45` |
| `LeanHorizontalOffset` (cm) / `LeanInterpSpeed` | `32.0` / `5.4` | `off` | `32.0` / `4.0` | `38.0` / `3.8` | `34.0` / `6.2` | `off` |
| `3P Shoulder Right` / `3P Up` (cm) | `54.0` / `16.0` | `50.0` / `15.0` | `54.0` / `16.0` | `56.0` / `13.0` | `64.0` / `31.0` | `34.0` / `38.0` |
| `LandingImpactDropDistance` / `MaxDropCm` | `14.5` / `64.0` | `2.8` / `22.0` | `13.0` / `68.0` | `11.4` / `52.0` | `12.6` / `52.0` | `10.6` / `42.0` |
| `RecoilVerticalKick` (deg) / `3P Hip Scale` | `1.52` / `0.28` | `0.78` / `0.22` | `2.60` / `0.30` | `1.18` / `0.30` | `1.32` / `0.38` | `1.08` / `0.32` |
| `bEnableDynamicDOF` / `ApertureFStop` (Hip/ADS) | `true` / `7.1 / 2.8` | `false` / `16.0 / 8.0` | `true` / `7.1 / 1.8` | `true` / `5.6 / 2.4` | `true` / `6.3 / 3.4` | `false` / `14.0 / 8.0` |
| `MaxFocusTraceDistance` (cm) | `15000.0` | `20000.0` | `85000.0` | `15000.0` | `15000.0` | `25000.0` |
| `ADSNearBlurSizePercent` (%) | `14.5` | `off (0.0)` | `off (0.0)` | `off (13.5)` | `off (13.5)` | `off (0.0)` |
| `bEnableSniperScope` / `Parallax` | `false` / `-` | `false` / `-` | `true` / `1.28` | `false` / `-` | `false` / `-` | `false` / `-` |
| `SuppressionDesaturation` / `EdgeBlur` | `0.74` / `0.82` | `off` | `0.80` / `0.86` | `0.74` / `0.80` | `0.66` / `0.72` | `0.44` / `0.48` |
| `FlashbangMaxDuration` (s) / `StuckFrame` | `3.8` / `0.86` | `3.1` / `0.54` | `4.5` / `0.88` | `4.0` / `0.80` | `3.7` / `0.80` | `3.4` / `0.76` |

---

## 4. Automation Tests and Fab Packaging

- **C++ Automation Tests (`AdaptiveCamera.Shooter.*` - 36 tests):**
  Includes 36 built-in C++ automation tests (32 runtime and 4 Editor Studio) under `WITH_DEV_AUTOMATION_TESTS` covering damped spring convergence, preset `.uasset` parity, accessibility scaling, runtime override persistence, PlayerController respawn and lifecycle isolation, first-person and third-person framing and collision, cooperative `USpringArmComponent` smoothing and predictive feelers, close-range character fade and `MF_AdaptiveCameraShooter_Dither`, anisotropic lag, movement anticipation, pitch framing, slope pitch, ceiling anticipation, 1P isolation guards, recoil, reload, jump/landing, sniper scope optics, real WASD/mouse input + SpringArm trace integration, hot profile switch + pause/respawn stress, shader ViewRect/seam parity, Studio panel row-by-row gating and preset parity, editor preview volume targeting, HDR output auto-bypass, and pause/cutscene bypass. Run headless via:
```powershell
& "<UE_5.8_or_5.9>\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "<PathToProject>.uproject" `
  -unattended -nop4 -nosplash -NullRHI `
  "-ExecCmds=Automation RunTests AdaptiveCamera.Shooter;Quit" `
  "-TestExit=Automation Test Queue Empty"
```
- **Packaging (`Config/FilterPlugin.ini`):** Includes `/Config/...`, `/Content/...`, `/Resources/...`, `/Shaders/...`, `/Source/...`, and `/README.md` under `[FilterPlugin]` so `BuildPlugin` packages all 6 starter profiles (`Content/Presets/`), `Content/Materials/MF_AdaptiveCameraShooter_Dither.uasset`, icons, shaders, and source without `Binaries/` or `Intermediate/`.

```powershell
# Ensure LINUX_MULTIARCH_ROOT points to Unreal Engine 5.8 and 5.9's v26_clang-20.1.8-rockylinux8 toolchain when compiling Linux targets
& "<UE_5.8_or_5.9>\Engine\Build\BatchFiles\RunUAT.bat" BuildPlugin `
  -Plugin="<PathToProject>\Plugins\AdaptiveCamera_Shooter\AdaptiveCamera_Shooter.uplugin" `
  -Package="<OutputDir>\AdaptiveCamera_Shooter" `
  -TargetPlatforms=Win64+Linux -Rocket -StrictIncludes
```

---

## 5. License and Support

- **Documentation:** [https://fractumsoftware.github.io/adaptive-camera-docs/](https://fractumsoftware.github.io/adaptive-camera-docs/)
- **Discord Support:** [https://discord.gg/94QrNEA7Gb](https://discord.gg/94QrNEA7Gb)
- **Email Support:** `fractumsoftware@gmail.com`
- **Fab Storefront:** [https://www.fab.com/sellers/Fractum%20Software](https://www.fab.com/sellers/Fractum%20Software)
- **Target Platforms:** Windows (`Win64`) and Linux Unreal Engine builds (Editor and packaged desktop builds, SM5 and SM6 renderers, non-VR, SDR output).
- **Origin and Licensing:** All C++ source code, pixel shader files, and data asset presets included in this plugin are original Fractum Software assets.
