# Adaptive Camera Suite - Official Documentation (Unreal Engine 5.8)

**Publisher:** Fractum Software (`Ricardo Pinto / Fractum Software`)  
**Engine Version:** Unreal Engine `5.8`  
**Supported Platforms:** Windows (`Win64`), Linux (Desktop Non-VR, SM5/SM6 Renderers)  
**Architecture:** Blueprint-Ready Drop-In Components, 24 Adaptable `UDataAsset` Profiles, Standalone C++ Runtime (`PostConfigInit`) + Editor (`PostEngineInit`) Modules, Physical DOF, and Bonus Post-Tonemap RDG HLSL Genre FX

---

## Product Line Overview

The **Adaptive Camera** line consists of four standalone Unreal Engine 5.8 plugins. Every plugin compiles and runs independently with zero shared-core plugins, zero cross-plugin dependencies, isolated UHT symbols, dedicated shader mounts (`/Plugin/AdaptiveCamera_*`), non-colliding Console Variables, and its own dockable Editor Studio panel. You can enable a single plugin or install all four side-by-side in the same project.

| Plugin | Perspective Scope | Adaptable Starter Profiles (`6` each - `24` total) | Documentation |
| :--- | :--- | :--- | :--- |
| **Adaptive Camera: Shooter** (`AdaptiveCamera_Shooter`) | First-Person & Third-Person *(direct 1P/3P Sniper Scope + optional 3P perspective lock)* | `Modern FPS`, `Classic FPS`, `Sniper Optics`, `Tactical TPS`, `Modern TPS`, `Hero Shooter` | [Shooter Documentation](docs/shooter.md) \| [Quick-Start PDF](manuals/AdaptiveCamera_Shooter_QuickStart_UE58.pdf) |
| **Adaptive Camera: Horror** (`AdaptiveCamera_Horror`) | **First-Person Only** *(bodycam / found-footage / survival horror rigs)* | `Found-Footage VHS`, `Bodycam Paranormal`, `Psychological Dread`, `Survival Horror`, `Pursuit Panic`, `Analog Low-Light Camcorder` | [Horror Documentation](docs/horror.md) \| [Quick-Start PDF](manuals/AdaptiveCamera_Horror_QuickStart_UE58.pdf) |
| **Adaptive Camera: Action - Adventure** (`AdaptiveCamera_Action`) | Third-Person *(cooperates with `USpringArmComponent` rigs)* | `Precision Duel Lock-On`, `Crowd Hack and Slash`, `Cinematic Execution`, `Aggressive Combo Spectacle`, `Boss Low-Angle Duel`, `Narrative Exploration` | [Action - Adventure Documentation](docs/action-adventure.md) \| [Quick-Start PDF](manuals/AdaptiveCamera_ActionAdventure_QuickStart_UE58.pdf) |
| **Adaptive Camera: Strategy** (`AdaptiveCamera_Strategy`) | Top-Down / Isometric / Tactical Aerial *(Plug-and-Play `AAdaptiveCameraStrategyPawn`, Perspective/Ortho, or Overlay Mode)* | `Tactical Field Command`, `Miniature Tilt-Shift Diorama`, `Isometric Squad Tactics`, `Urban Construction Macro`, `Grand Map Overview`, `Heavy Siege Battlefield` | [Strategy Documentation](docs/strategy.md) \| [Quick-Start PDF](manuals/AdaptiveCamera_Strategy_QuickStart_UE58.pdf) |

- **Bundle:** `Adaptive Camera: Volume 1` groups all four plugins above on Epic Games Fab (`Adaptive Camera: Complete Suite` is reserved for future multi-volume bundles).
- **Origin & Licensing:** All C++ source code, HLSL shaders, UI icons, and 24 `UDataAsset` starter profiles are 100% original Fractum Software assets with zero third-party runtime dependencies.
- **Release History:** See [CHANGELOG.md](CHANGELOG.md).

---

## 4-Step Quick Start (All Plugins)

1. **Install & Enable:** Install the plugin via Fab / Epic Games Launcher (or copy `Plugins/AdaptiveCamera_<Genre>/` into `<PathToProject>/Plugins/`), open your UE 5.8 project, enable the plugin in **Edit -> Plugins -> Camera**, and restart the Editor.
2. **Attach Component (or Assign `AAdaptiveCameraStrategyPawn`):** Add the plugin's Actor Component (`UAdaptiveCamera<Genre>Component`) to your Player Character, Pawn, or `APlayerController` (or set your Strategy GameMode `DefaultPawnClass` to `AAdaptiveCameraStrategyPawn` for zero-boilerplate controls). The component skips dedicated servers and remote proxies automatically and registers its `UCameraModifier` on local players.
3. **Assign an Adaptable Preset:** Enable **Show Plugin Content** in the Content Browser and pick one of the `6` included `UDataAsset` profiles (`Content/Presets/`) in **Default Profile**, or click **Temp Scratch** / **Save as DataAsset...** in the Studio panel. Every starter profile defaults to `Profile.MasterIntensity = 0.65` and category `MasterIntensity = 1.0`.
4. **Tune Live in the Editor Studio Panel:** Open the dockable Studio panel from `PlayToolBar` to edit Modular Feature Rack cards (`5` rack tabs + Profiles on Shooter/Horror/Action; `4` rack tabs + Profiles on Strategy), toggle **Live Preview**, inspect **A/B Split Compare**, apply/revert viewport previews (`Ctrl+Z`), and test gameplay impulses live in PIE via **Live PIE Tester**.

---

## Shared Architecture & Runtime Guarantees

- **Strict Runtime / Editor Split & Automation Suite:** Runtime modules carry zero `UnrealEd`, `Slate`, `ToolMenus`, `LevelEditor`, or `CinematicCamera` dependencies, build cleanly for `Win64` and `Linux` (`Development` and `Shipping`, `-Rocket -StrictIncludes`), and include **91 built-in plugin C++ automation tests** (`21` Shooter + `17` Horror + `27` Action - Adventure + `26` Strategy).
- **Pause Freeze & Sequencer Compatibility:** Every modifier freezes procedural oscillation, breathing/physiological timers, and time-varying post-process timers automatically while `World->IsPaused()` is true, and bypasses modification on `ACineCameraActor` rigs (`bBypassForCineCamera = true`) and external `ACameraActor` rigs (`bBypassForExternalCameraActors = true`) by default.
- **Incoming FOV & Collision Avoidance:** Shooter, Horror, and Action support `bUseIncomingBaseFOV` when integrating with existing camera rigs. Shooter 3P and Action include `ECC_Camera` collision avoidance (`bPreventCameraObstruction`).
- **ViewRect-Safe RDG Post-Process (`EPostProcessingPass::Tonemap`):** Every HLSL shader pass targets desktop SDR output (`r.HDR.EnableHDROutput 0`, with automatic Forward MSAA handling) and clamps texture sampling inside `ViewRect` bilinear bounds for Screen Percentage scaling, up to 4-player local split-screen, PIE, Editor preview, and Movie Render Queue offline renders.
- **Non-Destructive Runtime & Accessibility Overrides (`Adaptive Camera|Runtime`):**
  - `SetMasterIntensityOverride` / `SetRuntimeMasterIntensityScale`
  - `SetMotionIntensityScale` *(setting `0.0` removes involuntary bob, hover, and screen shake while preserving voluntary framing, ADS, lean, pan, zoom, and lock-on controls)*
  - `SetCameraRollScale` *(setting `0.0` guarantees exact `0.0` camera roll)*
  - `SetChromaticAberrationScale`
  - `SetReduceFlashIntensity` *(plus `SetUseDarkFlashbang` in Shooter and automatic negative-frame suppression in Action)*
- **Console Variables (`ECVF_RenderThreadSafe`):**
  - `r.AdaptiveCameraShooter.Enable` (`1`) / `.Debug` (`0`)
  - `r.AdaptiveCameraHorror.Enable` (`1`) / `.Debug` (`0`)
  - `r.AdaptiveCameraAction.Enable` (`1`) / `.Debug` (`0`)
  - `r.AdaptiveCameraStrategy.Enable` (`1`) / `.Debug` (`0`)

---

## Frequently Asked Questions (FAQ)

**Can I install all four plugins in the same Unreal Engine 5.8 project?**  
Yes. All four plugins use isolated modules, UHT symbol prefixes, `FPrimaryAssetType` identifiers, toolbar tabs, CVars, and shader virtual paths (`/Plugin/AdaptiveCamera_*`).

**Does Adaptive Camera require C++ in my project?**  
No. You can use every plugin directly in Blueprint-only projects via components, `AAdaptiveCameraStrategyPawn`, `UDataAsset` presets, `UAnimNotify` classes, and BlueprintCallable functions, or integrate directly in C++ using the exported `*_API` classes.

**Are macOS, Android, or Console platforms supported?**  
Currently verified and supported target platforms are **Windows (`Win64`)** and **Linux (Desktop Non-VR, SM5/SM6 Renderers)** on Unreal Engine `5.8`.

**Does Adaptive Camera: Horror support third-person cameras?**  
No. `Adaptive Camera: Horror` is strictly **First-Person Only** (bodycam, found-footage, and first-person survival horror rigs).

**Can Adaptive Camera: Strategy work with an existing custom strategy or city-building camera controller?**  
Yes. Set `bDriveAltitudeAndPitch = false` (Overlay Mode) to preserve your existing pawn altitude, pitch, and FOV while layering pan momentum tilt, altitude-coupled tilt-shift DOF, 3D `SceneDepth` tactical markers, perimeter map alerts, explosion shocks, and combat proximity rumble - or drop in `AAdaptiveCameraStrategyPawn` for zero-boilerplate controls.

**Do `Content/Presets/*.uasset` profiles cook automatically in packaged builds?**  
Direct `DefaultProfile` and Blueprint references cook automatically. If you load profiles dynamically by `FPrimaryAssetId` in Shipping builds, add `AdaptiveCamera<Genre>Profile` under **Project Settings -> Asset Manager -> Primary Asset Types to Scan**.

---

## Support & Community

- **Discord Support & Community:** `https://discord.gg/3ZYSpCJwb`
- **Email Support (Studio & Professional Licenses):** `fractumsoftware@gmail.com`
- **X (Updates & Release Notes):** `https://x.com/FractumSoftware`
- **Fab Storefront:** `https://www.fab.com/sellers/Fractum%20Software`

When reporting an issue, please include your Unreal Engine version (`5.8.x`), target platform (`Win64` or `Linux`), plugin name, reproduction steps, and relevant lines from `Saved/Logs/`.
