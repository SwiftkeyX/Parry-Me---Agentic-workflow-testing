# Input System

> **Status**: In Design
> **Author**: User + Claude
> **Last Updated**: 2026-05-21
> **Implements Pillar**: Power Earned, Not Given (parry precision) / Well-Telegraphed Attacks (parry window accuracy)

## Overview

The Input System is the single point of entry for all hardware input in *Parry Me*. It wraps Unity's New Input System package (com.unity.inputsystem) and exposes a set of named actions — `Parry`, `Move`, `UINavigate`, `UIConfirm`, `UIPause` — to all other systems. Nothing reads hardware directly; all input flows through this system's action map. It supports two control schemes (Gamepad as primary, Keyboard/Mouse as secondary) with automatic scheme switching and full runtime rebinding. The system produces raw, frame-accurate input events — it does not buffer, predict, or modify timing. Input buffering for the parry window is the Rhythmic Parry System's responsibility, not this one.

## Player Fantasy

*Indirect — players feel what this system enables, not the system itself.*

You press the button and the game responds — instantly, exactly. The Input System is the promise that the controls are not an obstacle between the player's intent and the parry timing. When a parry fails, it should always be because the player misjudged the window, never because the input felt late or imprecise. The fantasy belongs to the Rhythmic Parry System; this system's job is to never be the reason that fantasy breaks.

## Detailed Design

### Core Rules

1. The Input System defines all player and UI actions in a single Unity `InputActionAsset` (.inputactions file). No other system reads hardware input directly.
2. Actions are organized into two Action Maps, and only one is active at a time:
   - `Gameplay` — active during any boss encounter: `Parry`, `Move`, `Jump`, `StanceRelease`
   - `UI` — active during menus, modifier selection, and pause: `UINavigate`, `UIConfirm`, `UICancel`, `UIPause`
3. The Game Loop / Scene Manager is the only system that switches Action Maps. It calls `SwitchCurrentActionMap("Gameplay")` or `SwitchCurrentActionMap("UI")` on scene/state transitions.
4. Per action, the system exposes three event phases: `started` (first frame active), `performed` (fully activated), `canceled` (released). Consuming systems subscribe to whichever phase they need.
5. Frame-accurate press detection is available via `WasPressedThisFrame()`. All timing decisions (parry windows, input buffering) are made by consuming systems — this system delivers raw events only.
6. Two control schemes are supported: `Gamepad` (primary) and `Keyboard&Mouse` (secondary). Scheme switching is automatic when the player uses a different device.
7. Runtime rebinding is supported for all Gameplay actions via `SaveBindingOverridesAsJson()` and `LoadBindingOverridesFromJson()`. Bindings are saved to player prefs and loaded at startup.

### Default Bindings

| Action | Action Map | Gamepad | Keyboard / Mouse |
|--------|-----------|---------|-----------------|
| `Parry` | Gameplay | LB (L1) | Right Mouse Button |
| `Move` | Gameplay | Left Stick X, D-Pad Left/Right | A / D (or ← / →) |
| `Jump` | Gameplay | South (A / Cross) | Spacebar |
| `StanceRelease` | Gameplay | TBD — confirmed in Stance Meter System GDD | TBD |
| `UINavigate` | UI | Left Stick, D-Pad | Arrow Keys / WASD |
| `UIConfirm` | UI | South (A / Cross) | Enter / Space |
| `UICancel` | UI | East (B / Circle) | Escape / Backspace |
| `UIPause` | UI | Start / Options | Escape |

### States and Transitions

| State | When Active |
|-------|------------|
| `Gameplay` | Default during all boss encounters |
| `UI` | Modifier selection screen, main menu, pause |

- `Gameplay → UI`: Game Loop triggers on entering any menu/UI state
- `UI → Gameplay`: Game Loop triggers on resuming combat

### Interactions with Other Systems

| System | What It Reads | Interface |
|--------|--------------|-----------|
| Player Controller | `Move` (1D axis, −1 to +1 per frame), `Jump` (started event) | Subscribes to action callbacks |
| Rhythmic Parry System | `Parry` (started event, frame-accurate) | Subscribes to started; applies its own buffering internally |
| Stance Meter System | `StanceRelease` (started event) | Subscribes to started |
| Game Loop / Scene Manager | Action Map control | Calls `SwitchCurrentActionMap()` |
| Main Menu & Settings | Rebinding serialization | Calls `SaveBindingOverridesAsJson()` / `LoadBindingOverridesFromJson()` |

## Formulas

The Input System performs no mathematical calculations. It delivers hardware input as-is to consuming systems.

**Move axis output:** The `Move` action returns a normalized float in the range **[−1.0, +1.0]**, where −1.0 is full left and +1.0 is full right. On gamepad, this reflects the analog stick position. On keyboard, it is −1.0 (A/←), 0.0 (no input), or +1.0 (D/→). No dead zone processing is applied here — dead zones are configured in the InputActionAsset and handled by the Unity Input System package.

All timing formulas (parry window size, input buffer duration) are defined in the **Rhythmic Parry System GDD**, which owns those decisions.

## Edge Cases

- **If both Gamepad and Keyboard/Mouse input occur in the same frame:** The most recent device takes priority. Scheme switches to that device. No input is dropped — both events fire, but the active scheme indicator updates to match the last-used device.
- **If `StanceRelease` is pressed while the Gameplay Action Map is inactive (e.g., during a UI transition):** The event is silently ignored — the UI Action Map does not include this action.
- **If the player presses `Parry` and `Jump` in the same frame:** Both `started` events fire independently. The Rhythmic Parry System and Player Controller each receive their respective events and process them in their own update order. No conflict resolution needed at the input layer.
- **If a saved rebinding references a key that no longer exists (e.g., after a game update removes an action):** Unity's Input System falls back to the default binding for that action. No crash. Log a warning.
- **If no input device is connected at startup:** The system initializes with Keyboard/Mouse as the fallback scheme. If a gamepad is plugged in during play, automatic scheme switching activates it immediately.
- **If `Move` receives simultaneous left and right input (keyboard both keys held):** The Unity Input System resolves this to 0.0 (neutral) by default. This is the correct behavior — opposing inputs cancel.

## Dependencies

**Upstream dependencies (systems this one depends on):**
- None. Input System is a Foundation layer system — it has no dependencies.

**Downstream dependents (systems that depend on this one):**

| System | What It Needs | Interface Type |
|--------|--------------|---------------|
| Player Controller | `Move` axis value, `Jump` started event | Hard dependency — cannot function without input |
| Rhythmic Parry System | `Parry` started event | Hard dependency — parry verb requires this |
| Stance Meter System | `StanceRelease` started event | Hard dependency — release trigger requires this |
| Game Loop / Scene Manager | Action Map switching API | Hard dependency — scene transitions control input mode |
| Main Menu & Settings | Rebinding serialization API | Soft dependency — settings work, rebinding unavailable without this |

**Bidirectional note:** Each downstream system's GDD should list the Input System under its own Dependencies section.

## Tuning Knobs

| Knob | Default | Safe Range | What Breaks If Too High | What Breaks If Too Low |
|------|---------|-----------|------------------------|----------------------|
| Gamepad stick dead zone | 0.15 | 0.05 – 0.30 | Stick drift becomes invisible; player can't hold neutral | Any analog stick drift registers as movement input |
| Gamepad stick sensitivity (Move axis scale) | 1.0 | 0.5 – 1.0 | N/A (capped at 1.0) | Movement feels sluggish / unresponsive |
| Simultaneous input window (scheme switch debounce) | 0.1s | 0.05s – 0.3s | Device switches too slowly when player swaps controllers | Phantom scheme switches on accidental multi-device input |

**Notes:**
- Dead zone and sensitivity are configured in the Unity InputActionAsset, not in code — a designer can adjust them without a code change.
- All parry timing values (buffer window, input grace period) are tuning knobs in the **Rhythmic Parry System GDD**, not here.

## Visual/Audio Requirements

N/A — Input System is infrastructure with no visual or audio output.

## UI Requirements

N/A — Input System has no direct UI. Rebinding UI belongs to Main Menu & Settings GDD.

## Acceptance Criteria

- **GIVEN** the game starts with a gamepad connected, **WHEN** the player presses LB/L1, **THEN** the `Parry` action fires a `started` event on that exact frame with no additional latency.
- **GIVEN** the game starts with no gamepad connected, **WHEN** the player right-clicks the mouse, **THEN** the `Parry` action fires a `started` event and the active scheme is `Keyboard&Mouse`.
- **GIVEN** the Gameplay Action Map is active, **WHEN** the player pushes the left stick fully right, **THEN** the `Move` action reads +1.0; fully left reads −1.0; no input reads 0.0.
- **GIVEN** the player holds both A and D simultaneously on keyboard, **WHEN** the `Move` action is sampled, **THEN** it returns 0.0.
- **GIVEN** the UI Action Map is active, **WHEN** the player presses LB/L1, **THEN** no `Parry` event fires — the action is not available in the UI map.
- **GIVEN** a gamepad is in use, **WHEN** the player presses any key on keyboard, **THEN** the active scheme switches to `Keyboard&Mouse` within one frame.
- **GIVEN** the player has rebound `Parry` to a custom key and the game is restarted, **WHEN** the game loads, **THEN** the rebinding is preserved and the custom key fires the `Parry` action.
- **GIVEN** a saved rebinding references a removed action, **WHEN** the game loads, **THEN** the default binding is used and a warning is logged — no crash occurs.
- **GIVEN** the game is running at 60fps, **WHEN** the player presses `Parry`, **THEN** `WasPressedThisFrame()` returns true for exactly one frame then false. *(Flagged as suspicious — verify against Unity 6.4 New Input System frame polling behavior during implementation.)*

## Open Questions

- **`WasPressedThisFrame()` single-frame guarantee** — The acceptance criterion assumes this returns true for exactly one frame at 60fps. Verify against Unity 6.4 New Input System's actual frame-polling behavior during implementation. If the engine processes input events before or after the physics step, this assumption may not hold. *(Owner: programmer; resolve during implementation spike)*
- **`StanceRelease` binding** — Default gamepad and keyboard bindings are TBD. To be confirmed during Stance Meter System GDD design. *(Owner: designer; resolve when Stance Meter System GDD is authored)*
- **Jump binding conflict on gamepad** — South (A/Cross) is bound to `Jump` in Gameplay and `UIConfirm` in UI. Verify Unity's Action Map switching fully prevents cross-map input bleed. *(Owner: programmer; resolve during Input System implementation)*
