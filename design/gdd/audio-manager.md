# Audio Manager

> **Status**: Designed (pending /design-review)
> **Author**: User + Claude
> **Last Updated**: 2026-05-21
> **Implements Pillar**: Each Boss Is a World (distinct musical identity) / Well-Telegraphed Attacks (audio cues)

## Overview

The Audio Manager is the sole routing layer for all sound in *Parry Me*. It manages two audio channels through Unity's Audio Mixer — Music and SFX — and exposes volume controls for each to the Settings system. Music playback is per-boss: each boss has one or more tracks that the Audio Manager loads, plays on loop, and crossfades between on phase transitions. SFX playback is fire-and-forget: other systems request named sounds (parry crunch, attack telegraph, stance fill, counter release) and the Audio Manager handles routing, pooling, and volume. No other system touches the audio engine directly. For the player, this system is what makes each boss feel like a world of its own — the musical theme establishes tone before the first attack lands, and the SFX cues communicate game state without requiring a look at the UI.

## Player Fantasy

*Both direct and indirect — SFX is a felt reward; music is absorbed atmosphere.*

**Direct (SFX):** Every successful parry lands with a crunch. That sound is a reward signal — before the player consciously processes the stance meter filling, the audio has already told them they did it right. The counter release has its own payoff sound: louder, fuller, the sonic equivalent of the hit landing. SFX turns mechanical correctness into sensation.

**Indirect (music):** Each boss's music communicates who they are before the first attack. The player doesn't analyze it — they feel it. A measured, heavy theme sets a different emotional tone than a frantic one. The phase crossfade tells the player the fight has shifted before they fully register the new attack pattern. Music is the emotional layer beneath the mechanical layer; it makes the boss feel like a character, not a pattern set.

Together: sound confirms skill and establishes stakes. A player with audio off is playing a harder, flatter version of the same game.

## Detailed Design

### Core Rules

1. **Single audio gateway**: The Audio Manager is the sole gateway to Unity's audio engine. No other system references an `AudioSource`, `AudioClip`, or `AudioMixerGroup` directly. All audio passes through the Audio Manager.

2. **Two independent channels**: Music and SFX are separate mixer channels with independent volume controls. Adjusting music volume does not affect SFX and vice versa.

3. **Music is per-boss and per-phase**: Each boss has a defined set of phase tracks (one track per phase). On fight start, the Audio Manager loads the relevant track set. On phase transition, it crossfades to the next track.

4. **Phase crossfade**: When a boss transitions to a new phase, the Audio Manager performs a volume crossfade from the outgoing track to the incoming track. The crossfade runs concurrently with gameplay — it does not pause or interrupt the fight. Crossfade duration is configurable (default: 1.5 seconds).

5. **Music is silent outside fights**: Music plays only during an active boss encounter. On boss defeat, player death, or scene transition, the current track fades to silence over a short configurable duration (default: 0.5 seconds). No ambient music plays between encounters.

6. **SFX is fire-and-forget by named event**: Calling systems request SFX by a named event string (e.g., `"parry_success"`, `"telegraph_slash"`). The Audio Manager resolves which clip to play, routes it to the SFX channel, and plays it. The calling system does not hold a clip reference.

7. **Multiple SFX play simultaneously**: No hard cap on concurrent SFX. The Audio Manager does not interrupt an in-progress SFX to play a new one. Exception: if an event is flagged `exclusive`, it cancels any in-progress instance of the same event before replaying.

8. **Volume persisted via PlayerPrefs**: Volume values stored as linear floats (0.0–1.0) in PlayerPrefs. Read on startup, written immediately on change.

### States and Transitions

| State | Description | Entry | Exit |
|-------|-------------|-------|------|
| **Silent** | No music; SFX still functional | Startup; boss defeated; player died | `OnBossStarted` received |
| **Boss Music Active** | A phase track playing and looped | Fight start; crossfade completes | Phase transition; fight ends |
| **Crossfading** | Outgoing track fading out, incoming fading in | `OnPhaseTransition` received | Crossfade duration elapses |

**Transitions:**
- **Silent → Boss Music Active**: `OnBossStarted(bossId)` → load track set for `bossId`, begin looping Phase 1 track
- **Boss Music Active → Crossfading**: `OnPhaseTransition(newPhase)` → start crossfade to Phase N track
- **Crossfading → Boss Music Active**: Crossfade completes → outgoing track stopped, new track looping
- **Any → Silent**: `OnBossDefeated` or `OnPlayerDied` → fade out current track(s) over `MusicFadeOutDuration` (default: 0.5s)
- **Mid-crossfade + `OnPlayerDied`**: Both tracks immediately fade to silence

### Interactions with Other Systems

| System | Sends to Audio Manager | Audio Manager Action |
|--------|----------------------|---------------------|
| **Game Loop / Scene Manager** | `OnBossStarted(bossId)`, `OnBossDefeated`, `OnPlayerDied` | Loads / starts / stops boss music |
| **Boss State Machine** | `OnPhaseTransition(phaseIndex)` | Begins crossfade to next phase track |
| **Boss Attack Pattern System** | `PlaySFX("attack_cue_[name]")` | Plays named SFX on SFX channel |
| **Attack Telegraph System** | `PlaySFX("telegraph_[name]")` | Plays named SFX on SFX channel |
| **Parry Feedback System** | `PlaySFX("parry_success")`, `PlaySFX("parry_miss")`, `PlaySFX("counter_release")`, `PlaySFX("stance_fill_tick")` | Plays named SFX on SFX channel |
| **Settings System** | `SetMusicVolume(float)`, `SetSFXVolume(float)` | Converts to dB, applies to mixer, persists to PlayerPrefs |

**Interface Audio Manager exposes (pull):**
- `PlaySFX(string eventName)` — fire-and-forget SFX
- `SetMusicVolume(float linear)` / `SetSFXVolume(float linear)` — 0.0–1.0

**Interface Audio Manager consumes (push/events):**
- `OnBossStarted(bossId)`, `OnBossDefeated`, `OnPlayerDied` — from Game Loop
- `OnPhaseTransition(phaseIndex)` — from Boss State Machine

> **Provisional assumption**: Boss State Machine fires `OnPhaseTransition` that the Audio Manager subscribes to. This contract will be confirmed when Boss State Machine GDD is authored.

## Formulas

The Audio Manager has three mathematical formulas. All are applied internally — calling systems pass linear 0.0–1.0 values; the Audio Manager handles all dB conversion.

---

### Formula 1: Linear Volume to dB Conversion

The `volume_to_db` formula converts the player-facing linear volume value (0.0–1.0) to the dB value Unity's Audio Mixer requires.

```
volume_db = 20 × log₁₀(volume_linear)        [when volume_linear > 0]
volume_db = -80                                [when volume_linear = 0]
```

**Variables:**

| Variable | Symbol | Type | Range | Description |
|----------|--------|------|-------|-------------|
| Linear volume | `volume_linear` | float | 0.0–1.0 | Player-facing value from Settings slider |
| dB volume | `volume_db` | float | -80 to 0 | Applied to `AudioMixer.SetFloat()` |

**Output range:** -80 dB (silence) to 0 dB (full volume)

**Example:** Player sets music to 80% → `20 × log₁₀(0.8) = -1.94 dB`

**Edge case:** `volume_linear = 0` → log₁₀(0) = -∞. Clamp to -80 dB instead, which Unity treats as silence.

---

### Formula 2: Equal-Power Crossfade

The `crossfade_volume` formula drives the two-track crossfade during boss phase transitions. Equal-power (cosine/sine curve) is used instead of linear lerp — at the midpoint of a linear crossfade, both tracks are at 50%, causing a perceived volume dip. Equal-power keeps loudness perceptually constant throughout, which matters during active combat.

```
outgoing_volume = cos(t × π/2)
incoming_volume = sin(t × π/2)

where t = elapsed_time / crossfade_duration,  clamped to [0.0, 1.0]
```

**Variables:**

| Variable | Symbol | Type | Range | Description |
|----------|--------|------|-------|-------------|
| Normalized crossfade progress | `t` | float | 0.0–1.0 | 0 = transition start, 1 = transition end |
| Elapsed time | `elapsed_time` | float | 0.0–`crossfade_duration` | Seconds since crossfade began |
| Crossfade duration | `crossfade_duration` | float | 0.1–5.0 s | Tuning knob (default: 1.5 s) |
| Outgoing track volume | `outgoing_volume` | float | 0.0–1.0 | Linear; converted to dB before applying |
| Incoming track volume | `incoming_volume` | float | 0.0–1.0 | Linear; converted to dB before applying |

**Output range:** Both volumes stay in [0.0, 1.0]. At t=0: out=1.0, in=0.0. At t=0.5: out≈0.707, in≈0.707. At t=1.0: out=0.0, in=1.0. Sum of squares equals 1.0 throughout (constant power).

**Example:** At t=0.5 (halfway through a 1.5s crossfade at 0.75s elapsed): out = cos(0.25π) ≈ 0.707, in = sin(0.25π) ≈ 0.707.

---

### Formula 3: Music Fade-Out

The `fade_out_volume` formula drives the linear volume ramp when music stops on boss defeat or player death. Linear is used here (not equal-power) because we're fading to silence, not crossing to another track — a brief linear fade at 0.5s is perceptually acceptable.

```
fade_volume = 1 - t

where t = elapsed_time / fade_out_duration,  clamped to [0.0, 1.0]
```

**Variables:**

| Variable | Symbol | Type | Range | Description |
|----------|--------|------|-------|-------------|
| Normalized fade progress | `t` | float | 0.0–1.0 | 0 = fade start, 1 = full silence |
| Elapsed time | `elapsed_time` | float | 0.0–`fade_out_duration` | Seconds since fade began |
| Fade-out duration | `fade_out_duration` | float | 0.1–2.0 s | Tuning knob (default: 0.5 s) |
| Current track volume | `fade_volume` | float | 1.0–0.0 | Linear; converted to dB before applying |

**Output range:** 1.0 → 0.0 over the duration. At completion, set to exactly 0.0 and stop the AudioSource.

**Example:** At 0.25s into a 0.5s fade: t = 0.5, fade_volume = 0.5 → -6 dB.

## Edge Cases

- **If `OnPhaseTransition` fires while a crossfade is already in progress**: Cancel the in-progress crossfade immediately. Set the outgoing track's volume to 0 and stop it. Start a new crossfade from the mid-transition incoming track (at its current volume) to the newly requested track.

- **If `OnPlayerDied` or `OnBossDefeated` fires while a crossfade is in progress**: Abort the crossfade. Both tracks fade to silence simultaneously using `MusicFadeOutDuration`. Do not finish the phase crossfade first.

- **If `OnBossStarted` fires while music is already playing** (e.g., sequence error or rapid scene transition): Stop current music immediately without fading. Load and begin the new boss track set from Phase 1. Log a warning — this transition should not occur in normal flow.

- **If `PlaySFX` is called with an unknown event name**: Play nothing. Log a warning with the unknown event name. Do not throw an exception — a missing SFX is a content bug, not a fatal error.

- **If a boss audio track fails to load** (missing asset, corrupt file): Music channel remains silent. SFX continues to function. Log an error with the boss ID and track index. The fight proceeds without music rather than blocking.

- **If `crossfade_duration` is set to 0**: Treat as an instant hard-cut — set outgoing volume to 0, incoming to 1.0, stop outgoing AudioSource immediately. No coroutine is started.

- **If `volume_linear` is set above 1.0 or below 0.0 by a caller**: Clamp to [0.0, 1.0] before applying the dB conversion. Log a warning if the value was outside range.

- **If `PlayerPrefs` volume values are missing on first launch** (no saved data): Default to `MusicVolume = 1.0`, `SFXVolume = 1.0`. Write defaults to PlayerPrefs on startup so subsequent reads succeed.

- **If `SetMusicVolume(0.0)` is called while a crossfade is in progress**: Apply the volume change to the mixer group globally. Both crossfading tracks scale down together — the crossfade math still runs but both outputs are multiplied by the master music volume.

## Dependencies

### Upstream Dependencies (this system depends on)

**None.** The Audio Manager is a Foundation-layer system with zero upstream dependencies. It can be implemented and tested in isolation before any other system exists.

---

### Downstream Dependents (systems that depend on this one)

| System | Nature | What They Need From Audio Manager |
|--------|--------|----------------------------------|
| **Boss Attack Pattern System** | Hard | Calls `PlaySFX("attack_cue_[name]")` to accompany attack execution |
| **Attack Telegraph System** | Hard | Calls `PlaySFX("telegraph_[name]")` to play the audio component of each telegraph |
| **Parry Feedback System** | Hard | Calls `PlaySFX("parry_success")`, `PlaySFX("parry_miss")`, `PlaySFX("counter_release")`, `PlaySFX("stance_fill_tick")` |

---

### Event Sources (systems that send events the Audio Manager reacts to)

These systems are not formal dependencies in the systems index — they push events that the Audio Manager subscribes to, but the Audio Manager does not call back to them.

| System | Events Sent | Contract Status |
|--------|-------------|-----------------|
| **Game Loop / Scene Manager** | `OnBossStarted(bossId)`, `OnBossDefeated`, `OnPlayerDied` | Provisional — confirmed when Game Loop GDD is authored |
| **Boss State Machine** | `OnPhaseTransition(phaseIndex)` | Provisional — confirmed when Boss State Machine GDD is authored |
| **Settings System / Main Menu** | `SetMusicVolume(float)`, `SetSFXVolume(float)` | Provisional — confirmed when Main Menu & Settings GDD is authored |

> **Note for downstream GDD authors**: When authoring Boss Attack Pattern System, Attack Telegraph System, or Parry Feedback System GDDs, add Audio Manager to their Dependencies section as a hard upstream dependency.

## Tuning Knobs

| Knob | Default | Safe Range | Too Low | Too High |
|------|---------|------------|---------|----------|
| `CrossfadeDuration` | 1.5 s | 0.1–5.0 s | Below 0.3s feels abrupt — the phase shift isn't felt | Above 3.0s the new phase's music is delayed too long during combat |
| `MusicFadeOutDuration` | 0.5 s | 0.1–2.0 s | Below 0.2s feels like a hard cut on death | Above 1.5s the music lingers awkwardly after death before the retry |
| `DefaultMusicVolume` | 1.0 | 0.0–1.0 | — | Hard cap is 1.0; no headroom above this |
| `DefaultSFXVolume` | 1.0 | 0.0–1.0 | — | Hard cap is 1.0; no headroom above this |

**Notes:**
- `CrossfadeDuration` can be set per-boss or globally. If a boss's phase transition is designed to feel sudden, use 0.3–0.5s. If it's designed to feel like a gradual escalation, use 1.5–2.5s.
- `MusicFadeOutDuration` affects death feel as much as audio design. A very fast fade (0.1–0.2s) sharpens the death moment; a slower fade (0.8–1.0s) creates lingering tension. Should be tuned alongside the death animation and respawn timing.
- Default volumes set the first-launch experience. Both default to 1.0 (max); players adjust down from there. Do not default below 0.8 — players expect games to launch at near-full volume.

## Visual/Audio Requirements

[To be designed]

## UI Requirements

[To be designed]

## Acceptance Criteria

**Volume System**

- **GIVEN** the game launches for the first time with no PlayerPrefs data, **WHEN** audio initializes, **THEN** music and SFX channels default to 1.0 (0 dB) and those defaults are written to PlayerPrefs.
- **GIVEN** a player sets music volume to 0.8 in Settings, **WHEN** the game is closed and reopened, **THEN** music volume initializes to 0.8 without the player re-entering Settings.
- **GIVEN** `volume_linear = 0.0` is passed to `SetMusicVolume`, **WHEN** the dB conversion runs, **THEN** the Audio Mixer receives exactly -80 dB (not -∞ or NaN) and the music channel is silent.
- **GIVEN** `volume_linear = 1.0` is passed to `SetMusicVolume`, **WHEN** the dB conversion runs, **THEN** the Audio Mixer receives 0 dB.

**Music Playback**

- **GIVEN** no boss fight is active (main menu, modifier card screen, death screen), **WHEN** those scenes are running, **THEN** no music is playing and the music AudioSource is stopped.
- **GIVEN** `OnBossStarted("boss_01")` fires, **WHEN** the Audio Manager receives it, **THEN** the Phase 1 track for `boss_01` begins playing and looping within 1 frame (no audible delay).

**Phase Crossfade**

- **GIVEN** a boss fight is active in Phase 1, **WHEN** `OnPhaseTransition(2)` fires, **THEN** an equal-power crossfade begins and completes within `CrossfadeDuration` ± 0.1 seconds.
- **GIVEN** a crossfade is running, **WHEN** measured at the exact midpoint (t = 0.5), **THEN** the outgoing track volume ≈ 0.707 and the incoming track volume ≈ 0.707 (±0.05).
- **GIVEN** a crossfade is running, **WHEN** a second `OnPhaseTransition` fires before it completes, **THEN** the first crossfade aborts, the in-progress incoming track becomes the new outgoing, and a new crossfade starts immediately.

**Music Fade-Out**

- **GIVEN** a boss fight is active, **WHEN** `OnPlayerDied` fires, **THEN** music fades to silence over `MusicFadeOutDuration` seconds and the AudioSource is stopped at the end (volume does not stay at near-zero but non-zero).
- **GIVEN** a crossfade is in progress, **WHEN** `OnPlayerDied` fires, **THEN** both tracks fade to silence simultaneously; neither continues after `MusicFadeOutDuration`.

**SFX**

- **GIVEN** a fight is active, **WHEN** `PlaySFX("parry_success")` is called, **THEN** the parry success audio clip plays within 1 frame on the SFX channel.
- **GIVEN** `PlaySFX` is called with an unknown event name (e.g., `"nonexistent_sound"`), **WHEN** no clip is registered for that name, **THEN** nothing plays, a warning is logged to the console, and no exception is thrown.
- **GIVEN** three SFX events fire in the same frame, **WHEN** the Audio Manager processes them, **THEN** all three clips play simultaneously (no cancellation unless they are marked `exclusive`).

## Open Questions

[To be designed]
