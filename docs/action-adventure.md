# Adaptive Camera: Action-Adventure - Third-Person Melee and Lock-On Camera System (UE 5.8 and 5.9)

**Fab Title:** `Adaptive Camera: Action-Adventure - Third-Person Melee and Lock-On Camera System`  
**Author:** Fractum Software  
**Support:** `fractumsoftware@gmail.com`  
**Target Engine:** Unreal Engine 5.8 and 5.9  
**Target Platforms:** Windows (`Win64`) and Linux Unreal Engine builds (Editor and packaged desktop builds, SM5 and SM6 renderers, SDR and HDR output, non-VR)

Blueprint-ready third-person camera modifier cooperating with `USpringArmComponent`, polarized exploration distance (`ExplorationCameraPullbackCm`) and combat distance expansion (`CombatDistanceExpansionCm`), over-the-shoulder framing, orbital inertia, diagonal and low-angle boss lock-on with target rack focus DOF, synchronized dolly-zoom, dodge and perfect evade reflex focus (`TriggerDodgeMotion`), 360-degree victim-centric incoming hit reaction and shockwave refraction (`TriggerIncomingHitReaction`, `TriggerShockwavePulse`), directional slash motion shear, dynamic optical lens vignette (`bEnableOpticalLensVignette`), two-shot dialogue camera, jump and landing motion, critical hit-stop with optional single-player world time dilation, low-health and healing states, animation notifies, and post-tonemap HLSL combat impact passes for **Action-Adventure** games in **Unreal Engine 5.8 and 5.9**.

---

## 1. Architecture and Modules

**Adaptive Camera: Action-Adventure** (`Plugins/AdaptiveCamera_Action/`) is a standalone C++ plugin with no external plugin or game-module dependencies. It can be installed on its own or alongside the other plugins in the **Adaptive Camera** suite (`Adaptive Camera: Shooter`, `Adaptive Camera: Horror`, `Adaptive Camera: Strategy`) in the same project.

- **Public Symbol Prefix:** `AAdaptiveCameraAction*` (`AAdaptiveCameraActionSplineActor`), `UAdaptiveCameraAction*`, `FAdaptiveCameraAction*`, and `EAdaptiveCameraAction*`; primary asset type `AdaptiveCameraActionProfile`.
- **Feature Scope:** Third-person exploration (`BaseFOV`, `ShoulderHorizontalOffset`, `ShoulderVerticalOffset`, `ExplorationCameraPullbackCm`, `CombatDistanceExpansionCm`, with optional `bUseIncomingBaseFOV` camera FOV preservation) with cooperative `USpringArmComponent` collision smoothing and multi-ray Predictive Collision Feelers (`bManageSpringArmCollisionAndSmoothing`, `bEnablePredictiveAvoidance`), Close-Range Character Fade (`FAdaptiveCameraActionDitherSettings` + `/AdaptiveCamera_Action/Materials/MF_AdaptiveCameraAction_Dither`), Movement Anticipation, Anisotropic Location Lag for stairs and airborne vertical transitions, Pitch Framing Modifier, Slope Pitch Support, Ceiling Anticipation, opt-in Movement Auto-Follow (`bEnableMovementAutoFollow`), dynamic combat lateral framing (`NotifyCombatEngagement`), orbital yaw inertia, idle motion, sprint FOV and peripheral speed blur (`bEnableSprintCameraEffect`, `SprintPeripheralBlurStrength`), crouch camera transitions (`bEnableCrouchCameraMotion`), jump and landing camera motion (`AutoLandingMinSpeedCmPerSec`), `ECC_Camera` collision avoidance (`bPreventCameraObstruction`), directional melee follow-through and slash motion shear (`TriggerAttackMotion`, `AttackCameraMotionScale`, `AttackInstabilityScale`, `SlashShearStrength`), dodge and perfect evade reflex warp with optional time dilation (`TriggerDodgeMotion`, `IsInPerfectEvadeWindow`, `GetReflexFocusAlpha`), 360-degree incoming hit reaction and shockwave refraction (`TriggerIncomingHitReaction`, `TriggerShockwavePulse`), diagonal and boss low-angle lock-on framing with flexible target focus (`SetLockOnTarget`, `SetLockOnTargetSocket`, `SetLockOnTargetComponent`, `SetLockOnWorldLocation`), `HardLock` / `SoftLock` modes (`SetLockModeOverride`), distance and LOS auto-break (`OnLockOnLost`), soft pitch/yaw constraints, toggleable distance-coupled dolly-zoom (`bEnableLockOnCinematicZoomPullback`, `SetLockOnDollyZoomOverride`), automatic target Rack Focus (`bMandatoryRackFocusOnLockOn`, `LockOnMidpointFocusBias`), Spline Camera Rails (`AAdaptiveCameraActionSplineActor` in `Timed`, `Tethered`, or `Manual` modes via overlap or `PlayCameraSpline`), two-shot dialogue camera (`StartDialogueCamera`, `StopDialogueCamera`), critical micro hit-stop with optional single-player world time dilation (`SetCriticalMicroHitStopOverride`), negative impact frame (`bEnableNegativeImpactFrame`, disabled when `bReduceFlashIntensity = true`), parry flash, red low-health vignette and desaturation, healing wave, physical optical lens vignette (`GetCurrentLensVignetteStrength`), `UAdaptiveCameraActionAnimNotify`, `bDrawCameraDebugShapes` 3D visualization, and local-player split-screen isolation.
- **`MasterIntensity` Scaling:** `UAdaptiveCameraActionProfileDataAsset::MasterIntensity` defaults to `0.65`, while every category struct exposes `MasterIntensity` defaulting to `1.0` (`[0.0 .. 1.0]`). Setting either scalar to `0.0` disables output and skips the RDG shader pass; `1.0` applies full configured values without double attenuation.
- **Module Breakdown (`AdaptiveCamera_Action.uplugin`):**

| Module | Type | `LoadingPhase` | `PlatformAllowList` | Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **`AdaptiveCameraAction`** | `Runtime` | `PostConfigInit` | `Win64`, `Linux` | Mounts `/Plugin/AdaptiveCamera_Action` (`Shaders/AdaptiveCameraActionFX.usf`), registers `r.AdaptiveCameraAction.Enable` and `r.AdaptiveCameraAction.Debug` CVars, registers `FAdaptiveCameraActionViewExtension` after `FCoreDelegates::GetOnPostEngineInit()`, and provides the runtime classes (`UAdaptiveCameraActionProfileDataAsset`, `UAdaptiveCameraActionCameraModifier`, `UAdaptiveCameraActionComponent`, `UAdaptiveCameraActionAnimNotify`, and `FAdaptiveCameraAction*` structs). Zero editor dependencies. |
| **`AdaptiveCameraActionEditor`** | `Editor` | `PostEngineInit` | `Win64`, `Linux` | Registers `FAdaptiveCameraActionEditorStyle` (`Resources/Icon128.png`, `Resources/IconToolbar.svg`), the dockable **Adaptive Camera: Action-Adventure** panel (`AdaptiveCameraActionStudioTab`) via `FGlobalTabmanager`, and the Play toolbar button (`AdaptiveCameraActionStudioToolbarButton`) under `AdaptiveCameraActionToolbar`, providing a unified top profile/preset bar and **4 feature rack tabs** (**Third-Person**, **Combat and Lock-On**, **Post-Process**, **Accessibility**), Live Preview, A/B Split Compare, Save as Asset (under `/Game/`), Apply/Revert Viewport (on selected actors/volumes), and Live PIE impulse/state testing. |

- **Render Thread and HLSL Pipeline (`/Plugin/AdaptiveCamera_Action`):**
  - The global pixel shader `FAdaptiveCameraActionFXPS` (`Shaders/AdaptiveCameraActionFX.usf`, entry point `MainPS`) runs at `EPostProcessingPass::Tonemap` via RDG (`AddDrawScreenPass`), clamping all `Texture2DSampleLevel` UVs to `[Input_UVViewportBilinearMin, Input_UVViewportBilinearMax]`.
  - Includes radial impact blur around `RadialBlurCenterUV`, UV refractive shockwave ring (`ShockwaveRefractionStrength`), directional slash motion shear (`SlashShearStrength`), perfect evade peripheral focus grade (`bEnableReflexFocusGrade`), 360-degree directional incoming hit edge pulse (`bEnableDirectionalHitTrauma`), sprint peripheral speed blur (`SprintPeripheralBlurStrength`), peripheral chromatic dispersion, desaturation with `AccentTint`, hit-stop contrast grading, optional negative impact frame (`NegativeFrameIntensity`, `NegativeFrameTint`, disabled when `bReduceFlashIntensity == true`), parry ring flash, red low-health vignette, healing wave, optical lens vignette (`bEnableOpticalLensVignette`), and A/B Split Compare.

---

## 2. Installation and Integration

### Step 1 - Enable the Plugin and Add `UAdaptiveCameraActionComponent`
1. Copy `AdaptiveCamera_Action/` into `<PathToProject>/Plugins/` and enable it under **Edit -> Plugins -> Camera -> Adaptive Camera: Action-Adventure** or in `<PathToProject>.uproject`:
   ```json
   "Plugins": [
     { "Name": "AdaptiveCamera_Action", "Enabled": true }
   ]
   ```
2. Open your player `ACharacter` or `APawn` Blueprint/C++ class, click **Add Component**, and add **Adaptive Camera: Action-Adventure Component** (`UAdaptiveCameraActionComponent`).
3. Dedicated servers and non-local simulated proxies are bypassed automatically; only locally controlled players register `UAdaptiveCameraActionCameraModifier` on their `APlayerCameraManager` and push per-player HLSL state.

### Step 2 - Select, Customize, or Create a `UAdaptiveCameraActionProfileDataAsset`
1. **Included Adaptable Starter Profiles (`Content/Presets/` - 6 data assets):**
   - `/AdaptiveCamera_Action/Presets/DA_Action_SoulsLikeLockOn` (`Precision Duel Lock-On`)
   - `/AdaptiveCamera_Action/Presets/DA_Action_HackAndSlash` (`Crowd Hack and Slash`)
   - `/AdaptiveCamera_Action/Presets/DA_Action_CinematicExecution` (`Cinematic Execution`)
   - `/AdaptiveCamera_Action/Presets/DA_Action_AggressiveSpectacle` (`Aggressive Combo Spectacle`)
   - `/AdaptiveCamera_Action/Presets/DA_Action_BossLowAngle` (`Boss Low-Angle Duel`)
   - `/AdaptiveCamera_Action/Presets/DA_Action_NarrativeExploration` (`Narrative Exploration`)
   All 6 starter profiles are designed as customizable baselines that you can tune or duplicate per combat style or encounter.
2. **Adaptive Camera: Action-Adventure Panel:** Open from **Tools -> Adaptive Camera: Action-Adventure** or the Level Editor Play toolbar (`AdaptiveCameraActionStudioTab`):
   - Use the top profile/preset bar (**Unsaved Draft** or assigned DataAsset) to load any of the 6 starter profiles from the 3x2 **Apply Base Preset** selector, and edit creative camera parameters across the **4 feature rack tabs** (**Third-Person**, **Combat and Lock-On**, **Post-Process**, **Accessibility**), including **3P framing**, **3P pivot lag**, **3P movement anticipation**, **3P pitch and slope framing**, **Orbital inertia**, **Movement speed FOV and bob**, **Sprint and speed blur**, **Idle motion**, **Crouch and stand-up motion**, **Jump and landing**, **Dialogue camera**, **Movement auto-follow**, **Dodge and perfect evade**, **Incoming hit and shockwave**, **Exploration and rack focus DOF**, **Lock-on rack focus**, **Perfect evade optical grade**, **Directional hit edge FX**, **Optical lens vignette**, and **Pitch and yaw soft constraints** (while 3P collision smoothing, predictive wall feelers, and close-range character fade operate automatically under the hood).
   - Technical setup parameters (`bUseIncomingBaseFOV`, `DitherSettings`, `CollisionIgnoreActorTags`, focus trace bounds, `DiaphragmBladeCount`, `SensorWidthMM`) remain directly editable in the Unreal DataAsset Editor and C++.
   - Use **Live Preview** (incl. quick **Impact**, **Low HP**, **Heal**, **Hit Edge**, and **Reflex** triggers), **A/B Split Compare**, **Save as Asset...**, **Apply to Viewport** / **Revert Viewport** (`Ctrl+Z` on selected Camera/Post Process actors), and **Live PIE Tester** (**Parry**, **Critical Hit**, **Hit-Stop**, **Attack Swing**, **Evade**, **Incoming Hit**, **Shockwave**, **Rack Focus**, **Dialogue**, **Low Health**, **Heal Pulse**, **Toggle Lock-On**, **Socket Focus**, **Spline Rail**, **3D Debug**).
3. **`USpringArmComponent`, Collision Smoothing, and Close-Range Character Fade Note:** `UAdaptiveCameraActionCameraModifier` cooperates cleanly with your existing `USpringArmComponent` (`CameraBoom`), preserving its hierarchy (`bManageSpringArmCollisionAndSmoothing = true` by default) and applying exploration pullback, combat distance expansion, and shoulder offsets additively. The 6 starter presets use a **`TargetArmLength = 285 cm`**, **`SocketOffset.Z = 48 cm`** baseline; on the standard UE Third Person Template (`TargetArmLength = 400 cm`, `SocketOffset = (0, 0, 0)`), your camera will sit farther back and lower until you set `CameraBoom` to `285 cm` / `SocketOffset.Z = 48 cm` or tune `ExplorationCameraPullbackCm` and `ShoulderVerticalOffset` (`Vertical Offset`) in the preset or Studio panel. A single critically-damped collision solver with forward-looking feeler sweeps (`bEnablePredictiveAvoidance`) pre-compresses camera distance smoothly before hard wall hits, ignoring pawns (`bIgnoreCharacterPawns`) and custom tags (`CollisionIgnoreActorTags`). For close-range character and attached gear fading without `UMaterialInstanceDynamic` overhead on Nanite or Instanced Static Meshes:
   - Set your Material's **Blend Mode** to **Masked**, drop **`/AdaptiveCamera_Action/Materials/MF_AdaptiveCameraAction_Dither`** (`Adaptive Camera Action Dither`) into the Material Graph, and wire its **`OpacityMask`** output (and optional **`BaseOpacityMask`** scalar input, default `1.0`) into the Material's **Opacity Mask** pin.
   - By default (`bWriteCustomPrimitiveData = true`), the modifier writes fade alpha (`1.0 - Opacity`) to **Custom Primitive Data index `0`** (`AdaptiveCameraDitherFadeCPD`), or optionally drives the **`CameraDitherOpacity`** scalar parameter (`bUseDynamicMaterialParameter = true`).
   - Close-range owner characters and attached equipment automatically fade smoothly inside `OwnerDitherStartDistanceCm` .. `OwnerDitherFullDistanceCm` down to `OwnerMinOpacity` (default `0.0`).
4. **Spline Camera Rails (`AAdaptiveCameraActionSplineActor`):** Drop `AAdaptiveCameraActionSplineActor` directly into your level and adjust its spline points and overlap box, choosing **`Timed`**, **`Tethered`** (tracks closest spline point to player), or **`Manual`** (`SetSplineManualAlpha` / `SetSplineManualDistance`) playback with `FollowSplineTangent`, `LookAtPlayer`, or `LookAtActor` orientation. Overlap triggers (`bAutoActivateOnPlayerOverlap`) or Blueprint calls (`PlayCameraSpline` / `StopCameraSpline`) blend smoothly in and out without replacing your gameplay camera setup.
5. **Two-Shot Dialogue Camera Wiring (`StartDialogueCamera` / `StopDialogueCamera`):**
   - **Start conversation:** On your NPC interact event, trigger volume, or dialogue UI open, get `UAdaptiveCameraActionComponent` on the player character and call `StartDialogueCamera(DialoguePartner, BlendTime = 0.35f)` passing the NPC actor. The camera blends smoothly into over-the-shoulder two-shot framing (`DialogueTwoShotLateralOffsetCm`, `DialogueForwardCloseInCm`, `DialogueVerticalOffsetCm`), switches to `DialogueTargetFOV`, focuses depth of field on the speaker (`DialogueApertureFStop`, `DialogueFocusPartnerBias`), and applies damped free-look limits (`DialogueFreeLookRestriction`).
   - **Switch speaker and sync UI:** Bind `OnDialogueCameraChanged(bIsActive, DialoguePartner)` (or query `IsInDialogueCamera()` / `GetDialoguePartner()`) to drive HUD visibility or movement locks. In multi-NPC conversations, call `StartDialogueCamera` again with the new speaker actor to transition smoothly without an intermediate stop.
   - **End conversation:** When the dialogue UI closes or the player exits range, call `StopDialogueCamera(BlendTime = 0.35f)` to release free-look limits and blend back to exploration (or Lock-On if a combat target remains active).
   - **Runtime safeguards and tuning:** Active dialogue framing takes priority over combat Lock-On, automatically calls `StopDialogueCamera` and broadcasts `OnDialogueCameraChanged(false, nullptr)` if `DialoguePartner` becomes invalid or destroyed mid-conversation, and safely ignores `nullptr`, the player actor itself, or profiles with `bEnableDialogueCamera = false` / `DialogueCameraIntensity = 0.0`. Tune framing, FOV, aperture, focus bias, and free-look restriction in **Studio Panel -> Third-Person -> Dialogue camera** or inside your DataAsset `DOFSettings`.

### Step 3 - Connect Blueprint Events, Delegates, and `UAdaptiveCameraActionAnimNotify`

| Blueprint / C++ Function | Signature and Defaults | Gameplay Usage |
| :--- | :--- | :--- |
| **`SetLockOnTarget`** / **`ClearLockOnTarget`** | `(AActor* TargetActor)` / `None` | Enables diagonal or boss low-angle (`bEnableBossLowAngleLockOn`) dual-target framing, dynamic Dutch tilt, constrained free-look, soft pitch/yaw constraints, optional dolly-zoom, and target Rack Focus (`ClearLockOnTarget` disengages cleanly). |
| **`SetLockOnTargetSocket`** / **`SetLockOnTargetComponent`** / **`SetLockOnWorldLocation`** | `(AActor* TargetActor, FName SocketName)` / `(USceneComponent*, FName)` / `(FVector WorldLocation)` | Locks framing and focus onto a skeletal bone/socket (with clean actor fallback if missing), an explicit sub-component, or a fixed world coordinate (`GetFocusTargetType`, `GetLockOnTargetSocketName`, `GetLockOnTargetComponent`, `GetCurrentFocusWorldLocation`). |
| **`SetLockModeOverride`** / **`ClearLockModeOverride`** / **`GetEffectiveLockMode`** | `(EAdaptiveCameraActionLockMode NewMode)` / `None` / `const` | Switches lock behavior at runtime between `HardLock` (automatic target centering) and `SoftLock` (weighted assist yielding smoothly to manual stick/mouse aim), with configurable distance and LOS auto-break (`OnLockOnLost`). |
| **`PlayCameraSpline`** / **`PlayCameraSplineWithSettings`** / **`StopCameraSpline`** | `(AAdaptiveCameraActionSplineActor*, float BlendIn = -1.0f)` / `(Actor, Settings)` / `(float BlendOut = -1.0f)` | Blends onto a level spline rail in `Timed`, `Tethered`, or `Manual` mode, or exits smoothly back to gameplay (`IsSplineCameraActive`, `GetActiveSplineActor`, `SetSplineManualAlpha`, `SetSplineManualDistance`, `GetActiveSplineBlendWeight`). |
| **`IsCameraCompressedByCollision`** / **`GetActiveDitheredActorCount`** / **`GetCurrentOwnerDitherOpacity`** | `None` (`const`) | Query live 3P arm compression (`GetCurrentCollisionCompressionRatio`), number of active dithered actors, and current owner mesh fade opacity `[0..1]`. |
| **`SetDrawCameraDebugShapes`** / **`GetDrawCameraDebugShapes`** | `(bool bEnable)` / `const -> bool` | Toggles real-time 3D debug drawing of pivot smoothing, predictive collision feelers, and close-range fade bounds in non-Shipping builds. |
| **`NotifyCombatEngagement`** / **`TriggerAttackMotion`** | `(float HoldDuration = 2.6f)` / `(const FVector& LocalSwingDirection, float Intensity = 1.0f)` | Opens combat lateral framing and injects directional melee follow-through impulse (`AttackCameraMotionScale`, `AttackInstabilityScale`, `CloseCombatChaosOrderAlpha`). |
| **`SetSprintState`** / **`SetCrouchState`** | `(bool bNewSprinting)` / `(bool bNewCrouched)` | Explicit runtime sprint/crouch overrides (also auto-detected on `ACharacter`), driving sprint motion + peripheral blur (`GetSprintEffectAlpha`) and crouch camera transitions. |
| **`SetLockOnDollyZoomOverride`** / **`ClearLockOnDollyZoomOverride`** | `(bool bEnabled)` / `None` | Enables or disables synchronized Lock-On dolly-zoom at runtime without mutating data assets (`IsLockOnDollyZoomEnabled`). |
| **`SetLockOnDuelSide`** / **`GetLockOnDuelSide`** | `(float SideSign)` / `None -> float (const)` | Flips or centers the lateral duel offset relative to the player-to-enemy axis (`-1.0` = left, `0.0` = centered, `+1.0` = right). |
| **`StartDialogueCamera`** / **`StopDialogueCamera`** / **`IsInDialogueCamera`** | `(AActor* DialoguePartner, float BlendTime = 0.35f)` / `(float BlendTime = 0.35f)` / `const -> bool` | Engages or exits two-shot dialogue framing between protagonist and NPC (`DialogueTargetFOV`, `DialogueTwoShotLateralOffsetCm`, `DialogueForwardCloseInCm`) with automatic speaker DOF focus (`DialogueApertureFStop`). |
| **`TriggerJump`** / **`TriggerLandingImpact`** | `(float Intensity = 1.0f)` / `(float DownwardSpeedCmPerSec = 500.0f, float Intensity = 1.0f)` | Triggers jump and landing camera motion (also auto-detected on `ACharacter`). |
| **`TriggerNegativeImpactFrame`** | `(float DurationOverride = -1.0f, float Intensity = 1.0f)` | Triggers a negative impact frame burst (suppressed when `bReduceFlashIntensity == true`). |
| **`TriggerCriticalHitImpact`** | `(const FVector& WorldImpactLocation, float Intensity = 1.0f)` | Triggers critical hit-stop with optional single-player world time dilation, release impulse (`HitStopReleasePunchScale`), impact contrast grading, radial blur, and optional negative impact frame (`bTriggerNegativeOnCritical`). |
| **`SetCriticalMicroHitStopOverride`** / **`ClearCriticalMicroHitStopOverride`** | `(bool bEnabled)` / `None` | Toggles critical/combo Hit-Stop and world time dilation ON/OFF at runtime without mutating data assets. |
| **`TriggerHitStopPulse`** | `(float Duration = 0.45f, float Intensity = 1.0f)` | Triggers hit-stop freeze (`0.02..1.20 s`), release impulse, impact grading, and optional negative impact frame (`bTriggerNegativeOnComboHitStop`). |
| **`TriggerParryImpact`** | `(const FVector& WorldImpactLocation, float Intensity = 1.0f)` | Triggers parry FOV impulse (`ParryFOVPunch`), radial blur centered at `WorldImpactLocation`, parry ring flash, and accent tint. |
| **`SetHealthNormalized`** / **`IsLowHealth`** | `(float Health01)` / `const -> bool` | Below `LowHealthThreshold` (`0.30`), ramps low-health sway, red vignette pulse, and desaturation. |
| **`TriggerHealEffect`** | `(float Intensity = 1.0f, float DurationOverride = -1.0f)` | Triggers upward relief pitch lift, FOV relaxation, low-health sway attenuation, and a healing shader wave. |
| **`StartRackFocus`** / **`ClearRackFocus`** / **`IsRackFocusActive`** | `(float TargetDistanceCm, float TargetApertureFStop = 2.2f, float Duration = -1.0f)` / `None` / `const -> bool` | Manual focal distance and aperture transition (`Duration < 0` holds until `ClearRackFocus`); notifies `OnRackFocusChanged` when timed rack focus expires. |
| **`IsLockedOn`** / **`GetLockOnTarget`** / **`GetCurrentProfile`** | `const -> bool` / `const -> AActor*` / `const -> DataAsset*` | `BlueprintPure` accessors for active lock-on state, locked adversary, and assigned profile asset. |
| **`TriggerDodgeMotion`** / **`IsInPerfectEvadeWindow`** | `(const FVector& WorldDodgeDir, bool bPerfectEvade = false, float Intensity = 1.0f)` / `const -> bool` | Triggers dodge whip offset, FOV boost, and roll tilt; when `bPerfectEvade = true`, opens the reflex focus optical grade and optional time dilation (`GetReflexFocusAlpha`). |
| **`TriggerIncomingHitReaction`** / **`TriggerShockwavePulse`** | `(const FVector& WorldHitOrigin, bool bGuardBreak = false, float Intensity = 1.0f)` / `(const FVector& WorldOrigin, float Intensity = 1.0f)` | Triggers 360-degree victim-centric camera kick, directional edge pulse, guard-break multiplier, and refractive UV shockwave ring. |
| **`GetCurrentLensVignetteStrength`** | `None` (`const -> float`) | Returns the current effective optical lens vignette strength `[0..1]`. |
| **`SwitchProfile`** | `(UAdaptiveCameraActionProfileDataAsset* NewProfile, float BlendTime = -1.0f)` | Interpolates between profiles while preserving active runtime overrides; passing `nullptr` reverts to `DefaultProfile` (or default settings if unset). |

- **BlueprintAssignable Delegates:** `OnParryImpactTriggered`, `OnCriticalHitTriggered`, `OnHitStopTriggered`, `OnDodgeMotionTriggered`, `OnIncomingHitTriggered`, `OnShockwaveTriggered`, `OnLockOnTargetChanged`, `OnLockOnLost`, `OnSplineCameraStateChanged`, `OnRackFocusChanged`, `OnLowHealthStateChanged`, `OnHealEffectTriggered`, `OnDialogueCameraChanged`.
- **Animation Notify (`UAdaptiveCameraActionAnimNotify`):** Supports `ParryImpact`, `CriticalHit`, `HitStopPulse`, `AttackMotion`, `StartRackFocus`, `ClearRackFocus`, `HealEffect`, `JumpTakeoff`, `JumpLanding`, `DodgeEvade`, `PerfectEvade`, `IncomingHit`, and `ShockwaveSlam`. Evaluates only on non-player-controlled pawns, independent projectiles, or remote contexts so local player montages do not trigger radial NPC loops.
- **Runtime Overrides API (`Category = "Adaptive Camera|Runtime"`):** Identical setters/getters on both Component and CameraModifier (`SetMasterIntensityOverride`, `SetRuntimeMasterIntensityScale`, `SetAccessibilityOverrides`, `SetMotionIntensityScale`, `SetCameraRollScale`, `SetChromaticAberrationScale`, `SetReduceFlashIntensity`, `SetCriticalMicroHitStopOverride`, `ClearCriticalMicroHitStopOverride`, `SetNegativeImpactFrameOverride`, `ClearNegativeImpactFrameOverride`, `SetLockOnDollyZoomOverride`, `ClearLockOnDollyZoomOverride`, `SetBypassForCineCamera`, `SetBypassForExternalCameraActors`).
- **Shipping, Renderer, and Asset Manager Notes:** `AdaptiveCameraActionFX.usf` supports Unreal Engine desktop SDR and HDR (`r.HDR.EnableHDROutput 1`, ST2084 PQ and linear scRGB) post-tonemap outputs on SM5 and SM6 renderers (non-VR). Direct `DefaultProfile` or Blueprint references cook automatically; if loading `AdaptiveCameraActionProfile` assets dynamically by `FPrimaryAssetId` in a packaged Shipping build, register `AdaptiveCameraActionProfile` under **Project Settings -> Asset Manager -> Primary Asset Types to Scan**.

---

## 3. Adaptable Starter Profiles Summary (6 Built-In data assets)

All 6 starter profiles default to `Profile.MasterIntensity = 0.65` with each category `MasterIntensity = 1.0` and `bUseIncomingBaseFOV = false` (so each archetype's `BaseFOV` applies directly; enable `bUseIncomingBaseFOV` via Blueprint or C++ if you prefer preserving the camera component's incoming FOV).

| Parameter | `Precision Duel Lock-On` | `Crowd Hack and Slash` | `Cinematic Execution` | `Aggressive Combo Spectacle` | `Boss Low-Angle Duel` | `Narrative Exploration` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `BaseFOV` (deg) | `74.0` | `86.0` | `65.0` | `88.0` | `78.0` | `68.0` |
| `ShoulderHorizontalOffset` / `Vertical` (cm) | `24.0` / `+14.0` | `8.0` / `+42.0` | `44.0` / `+2.0` | `28.0` / `-4.0` | `22.0` / `-10.0` | `50.0` / `+10.0` |
| `ExplorationCameraPullbackCm` / `CombatExp` (cm) | `0.0` / `+20.0` | `+195.0` / `+65.0` | `-130.0` / `+20.0` | `-55.0` / `+35.0` | `+95.0` / `+50.0` | `-35.0` / `+115.0` |
| `SprintPeripheralBlurStrength` (`Card %`) | `0.24` (`74%`) | `0.26` (`82%`) | `0.22` (`72%`) | `0.34` (`92%`) | `0.22` (`76%`) | `0.08` (`68%`) |
| `LockMode` (`AutoFollow`) | `HardLock` | `SoftLock` | `HardLock` | `HardLock` | `HardLock` | `SoftLock` (`52%`) |
| `LockOnPitchBiasDegrees` (deg) | `-4.1` | `0.0` | `-0.8` | `+0.6` | `+4.8` (`+6.6` Boss) | `-1.5` |
| `LockOnVerticalOffsetCm` (cm) | `+26.0` | `+80.0` | `+2.0` | `-5.0` | `-38.0` (`-62.0` Boss) | `+6.0` |
| `LockOnDuelLateralOffsetCm` (cm) | `84.0` | `66.0` | `92.0` | `94.0` | `96.0` | `86.0` |
| `LockOnBasePullbackCm` (cm) | `37.0` | `26.0` | `19.0` | `45.0` | `50.0` | `22.0` |
| `bEnableLockOnCinematicZoomPullback` (`Card %`) | `true` (`90%`) | `false` | `true` (`94%`) | `true` (`88%`) | `true` (`92%`) | `false` |
| `bEnableBossLowAngleLockOn` / `RestrictFreeLook` | `false` / `true` (`86%`) | `false` / `false` | `false` / `true` (`90%`) | `false` / `true` (`42%`) | `true` (`92%`) / `true` (`88%`) | `false` / `false` |
| `AttackCameraMotionScale` (`SlashShear`) | `0.84` (`0.25`) | `0.96` (`0.54`) | `0.88` (`0.38`) | `1.68` (`0.72`) | `0.84` (`0.32`) | `0.56` (`0.14`) |
| `PerfectEvadeTimeDilation` (`Reflex %`) | `0.38x` (`55%`) | `0.28x` (`88%`) | `0.24x` (`76%`) | `0.22x` (`94%`) | `0.30x` (`62%`) | `0.38x` (`OFF`) |
| `ShockwaveRefractionStrength` (`Card %`) | `0.055` (`82%`) | `0.068` (`74%`) | `0.062` (`90%`) | `0.078` (`95%`) | `0.088` (`84%`) | `0.025` (`54%`) |
| `bEnableOpticalLensVignette` (`Base` / `Boost`) | `true` (`0.16` / `+0.14`) | `false` | `true` (`0.30` / `+0.22`) | `true` (`0.18` / `+0.24`) | `true` (`0.26` / `+0.24`) | `true` (`0.32` / `+0.14`) |
| `bEnableCriticalMicroHitStop` (`Duration` s / `Card %`) | `true` (`0.45` / `88%`) | `false` | `true` (`0.58` / `95%`) | `true` (`0.50` / `92%`) | `true` (`0.48` / `90%`) | `false` |
| `bMandatoryRackFocusOnLockOn` (`f-stop` / `Card %`) | `true` (`2.6` / `76%`) | `false` | `true` (`3.8` / `68%`) | `true` (`2.8` / `78%`) | `true` (`2.8` / `74%`) | `true` (`3.6` / `72%`) |
| `DialogueTargetFOV` (deg) / `f-stop` (`Card %`) | `55.0` / `2.5` (`85%`) | `58.0` / `3.4` (`74%`) | `53.0` / `2.8` (`92%`) | `55.0` / `2.4` (`78%`) | `55.0` / `2.4` (`82%`) | `55.0` / `2.6` (`95%`) |
| `bEnableNegativeImpactFrame` (`Crit / Combo`) | `false` | `false` | `true` (`Crit`, `83%`) | `true` (`Crit+Combo`, `94%`) | `false` | `false` |
| `LowHealthVignetteStrength` / `Desat` (`Card %`) | `0.76` / `0.68` (`80%`) | `0.68` / `0.62` (`72%`) | `0.84` / `0.78` (`90%`) | `0.78` / `0.72` (`84%`) | `0.80` / `0.74` (`86%`) | `0.70` / `0.66` (`76%`) |

---

## 4. Building, Automation Tests, and Packaging

Includes **50** built-in C++ automation tests (`AdaptiveCamera.ActionAdventure.*`: 47 runtime tests and 3 Editor Studio tests) under `WITH_DEV_AUTOMATION_TESTS` covering spring convergence, preset blending, exploration pullback and combat expansion, accessibility scaling, runtime override persistence, exploration autofocus, lock-on framing, socket/component/world focus, soft lock and auto-break, dodge and perfect evade reflex dilation, incoming hit reaction and guard-break shockwaves, slash motion shear, optical lens vignette, spline camera rails (`Timed`/`Tethered`/`Manual`), cooperative `USpringArmComponent` smoothing and predictive feelers, close-range owner fade and `MF_AdaptiveCameraAction_Dither`, anisotropic lag, movement anticipation, pitch framing, slope pitch, ceiling anticipation, auto-follow, dialogue framing, critical hit-stop, low-health/healing states, animation notify radius isolation, non-finite input safety, HDR detection, live CMC locomotion and obstacle handling, ViewExtension idle quiescence and ViewRect bounds, Studio panel tab expansion and PIE tester checks, and pause/cutscene bypass:

```powershell
& "<UE_5.8_or_5.9>\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "<PathToProject>.uproject" `
  -unattended -nop4 -nosplash -RenderOffScreen -d3d12 `
  "-ExecCmds=Automation RunTests AdaptiveCamera.ActionAdventure;Quit" `
  "-TestExit=Automation Test Queue Empty"
```

`Config/FilterPlugin.ini` includes `/Config/...`, `/Content/...`, `/Resources/...`, `/Shaders/...`, `/Source/...`, and `/README.md` under `[FilterPlugin]` so `BuildPlugin` packages source, icon, all 6 starter profiles (`Content/Presets/`), `Content/Materials/MF_AdaptiveCameraAction_Dither.uasset`, and `Shaders/AdaptiveCameraActionFX.usf` without `Binaries/` or `Intermediate/`:

```powershell
# Ensure LINUX_MULTIARCH_ROOT points to Unreal Engine 5.8 and 5.9's v26_clang-20.1.8-rockylinux8 toolchain when compiling Linux targets
& "<UE_5.8_or_5.9>\Engine\Build\BatchFiles\RunUAT.bat" BuildPlugin `
  -Plugin="<PathToProject>\Plugins\AdaptiveCamera_Action\AdaptiveCamera_Action.uplugin" `
  -Package="<OutputDir>\AdaptiveCamera_Action" `
  -TargetPlatforms=Win64+Linux -Rocket -StrictIncludes
```

---

## 5. License and Support

- **Documentation:** [https://fractumsoftware.github.io/adaptive-camera-docs/](https://fractumsoftware.github.io/adaptive-camera-docs/)
- **Discord Support:** [https://discord.gg/3ZYSpCJwb](https://discord.gg/3ZYSpCJwb)
- **Email Support:** `fractumsoftware@gmail.com`
- **Fab Storefront:** [https://www.fab.com/sellers/Fractum%20Software](https://www.fab.com/sellers/Fractum%20Software)
- **Target Platforms:** Windows (`Win64`) and Linux Unreal Engine builds (Editor and packaged desktop builds, SM5 and SM6 renderers, SDR and HDR output, non-VR).
- **Origin and Licensing:** All C++ source code, HLSL shaders, and data asset presets included in this plugin are original Fractum Software assets.
