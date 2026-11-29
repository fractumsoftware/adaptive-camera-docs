# Adaptive Camera: Action - Adventure - Third-Person Combat Camera & Impact FX (UE 5.8)

**Fab Title:** `Adaptive Camera: Action - Adventure | Lock-On, Presets & Bonus FX (Blueprint & C++)`  
**Author:** Ricardo Pinto / Fractum Software  
**Support:** `fractumsoftware@gmail.com`  
**Target Engine:** Unreal Engine 5.8 (`Win64`, `Linux` - SM5/SM6 Desktop Renderers)

Blueprint-ready third-person camera modifier cooperating with `USpringArmComponent`, centered exploration framing with combat engagement offset, diagonal and near-ground boss lock-on framing with 100% adversary optical DOF focus and vertical free-look lock, synchronized dolly-zoom, cinematic two-shot dialogue camera, 3-phase jump arc with multi-axis landing absorption, standalone time-dilation critical hit-stop, continuous low-health and healing states, animation notifies, and post-tonemap HLSL parry/hit-stop/negative-frame impact shader pass for **Action - Adventure** games in **Unreal Engine 5.8**.

---

## 1. Architecture & Modules

**Adaptive Camera: Action - Adventure** (`Plugins/AdaptiveCamera_Action/`) is a standalone C++ plugin with no external plugin or game-module dependencies. It can be installed on its own or alongside the other plugins in the **Adaptive Camera** suite (`Adaptive Camera: Shooter`, `Adaptive Camera: Horror`, `Adaptive Camera: Strategy`) in the same project.

- **Public Symbol Prefix:** `UAdaptiveCameraAction*`, `FAdaptiveCameraAction*`, and `EAdaptiveCameraAction*`; primary asset type `AdaptiveCameraActionProfile`.
- **Feature Scope:** Configurable third-person exploration (`ShoulderHorizontalOffset` off-center on narrative duel presets or centered `0.0` on crowd/boss presets, plus optional `bUseIncomingBaseFOV` preservation) with automatic lateral framing shift during unlocked combat (`NotifyCombatEngagement`), orbital inertia, translation lag, steadicam idle float, sprint irregular motion + FOV boost + HLSL peripheral speed blur (`bEnableSprintCameraEffect`, `SprintPeripheralBlurStrength`), asymmetric crouch-down vs. stand-up camera smoothing (`bEnableCrouchCameraMotion`), fluid knee-cushioning 3-phase jump arc (anticipation dip -> airborne lift -> damped multi-axis landing absorption gated by `AutoLandingMinSpeedCmPerSec`), native 3-stage SafePivot `ECC_Camera` collision avoidance ignoring pawns so close-quarters NPCs and corner walls never collapse camera pullback or clip geometry, directional melee follow-through (`TriggerAttackMotion`, `AttackCameraMotionScale`, `AttackInstabilityScale`) plus adaptive close-combat chaos/order stability (`CloseCombatChaosOrderAlpha`, `CloseCombatLateralBoostCm`), diagonal low-angle duel lock-on framing with elastic soft-saturated free-look (zero hard-clamp stutter), `95%` vertical free-look pitch restriction on `Boss Low-Angle Duel` (`LockOnVerticalFreeLookRestriction`), toggleable distance-coupled Lock-On dolly-zoom (`bEnableLockOnCinematicZoomPullback`, `SetLockOnDollyZoomOverride`), mandatory planar-depth Lock-On Rack Focus (`100%` adversary optical focus via `LockOnMidpointFocusBias = 1.0`), cinematic two-shot Dialogue Camera (`StartDialogueCamera`, `StopDialogueCamera`, `50-54 deg` FOV, `100%` locked two-shot framing by default with protagonist radial clearance guard and `100%` NPC optical focus at `f/2.0 - f/2.6`), impactful critical and combo **Hit-Stop** (`0.40s` - `0.58s` single-player world time dilation guarded against split-screen and external slow-mo overrides + tension lock + crisp post-freeze release punch, runtime `SetCriticalMicroHitStopOverride`), optional clean stylized negative impact frame (`bEnableNegativeImpactFrame`, strictly zeroed when `bReduceFlashIntensity = true`), vivid crimson low-health borders + screen-wide mild desaturation, luminous edge-to-center healing wave, `UAdaptiveCameraActionAnimNotify`, and multiplayer local-player isolation.
- **`MasterIntensity` Scaling:** `UAdaptiveCameraActionProfileDataAsset::MasterIntensity` defaults to `0.65`, while every category struct exposes `MasterIntensity` defaulting to `1.0` (`[0.0 .. 1.0]`). Setting either scalar to `0.0` disables output and skips the RDG shader pass; `1.0` applies full configured values without double attenuation.
- **Module Breakdown (`AdaptiveCamera_Action.uplugin`):**

| Module | Type | `LoadingPhase` | `PlatformAllowList` | Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **`AdaptiveCameraAction`** | `Runtime` | `PostConfigInit` | `Win64`, `Linux` | Mounts `/Plugin/AdaptiveCamera_Action` (`Shaders/AdaptiveCameraActionFX.usf`), registers `r.AdaptiveCameraAction.Enable` and `r.AdaptiveCameraAction.Debug` CVars, registers `FAdaptiveCameraActionViewExtension` after `FCoreDelegates::GetOnPostEngineInit()`, and provides the runtime classes (`UAdaptiveCameraActionProfileDataAsset`, `UAdaptiveCameraActionCameraModifier`, `UAdaptiveCameraActionComponent`, `UAdaptiveCameraActionAnimNotify`, and `FAdaptiveCameraAction*` structs). Zero editor dependencies. |
| **`AdaptiveCameraActionEditor`** | `Editor` | `PostEngineInit` | `Win64`, `Linux` | Registers `FAdaptiveCameraActionEditorStyle` (`Resources/Icon128.png`, `Resources/IconToolbar.svg`), the dockable **Adaptive Camera: Action - Adventure** panel (`AdaptiveCameraActionStudioTab`) via `FGlobalTabmanager`, and the Play toolbar button (`AdaptiveCameraActionStudioToolbarButton`) under `AdaptiveCameraActionToolbar`, providing **5 Modular Feature Rack tabs + Profiles (6 tabs total)**, Live Preview, A/B Split Compare, Save as DataAsset (under `/Game/`), Revert Viewport, and Live PIE impulse/state testing. |

- **Render Thread & HLSL Pipeline (`/Plugin/AdaptiveCamera_Action`):**
  - The global pixel shader `FAdaptiveCameraActionFXPS` (`Shaders/AdaptiveCameraActionFX.usf`, entry point `MainPS`) runs at `EPostProcessingPass::Tonemap` via RDG (`AddDrawScreenPass`), clamping all `Texture2DSampleLevel` UVs to `[Input_UVViewportBilinearMin, Input_UVViewportBilinearMax]`.
  - Includes a 12-tap weighted radial blur around `RadialBlurCenterUV`, 8-tap radial peripheral sprint speed blur preserving center clarity (`SprintPeripheralBlurStrength`), peripheral R/B chromatic dispersion, luminance desaturation with `AccentTint`, HDR-preserving S-curve hit-stop contrast grading, optional clean high-contrast stylized negative impact frame (`NegativeFrameIntensity`, `NegativeFrameTint`, free of distracting radial rays and strictly disabled when `bReduceFlashIntensity == true`), Perfect Parry edge/ring flash, vivid crimson low-health borders with mild screen-wide desaturation, luminous edge-to-center healing wave, and interactive A/B Split Compare.

---

## 2. Installation & Integration

### Step 1 - Enable the Plugin & Add `UAdaptiveCameraActionComponent`
1. Copy `AdaptiveCamera_Action/` into `<PathToProject>/Plugins/` and enable it under **Edit -> Plugins -> Camera -> Adaptive Camera: Action - Adventure** or in `<PathToProject>.uproject`:
   ```json
   "Plugins": [
     { "Name": "AdaptiveCamera_Action", "Enabled": true }
   ]
   ```
2. Open your player `ACharacter` or `APawn` Blueprint/C++ class, click **Add Component**, and add **Adaptive Camera: Action - Adventure Component** (`UAdaptiveCameraActionComponent`).
3. Dedicated servers and non-local simulated proxies are bypassed automatically; only locally controlled players register `UAdaptiveCameraActionCameraModifier` on their `APlayerCameraManager` and push per-player HLSL state.

### Step 2 - Select, Customize, or Create a `UAdaptiveCameraActionProfileDataAsset`
1. **Included Adaptable Starter Profiles (`Content/Presets/` - 6 Data Assets):**
   - `/AdaptiveCamera_Action/Presets/DA_Action_SoulsLikeLockOn` (`Precision Duel Lock-On`)
   - `/AdaptiveCamera_Action/Presets/DA_Action_HackAndSlash` (`Crowd Hack and Slash`)
   - `/AdaptiveCamera_Action/Presets/DA_Action_CinematicExecution` (`Cinematic Execution`)
   - `/AdaptiveCamera_Action/Presets/DA_Action_AggressiveSpectacle` (`Aggressive Combo Spectacle`)
   - `/AdaptiveCamera_Action/Presets/DA_Action_BossLowAngle` (`Boss Low-Angle Duel`)
   - `/AdaptiveCamera_Action/Presets/DA_Action_NarrativeExploration` (`Narrative Exploration`)
   All 6 starter profiles are designed as customizable baselines that you can tune or duplicate per combat style or encounter.
2. **Adaptive Camera: Action - Adventure Panel:** Open from the Level Editor Play toolbar (`AdaptiveCameraActionStudioTab`):
   - Load any of the 6 starter profiles from the 3x2 **Apply Preset** selector and edit parameters across the **5 Modular Feature Rack tabs + Profiles (6 tabs total)** (**Third-Person Camera**, **Combat & Lock-On**, **DOF & Rack Focus**, **Impact / Parry Shader**, **Accessibility**, **Profiles**).
   - Use **Live Preview**, **A/B Split Compare**, **Save as DataAsset...**, **Apply to Viewport** / **Revert Viewport** (`Ctrl+Z`), and **Live PIE Tester** (**Test Parry**, **Test Critical Hit**, **Test Hit-Stop**, **Test Rack Focus**, **Test Dialogue**, **Test Low Health**, **Test Heal**).
3. **`USpringArmComponent` & Camera Collision Note:** `UAdaptiveCameraActionCameraModifier` cooperates with `USpringArmComponent` setups (`bUsePawnControlRotation = true`) and sweeps the complete camera offset (including diagonal and boss low-angle lock-on framing and two-shot dialogue offsets) against `ECC_Camera` (`bPreventCameraObstruction`, `CollisionProbeSize`).

### Step 3 - Connect Blueprint Events, Delegates & `UAdaptiveCameraActionAnimNotify`

| Blueprint / C++ Function | Signature & Defaults | Gameplay Usage |
| :--- | :--- | :--- |
| **`SetLockOnTarget`** | `(AActor* TargetActor)` | Enables diagonal or Boss Low-Angle (`bEnableBossLowAngleLockOn`) dual-target framing, dynamic Dutch tilt, horizontal/vertical free-look fencing (`bRestrictLockOnFreeLook`, `LockOnVerticalFreeLookRestriction`), optional synchronized dolly-zoom (`bEnableLockOnCinematicZoomPullback`), and 100% adversary planar Rack Focus (`bMandatoryRackFocusOnLockOn`). |
| **`ClearLockOnTarget`** | `()` | Disengages lock-on and returns smoothly to centered orbital exploration framing. |
| **`NotifyCombatEngagement`** / **`TriggerAttackMotion`** | `(float HoldDuration = 2.2f)` / `(const FVector& LocalSwingDirection, float Intensity = 1.0f)` | Opens off-center combat framing and injects directional melee follow-through impulse modulated by `AttackCameraMotionScale`, `AttackInstabilityScale`, and `CloseCombatChaosOrderAlpha`. |
| **`SetSprintState`** / **`SetCrouchState`** | `(bool bNewSprinting)` / `(bool bNewCrouched)` | Explicit runtime sprint/crouch overrides (also auto-detected on `ACharacter`), driving sprint irregular motion + peripheral edge blur (`GetSprintEffectAlpha`) and asymmetric crouch transitions. |
| **`SetLockOnDollyZoomOverride`** / **`ClearLockOnDollyZoomOverride`** | `(bool bEnabled)` / `()` | Enables or disables synchronized Lock-On dolly-zoom at runtime without mutating Data Assets (`IsLockOnDollyZoomEnabled`). |
| **`SetLockOnDuelSide`** / **`GetLockOnDuelSide`** | `(float SideSign)` / `() const -> float` | Flips or centers the lateral duel offset relative to the player-to-enemy axis (`-1.0` = left, `0.0` = centered, `+1.0` = right). |
| **`StartDialogueCamera`** / **`StopDialogueCamera`** / **`IsInDialogueCamera`** | `(AActor* DialoguePartner, float BlendTime = 0.35f)` / `(float BlendTime = 0.35f)` / `() const -> bool` | Engages or exits cinematic two-shot dialogue framing between protagonist and NPC (`DialogueTargetFOV`, `DialogueTwoShotLateralOffsetCm`, `DialogueForwardCloseInCm`, smooth `100%` default lock with zero hard-clamp stutter, and 100% NPC focus at `DialogueApertureFStop`). |
| **`TriggerJump`** / **`TriggerLandingImpact`** | `(float Intensity = 1.0f)` / `(float DownwardSpeedCmPerSec = 500.0f, float Intensity = 1.0f)` | Triggers the 3-phase jump camera arc (anticipation dip -> airborne apex lift -> fluid knee-cushioning landing absorption and micro-vibration; also auto-detected on `ACharacter`). |
| **`TriggerNegativeImpactFrame`** | `(float DurationOverride = -1.0f, float Intensity = 1.0f)` | Triggers an explicit stylized negative impact frame burst (suppressed when `bReduceFlashIntensity == true`). |
| **`TriggerCriticalHitImpact`** | `(const FVector& WorldImpactLocation, float Intensity = 1.0f)` | Triggers standalone time-dilation Hit-Stop (`0.38s` - `0.52s`), locked impact tension, crisp post-freeze release punch (`HitStopReleasePunchScale`), S-curve contrast boost, radial blur, and optional stylized negative impact frame (`bTriggerNegativeOnCritical`). |
| **`SetCriticalMicroHitStopOverride`** / **`ClearCriticalMicroHitStopOverride`** | `(bool bEnabled)` / `()` | Toggles critical/combo Hit-Stop and standalone world time dilation ON/OFF at runtime without mutating any Data Asset. |
| **`TriggerHitStopPulse`** | `(float Duration = 0.45f, float Intensity = 1.0f)` | Triggers real time-dilation Hit-Stop freeze (`0.02..1.20 s`), crisp release punch, HLSL impact framing, and optional combo negative impact frame (`bTriggerNegativeOnComboHitStop`). |
| **`TriggerParryImpact`** | `(const FVector& WorldImpactLocation, float Intensity = 1.0f)` | Triggers parry FOV impulse (`ParryFOVPunch`), 12-tap radial blur centered at `WorldImpactLocation`, parry ring flash, and accent tint. |
| **`SetHealthNormalized`** / **`IsLowHealth`** | `(float Health01)` / `() const -> bool` | Below `LowHealthThreshold` (`0.30`), ramps organic low-health sway, vivid crimson border pulse, and mild screen-wide desaturation. |
| **`TriggerHealEffect`** | `(float Intensity = 1.0f, float DurationOverride = -1.0f)` | Triggers upward relief pitch lift, damped FOV relaxation, temporary low-health sway attenuation, and a luminous edge-to-center recovery shader wave. |
| **`StartRackFocus`** / **`ClearRackFocus`** | `(float TargetDistanceCm, float TargetApertureFStop = 2.2f, float Duration = -1.0f)` / `()` | Manual focal distance and aperture transition (`Duration < 0` holds until `ClearRackFocus`). |
| **`SwitchProfile`** | `(UAdaptiveCameraActionProfileDataAsset* NewProfile, float BlendTime = -1.0f)` | Interpolates between profiles while preserving active runtime overrides. |

- **BlueprintAssignable Delegates:** `OnParryImpactTriggered`, `OnCriticalHitTriggered`, `OnHitStopTriggered`, `OnLockOnTargetChanged`, `OnRackFocusChanged`, `OnLowHealthStateChanged`, `OnHealEffectTriggered`, `OnDialogueCameraChanged`.
- **Animation Notify (`UAdaptiveCameraActionAnimNotify`):** Supports `ParryImpact`, `CriticalHit`, `HitStopPulse`, `AttackMotion`, `StartRackFocus`, `ClearRackFocus`, `HealEffect`, `JumpTakeoff`, and `JumpLanding`.
- **Runtime Overrides API (`Category = "Adaptive Camera|Runtime"`):** Identical setters/getters on both Component and CameraModifier (`SetMasterIntensityOverride`, `SetRuntimeMasterIntensityScale`, `SetAccessibilityOverrides`, `SetMotionIntensityScale`, `SetCameraRollScale`, `SetChromaticAberrationScale`, `SetReduceFlashIntensity`, `SetCriticalMicroHitStopOverride`, `ClearCriticalMicroHitStopOverride`, `SetNegativeImpactFrameOverride`, `ClearNegativeImpactFrameOverride`, `SetLockOnDollyZoomOverride`, `ClearLockOnDollyZoomOverride`, `SetBypassForCineCamera`, `SetBypassForExternalCameraActors`).
- **Shipping, Renderer & Asset Manager Notes:** `AdaptiveCameraActionFX.usf` targets desktop SDR post-tonemap output (`r.HDR.EnableHDROutput 0`, SM5/SM6, non-VR). Direct `DefaultProfile` or Blueprint references cook automatically; if loading `AdaptiveCameraActionProfile` assets dynamically by `FPrimaryAssetId` in a packaged Shipping build, register `AdaptiveCameraActionProfile` under **Project Settings -> Asset Manager -> Primary Asset Types to Scan**.

---

## 3. Adaptable Starter Profiles Summary (6 Built-In Data Assets)

All 6 starter profiles default to `Profile.MasterIntensity = 0.65` with each category `MasterIntensity = 1.0`.

| Parameter | `Precision Duel Lock-On` | `Crowd Hack and Slash` | `Cinematic Execution` | `Aggressive Combo Spectacle` | `Boss Low-Angle Duel` | `Narrative Exploration` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `BaseFOV` (deg) | `74.0` | `79.0` | `66.0` | `80.0` | `76.0` | `72.0` |
| `ShoulderHorizontalOffset` (cm) | `28.0` | `14.0` | `36.0` | `26.0` | `20.0` | `42.0` |
| `SprintPeripheralBlurStrength` | `0.20` | `0.28` | `0.18` | `0.26` | `0.18` | `0.04` |
| `LockOnPitchBiasDegrees` (deg) | `-3.8` | `+0.5` | `-0.8` | `+0.6` | `4.8` (`+6.6` Boss) | `-1.5` |
| `LockOnVerticalOffsetCm` (cm) | `+24.0` | `+80.0` | `+2.0` | `-4.0` | `-36.0` (`-48.0` Boss) | `+6.0` |
| `LockOnDuelLateralOffsetCm` (cm) | `78.0` | `64.0` | `88.0` | `88.0` | `92.0` | `78.0` |
| `LockOnBasePullbackCm` (cm) | `34.0` | `24.0` | `18.0` | `42.0` | `46.0` | `20.0` |
| `bEnableLockOnCinematicZoomPullback` (`Pull / FOV`) | `true` (`118 / -15.0`) | `false` (`110 / -13.5`) | `true` (`152 / -20.5`) | `true` (`96 / -14.5`) | `true` (`128 / -18.5`) | `false` (`115 / -14.0`) |
| `bEnableBossLowAngleLockOn` / `RestrictFreeLook` | `false` / `true` (`86%`) | `false` / `false` | `false` / `true` (`90%`) | `false` / `true` (`42%`) | `true` / `true` (`88%`) | `false` / `true` (`88%`) |
| `AttackCameraMotionScale` / `ChaosOrder` | `0.68` / `0.85` | `0.88` / `0.35` | `0.90` / `0.80` | `1.65` / `0.10` | `0.78` / `0.78` | `0.52` / `0.85` |
| `bEnableCriticalMicroHitStop` (`Duration` s) | `true` (`0.40`) | `false` | `true` (`0.58`) | `true` (`0.50`) | `true` (`0.48`) | `false` |
| `bMandatoryRackFocusOnLockOn` (`f-stop`) | `true` (`2.6`) | `false` (`4.5`) | `true` (`1.8`) | `true` (`2.8`) | `true` (`2.2`) | `true` (`2.8`) |
| `DialogueTargetFOV` (deg) / `f-stop` | `54.0` / `2.6` | `56.0` / `3.5` | `50.0` / `2.4` | `52.0` / `2.4` | `52.0` / `2.4` | `50.0` / `2.0` |
| `bEnableNegativeImpactFrame` (`Crit / Combo`) | `false` | `false` | `true` (`Crit`) | `true` (`Crit+Combo`) | `false` | `false` |
| `LowHealthVignetteStrength` / `Desat` | `0.74` / `0.50` | `0.62` / `0.40` | `0.84` / `0.62` | `0.74` / `0.52` | `0.72` / `0.50` | `0.64` / `0.46` |

---

## 4. Building, Automation Tests & Packaging

Built-in C++ automation tests (`23` tests under `WITH_DEV_AUTOMATION_TESTS`) cover:
- `AdaptiveCamera.ActionAdventure.SpringConvergenceAndBounds`
- `AdaptiveCamera.ActionAdventure.ProfileLerpAndPresets`
- `AdaptiveCamera.ActionAdventure.AccessibilityZeroMotion`
- `AdaptiveCamera.ActionAdventure.RuntimeOverridesPersistence`
- `AdaptiveCamera.ActionAdventure.ExplorationAutofocus`
- `AdaptiveCamera.ActionAdventure.ZeroScaleExactDeltaWithBaseFeel`
- `AdaptiveCamera.ActionAdventure.CinematicDuelLockOnFraming`
- `AdaptiveCamera.ActionAdventure.LowHealthStateAndEffects`
- `AdaptiveCamera.ActionAdventure.HealEffectAndSwayAttenuation`
- `AdaptiveCamera.ActionAdventure.LockOnControllerYawWrap`
- `AdaptiveCamera.ActionAdventure.PostProcessMasterIntensityZero`
- `AdaptiveCamera.ActionAdventure.AnimNotifyWorldRadiusIsolation`
- `AdaptiveCamera.ActionAdventure.PauseFreezeAndCineCameraBypass`
- `AdaptiveCamera.ActionAdventure.PolishMechanicsAndModes`
- `AdaptiveCamera.ActionAdventure.EdgeCasesTargetDestroyAndFps`
- `AdaptiveCamera.ActionAdventure.ReworkedHitStopSprintCrouchAttackAndNPCCollision`
- `AdaptiveCamera.ActionAdventure.FeatureRackReflectionAndIntensityGating`
- `AdaptiveCamera.ActionAdventure.CommercialReadinessP0P1`
- `AdaptiveCamera.ActionAdventure.AuditRegressions`
- `AdaptiveCamera.ActionAdventure.SmoothWallCollisionSprintAndDollyZoom`
- `AdaptiveCamera.ActionAdventure.StrictSmoothFreeLookSpringArmGuard`
- `AdaptiveCamera.ActionAdventure.DistanceDrivenDollyZoomAndPresetDiversity`
- `AdaptiveCamera.ActionAdventure.CloseCombatStabilityFreeLookOrbitAndSprint`

`Config/FilterPlugin.ini` includes `/Config/...`, `/Content/...`, `/Resources/...`, `/Shaders/...`, `/Source/...`, and `/README.md` under `[FilterPlugin]` so `BuildPlugin` packages source, icon, all 6 starter profiles, and `Shaders/AdaptiveCameraActionFX.usf` without `Binaries/` or `Intermediate/`:

```powershell
# Ensure LINUX_MULTIARCH_ROOT points to Unreal Engine 5.8's v26_clang-20.1.8-rockylinux8 toolchain when compiling Linux targets
& "<UE_5.8>\Engine\Build\BatchFiles\RunUAT.bat" BuildPlugin `
  -Plugin="<PathToProject>\Plugins\AdaptiveCamera_Action\AdaptiveCamera_Action.uplugin" `
  -Package="<OutputDir>\AdaptiveCamera_Action" `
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
