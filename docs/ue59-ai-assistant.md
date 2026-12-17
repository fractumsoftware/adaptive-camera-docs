# Wiring Adaptive Camera with Unreal Engine 5.9 AI Assistant

**Availability Note:** Built-in Editor AI Assistant automation is **available only in Unreal Engine 5.9** (not in Unreal Engine 5.8). In Unreal Engine 5.8, follow the standard 4-step Blueprint or C++ setup in each plugin's documentation page.

---

## Overview

All four **Adaptive Camera** plugins (`Adaptive Camera: Shooter`, `Adaptive Camera: Horror`, `Adaptive Camera: Action-Adventure`, and `Adaptive Camera: Strategy`) ship as pure C++ Blueprint-callable plugins with zero runtime AI dependencies. Because every component exposes `BlueprintSpawnableComponent`, explicit `DisplayName` metadata, typed `UFUNCTION(BlueprintCallable)` / `UFUNCTION(BlueprintPure)` nodes, and descriptive UHT tooltips, **Unreal Engine 5.9's built-in AI Assistant** can inspect the plugin API and automatically:

1. Attach the plugin component (`UAdaptiveCamera<Genre>Component`) to your Character, Pawn, or `APlayerController`.
2. Assign one of the `6` starter `UDataAsset` profiles in `Content/Presets/` to `DefaultProfile`.
3. Connect key gameplay events (fire recoil, ADS, sprint, jump, lock-on, dodge, parry, tactical scan, or fear spikes) directly in your Blueprints for immediate PIE testing.
4. Keep passive locomotion features (idle breathing, walk bob, turn inertia, raycast autofocus, landing detection, and 3P cooperative spring-arm smoothing) active automatically without manual event wiring.

---

## Prerequisites Before Prompting (UE 5.9)

1. Enable your **Adaptive Camera** plugin(s) in **Edit -> Plugins -> Camera** and restart the Unreal Engine 5.9 Editor.
2. Enable **Show Plugin Content** in the Content Browser if you want to reference preset assets directly by name from `/AdaptiveCamera_<Genre>/Presets/`.
3. Open the target Character, Pawn, or `APlayerController` Blueprint (or identify it by asset name in your prompt).

---

## Ready-to-Use Prompts by Plugin (UE 5.9)

### 1. Adaptive Camera: Shooter (FPS and TPS)

Use this prompt on a third-person or first-person shooter Character Blueprint:

```text
Inspect the Adaptive Camera: Shooter plugin API in this Unreal Engine 5.9 project and integrate UAdaptiveCameraShooterComponent into my playable Character Blueprint (<YourCharacterBP>) for PIE testing:
1. Add UAdaptiveCameraShooterComponent and set DefaultProfile to DA_Shooter_TacticalTPS (or DA_Shooter_TacticalMilSim for Modern FPS).
2. Wire my weapon fire event to TriggerRecoil, my aim/ADS input to SetAimingState, my sprint input to SetSprintState, my jump input to TriggerJump, my reload event to TriggerReloadCameraMotion, and my shoulder swap input to ToggleShoulderSide.
3. Optional 3P framing: if my Character uses the default Third Person Template CameraBoom (TargetArmLength = 400 cm, SocketOffset.Z = 0 cm), adjust it to TargetArmLength = 215 cm and SocketOffset.Z = 44 cm to match the factory 3P preset baseline.
4. Leave passive features (idle breathing, walk bob, turn inertia, autofocus DOF, and 3P collision feelers) running automatically, compile the Blueprint, and confirm no errors.
```

- **Key nodes available for follow-up prompts:** `SetPerspectiveMode`, `SetLeanInput`, `SetWeaponZoomMagnification`, `GetRecommendedLookSensitivityScale`, `TriggerSuppression`, `TriggerDamageImpact`, `TriggerExplosionShock`, `TriggerFlashbang`, `StartGrenadeWindup`, `ReleaseGrenadeThrow`.

### 2. Adaptive Camera: Horror (First-Person Only)

Use this prompt on a first-person Character or Pawn Blueprint:

```text
Inspect the Adaptive Camera: Horror plugin API in this Unreal Engine 5.9 project and integrate UAdaptiveCameraHorrorComponent into my first-person Character Blueprint (<YourCharacterBP>) for PIE testing:
1. Add UAdaptiveCameraHorrorComponent and assign DA_Horror_BodycamParanormal (or DA_Horror_FoundFootageVHS) to DefaultProfile.
2. Wire my crouch input or gameplay threat triggers to SetCrouchState, TriggerTensionSpike, TriggerJumpScare, and TriggerVHSGlitch.
3. If I have an enemy reveal or scripted encounter event, connect StartThreatDollyZoom and StopThreatDollyZoom (or TriggerDreadDollyZoomPulse).
4. Leave automatic locomotion cadence, breathing, low-light focus hunting, and bodycam/VHS shader effects active, compile the Blueprint, and report all wired nodes.
```

- **Key nodes available for follow-up prompts:** `SetFearLevel`, `SetSanityLevel`, `SetAmbientLightFactor`, `SetMasterIntensityOverride`, `SetMotionIntensityScale`.

### 3. Adaptive Camera: Action-Adventure (Third-Person Melee and Lock-On)

Use this prompt on a third-person melee or adventure Character Blueprint:

```text
Inspect the Adaptive Camera: Action-Adventure plugin API in this Unreal Engine 5.9 project and integrate UAdaptiveCameraActionComponent into my third-person Character Blueprint (<YourCharacterBP>) for PIE testing:
1. Add UAdaptiveCameraActionComponent and set DefaultProfile to DA_Action_SoulsLikeLockOn (Precision Duel Lock-On) or DA_Action_HackAndSlash (Crowd Hack and Slash).
2. Wire my lock-on toggle to SetLockOnTarget / ClearLockOnTarget, melee attacks to TriggerAttackMotion, dodge/evade to TriggerDodgeMotion, parry and heavy hits to TriggerParryImpact / TriggerCriticalHitImpact, jump to TriggerJump, sprint to SetSprintState, and damage/heal events to SetHealthNormalized, TriggerIncomingHitReaction, and TriggerHealEffect.
3. If my Character uses the default Third Person Template CameraBoom (400 cm), adjust TargetArmLength to 285 cm and SocketOffset.Z to 48 cm to match the factory preset baseline.
4. Compile the Blueprint and summarize each connected node.
```

- **Key nodes available for follow-up prompts:** `SetLockOnTargetSocket`, `SetLockOnTargetComponent`, `SetLockModeOverride`, `StartDialogueCamera`, `StopDialogueCamera`, `PlayCameraSpline`, `TriggerShockwavePulse`.

### 4. Adaptive Camera: Strategy (Top-Down, Isometric, and Tactical Aerial)

Use one of two prompts depending on whether you want the built-in Pawn or an existing custom Pawn/Controller:

- **Option A - Plug-and-Play Pawn (`AAdaptiveCameraStrategyPawn`):**

```text
Inspect the Adaptive Camera: Strategy plugin in this Unreal Engine 5.9 project and configure my GameMode (<YourGameModeBP>) to use AAdaptiveCameraStrategyPawn with the Balanced Tactical preset (or DA_Strategy_IsometricSquadCommand) assigned as DefaultProfile on StrategyCameraComponent, then verify PIE readiness with built-in WASD, edge scroll, middle-mouse grab-pan, right-mouse orbit/tilt, and mouse-wheel zoom-to-cursor controls.
```

- **Option B - Existing Custom Strategy Pawn or PlayerController:**

```text
Inspect UAdaptiveCameraStrategyComponent in this Unreal Engine 5.9 project and integrate it into <YourStrategyPawnOrControllerBP>:
1. Add UAdaptiveCameraStrategyComponent and assign the Balanced Tactical preset (or DA_Strategy_IsometricSquadCommand) from /AdaptiveCamera_Strategy/Presets/ to DefaultProfile.
2. Wire my zoom wheel input to AddZoomDeltaAtCursor, horizontal pan velocity to SetPanVelocityInput, middle-mouse drag to BeginCursorGrabPan / EndCursorGrabPan, right-mouse or yaw/pitch inputs to AddOrbitalYawInput and AddOrbitalPitchInput, and tactical abilities to TriggerTacticalScanAtCursor, TriggerWorldMarkerAtCursor, TriggerMapAlert, and Trigger Explosion Shock (TriggerArtilleryShock).
3. Compile and confirm no Blueprint errors.
```

---

## Verification Checklist After AI Wiring

After the Unreal Engine 5.9 AI Assistant finishes editing your Blueprint(s):

1. **Confirm `DefaultProfile`:** Select the added `Adaptive Camera` component and verify that **Default Profile** points to a valid `UDataAsset` preset (if it is `None`, the modifier still initializes with fallback defaults rather than your chosen preset look).
2. **Inspect Blueprint Compile Status:** Open the edited Blueprint and confirm green compile status with no missing struct pins or disconnected `Exec` wires.
3. **Check `USpringArmComponent` Baseline (3P Shooter and Action-Adventure):** Verify `TargetArmLength` and `SocketOffset.Z` match your framing preference, since both plugins apply third-person offsets additively over your existing Spring Arm.
4. **Test Live in PIE + Studio Panel:** Press **Play in Editor (PIE)** and open **Tools -> Adaptive Camera: <Genre>** to verify real-time movement response, event triggers, and **Live PIE Tester** controls.

---

## Related Documentation

- [Documentation Home](../README.md)
- [Adaptive Camera: Shooter](shooter.md)
- [Adaptive Camera: Horror](horror.md)
- [Adaptive Camera: Action-Adventure](action-adventure.md)
- [Adaptive Camera: Strategy](strategy.md)
- [Combining Multiple Adaptive Camera Plugins at Runtime](combining-plugins.md)
