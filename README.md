# Adaptive Camera: Volume 1 - Official Documentation (Unreal Engine 5.8 and 5.9)

**Publisher:** Fractum Software  
**Engine Version:** Unreal Engine `5.8` and `5.9`  
**Target Platforms:** Windows (`Win64`) and Linux Unreal Engine builds (Editor and packaged desktop builds, SM5 and SM6 renderers; Default RHI: DirectX 12 recommended, non-VR)  
**Architecture:** Blueprint-ready drop-in components, 24 adaptable `UDataAsset` profiles, standalone C++ Runtime (`PostConfigInit`) and Editor (`PostEngineInit`) modules, physical DOF, and optional post-tonemap RDG HLSL effects

---

## Product line overview

**Adaptive Camera: Volume 1** consists of four standalone Unreal Engine 5.8 and 5.9 plugins. Every plugin compiles and runs independently with zero shared-core plugins, zero cross-plugin dependencies, isolated UHT symbols, dedicated shader mounts (`/Plugin/AdaptiveCamera_*`), non-colliding Console Variables, and its own dockable Editor Studio panel. You can enable a single plugin or install all four side-by-side in the same project.

| Plugin | Perspective Scope | Starter profiles (`6` each - `24` total) | Documentation |
| :--- | :--- | :--- | :--- |
| **Adaptive Camera: Shooter** (`AdaptiveCamera_Shooter`) | First-person and third-person *(direct 1P/3P Sniper Scope + optional 3P perspective lock)* | `Modern FPS`, `Classic FPS`, `Sniper Optics`, `Tactical TPS`, `Modern TPS`, `Hero Shooter` | [Shooter Documentation](docs/shooter.md) \| [Quick-start PDF](manuals/AdaptiveCamera_Shooter_QuickStart_UE58.pdf) |
| **Adaptive Camera: Horror** (`AdaptiveCamera_Horror`) | **First-Person Only** *(bodycam / found-footage / survival horror cameras)* | `Found-Footage VHS`, `Bodycam Paranormal`, `Psychological Horror`, `Survival Horror`, `Pursuit Panic`, `Analog Low-Light Camcorder` | [Horror Documentation](docs/horror.md) \| [Quick-start PDF](manuals/AdaptiveCamera_Horror_QuickStart_UE58.pdf) |
| **Adaptive Camera: Action-Adventure** (`AdaptiveCamera_Action`) | Third-Person *(cooperates with `USpringArmComponent`, collision feelers, dithering, spline rails)* | `Precision Duel Lock-On`, `Crowd Hack and Slash`, `Cinematic Execution`, `Aggressive Combo Spectacle`, `Boss Low-Angle Duel`, `Narrative Exploration` | [Action-Adventure Documentation](docs/action-adventure.md) \| [Quick-start PDF](manuals/AdaptiveCamera_ActionAdventure_QuickStart_UE58.pdf) |
| **Adaptive Camera: Strategy** (`AdaptiveCamera_Strategy`) | Top-down, isometric, and tactical aerial *(Plug-and-Play `AAdaptiveCameraStrategyPawn`, Perspective/Ortho, or overlay mode)* | `Balanced Tactical`, `Miniature Diorama`, `Isometric Tactics`, `Free Camera`, `Realistic Aerial`, `Siege Battlefield` | [Strategy Documentation](docs/strategy.md) \| [Quick-start PDF](manuals/AdaptiveCamera_Strategy_QuickStart_UE58.pdf) |

- **Bundle:** `Adaptive Camera: Volume 1` groups all four plugins above on Epic Games Fab (`Adaptive Camera: Complete Suite` is reserved for future multi-volume bundles).
- **Multi-Plugin Runtime Guide:** [Combining Multiple Adaptive Camera Plugins at Runtime](docs/combining-plugins.md)
- **UE 5.9 Workflow Guide:** [Wiring Adaptive Camera with Unreal Engine 5.9 AI Assistant](docs/ue59-ai-assistant.md) *(Unreal Engine 5.9 only)*
- **Origin and licensing:** All C++ source code, HLSL shaders, UI icons, and 24 `UDataAsset` starter profiles are 100% original Fractum Software assets with zero third-party runtime dependencies.
- **Demo assets disclaimer:** Promotional levels, characters, weapons, props, buildings, units, and showcase animations visible in documentation screenshots and preview videos are demonstration context only and are not included in the plugin packages.
- **Release history:** See [CHANGELOG.md](CHANGELOG.md).

---

## 4-step quick start (all plugins)

1. **Install and Enable:** Install the plugin via Fab / Epic Games Launcher (or copy `Plugins/AdaptiveCamera_<Genre>/` into `<PathToProject>/Plugins/`), open your UE 5.8 and 5.9 project, enable the plugin in **Edit -> Plugins -> Camera**, and restart the Editor.
2. **Attach Component (or Assign `AAdaptiveCameraStrategyPawn`):** Add the plugin's Actor Component (`UAdaptiveCamera<Genre>Component`) to your Player Character, Pawn, or `APlayerController` (or set your Strategy GameMode `DefaultPawnClass` to `AAdaptiveCameraStrategyPawn` for zero-boilerplate controls). The component skips dedicated servers and remote proxies automatically and registers its `UCameraModifier` on local players.
3. **Assign an Adaptable Preset:** Enable **Show Plugin Content** in the Content Browser and pick one of the `6` included `UDataAsset` profiles (`Content/Presets/`) in **Default Profile**, or click **Temp Scratch** (**Unsaved Draft** in Action-Adventure) / **Save as DataAsset...** in the Studio panel. Every starter profile defaults to `Profile.MasterIntensity = 0.65` and category `MasterIntensity = 1.0`.
4. **Tune Live in the Editor Studio panel:** Open the dockable Studio panel from **Tools -> Adaptive Camera: <Genre>** or `PlayToolBar` to edit feature rack cards (`4` rack tabs on all four plugins), toggle **Live Preview**, inspect **A/B Split Compare**, apply/revert viewport previews (`Ctrl+Z`), and test gameplay impulses live in PIE via **Live PIE Tester**.

---

## Shared architecture and runtime guarantees

- **Strict Runtime and Editor split and automation suite:** Runtime modules carry zero `UnrealEd`, `Slate`, `ToolMenus`, `LevelEditor`, or `CinematicCamera` dependencies, build cleanly for `Win64` and `Linux` (`Development` and `Shipping`, `-Rocket -StrictIncludes`), and include **152 built-in plugin C++ automation tests** (`36` Shooter [`32` runtime and `4` Editor Studio] + `28` Horror [`24` runtime and `4` Editor Studio] + `51` Action-Adventure [`48` runtime and `3` Editor Studio] + `37` Strategy [`34` runtime and `3` Editor Studio], plus `7` `CineFX.QA` project integration tests = `159` total).
- **Pause freeze and Sequencer compatibility:** Every modifier freezes procedural oscillation, breathing/physiological timers, and time-varying post-process timers automatically while `World->IsPaused()` is true, and bypasses modification on `ACineCameraActor` cameras (`bBypassForCineCamera = true`) and external `ACameraActor` cameras (`bBypassForExternalCameraActors = true`) by default.
- **Incoming FOV, predictive collision, and close-range fade:** Shooter, Horror, and Action support `bUseIncomingBaseFOV` when integrating with existing camera setups. Shooter 3P includes automatic `USpringArmComponent` collision smoothing, predictive corner avoidance, automatic vertical stair/fall smoothing, and close-range character and equipment fade (`MF_AdaptiveCameraShooter_Dither` with Custom Primitive Data index `0`, keeping walls opaque), while exposing horizontal pivot lag, lateral movement anticipation, and pitch distance framing in the Studio panel; Action-Adventure includes cooperative `USpringArmComponent` collision feelers plus close-range character and equipment fade (`MF_AdaptiveCameraAction_Dither` + `OwnerCloseClipHideDistanceCm` fallback), along with anisotropic Z-lag, movement anticipation, pitch/slope/ceiling framing, and opt-in auto-follow. Action also includes flexible `Actor`/`Socket`/`Component`/`WorldLocation` lock-on targeting (`HardLock`/`SoftLock`, auto-break) and `AAdaptiveCameraActionSplineActor` camera rails (`Timed`, `Tethered`, `Manual`).
- **ViewRect-safe RDG post-process (`EPostProcessingPass::Tonemap`):** Shooter, Horror, and Strategy HLSL passes target Unreal Engine desktop SDR output (`r.HDR.EnableHDROutput 0`, with automatic HDR view bypass across Shooter, Horror, and Strategy plus automatic Forward MSAA handling), while Action-Adventure supports both desktop SDR and HDR (`r.HDR.EnableHDROutput 1`, `ST2084 PQ` and linear `scRGB`). All passes clamp texture sampling inside `ViewRect` bilinear bounds for screen percentage scaling, up to 4-player local split-screen, PIE, Editor preview, and Movie Render Queue offline renders.
- **Non-destructive runtime and accessibility overrides (`Adaptive Camera|Runtime`):**
  - `SetMasterIntensityOverride` / `SetRuntimeMasterIntensityScale`
  - `SetMotionIntensityScale` *(setting `0.0` removes involuntary bob, hover, and screen shake while preserving voluntary framing, ADS, lean, pan, zoom, and lock-on controls)*
  - `SetCameraRollScale` *(setting `0.0` guarantees exact `0.0` camera roll)*
  - `SetChromaticAberrationScale`
  - `SetReduceFlashIntensity` *(plus `SetUseDarkFlashbang` in Shooter and automatic negative-frame suppression in Action)*
- **Console Variables (`ECVF_RenderThreadSafe`):**
  - `r.AdaptiveCameraShooter.Enable` (`1`: shader pass) / `.Debug` (`0` = off, `1` = shader bar, `2` = shader bar and 3D spatial debug shapes)
  - `r.AdaptiveCameraHorror.Enable` (`1`) / `.Debug` (`0`)
  - `r.AdaptiveCameraAction.Enable` (`1`: shader pass) / `.Debug` (`0` = off, `1` = shader telemetry bar, `2` = telemetry bar and 3D spatial shapes)
  - `r.AdaptiveCameraStrategy.Enable` (`1`: shader pass) / `.Debug` (`0` = off, `1` = shader telemetry bar)

---

## Frequently Asked Questions (FAQ)

**Can I install all four plugins in the same Unreal Engine 5.8 and 5.9 project?**  
Yes. All four plugins use isolated modules, UHT symbol prefixes, `FPrimaryAssetType` identifiers, toolbar tabs, CVars, and shader virtual paths (`/Plugin/AdaptiveCamera_*`).

**Does Adaptive Camera require C++ in my project?**  
No. You can use every plugin directly in Blueprint-only projects via components, `AAdaptiveCameraStrategyPawn`, `UDataAsset` presets, `UAnimNotify` classes, and BlueprintCallable functions, or integrate directly in C++ using the exported `*_API` classes.

**Which Unreal Engine target platforms are supported? Are macOS, Android, or consoles supported?**  
Target platforms are **Windows (`Win64`)** and **Linux** Unreal Engine `5.8` and `5.9` builds (Editor and packaged desktop builds, SM5 and SM6 renderers, non-VR). macOS, Android, and console platforms are not supported.

**Does Adaptive Camera: Horror support third-person cameras?**  
No. `Adaptive Camera: Horror` is strictly **First-Person Only** (bodycam, found-footage, and first-person survival horror cameras).

**Can Adaptive Camera: Strategy work with an existing custom strategy or city-building camera controller?**  
Yes. Open your profile DataAsset in the standard Unreal DataAsset Editor and set `PanZoomSettings -> bDriveAltitudeAndPitch = false` (overlay mode) to preserve your existing pawn altitude, pitch, and FOV while layering pan momentum tilt, altitude-coupled tilt-shift DOF, 3D `SceneDepth` tactical markers and scans, customizable luminous directional map alerts, explosion shocks, and combat proximity rumble - or drop in `AAdaptiveCameraStrategyPawn` for zero-boilerplate controls.

**Can I combine multiple Adaptive Camera plugins in the same project or switch between them at runtime?**  
Yes. See [Combining Multiple Adaptive Camera Plugins at Runtime](docs/combining-plugins.md) for verified multi-plugin patterns (layering Horror VHS optics on Shooter 3P or Action-Adventure 3P, switching between Shooter 1P and Strategy aerial view, and switching between Shooter and Action-Adventure).

**Do `Content/Presets/*.uasset` profiles cook automatically in packaged builds?**  
Direct `DefaultProfile` and Blueprint references cook automatically. If you load profiles dynamically by `FPrimaryAssetId` in Shipping builds, add `AdaptiveCamera<Genre>Profile` under **Project Settings -> Asset Manager -> Primary Asset Types to Scan**.

---

## Support and Community

- **Discord Support and Community:** `https://discord.gg/94QrNEA7Gb`
- **Email Support (Personal and Professional Licenses):** `fractumsoftware@gmail.com`
- **X (Updates and Release Notes):** `https://x.com/FractumSoftware`
- **Fab Storefront:** `https://www.fab.com/sellers/Fractum%20Software`

When reporting an issue, please include your Unreal Engine version (`5.8.x` or `5.9.x`), target platform (`Win64` or `Linux`), plugin name, reproduction steps, and relevant lines from `Saved/Logs/`.
