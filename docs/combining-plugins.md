# Combining Multiple Adaptive Camera Plugins at Runtime (UE 5.8 and 5.9)

All four **Adaptive Camera** plugins (`AdaptiveCamera_Shooter`, `AdaptiveCamera_Horror`, `AdaptiveCamera_Action`, and `AdaptiveCamera_Strategy`) are standalone C++ modules with isolated UHT symbols, Console Variables, shader mounts (`/Plugin/AdaptiveCamera_*`), and per-player shader slots. You can enable two, three, or all four plugins in the same Unreal Engine 5.8 and 5.9 project without conflicts.

This guide documents the three verified runtime combination patterns, including profile settings, modifier ordering, `USpringArmComponent` and Custom Primitive Data ownership, and clean activation/deactivation calls.

---

## 1. Layering Horror Bodycam / VHS Optics Over Shooter 3P or Action-Adventure 3P

Use this pattern when you want Shooter third-person gunplay or Action-Adventure third-person melee and lock-on framing combined with Horror's post-tonemap optical distortion, scanlines, tape noise, and glitch bursts.

### Setup
1. Keep `UAdaptiveCameraShooterComponent` or `UAdaptiveCameraActionComponent` on your player Character as the primary camera driver.
2. Add `UAdaptiveCameraHorrorComponent` to the same player Character (or `APlayerController`).
3. Create a custom `UAdaptiveCameraHorrorProfileDataAsset` (or configure one via `Save as DataAsset...`) with the following settings:
   - `Profile.MasterIntensity = 1.0` (or tune to taste; only `PostProcessSettings` will remain active).
   - `MovementSettings.bUseIncomingBaseFOV = true`
   - `MovementSettings.MasterIntensity = 0.0`
   - `FearSettings.MasterIntensity = 0.0`
   - `DOFSettings.MasterIntensity = 0.0`
   - `DOFSettings.bEnableDynamicDOF = false`
   - `PostProcessSettings.MasterIntensity = 1.0`
   - `PostProcessSettings.bEnableBodycamVHSPass = true` (enable fisheye, edge darkening, scanlines, temporal noise, chroma bleed, or `TriggerVHSGlitch` as needed)

### Modifier Order and Runtime Guarantees
- `APlayerCameraManager` evaluates registered `UCameraModifier` instances sequentially in registration order.
- When `MovementSettings.bUseIncomingBaseFOV = true`, `UAdaptiveCameraHorrorCameraModifier` preserves the FOV computed by Shooter or Action-Adventure instead of forcing `BaseFOV`.
- With `MovementSettings.MasterIntensity = 0.0`, `FearSettings.MasterIntensity = 0.0`, and `DOFSettings.MasterIntensity = 0.0` (`bEnableDynamicDOF = false`), Horror contributes exact `0.0` location, crouch, rotation, and depth-of-field offsets while keeping its RDG shader pass (`AdaptiveCameraHorrorFX.usf`) active.
- **SDR and HDR note:** `AdaptiveCameraHorrorFX.usf` targets desktop SDR output (`r.HDR.EnableHDROutput 0`) and automatically bypasses its post-tonemap pass when HDR display output is active (`bIsHDR`, HDR render target format, or `r.HDR.EnableHDROutput != 0`), whereas `AdaptiveCamera_Action` supports both SDR and HDR.

---

## 2. Switching Between Shooter 1P and Strategy Aerial Tactical View

Use this pattern when gameplay transitions between first-person combat and a top-down, isometric, or tactical map view (for example, tactical commander views, drone/artillery targeting, or base-management phases).

### Recommended Pattern: Separate Pawn Possession or `ViewTarget` Switching
1. Keep `UAdaptiveCameraShooterComponent` on your first-person Character Pawn and use `AAdaptiveCameraStrategyPawn` (or a Pawn carrying `UAdaptiveCameraStrategyComponent`) for the tactical view.
2. Transition via `APlayerController::Possess(...)` or `APlayerController::SetViewTargetWithBlend(...)`.
3. **Automatic cleanup:** Both Shooter and Strategy monitor pawn possession and active `ViewTarget` changes. When the player leaves a Pawn (`UnPossessed()` or `ViewTarget` switch), the outgoing component runs `CleanupCameraModifier()`, disables its `UCameraModifier`, and clears its render-thread shader slot automatically so no first-person or tactical shader artifacts carry over.

### Alternative: Sharing One `APlayerController`
If both components are attached to the same `APlayerController` instead of separate Pawns:
- When entering tactical view, call `ShooterComp->Deactivate()` (which sets `bExplicitlyDeactivated = true`, unregisters its modifier, and clears its shader slot) before activating Strategy.
- When returning to first-person gameplay, disable the Strategy modifier (`StrategyComp->GetCameraModifier()->DisableModifier(true)` or `StrategyComp->UnregisterComponent()`) and call `ShooterComp->Activate(true)`.
- If using `AAdaptiveCameraStrategyPawn` alongside custom Enhanced Input bindings on your controller, set `bAllowZeroBoilerplateDirectInput = false` or toggle pawn input cleanly during mode swaps.

---

## 3. Switching Between Shooter and Action-Adventure (Ranged <-> Melee)

Use this pattern in hybrid games that switch between first-person/third-person ranged gunplay and third-person melee lock-on combat.

### Recommended Pattern: Separate-Pawn `Possess()` or Single-Character Mutual Deactivation
1. **Separate Pawns (cleanest):** Place `UAdaptiveCameraShooterComponent` on the ranged Pawn and `UAdaptiveCameraActionComponent` on the melee Pawn, and transition with `APlayerController::Possess(...)`.
2. **Single Character:** If both `UAdaptiveCameraShooterComponent` and `UAdaptiveCameraActionComponent` reside on the same `ACharacter`, keep only one active at a time:
   - **Switch to Action-Adventure:** Call `ShooterComp->Deactivate()`, then `ActionComp->Activate(true)`.
   - **Switch to Shooter:** Call `ActionComp->Deactivate()`, then `ShooterComp->Activate(true)`.

### Why Mutual Deactivation Is Required
- **Single `USpringArmComponent` ownership:** Both Shooter 3P and Action-Adventure manage `USpringArmComponent` arm length, socket offsets, collision smoothing, and predictive feelers (`bManageSpringArmCollisionAndSmoothing`). Running both modifiers simultaneously on the same spring arm causes competing target-arm and offset updates.
- **Custom Primitive Data index `0` (`CPD Index 0`):** Both `MF_AdaptiveCameraShooter_Dither` and `MF_AdaptiveCameraAction_Dither` read close-range character fade alpha from `CustomPrimitiveDataIndex = 0` by default (`bWriteCustomPrimitiveData = true`). Deactivating the outgoing component clears its modifier and prevents both plugins from writing to CPD index `0` on the same character mesh.
- **Consistent FOV and DOF:** Deactivating the unused component prevents its `UCameraModifier` and post-tonemap shader slot from stacking onto the active camera mode.

---

## 4. Quick Reference: Deactivating Each Plugin Cleanly

| Plugin | Temporary Cutscene Bypass | Zero-Motion / Zero-FX | Complete Runtime Deactivation |
| :--- | :--- | :--- | :--- |
| **Shooter** | `SetBypassForCineCamera(true)` / `SetBypassForExternalCameraActors(true)` | `SetMasterIntensityOverride(0.0)` or `SetMotionIntensityScale(0.0)` | `ShooterComp->Deactivate()` (re-enable with `Activate(true)`) |
| **Action-Adventure** | `SetBypassForCineCamera(true)` / `SetBypassForExternalCameraActors(true)` | `SetMasterIntensityOverride(0.0)` or `SetMotionIntensityScale(0.0)` | `ActionComp->Deactivate()` (re-enable with `Activate(true)`) |
| **Horror** | `SetBypassForCineCamera(true)` / `SetBypassForExternalCameraActors(true)` | `SetMasterIntensityOverride(0.0)` or `SetMotionIntensityScale(0.0)` | `HorrorComp->UnregisterComponent()` / `DestroyComponent()`, `GetCameraModifier()->DisableModifier(true)`, or switch `ViewTarget` / `Possess` |
| **Strategy** | `SetBypassForCineCamera(true)` / `SetBypassForExternalCameraActors(true)` | `SetMasterIntensityOverride(0.0)` or `SetMotionIntensityScale(0.0)` | `StrategyComp->UnregisterComponent()` / `DestroyComponent()`, `GetCameraModifier()->DisableModifier(true)` (+ `SetActorTickEnabled(false)` / `bAllowZeroBoilerplateDirectInput = false` on Strategy Pawn), or switch `ViewTarget` / `Possess` |
