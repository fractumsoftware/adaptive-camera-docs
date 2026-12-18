# Adaptive Camera: Horror - Survival Horror, Bodycam, and VHS Camera FX (UE 5.8 and 5.9)

**Fab Title:** `Adaptive Camera: Horror - Complete First-Person Camera System`  
**Author:** Fractum Software  
**Support:** `fractumsoftware@gmail.com`  
**Target Engine:** Unreal Engine 5.8 and 5.9  
**Target Platforms:** Windows (`Win64`) and Linux Unreal Engine builds (Editor and packaged desktop builds, SM5 and SM6 renderers, non-VR, SDR output)  
**Camera Perspective:** **First-Person Only**

Blueprint-ready **First-Person Only** camera modifier, low-light focus hunting DOF, directional jump scare shock springs, accessibility comfort scaling, and post-tonemap HLSL bodycam/VHS shader pass for survival horror, found-footage, and bodycam games in **Unreal Engine 5.8 and 5.9**.

---

## 1. Architecture and Modules

**Adaptive Camera: Horror** (`Plugins/AdaptiveCamera_Horror/`) is a standalone C++ plugin with no external plugin or game-module dependencies. It can be installed on its own or alongside the other plugins in the **Adaptive Camera** suite (`Adaptive Camera: Shooter`, `Adaptive Camera: Action-Adventure`, `Adaptive Camera: Strategy`) in the same project.

- **Public Symbol Prefix:** `UAdaptiveCameraHorror*`, `FAdaptiveCameraHorror*`, and `EAdaptiveCameraHorror*`; primary asset type `AdaptiveCameraHorrorProfile`.
- **Perspective Scope (First-Person Only):** Built for first-person character, bodycam, and found-footage camera setups (third-person orbit and spring-arm cameras are not supported).
- **Feature Scope:** Tension-driven breathing, cardiac pulse, bodycam footstep stride, crouch camera transitions (`bEnableCrouchCameraMotion`), handheld sway and fear tremor, turn inertia, directional jump scare impulse, **Threat Gaze Lock-On, and Optical Dolly Zoom** (`StartThreatDollyZoom`, `StartThreatDollyZoomAtLocation`, `TriggerDreadDollyZoomPulse`, `StopThreatDollyZoom`, with collision-aware framing, manual look-away break, and `ClaustrophobicCompress` / `AbyssalStretch` modes), stress vignette and low-sanity FOV/Dutch tilt, raycast autofocus with low-light focus hunting, runtime overrides, accessibility scaling, animation notifies, and a post-tonemap HLSL bodycam/VHS shader.
- **`MasterIntensity` Scaling:** The profile asset (`UAdaptiveCameraHorrorProfileDataAsset::MasterIntensity`, default `0.65`) and every category struct (`MasterIntensity`, default `1.0`, range `[0.0 .. 1.0]`) expose independent intensity scalars, where `0.0` disables output and `1.0` applies full configured values without compounding attenuation.
- **Module Breakdown (`AdaptiveCamera_Horror.uplugin`):**

| Module | Type | `LoadingPhase` | `PlatformAllowList` | Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **`AdaptiveCameraHorror`** | `Runtime` | `PostConfigInit` | `Win64`, `Linux` | Mounts `/Plugin/AdaptiveCamera_Horror` (`Shaders/AdaptiveCameraHorrorFX.usf`), registers `r.AdaptiveCameraHorror.Enable` / `r.AdaptiveCameraHorror.Debug` CVars and `FAdaptiveCameraHorrorViewExtension`, and provides the runtime classes (`UAdaptiveCameraHorrorProfileDataAsset`, `UAdaptiveCameraHorrorCameraModifier`, `UAdaptiveCameraHorrorComponent`, `UAdaptiveCameraHorrorAnimNotify`, and `FAdaptiveCameraHorror*` structs). Zero dependencies on `UnrealEd`, `Slate`, `PropertyEditor`, `ToolMenus`, or `CinematicCamera`. |
| **`AdaptiveCameraHorrorEditor`** | `Editor` | `PostEngineInit` | `Win64`, `Linux` | Registers `FAdaptiveCameraHorrorEditorStyle` (`AdaptiveCameraHorrorEditorStyle` using `Resources/Icon128.png` and `Resources/IconToolbar.svg`), the dockable **Adaptive Camera: Horror** panel (`AdaptiveCameraHorrorStudioTab`), the **Adaptive Camera: Horror** toolbar button (`AdaptiveCameraHorrorStudioToolbarButton`) in `LevelEditor.LevelEditorToolBar.PlayToolBar` (section `AdaptiveCameraHorrorToolbar`), Live Preview, A/B Split compare, DataAsset saving (under `/Game/`), Scene Camera Sync / Revert Viewport (`Ctrl+Z` for `ACineCameraActor` plus transient non-saved preview volumes), and Live PIE Tester triggers. |

- **Render Thread, Multi-Viewport Isolation, and HLSL Pipeline (`/Plugin/AdaptiveCamera_Horror`):**
  - The global pixel shader `FAdaptiveCameraHorrorFXPS` (`Shaders/AdaptiveCameraHorrorFX.usf`) runs at `EPostProcessingPass::Tonemap` via RDG (`AddDrawScreenPass`).
  - **Console Variables:** `r.AdaptiveCameraHorror.Enable` (default `1`) toggles the HLSL pass; `r.AdaptiveCameraHorror.Debug` (default `0`) renders a ViewRect-safe telemetry bar showing intensity, glitch/chroma, tape noise, and split-compare divider position.
  - **Per-Viewport and Split-Screen Isolation:** `FAdaptiveCameraHorrorViewExtension` isolates up to 4 local players across multiple scenes via scene-keyed `RuntimeSlots` (`MaxRuntimeShaderSlots = 16`) from the editor viewport preview (`EditorPreview`) and rejects SceneCaptures, ReflectionCaptures, PlanarReflections, and VirtualTextures. `BeginRenderViewFamily` snapshots a POD bundle to the Render Thread, and each `SubscribeToPostProcessingPass` delegate captures its resolved view parameters by value.
  - **ViewRect Handling:** Maps `UVAndScreenPos.xy` through `Input_UVViewportMin` and `Input_UVViewportSizeInverse` and clamps all sample UVs to `[Input_UVViewportBilinearMin, Input_UVViewportBilinearMax]` for screen percentage, split-screen, and Movie Render Queue compatibility.
  - **Shader Modes:** Optical fisheye barrel distortion, dual-band VHS tracking drift, temporal luma/chroma tape noise, radial chromatic aberration + horizontal analog chroma bleed, analog sensor/tape color cast (`VHSSensorTint`), and A/B Split Compare (`bEnableSplitCompare`, `SplitComparePosition`).

---

## 2. Installation and Integration

> **Perspective Compatibility (First-Person Only):** `Adaptive Camera: Horror` supports **First-Person Only** camera setups (first-person character, bodycam, and found-footage cameras). Third-person spring-arm or orbit cameras are not supported by this plugin.

### Integration Tiers (Automatic vs. Blueprint)
- **Automatic (Zero Blueprint Wiring):** Passive breathing, heartbeat pulse, bodycam footstep stride, handheld drift, turn inertia, `ACharacter` crouch auto-detection, raycast autofocus DOF, Sequencer/external camera bypass, and pause freeze run automatically once `UAdaptiveCameraHorrorComponent` is attached.
- **Blueprint / AnimNotify Driven:** Dynamic fear and sanity scaling (`SetFearLevel`, `SetSanityLevel`), ambient illumination overrides (`SetAmbientLightFactor`), tension spikes, directional jump scares (`TriggerJumpScare`), threat gaze lock-on and dolly zoom (`StartThreatDollyZoom`, `TriggerDreadDollyZoomPulse`), VHS glitch bursts (`TriggerVHSGlitch`), custom locomotion velocity feeds, and runtime/accessibility overrides.
- **Material Setup:** None required.

### Step 1 - Enable the Plugin and Add `UAdaptiveCameraHorrorComponent`
1. Copy `AdaptiveCamera_Horror/` into `<PathToProject>/Plugins/` and enable it under **Edit -> Plugins -> Camera -> Adaptive Camera: Horror** or in `<PathToProject>.uproject`:
   ```json
   "Plugins": [
     { "Name": "AdaptiveCamera_Horror", "Enabled": true }
   ]
   ```
2. Open your player `ACharacter`, `APawn`, `APlayerController`, or fixed diegetic `ACameraActor` Blueprint/C++ class, click **Add Component**, and add **Adaptive Camera: Horror Component** (`UAdaptiveCameraHorrorComponent`).
3. On local player clients (skipping dedicated servers and remote proxies automatically), the component registers a `UAdaptiveCameraHorrorCameraModifier` on the player's `APlayerCameraManager` during `BeginPlay` (or once possessed / active `ViewTarget` for `ACameraActor`), passively samples owner movement velocity and grounded state each tick for bodycam footstep bob, and unregisters on `UnPossess()` and `EndPlay`.

### Step 2 - Select, Tune, or Create a `UAdaptiveCameraHorrorProfileDataAsset`
1. **Included Presets (`Content/Presets/` - 6 data assets):** Six adaptable Data Assets are included (enable **Show Plugin Content** in Content Browser settings):
   - `/AdaptiveCamera_Horror/Presets/DA_Horror_FoundFootageVHS` (`Found-Footage VHS`)
   - `/AdaptiveCamera_Horror/Presets/DA_Horror_BodycamParanormal` (`Bodycam Paranormal`)
   - `/AdaptiveCamera_Horror/Presets/DA_Horror_PsychologicalDread` (`Psychological Horror`)
   - `/AdaptiveCamera_Horror/Presets/DA_Horror_SurvivalHorror` (`Survival Horror`)
   - `/AdaptiveCamera_Horror/Presets/DA_Horror_PursuitPanic` (`Pursuit Panic`)
   - `/AdaptiveCamera_Horror/Presets/DA_Horror_AnalogLowLight` (`Analog Low-Light Camcorder`)
   You can also create new assets via **Right-Click -> Miscellaneous -> Data Asset -> AdaptiveCameraHorrorProfileDataAsset** or directly from the Studio panel via **Save as DataAsset...**.
2. **Adaptive Camera: Horror Panel:** Click **Adaptive Camera: Horror** in the Level Editor Play toolbar (or open **Window / Tools -> Adaptive Camera: Horror**, Tab ID `AdaptiveCameraHorrorStudioTab`):
   - Pick a data asset from the top profile picker, click **Switch to Temp Scratch** (inside **Profile Info**) for in-memory editing, or click **Save as DataAsset...** to export a reusable asset.
   - Load any of the 6 presets from the **Apply Base Preset** selector (**Found-Footage VHS**, **Bodycam Paranormal**, **Psychological Horror**, **Survival Horror**, **Pursuit Panic**, **Analog Low-Light Camcorder**) and adjust parameters across the **4 feature rack tabs** (**Movement**, **Fear and Sanity**, **Post-Process**, **Accessibility**), where each feature card combines an explicit enable/disable toggle with its dedicated `0% .. 100%` intensity slider and full parameter access.
   - Under **Editor Viewport Preview**, enable **Live Preview** for instant HLSL feedback in the Level Editor viewport, toggle **A/B Split** with the divider slider, adjust **Tension Spike**, **Fear**, **Low-Light Hunt**, and **VHS Glitch**, or use **Scene Camera Sync** (**Apply to Viewport Camera** / **Revert Viewport Changes**) and **Revert Viewport** (`Ctrl+Z` supported for `ACineCameraActor`) using a transient non-saved `APostProcessVolume` (without modifying level `APostProcessVolume` actors); under **Live PIE Tester**, trigger **Tension Spike**, **Jump Scare**, **VHS Glitch**, **Threat Dolly Zoom**, and **Toggle Crouch** while running Play-In-Editor.
3. Assign your profile to `UAdaptiveCameraHorrorComponent::DefaultProfile` (and set `DefaultProfileBlendTime`, default `0.25 s`).
4. **Studio Panel vs. Standard Unreal DataAsset Editor:** Technical setup, curve, spring stiffness, and optics parameters hidden from the Studio rack remain editable directly in the standard **Unreal DataAsset Editor** (`UAdaptiveCameraHorrorProfileDataAsset`) and C++:
   - `MovementSettings`: `CrouchInitiationDelay`, `bUseIncomingBaseFOV`, `PulseWaveCurve`, `StrideReferenceSpeed`, `TurnInertiaSensitivity`.
   - `FearSettings`: `BaseVignetteIntensity`, `JumpScareSpringStiffness`, `JumpScareSpringDamping`.
   - `DOFSettings`: `bPreserveSceneExposure`, `AutofocusTraceChannel`, `MaxFocusTraceDistance`, `MinFocusDistance`, `DiaphragmBladeCount`, `SensorWidthMM`.
   - `PostProcessSettings`: `LensCubicDistortion`.
5. **First-person viewmodel and Low-Light DOF Note:** Low-light presets lower f-stop (`ApertureFStop` / `PanicApertureFStop` down to `1.4` - `2.6`) to emphasize focus hunting. Keep arm and flashlight viewmodel geometry clear of the `< 30 cm` near-focus zone or adjust `ApertureFStop` / `MinFocusDistance` if near-camera geometry softens excessively. `DOFSettings.bPreserveSceneExposure` (`true` by default) compensates physical-camera exposure (`CameraISO` / `CameraShutterSpeed`) when Dynamic DOF overrides `DepthOfFieldFstop` in `AEM_Manual` scenes.

### Step 3 - Connect Blueprint Events, Runtime Overrides, Delegates, and Animation Notifies
Call the `BlueprintCallable` / `BlueprintPure` functions on **`UAdaptiveCameraHorrorComponent`** from your gameplay triggers, darkness volumes, encounters, or stealth systems:

| Blueprint / C++ Function | Signature and Defaults | Gameplay Usage |
| :--- | :--- | :--- |
| **`SetFearLevel`** | `(float NewFear01)` | Normalized fear level (`0.0 = calm`, `1.0 = panic`). Accelerates heart BPM, breathing, handheld drift, focus hunting, stress vignette, and `PanicApertureFStop`. |
| **`SetSanityLevel`** | `(float NewSanity01)` | Normalized sanity level (`1.0 = lucid`, `0.0 = fractured`). Drives `SanityFOVDistortion`, oscillating Dutch tilt, low-sanity desaturation, and stress vignette. |
| **`SetAmbientLightFactor`** / **`ClearAmbientLightFactorOverride`** | `(float LightLevel01)` / `None` | Manual override for normalized ambient illumination (`1.0 = well lit`, `0.0 = pitch dark`) or clearing the override to resume automatic world-light estimation for `LowLightHuntingMultiplier` and VHS temporal noise. |
| **`TriggerTensionSpike`** | `(float Intensity = 1.0f)` | Transient tension spike accelerating breathing and pulse, tightening stress vignette, and increasing low-light focus hunting. |
| **`TriggerJumpScare`** | `(const FVector& ThreatOrigin, float Intensity = 1.0f)` | Directional camera whip toward `ThreatOrigin`, FOV tunnel compression, shallow DOF focus pull, post-scare tremor, transient fear spike, and optional VHS burst. |
| **`StartThreatDollyZoom`** / **`StartThreatDollyZoomAtLocation`** | `(AActor* ThreatActor, float Intensity = 1.0f, float BlendInTime = -1.0f)` / `(const FVector& ThreatLocation, float Intensity = 1.0f, float BlendInTime = -1.0f)` | Engages threat gaze lock-on and optical dolly zoom (`ClaustrophobicCompress` or `AbyssalStretch`; `BlendInTime < 0` uses the profile default) with collision-aware framing and look-away auto-break (`ThreatGazeAutoBreakAngleDegrees`). |
| **`TriggerDreadDollyZoomPulse`** / **`StopThreatDollyZoom`** | `(AActor* ThreatActor, float Duration = 2.0f, float Intensity = 1.0f)` / `(float BlendOutTime = -1.0f)` | Fires a timed dolly-zoom pulse toward a threat actor or releases an active threat dolly zoom lock (`BlendOutTime < 0` uses the profile default; `IsThreatDollyZoomActive`, `GetThreatDollyZoomAlpha`, `GetThreatDollyZoomTarget`). |
| **`SetCrouchState`** / **`ClearCrouchStateOverride`** / **`IsCrouchedState`** | `(bool bNewCrouched)` / `None` / `None -> bool (const)` | Optional crouch override (also auto-detected on `ACharacter`) driving crouch and stand-up camera transitions. |
| **`TriggerVHSGlitch`** | `(float Intensity = 1.0f, float Duration = 0.45f)` | Temporary burst of horizontal VHS tracking loss, tape tearing, chroma bleed, and temporal noise. |
| **`SwitchProfile`** | `(UAdaptiveCameraHorrorProfileDataAsset* NewProfile, float BlendTime = -1.0f)` | Blends between two profiles at runtime (`BlendTime < 0` uses `DefaultProfileBlendTime`). |
| **`SetMovementVelocity`** | `(const FVector& NewVelocity)` | Optional manual velocity override (`cm/s`) for footstep bob when using custom movement without `UCharacterMovementComponent`. |
| **`ClearMovementVelocityOverride`** | `None` | Clears manual velocity override and resumes passive `SampleOwnerVelocity()` sampling each tick. |
| **`SetMovementGrounded`** | `(bool bGrounded)` | Optional manual grounded-state override for footstep bob on custom locomotion setups. |
| **`ClearMovementGroundedOverride`** | `None` | Clears manual grounded-state override and resumes automatic grounded detection. |
| **`GetCameraModifier`** *(pure)* | `None -> UAdaptiveCameraHorrorCameraModifier* (const)` | Returns the active `UAdaptiveCameraHorrorCameraModifier` managed by the component (or `nullptr`). |
| **`GetFearLevel`** / **`GetEffectiveFearLevel`** *(pure)* | `None -> float (const)` | Returns base fear `[0..1]` or effective fear `[0..1]` including transient spikes and dolly boost. |
| **`GetSanityLevel`** / **`GetEffectiveSanityLevel`** *(pure)* | `None -> float (const)` | Returns base sanity `[0..1]` or effective sanity `[0..1]` including transient sanity drops. |
| **`GetAmbientLightFactor`** / **`GetCurrentHeartRateBPM`** *(pure)* | `None -> float (const)` | Returns current ambient illumination factor `[0..1]` or smoothed heart rate in BPM. |
| **`IsFocusHuntingActive`** / **`GetCurrentProfile`** *(pure)* | `None -> bool` / `UAdaptiveCameraHorrorProfileDataAsset* (const)` | Returns whether focus hunting is actively modulating focal distance, or returns the active profile asset. |

**Runtime Overrides API (`Category = "Adaptive Camera|Runtime"` on `UAdaptiveCameraHorrorComponent` and `UAdaptiveCameraHorrorCameraModifier`):**
Runtime overrides layer on top of the active profile blend without mutating any `UAdaptiveCameraHorrorProfileDataAsset`. Overrides cached on `UAdaptiveCameraHorrorComponent` persist across `SwitchProfile(...)` transitions and camera modifier re-registration:

| Blueprint / C++ Function | Signature | Behavior |
| :--- | :--- | :--- |
| **`SetMasterIntensityOverride`** | `(float NewIntensity01)` | Replaces profile `MasterIntensity` with a clamped `[0..1]` override without mutating the data asset. |
| **`ClearMasterIntensityOverride`** | `None` | Clears the `MasterIntensity` override and restores the blended profile value. |
| **`SetRuntimeMasterIntensityScale`** | `(float Scale01)` | Applies a multiplicative `[0..1]` runtime scalar (default `1.0`) on top of effective `MasterIntensity`. |
| **`ClearRuntimeMasterIntensityScale`** | `None` | Resets `RuntimeMasterIntensityScale` back to `1.0`. |
| **`GetEffectiveMasterIntensity`** *(pure)* | `None -> float (const)` | Returns effective `MasterIntensity` after override and multiplicative runtime scaling. |
| **`GetRuntimeMasterIntensityScale`** *(pure)* | `None -> float (const)` | Returns the current multiplicative runtime `MasterIntensity` scalar `[0..1]`. |
| **`HasMasterIntensityOverride`** *(pure)* | `None -> bool (const)` | Returns `true` when a runtime `MasterIntensity` override is active. |
| **`SetAccessibilityOverrides`** | `(const FAdaptiveCameraHorrorAccessibilitySettings& NewSettings)` | Overrides all accessibility comfort fields (`MotionIntensityScale`, `CameraRollScale`, `ChromaticAberrationScale`, `bReduceFlashIntensity`). |
| **`ClearAccessibilityOverrides`** | `None` | Clears all runtime accessibility overrides and restores blended profile values. |
| **`SetMotionIntensityScale`** | `(float NewScale)` | Overrides `MotionIntensityScale` (`[0..1]`; `0.0` zeroes all involuntary translation, pitch, yaw, stride, turn inertia, and FOV pulse). |
| **`SetCameraRollScale`** | `(float NewScale)` | Overrides `CameraRollScale` (`[0..1]`; `0.0` zeroes all camera roll, stride roll, turn inertia roll, and Dutch tilt). |
| **`SetChromaticAberrationScale`** | `(float NewScale)` | Overrides `ChromaticAberrationScale` (`[0..1]`) for the HLSL pass. |
| **`SetReduceFlashIntensity`** | `(bool bReduce)` | Overrides `bReduceFlashIntensity` to attenuate sudden flash, vignette, and VHS glitch bursts. |
| **`GetEffectiveAccessibilitySettings`** *(pure)* | `None -> FAdaptiveCameraHorrorAccessibilitySettings (const)` | Returns effective accessibility comfort settings after runtime overrides are applied. |
| **`HasAccessibilityOverride`** *(pure)* | `None -> bool (const)` | Returns `true` when any runtime accessibility override is active. |
| **`SetBypassForCineCamera`** | `(bool bBypass)` | Enables or disables automatic bypass (`bBypassForCineCamera`, default `true`) when the active ViewTarget is an `ACineCameraActor` (Sequencer cutscenes). |
| **`GetBypassForCineCamera`** *(pure)* | `None -> bool (const)` | Returns `true` when automatic bypass for `ACineCameraActor` ViewTargets is enabled. |
| **`SetBypassForExternalCameraActors`** | `(bool bBypass)` | Enables or disables automatic bypass (`bBypassForExternalCameraActors`, default `true`) when the active ViewTarget is an external `ACameraActor` (fixed security or cutscene camera). |
| **`GetBypassForExternalCameraActors`** *(pure)* | `None -> bool (const)` | Returns `true` when automatic bypass for external `ACameraActor` ViewTargets is enabled. |

- **Scene Post-Process Stack, Pause, Incoming FOV, SDR, and Asset Manager Notes:** `UAdaptiveCameraHorrorCameraModifier` evaluates your scene `PostProcessVolume` stack and camera post-process settings before writing overrides: stress vignette adds onto `BaselinePP.VignetteIntensity` without lowering level vignette, `ColorSaturation` scales multiplicatively against `BaselinePP.ColorSaturation` once sanity drops (`LowSanityDesaturation * SanityLoss > 0`), `DOFSettings.bPreserveSceneExposure` (`true` by default) preserves effective `EV100` under `AEM_Manual` physical camera exposure, and `MovementSettings.bUseIncomingBaseFOV` preserves existing camera FOV instead of forcing `BaseFOV`. Breathing motion, jump-scare springs, and VHS shader timers freeze automatically whenever `World->IsPaused()` is true. Set `bEnableBodycamVHSPass = false`, `MasterIntensity = 0.0`, or `r.AdaptiveCameraHorror.Enable 0` to skip the continuous RDG shader pass when analog distortion is not required. The post-tonemap shader targets Unreal Engine desktop SDR output (`r.HDR.EnableHDROutput 0`, SM5 and SM6 renderers, non-VR) and automatically bypasses HDR output views (`FAdaptiveCameraHorrorViewExtension::IsHDROutputActiveForView`). If loading `AdaptiveCameraHorrorProfile` assets dynamically by `FPrimaryAssetId` in a packaged Shipping build, register `AdaptiveCameraHorrorProfile` under **Project Settings -> Asset Manager -> Primary Asset Types to Scan**.

**BlueprintAssignable Component Delegates (`UAdaptiveCameraHorrorComponent`):**
- `OnHeartbeatPulse(float HeartRateBPM)` - Broadcast on each cardiac systole cycle synced to the active horror pulse rate.
- `OnJumpScareTriggered(FVector ThreatOrigin, float Intensity)` - Broadcast when `TriggerJumpScare` executes on a local player.
- `OnVHSGlitchTriggered(float Intensity, float Duration)` - Broadcast when `TriggerVHSGlitch` executes on a local player.
- `OnFocusHuntStateChanged(bool bIsHuntingActive)` - Broadcast when low-light or panic focus hunting activates or deactivates.
- `OnThreatDollyZoomStateChanged(bool bIsActive, AActor* ThreatActor)` - Broadcast when threat gaze lock-on and optical dolly zoom engages or releases.

**Animation Notify (`UAdaptiveCameraHorrorAnimNotify`):**
- Place **Adaptive Camera: Horror FX** on player or creature montages with `NotifyAction` (`JumpScare`, `TensionSpike`, `VHSGlitch`), clamped `Intensity`, `Duration`, `ThreatSocketName`, and `MaxAffectRadius` (`0` = owner-only; `> 0` = world-radius falloff).

### Compatibility and Complete Deactivation
- **Temporary Cutscene / External Camera Bypass:** `bBypassForCineCamera = true` (`SetBypassForCineCamera`) and `bBypassForExternalCameraActors = true` (`SetBypassForExternalCameraActors`).
- **Motion-Free / Zero-FX Accessibility:** Call `SetMasterIntensityOverride(0.0f)` or `SetMotionIntensityScale(0.0f)` (zeroes crouch, stride, handheld, and fear motion without a frame pop) and keeps the RDG shader pass idle when FX are off.
- **Shader-Only Disable:** Set `r.AdaptiveCameraHorror.Enable 0` or set `PostProcessSettings.bEnableBodycamVHSPass = false`.
- **Complete Runtime Deactivation:** Call `HorrorComponent->UnregisterComponent()` or `DestroyComponent()` (triggers `CleanupCameraModifier()`), call `GetCameraModifier()->DisableModifier(true)`, or switch `ViewTarget` / `Possess` another Pawn. For multi-plugin setups (such as layering Horror VHS optics over Shooter 3P or Action-Adventure 3P), see [Combining Multiple Adaptive Camera Plugins at Runtime](combining-plugins.md).

---

## 3. Built-In Preset Parameter Summary (6 data assets)

All 6 presets default to `Profile.MasterIntensity = 0.65` with each category `MasterIntensity = 1.0` (`0.0` disables output, `1.0` applies full configured values) and can be applied in C++/Blueprint via `UAdaptiveCameraHorrorProfileDataAsset::ApplyPresetValues(EAdaptiveCameraHorrorPresetArchetype)` or from the **Apply Base Preset** menu in **Adaptive Camera: Horror**.

| Parameter | `Found-Footage VHS` | `Bodycam Paranormal` | `Psychological Horror` | `Survival Horror` | `Pursuit Panic` | `Analog Low-Light Camcorder` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `BaseFOV` (deg) | `74.0` | `105.0` | `67.0` | `79.0` | `97.0` | `88.0` |
| `BaseHeartRateBPM` / `PanicBPM` | `76` / `148` | `80` / `154` | `52` / `114` | `62` / `124` | `102` / `174` | `68` / `136` |
| `BreathingRatePerMinute` (1/min) | `17.5` | `OFF` | `7.5` | `12.0` | `27.5` | `15.0` |
| `Handheld` / `Breathing` / `Footstep` (%) | `91%` / `82%` / `84%` | `62%` / `OFF` / `95%` | `66%` / `88%` / `OFF` | `52%` / `58%` / `72%` | `93%` / `96%` / `98%` | `48%` / `68%` / `56%` |
| `HandheldPitch` / `Roll` (deg) | `0.54` / `0.68` | `0.18` / `0.52` | `0.22` / `0.26` | `0.12` / `0.04` | `0.44` / `0.64` | `0.18` / `0.22` |
| `FearTremorAmplitude` / `Freq` (Hz) | `0.24` / `8.2` | `0.30` / `9.6` | `0.11` / `5.2` | `0.14` / `6.2` | `0.34` / `11.4` | `0.18` / `7.2` |
| `StrideVertical` (cm) / `TurnInertiaMaxLag` (deg) | `0.92` / `2.25` | `1.32` / `1.90` | `OFF` / `1.95` | `0.46` / `1.15` | `1.56` / `2.15` | `0.48` / `OFF` |
| `CrouchDown` / `StandUp` Speed (1/s) | `5.8` / `3.4` | `7.4` / `4.6` | `3.1` / `1.8` | `3.8` / `2.2` | `12.5` / `8.4` | `6.4` / `4.0` |
| `LowSanityDutchTiltDegrees` / `Desat` | `2.1` / `0.25` | `0.9` / `0.22` | `4.5` / `0.42` | `0.0` / `0.16` | `2.6` / `0.30` | `1.4` / `0.28` |
| `ThreatDollyZoomDirection` | `Compress` | `Compress` | `AbyssalStretch` | `Compress` | `Compress` | `Compress` |
| `ThreatGazeLockStrength` / `MaxDollyCm` | `0.36` / `205` | `0.30` / `195` | `0.58` / `225` | `0.20` / `185` | `0.24` / `220` | `0.34` / `210` |
| `bEnableDynamicDOF` / `Aperture` -> `Panic` | `true` (`78%`) / `f/2.8 -> f/1.9` | `true` (`38%`) / `f/8.0 -> f/5.6` | `true` (`92%`) / `f/2.2 -> f/1.5` | `true` (`60%`) / `f/4.2 -> f/2.8` | `false` | `true` (`88%`) / `f/2.2 -> f/1.6` |
| `bEnableFocusHunting` / `LowLightMult` | `true` (`86%`) / `2.45` | `false` | `true` (`52%`) / `2.05` | `false` | `false` | `true` (`95%`) / `3.15` |
| `bEnableBodycamVHSPass` | `true` | `true` | `false` (clean) | `false` (clean) | `true` | `true` |
| `bEnableBodycamLensDistortion` / `Barrel` | `true` (`54%`) / `0.018` | `true` (`84%`) / `0.088` | `false` / `0.0` | `false` / `0.0` | `false` / `0.0` | `true` (`46%`) / `0.016` |
| `ClaustrophobicEdgeDarkening` | `0.12` | `0.22` | `0.0` | `0.0` | `0.19` | `0.26` |
| `VHSTemporalNoise` / `TrackingGlitch` | `0.22` / `0.12` | `0.12` / `0.0` | `0.0` / `0.0` | `0.0` / `0.0` | `0.06` / `0.0` | `0.27` / `0.0` |
| `VHSScanline` / `ChromaticBleed` | `0.18` / `0.22` | `0.0` / `0.14` | `0.0` / `0.0` | `0.0` / `0.0` | `0.0` / `0.16` | `0.0` / `0.04` |
| `VHSSensorTint` (RGBA) | `(0.98,0.98,0.94,0.14)` | `(0.96,0.98,0.99,0.10)` | `(1,1,1,0)` | `(1,1,1,0)` | `(0.98,0.97,0.97,0.06)` | `(0.94,0.97,0.96,0.12)` |

### 3.1 Accessibility Comfort Scaling (`FAdaptiveCameraHorrorAccessibilitySettings`)

| Parameter | Range (`ClampMin..Max`) | Default | Effect |
| :--- | :--- | :---: | :--- |
| `MotionIntensityScale` | `0.0 .. 1.0` | `1.0` | Scales camera translation, pitch, yaw, and FOV pulses (`0.0` removes all involuntary motion). |
| `CameraRollScale` | `0.0 .. 1.0` | `1.0` | Scales camera roll and low-sanity Dutch tilt (`0.0` zeroes all roll). |
| `ChromaticAberrationScale` | `0.0 .. 1.0` | `1.0` | Scales HLSL chromatic aberration and VHS chroma bleed. |
| `bReduceFlashIntensity` | `bool` | `false` | Attenuates sudden flash, vignette, and VHS tracking spikes during jump scares and bursts. |

---

## 4. Verification, Building, and Packaging

### Automation Tests
Includes **28** built-in C++ automation tests under `WITH_DEV_AUTOMATION_TESTS` (`AdaptiveCamera.Horror.*`: 24 runtime tests and 4 Editor Studio subtests) covering spring convergence, preset blending, accessibility scaling, runtime override persistence, real `UCharacterMovementComponent` locomotion and crouch lifecycle (including zero-intensity crouch gating), bodycam stride, turn inertia, crouch transitions, threat dolly zoom mouse resistance and bypass transitions, first-person flashlight and viewmodel synchronization, framerate-independent auto-break, `ViewExtension` `ViewRect` and split-screen isolation, scene `PostProcessVolume` exposure/vignette/saturation preservation, synchronous `UnPossess()` cleanup, HLSL uniform finite sanitization, `ACameraActor` support, Editor transient preview safety, expanded row-by-row Studio gating, and full reflected preset `.uasset` parity:

```powershell
& "<UE_5.8_or_5.9>\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "<PathToProject>.uproject" `
  -unattended -nop4 -nosplash -RenderOffScreen -d3d12 -rdgimmediate -rdgvalidation `
  "-ExecCmds=Automation RunTests AdaptiveCamera.Horror;Quit" `
  "-TestExit=Automation Test Queue Empty"
```

### Fab Plugin Packaging
`Config/FilterPlugin.ini` includes `/Config/...`, `/Content/...`, `/Resources/...`, `/Shaders/...`, `/Source/...`, and `/README.md` under `[FilterPlugin]` so `BuildPlugin` packages source, icons, presets, and `Shaders/AdaptiveCameraHorrorFX.usf` without `Binaries/` or `Intermediate/`:

```powershell
# Ensure LINUX_MULTIARCH_ROOT points to Unreal Engine 5.8 and 5.9's v26_clang-20.1.8-rockylinux8 toolchain when compiling Linux targets
& "<UE_5.8_or_5.9>\Engine\Build\BatchFiles\RunUAT.bat" BuildPlugin `
  -Plugin="<PathToProject>\Plugins\AdaptiveCamera_Horror\AdaptiveCamera_Horror.uplugin" `
  -Package="<OutputDir>\AdaptiveCamera_Horror" `
  -TargetPlatforms=Win64+Linux -Rocket -StrictIncludes
```

---

## 5. License and Support

- **Documentation:** [https://fractumsoftware.github.io/adaptive-camera-docs/](https://fractumsoftware.github.io/adaptive-camera-docs/)
- **Discord Support:** [https://discord.gg/94QrNEA7Gb](https://discord.gg/94QrNEA7Gb)
- **Email Support:** `fractumsoftware@gmail.com`
- **Fab Storefront:** [https://www.fab.com/sellers/Fractum%20Software](https://www.fab.com/sellers/Fractum%20Software)
- **Target Platforms:** Windows (`Win64`) and Linux Unreal Engine builds (Editor and packaged desktop builds, SM5 and SM6 renderers, non-VR, SDR output, First-Person Only).
- **Origin and Licensing:** All C++ source code, HLSL shaders, and data asset presets included in this plugin are original Fractum Software assets.
