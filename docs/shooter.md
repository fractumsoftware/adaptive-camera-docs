# Adaptive Camera: Shooter - First-Person & Third-Person Camera & Optical FX (UE 5.8)

**Fab Title:** `Adaptive Camera: Shooter | Dynamic Motion, Presets & Bonus FX (Blueprint & C++)`  
**Author:** Ricardo Pinto / Fractum Software  
**Support:** `fractumsoftware@gmail.com`  
**Target Engine:** Unreal Engine 5.8 (`Win64`, `Linux` - SM5/SM6 Desktop Renderers)

Blueprint-ready first-person and third-person shooter camera modifier, raycast autofocus DOF with near-optic rear-sight blur and front-sight clarity, accessibility scaling, animation notifies, and post-tonemap HLSL optical shader pass with 6 adaptable starter `UDataAsset` profiles (`Modern FPS`, `Classic FPS`, `Sniper Optics`, `Tactical TPS`, `Modern TPS`, `Hero Shooter`) in **Unreal Engine 5.8**.

---

## 1. Architecture & Modules

**Adaptive Camera: Shooter** (`Plugins/AdaptiveCamera_Shooter/`) is a standalone C++ plugin with no external plugin or game-module dependencies. It can be installed on its own or alongside the other plugins in the **Adaptive Camera** suite (`Adaptive Camera: Horror`, `Adaptive Camera: Action - Adventure`, `Adaptive Camera: Strategy`) in the same project.

- **Public Symbol Prefix:** `UAdaptiveCameraShooter*`, `FAdaptiveCameraShooter*`, and `EAdaptiveCameraShooter*`; primary asset type `AdaptiveCameraShooterProfile`.
- **Feature Scope:**
  - **Native First-Person & Third-Person Support:** Profile-level `EAdaptiveCameraShooterPerspectiveMode` (`FirstPerson`, `ThirdPerson`) with optional Third-Person perspective lock (`bLockThirdPersonPerspective` and `bLockThirdPersonWhileScoped`, allowing direct 3P-to-scope entry by default or optional forced `FirstPerson` lock - including automatic `GetPawnViewLocation()` eye anchoring and non-destructive `OwnerNoSee` restoration on single-camera `USpringArmComponent` rigs), optional incoming FOV preservation (`bUseIncomingBaseFOV`), and runtime overrides (`SetPerspectiveMode`, `SetShoulderSide`, `ToggleShoulderSide`, `SetCrouchState`, `IsThirdPersonPerspectiveLocked`). Third-Person mode provides configurable over-the-shoulder right/up framing, crosshair-aligned shoulder swaps (`bEnableThirdPersonShoulderConvergence`, `ThirdPersonConvergenceDistance`), asymmetric crouch-down vs. stand-up camera smoothing (`ThirdPersonCrouchVerticalOffset`), ADS forward zoom and lateral tightening, native 3-stage SafePivot `ECC_Camera` collision avoidance (ceiling-safe pivot, primary + corner sweeps ignoring pawns, instant pull-in with damped pull-out recovery, and near-plane depenetration) so rear walls and nearby NPCs never clip or block lateral/forward `Q/E` corner peeking, attenuated 3P hip-fire recoil (`ThirdPersonHipRecoilScale`), attenuated 3P grenade and reload motion, and recursive character/weapon/owner exclusion during raycast autofocus.
  - **Reactive Sniper Scope Mode, Variable ADS Zoom & Long-Range Autofocus (`Sniper Optics`):** High-magnification scope FOV (`88 / 16 deg`, `ADSFOV` range `[5..95 deg]`) with non-mutating runtime variable zoom APIs (`SetADSZoomFOVOverride`, `SetWeaponZoomMagnification`, `AdjustADSZoomFOV`, `ClearADSZoomFOVOverride`, `GetEffectiveADSFOV`) for multi-optic weapons, focal-length-coherent look sensitivity query (`GetRecommendedLookSensitivityScale`), continuous camera-forward raycast autofocus up to `1000 m` (`MaxFocusTraceDistance`, ignoring player capsule, attached weapons, child actors, pawn/controller-owned viewmodel actors, and penetrating cover/foliage volumes), telephoto diaphragm DOF (`ADSApertureFStop = 1.8`), and a reactive HLSL ocular mask (`bEnableSniperScope`) combining circular peripheral lens defocus, damped eye-relief crescent shadow, and reticle parallax driven by look turn inertia, breathing, walk stride, and recoil. Buyers can assign any custom `1:1` or `16:9` RGBA `UTexture2D` reticle or full-screen mask (`SniperScopeCustomTexture`, resolved thread-safely via `FRHITextureReference` on the Render Thread with analytical pixel-footprint mipmapping and native aspect-ratio preservation) or use the built-in HLSL mil-dot reticle (`nullptr` default, zero external asset dependencies).
  - **First-Person Locomotion, Lean/ADS Weapon Sync & Knee-Flexion Kinematics:** Spring-damper recoil, variable ADS zoom and dual hip/ADS aperture DOF with depth-gated 1P near-weapon rear-sight blur (`bEnableADSNearWeaponBlur`, automatically widening physical DOF depth of field on long-range unscoped iron-sight aim so the front sight post and downrange target stay crisp while HLSL softens only geometry closer than `26 cm`), `A/D` lateral strafe weight roll (`MaxStrafeRollDegrees`), body-coherent sprint camera motion (`bEnableSprintCameraMotion`, cadence, forward pitch lean, lateral sway, and pitch pump), asymmetric 1P/3P crouch transitions, critically-damped tactical `Q/E` corner peek (`LeanInterpSpeed`, `LeanHorizontalOffset`, `LeanForwardPeekOffset`) coupled to the 1P weapon (`GetFirstPersonLeanWeaponTransform`, `GetFirstPersonADSWeaponMicroMotion`, `GetFirstPersonViewmodelSyncTransform`, `SetLeanWeaponComponent`), 3-phase knee-flexion jump camera arc (irregular knee-dip anticipation -> takeoff lift -> multi-axis damped joint landing absorption), progressive high-fall air turbulence with deep knee-compression landing and slower stand-up recovery (`LandingImpactMaxDropCm`, `HighFallKneeCompressionExponent`, `HighFallRecoveryStiffnessScale`), animation-agnostic 3-beat reload camera motion (`TriggerReloadCameraMotion`), static grenade cook hold with release-only throw impulse (`StartGrenadeWindup`, `ReleaseGrenadeThrow`, `GetGrenadeCookAlpha`), and shockwave vibration + opposite-side Z/Roll impulse on nearby explosions (`TriggerExplosionShock`).
  - **Passive Temporal Suppression vs. Cardinal Damage Mask:** `SetSuppressionLevel` and `TriggerSuppression` drive a calm, non-vibrating passive incoming-fire state (`SuppressionSustainDuration` + progressive decay, `0.0` default rotational shake) with peripheral tunnel vignette, progressive desaturation, and a 16-tap dual-ring hazy world blur (`0.0` red bias). `TriggerDamageImpact` applies an independent damped-spring directional whiplash and a 3-layer HLSL cardinal damage mask anchored to the hit edge.
  - **Flashbang Blindness & Extended Stuck-Frame Recovery:** `TriggerFlashbang` captures an RDG scene snapshot (`IPooledRenderTarget`, auto-released when idle) to hold full opaque blindness (`bUseDarkFlashbang` and `bReduceFlashIntensity` supported) followed by an extended swaying stuck-frame and live ghost shadow-frame trail during recovery.
- **`MasterIntensity` Scaling:** The profile asset (`UAdaptiveCameraShooterProfileDataAsset::MasterIntensity`, default `0.65`) and every category struct (`MasterIntensity`, default `1.0`, range `[0.0 .. 1.0]`) expose independent intensity scalars, where `0.0` disables involuntary output and `1.0` applies full configured values without compounding attenuation. Voluntary Third-Person shoulder, crouch, and ADS framing remains active regardless of `MasterIntensity` or `MotionIntensityScale`.
- **Module Breakdown (`AdaptiveCamera_Shooter.uplugin`):**

| Module | Type | `LoadingPhase` | `PlatformAllowList` | Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **`AdaptiveCameraShooter`** | `Runtime` | `PostConfigInit` | `Win64`, `Linux` | Mounts `/Plugin/AdaptiveCamera_Shooter` (`Shaders/AdaptiveCameraShooterFX.usf`), registers CVars `r.AdaptiveCameraShooter.Enable` and `r.AdaptiveCameraShooter.Debug`, registers `FAdaptiveCameraShooterViewExtension` after `FCoreDelegates::OnPostEngineInit`, and provides `UAdaptiveCameraShooterProfileDataAsset`, `UAdaptiveCameraShooterCameraModifier`, `UAdaptiveCameraShooterComponent`, `UAdaptiveCameraShooterAnimNotify`, and `FAdaptiveCameraShooter*` structs. Zero editor dependencies. |
| **`AdaptiveCameraShooterEditor`** | `Editor` | `PostEngineInit` | `Win64`, `Linux` | Registers `FAdaptiveCameraShooterEditorStyle` (`Resources/Icon128.png`, `Resources/IconToolbar.svg`), the dockable **Adaptive Camera: Shooter** panel (Tab ID: `AdaptiveCameraShooterStudioTab`) via `FGlobalTabmanager`, and the Play toolbar button (`AdaptiveCameraShooterStudioToolbarButton`) in `LevelEditor.LevelEditorToolBar.PlayToolBar` (`AdaptiveCameraShooterToolbar`). Provides Live Preview (ADS, Suppression, Damage, Flashbang), A/B Split Compare, Save as DataAsset (under `/Game/`), Undo/Redo Viewport apply/revert, and Live PIE Impulse Testing. |

- **Render Thread, Isolation & HLSL Pipeline (`/Plugin/AdaptiveCamera_Shooter`):**
  - The global pixel shader `FAdaptiveCameraShooterFXPS` (`Shaders/AdaptiveCameraShooterFX.usf`) runs at `EPostProcessingPass::Tonemap` via RDG (`AddDrawScreenPass`), capturing and sampling per-slot `IPooledRenderTarget` stuck-frames during active flashbang recovery and releasing pooled targets when inactive.
  - **Per-Viewport & Split-Screen Isolation:** `FAdaptiveCameraShooterViewExtension` isolates runtime slots keyed by `(Scene, LocalPlayerIndex)` (`MaxSupportedLocalPlayers = 4`, `MaxRuntimeShaderSlots = 16`) via `SetRuntimePassParameters_GameThread` from the editor viewport preview slot (`SetEditorPreviewPassParameters_GameThread`), skipping scene/reflection/planar captures.
  - **ViewRect Handling:** Maps `UVAndScreenPos.xy` through `Input_UVViewportMin` and `Input_UVViewportSizeInverse` and clamps all sample UVs (including suppression blur taps, stuck-frame/shadow-frame UVs, and chromatic shift taps) to `[Input_UVViewportBilinearMin, Input_UVViewportBilinearMax]` for Screen Percentage, split-screen, and Movie Render Queue compatibility.
  - **Console Variables:**
    - `r.AdaptiveCameraShooter.Enable` (default `1`, `ECVF_RenderThreadSafe`): globally enables or disables the HLSL post-tonemap pass.
    - `r.AdaptiveCameraShooter.Debug` (default `0`, `ECVF_RenderThreadSafe`): draws a top diagnostic telemetry bar inside the active `ViewRect` showing MasterIntensity, Optics, Suppression, Damage Impact, and Flashbang levels.

---

## 2. Installation & Integration

### Step 1 - Enable the Plugin & Add `UAdaptiveCameraShooterComponent`
1. Copy `AdaptiveCamera_Shooter/` into `<PathToProject>/Plugins/` and enable it under **Edit -> Plugins -> Camera -> Adaptive Camera: Shooter** or in `<PathToProject>.uproject`:
   ```json
   "Plugins": [
     { "Name": "AdaptiveCamera_Shooter", "Enabled": true }
   ]
   ```
2. Open your player `ACharacter` or `APawn` Blueprint/C++ class, click **Add Component**, and add **Adaptive Camera: Shooter Component** (`UAdaptiveCameraShooterComponent`).
3. The component guards against dedicated servers and non-local pawns, registering `UAdaptiveCameraShooterCameraModifier` on the owning local player's `APlayerCameraManager` during `BeginPlay`, auto-sampling `ACharacter` crouch, jump/fall, and landing states, and optionally driving an attached 1P weapon `USceneComponent` during `Q/E` lean (`SetLeanWeaponComponent`).

### Step 2 - Select, Customize, or Save a `UAdaptiveCameraShooterProfileDataAsset`
1. **Included Adaptable Starter Profiles (`Content/Presets/` - 6 Data Assets):**
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_TacticalMilSim` (`Modern FPS` - `FirstPerson` locked, `90 / 62 deg` FOV)
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_ClassicFPS` (`Classic FPS` - `FirstPerson` locked, `102 / 86 deg` FOV, zero DOF)
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_SniperADS` (`Sniper Optics` - `FirstPerson` default with 3P-compatible scope entry and scoped 3P lock, `88 / 16 deg` FOV, reactive HLSL Sniper Scope)
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_TacticalTPS` (`Tactical TPS` - `ThirdPerson`, `-12 cm` pullback, `76 / 54 deg` FOV)
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_ModernActionTPS` (`Modern TPS` - `ThirdPerson`, `+28 cm` pullback, `84 / 62 deg` FOV)
   - `/AdaptiveCamera_Shooter/Presets/DA_Shooter_HeroShooter` (`Hero Shooter` - `ThirdPerson`, `+125 cm` pullback, `98 / 78 deg` FOV)
   All built-in profiles serve as adaptable starting baselines that you can duplicate, customize, or save as new `UDataAsset` profiles for each weapon or stance.
2. **Adaptive Camera: Shooter Panel:** Open from the Level Editor Play toolbar (`AdaptiveCameraShooterStudioTab`):
   - Load any of the 6 starter profiles from the 3x2 **Apply Preset** selector and edit parameters across the **5 Modular Feature Rack tabs + Profiles (6 tabs total)** (**Movement**, **Combat & ADS**, **DOF & Optics**, **Optics & Flashbang**, **Accessibility**, **Profiles**), where every feature card pairs an explicit enable/disable toggle with its dedicated `0% .. 100%` intensity bar and direct parameter controls.
   - Use **Live Preview**, **A/B Split Compare**, **Save as DataAsset...**, **Apply to Viewport** / **Revert Viewport** (`Ctrl+Z`), and **Live PIE Tester** (**Test Recoil**, **Test Reload**, **Test Suppression**, **Test Damage**, **Test Explosion**, **Test Grenade**, **Test Flashbang**, **Test Landing**).

### Step 3 - Connect Blueprint Events, Delegates & Animation Notifies

| Blueprint / C++ API | Signature & Defaults | Gameplay Usage |
| :--- | :--- | :--- |
| **`TriggerRecoil`** | `(float Intensity = 1.0, float HorizontalBias = 0.0)` | Spring-damper recoil impulse on fire (automatically attenuated in 3P by `ThirdPersonHipRecoilScale` / `ThirdPersonADSRecoilScale`). |
| **`TriggerReloadCameraMotion`** | `(float DurationOverride = -1.0, float Intensity = 1.0)` | Animation-agnostic 3-beat reload camera motion (mag-out dip -> mag-in seat -> bolt-rack roll/yaw), scaled in 3P by `ThirdPersonReloadMotionScale`. |
| **`CancelReloadCameraMotion`** | `()` | Smoothly cancels an active reload camera motion sequence. |
| **`SetSuppressionLevel`** | `(float NewSuppression01)` | Sets passive incoming-fire suppression state (`[0..1]`), sustaining across `SuppressionSustainDuration` before decaying with mild world blur, desaturation, and dark tunnel vignette (`0` red tint, `0` vibration by default). |
| **`TriggerSuppression`** | `(FVector ThreatOrigin, float Intensity = 1.0)` | Accumulates passive incoming-fire suppression (and optional directional flinch when enabled in Advanced settings) from `ThreatOrigin`. |
| **`TriggerDamageImpact`** | `(FVector DamageOrigin, float Intensity = 1.0)` | Directional damped-spring whiplash and independent HLSL cardinal damage mask pointing toward `DamageOrigin`. |
| **`TriggerExplosionShock`** | `(FVector ExplosionOrigin, float Intensity = 1.0)` | High-frequency blast shockwave vibration plus directional impulse rotating Z/Yaw and Roll away from `ExplosionOrigin`. |
| **`TriggerFlashbang`** | `(FVector FlashOrigin, float Intensity = 1.0, float DurationOverride = -1.0)` | Opaque white or dark-slate blindness hold (`FlashbangBlindnessHoldRatio`) with look-away angular attenuation and extended stuck-frame + ghost shadow-frame recovery. |
| **`TriggerJump`** | `(float Intensity = 1.0)` | Triggers the 3-phase jump arc (anticipation dip -> takeoff lift -> airborne/landing). |
| **`TriggerLandingImpact`** | `(float ImpactSpeedZ = 600.0)` | Multi-axis damped joint absorption and height-scaled touchdown micro-vibration scaled up to `LandingImpactMaxScale` by fall speed. |
| **`TriggerGrenadeThrow`** | `(float Intensity = 1.0)` | Plays quick grenade throw wind-up -> release whip + FOV pulse -> spring recovery (full scale in 1P; attenuated by `ThirdPersonGrenadeThrowScale` in 3P when `bAllowGrenadeThrowInThirdPerson = true`). |
| **`StartGrenadeWindup`** | `()` | Enters a steady static grenade cook hold, accumulating cook charge up to `GrenadeMaxCookDuration` without shaking aim. |
| **`ReleaseGrenadeThrow`** | `(float Intensity = 1.0)` | Releases a held grenade throw, scaling directional release camera whip between `GrenadeQuickThrowScale` and `GrenadeCookedThrowMaxScale` by cook duration. |
| **`CancelGrenadeWindup`** | `()` | Smoothly relaxes an active grenade wind-up back to neutral without firing a release whip. |
| **`SetAimingState`** | `(bool bNewAiming)` | Enables/disables **ADS**: zoom transition, `ADSApertureFStop` + front-sight-safe 1P near rear-sight blur, reactive HLSL Sniper Scope (`bEnableSniperScope`), optic barrel curvature, 1P ADS weapon micro-motion, and 3P ADS framing. |
| **`SetADSZoomFOVOverride`** / **`SetWeaponZoomMagnification`** / **`AdjustADSZoomFOV`** / **`ClearADSZoomFOVOverride`** | `(float NewADSFOV)` / `(float MagnificationMultiplier)` / `(float DeltaFOVDegrees)` / `()` | Non-mutating runtime variable ADS/scope zoom overrides (`[5..95 deg]`) for variable-optic scopes and weapon attachments (`GetEffectiveADSFOV`, `HasADSZoomFOVOverride`). |
| **`GetRecommendedLookSensitivityScale`** *(pure)* | `() const -> float` | Returns a focal-length-coherent mouse/controller look sensitivity multiplier `[0.06..1.5]` scaled smoothly to live ADS and Sniper Scope FOV. |
| **`IsSniperScopeActive`** / **`GetSniperScopeAlpha`** / **`GetCurrentFocusDistance`** *(pure)* | `() const` | Queries active Sniper Scope state, normalized `[0..1]` scope weight, and current raycast autofocus focal distance (`cm`, e.g. for HUD rangefinder readouts). |
| **`SetCrouchState`** | `(bool bNewCrouched)` | Enables/disables explicit crouch state (also auto-detected on `ACharacter`), applying asymmetric crouch-down vs. stand-up camera smoothing in 1P and 3P. |
| **`SetLeanInput`** | `(float NewLeanInput)` | Normalized lean input `[-1..+1]`: critically-damped swept lateral + forward corner peek (`LeanHorizontalOffset`, `LeanForwardPeekOffset`) + camera-synced 1P weapon peeking, or two-stage wall-safe 3P corner peek. |
| **`SetLeanWeaponComponent`** / **`ClearLeanWeaponComponent`** | `(USceneComponent* InWeaponOrArmsComponent)` / `()` | Optionally couples a 1P weapon/arms component so `UAdaptiveCameraShooterComponent` applies combined camera-synced lean + ADS micro-motion automatically around its initial relative transform. |
| **`GetFirstPersonLeanWeaponTransform`** / **`GetFirstPersonADSWeaponMicroMotion`** / **`GetFirstPersonViewmodelSyncTransform`** *(pure)* | `(FVector& OutLocalOffset, FRotator& OutLocalRotation) const` | Computes additive local-space 1P weapon lean transform, ADS recoil/breathing micro-motion, or their combined synchronized viewmodel transform for Blueprint or AnimGraph use. |
| **`SwitchProfile`** | `(UAdaptiveCameraShooterProfileDataAsset* NewProfile, float BlendTime = -1.0)` | Blends between two profiles at runtime while preserving active runtime overrides. |

- **BlueprintAssignable Delegates:** `OnRecoilTriggered`, `OnSuppressionTriggered`, `OnDamageImpactTriggered`, `OnExplosionShockTriggered`, `OnFlashbangTriggered`, `OnLandingImpactTriggered`, `OnGrenadeThrowTriggered`, `OnReloadCameraMotionTriggered`, `OnJumpTriggered`.
- **Animation Notify (`UAdaptiveCameraShooterAnimNotify`):** Supports `Recoil`, `Suppression`, `DamageImpact`, `ExplosionShock`, `Flashbang`, `LandingImpact`, `GrenadeThrow`, `ReloadCameraMotion`, and `JumpTakeoff`.

### Runtime Overrides & Perspective API (`Category = "Adaptive Camera|Runtime"`)
Exposed identically on **`UAdaptiveCameraShooterComponent`** and **`UAdaptiveCameraShooterCameraModifier`**: `SetPerspectiveMode`, `ClearPerspectiveModeOverride`, `GetPerspectiveMode`, `HasPerspectiveModeOverride`, `IsThirdPersonPerspectiveLocked`, `SetShoulderSide`, `ToggleShoulderSide`, `GetShoulderSide`, `SetCrouchState`, `ClearCrouchStateOverride`, `IsCrouchedState`, `SetMasterIntensityOverride`, `ClearMasterIntensityOverride`, `SetRuntimeMasterIntensityScale`, `ClearRuntimeMasterIntensityScale`, `GetEffectiveMasterIntensity`, `SetAccessibilityOverrides`, `ClearAccessibilityOverrides`, `SetMotionIntensityScale`, `SetCameraRollScale`, `SetChromaticAberrationScale`, `SetReduceFlashIntensity`, `SetUseDarkFlashbang`, `SetBypassForCineCamera`, and `SetBypassForExternalCameraActors`.

### Shipping, Renderer & Asset Manager Notes
- **SDR Post-Tonemap & Forward MSAA Safety:** `AdaptiveCameraShooterFX.usf` targets desktop SDR post-tonemap output (`r.HDR.EnableHDROutput 0`, SM5/SM6, non-VR). Under Forward Shading with MSAA (`NumSamples > 1`), depth-gated 1P near blur safely disables its single-sample depth fetch rather than triggering an RDG validation mismatch.
- **Asset Manager Cooking (`UPrimaryDataAsset`):** Direct `DefaultProfile` or Blueprint `SoftObjectPtr` references cook automatically. If you load `AdaptiveCameraShooterProfile` assets dynamically by `FPrimaryAssetId` in a packaged Shipping build, register `AdaptiveCameraShooterProfile` under **Project Settings -> Asset Manager -> Primary Asset Types to Scan**.

---

## 3. Adaptable Starter Profiles Summary (6 Built-In Data Assets)

All 6 starter profiles default to `Profile.MasterIntensity = 0.65` with each category `MasterIntensity = 1.0`, and remain open for per-project tuning in the Studio Panel or DataAsset editor.

| Parameter | `Modern FPS` (1P) | `Classic FPS` (1P) | `Sniper Optics` (1P/3P) | `Tactical TPS` (3P) | `Modern TPS` (3P) | `Hero Shooter` (3P) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `PerspectiveMode` / `bLock3P` | `FirstPerson` / `true` | `FirstPerson` / `true` | `FirstPerson` / `false` (`Scoped`) | `ThirdPerson` / `false` | `ThirdPerson` / `false` | `ThirdPerson` / `false` |
| `ThirdPersonCameraPullbackCm` (cm) | `0.0` | `0.0` | `0.0` | `-12.0` | `+28.0` | `+125.0` |
| `BaseFOV` / `ADSFOV` (deg) | `90.0` / `62.0` | `102.0` / `86.0` | `88.0` / `16.0` | `76.0` / `54.0` | `84.0` / `62.0` | `98.0` / `78.0` |
| `SprintFOVOffset` (deg) | `3.8` | `4.5` | `3.0` | `3.8` | `5.2` | `6.5` |
| `MaxStrafeRollDegrees` (deg) | `2.60` | `2.40` | `2.10` | `1.65` | `1.85` | `2.20` |
| `LeanHorizontalOffset` (cm) / `LeanInterpSpeed` | `34.0` / `4.4` | `24.0` / `8.5` | `32.0` / `4.0` | `36.0` / `4.8` | `34.0` / `5.8` | `30.0` / `7.5` |
| `3P Shoulder Right` / `3P ADS Right` (cm) | `54.0` / `62.0` | `50.0` / `54.0` | `54.0` / `62.0` | `56.0` / `64.0` | `52.0` / `60.0` | `42.0` / `50.0` |
| `LandingImpactMaxDropCm` (cm) | `64.0` | `22.0` | `68.0` | `52.0` | `52.0` | `42.0` |
| `RecoilVerticalKick` (deg) / `3P Hip Scale` | `1.32` / `0.28` | `0.70` / `0.22` | `2.60` / `0.30` | `1.15` / `0.26` | `1.05` / `0.24` | `0.92` / `0.24` |
| `bEnableDynamicDOF` / `ApertureFStop` (Hip/ADS) | `true` / `6.3 / 2.6` | `false` / `16.0 / 8.0` | `true` / `7.1 / 1.8` | `true` / `6.3 / 2.8` | `true` / `5.6 / 3.2` | `true` / `14.0 / 8.0` |
| `MaxFocusTraceDistance` (cm) | `15000.0` | `20000.0` | `85000.0` | `15000.0` | `15000.0` | `25000.0` |
| `ADSNearBlurSizePercent` (%) | `14.0` | `0.0` (off) | `0.0` (off) | `13.5` | `13.5` | `0.0` (off) |
| `bEnableSniperScope` / `Parallax` | `false` / `-` | `false` / `-` | `true` / `1.28` | `false` / `-` | `false` / `-` | `false` / `-` |
| `SuppressionDesaturation` / `EdgeBlur` | `0.78` / `0.85` | `0.54` / `0.58` | `0.80` / `0.86` | `0.74` / `0.80` | `0.70` / `0.76` | `0.60` / `0.65` |
| `FlashbangMaxDuration` (s) / `StuckFrame` | `4.4` / `0.88` | `3.2` / `0.72` | `4.5` / `0.88` | `4.0` / `0.85` | `3.8` / `0.84` | `3.5` / `0.78` |

---

## 4. Automation Tests & Fab Packaging

- **C++ Automation Tests (`AdaptiveCamera.Shooter.*` - 18 tests):**
  - `AdaptiveCamera.Shooter.SpringConvergenceAndBounds`
  - `AdaptiveCamera.Shooter.ProfileLerpAndPresets`
  - `AdaptiveCamera.Shooter.AccessibilityZeroMotion`
  - `AdaptiveCamera.Shooter.RuntimeOverridesPersistence`
  - `AdaptiveCamera.Shooter.PassiveBaseFeelAndZeroScale`
  - `AdaptiveCamera.Shooter.ThirdPersonFramingAndAdaptation`
  - `AdaptiveCamera.Shooter.GrenadeThrowFirstPersonOnly`
  - `AdaptiveCamera.Shooter.SuppressionVsDamageSeparation`
  - `AdaptiveCamera.Shooter.SprintBaseFOVFlashOriginPauseAndBypass`
  - `AdaptiveCamera.Shooter.PolishMechanics1PAnd3P`
  - `AdaptiveCamera.Shooter.EdgeCasesFpsAndLifecycle`
  - `AdaptiveCamera.Shooter.SniperScopeOptics3PLockAndAutofocus`
  - `AdaptiveCamera.Shooter.VariableADSZoomLeanSyncSprintAndKneeFlexion`
  - `AdaptiveCamera.Shooter.FeatureRackReflectionAndIntensityGating`
  - `AdaptiveCamera.Shooter.CommercialReadinessP0P1`
  - `AdaptiveCamera.Shooter.AuditRegressions`
  - `AdaptiveCamera.Shooter.SmoothWallCollisionCloseADSConvergenceAndSprint`
  - `AdaptiveCamera.Shooter.StandardTPSShoulderAndFreeLookOrbit`
- **Packaging (`Config/FilterPlugin.ini`):** Includes `/Config/...`, `/Content/...`, `/Resources/...`, `/Shaders/...`, `/Source/...`, and `/README.md` under `[FilterPlugin]` so `BuildPlugin` packages all 6 starter profiles, icons, shaders, and source without `Binaries/` or `Intermediate/`.

```powershell
# Ensure LINUX_MULTIARCH_ROOT points to Unreal Engine 5.8's v26_clang-20.1.8-rockylinux8 toolchain when compiling Linux targets
& "<UE_5.8>\Engine\Build\BatchFiles\RunUAT.bat" BuildPlugin `
  -Plugin="<PathToProject>\Plugins\AdaptiveCamera_Shooter\AdaptiveCamera_Shooter.uplugin" `
  -Package="<OutputDir>\AdaptiveCamera_Shooter" `
  -TargetPlatforms=Win64+Linux -Rocket -StrictIncludes
```

---

## 5. License & Support

- **Documentation:** [https://fractumsoftware.github.io/adaptive-camera-docs/](https://fractumsoftware.github.io/adaptive-camera-docs/)
- **Discord Support:** [https://discord.gg/3ZYSpCJwb](https://discord.gg/3ZYSpCJwb)
- **Email Support:** `fractumsoftware@gmail.com`
- **Fab Storefront:** [https://www.fab.com/sellers/Fractum%20Software](https://www.fab.com/sellers/Fractum%20Software)
- **Target Scope:** Desktop `Win64` and `Linux` (SM5/SM6 renderers, non-VR).
- **Origin & Licensing:** All C++ source code, HLSL shaders, and Data Asset presets included in this plugin are original Fractum Software assets.
