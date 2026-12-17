# Quick Setup with Unreal Engine 5.9 AI Assistant

**Unreal Engine 5.9 Only:** Built-in Editor AI Assistant setup is available only in **Unreal Engine 5.9**. In Unreal Engine 5.8, follow the standard 4-step setup in each plugin's documentation page.

---

## How it works

All four **Adaptive Camera** plugins are pure C++ Blueprint-callable plugins with standard `BlueprintSpawnableComponent` classes and documented `UFUNCTION` nodes (no AI code or dependencies at runtime). In **Unreal Engine 5.9**, you can ask the built-in Editor AI Assistant to attach a plugin and wire its main camera events to your character or pawn in one prompt.

---

## 3-step setup (UE 5.9)

1. **Enable the plugin** in **Edit -> Plugins -> Camera** and restart Unreal Engine 5.9.
2. **Ask the UE 5.9 AI Assistant** in plain language. Example prompts:
   - **Shooter:** *"Attach Adaptive Camera: Shooter to my third-person character, assign a TPS preset, and wire the key combat and movement events for PIE testing."*
   - **Horror:** *"Attach Adaptive Camera: Horror to my first-person character, assign a bodycam preset, and wire fear, jump scare, and crouch events for PIE testing."*
   - **Action-Adventure:** *"Attach Adaptive Camera: Action-Adventure to my third-person character, assign a lock-on preset, and wire lock-on, attack, dodge, and parry events for PIE testing."*
   - **Strategy:** *"Set up Adaptive Camera: Strategy on my GameMode using Adaptive Camera: Strategy Pawn with a starter preset ready for PIE testing."*
3. **Press Play (PIE)** and tune any preset live from **Tools -> Adaptive Camera: <Genre>**.

---

## Quick check

- Verify **Default Profile** is assigned on the added component and that the edited Blueprint compiles cleanly.
- For third-person Shooter and Action-Adventure, offsets are additive over your existing `USpringArmComponent` and can be adjusted live in the Studio panel.

---

[Back to Documentation Home](../README.md)
