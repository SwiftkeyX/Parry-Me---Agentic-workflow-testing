# Systems Index: Parry Me

> **Status**: Draft
> **Created**: 2026-05-21
> **Last Updated**: 2026-05-21
> **Source Concept**: design/gdd/game-concept.md

---

## Overview

Parry Me is a sidescrolling boss rush built around a single core verb: the parry. The mechanical scope is deliberately narrow — no inventory, no stat progression, no open world. Every system either supports the moment-to-moment parry loop (read attack → time parry → fill stance → release counter) or the session-level roguelite layer (modifier cards between bosses). Systems are concentrated around combat depth, not breadth. The game's three pillars — Power Earned Not Given, Each Boss Is a World, and Well-Telegraphed Attacks — constrain every design decision in this index.

---

## Systems Enumeration

| # | System Name | Category | Priority | Status | Design Doc | Depends On |
|---|-------------|----------|----------|--------|------------|------------|
| 1 | Input System | Core | MVP | Designed | design/gdd/input-system.md | — |
| 2 | Audio Manager | Audio | MVP | Designed | design/gdd/audio-manager.md | — |
| 3 | Game Loop / Scene Manager | Core | MVP | Not Started | — | — |
| 4 | Player Health & Death System | Core | MVP | Not Started | — | — |
| 5 | Boss Health System | Core | MVP | Not Started | — | — |
| 6 | Player Controller | Core | MVP | Not Started | — | Input System |
| 7 | Hit Detection | Core | MVP | Not Started | — | Player Controller |
| 8 | Boss State Machine | Core | MVP | Not Started | — | Boss Health System, Game Loop / Scene Manager |
| 9 | Boss Attack Pattern System | Gameplay | MVP | Not Started | — | Boss State Machine, Audio Manager |
| 10 | Attack Telegraph System | Gameplay | MVP | Not Started | — | Boss Attack Pattern System, Audio Manager |
| 11 | Rhythmic Parry System | Gameplay | MVP | Not Started | — | Input System, Hit Detection |
| 12 | Stance Meter System | Gameplay | MVP | Not Started | — | Rhythmic Parry System |
| 13 | Counter Ability System | Gameplay | MVP | Not Started | — | Stance Meter System, Boss Health System |
| 14 | Run State Manager | Progression | Vertical Slice | Not Started | — | Game Loop / Scene Manager |
| 15 | Modifier Card System | Progression | Vertical Slice | Not Started | — | Run State Manager |
| 16 | Parry Feedback System | UI | MVP | Not Started | — | Rhythmic Parry System, Audio Manager |
| 17 | Stance Meter UI | UI | MVP | Not Started | — | Stance Meter System |
| 18 | Boss Health UI | UI | MVP | Not Started | — | Boss Health System, Boss State Machine |
| 19 | Player Health UI | UI | MVP | Not Started | — | Player Health & Death System |
| 20 | HUD System | UI | MVP | Not Started | — | Parry Feedback System, Stance Meter UI, Boss Health UI, Player Health UI |
| 21 | Modifier Card Selection Screen | UI | Vertical Slice | Not Started | — | Modifier Card System |
| 22 | Main Menu & Settings | UI | Polish | Not Started | — | Game Loop / Scene Manager |

---

## Categories

| Category | Description | Systems in This Game |
|----------|-------------|---------------------|
| **Core** | Foundation systems everything depends on | Input, Audio Manager, Game Loop, Player Controller, Hit Detection, Boss State Machine, Player Health, Boss Health |
| **Gameplay** | The systems that make the game fun | Boss Attack Pattern, Attack Telegraph, Rhythmic Parry, Stance Meter, Counter Ability |
| **Progression** | Session-level meta layer | Run State Manager, Modifier Card System |
| **UI** | Player-facing information and interaction | All feedback, meter, health, HUD, and menu systems |
| **Audio** | Sound and music | Audio Manager |

---

## Priority Tiers

| Tier | Definition | Target | Systems |
|------|------------|--------|---------|
| **MVP** | Required for the core parry loop to function with one boss | First playable | 16 systems |
| **Vertical Slice** | Required for the roguelite layer — 2 bosses, modifier selection | Demo-ready build | 3 systems |
| **Polish** | Launch-required but not needed to validate fun | Release | 1 system |

---

## Dependency Map

### Foundation Layer (no dependencies)

1. **Input System** — raw hardware input; every player action reads from here
2. **Audio Manager** — SFX and music playback; all audio calls route through here
3. **Game Loop / Scene Manager** — controls run flow and scene transitions; owns the instant death-retry loop
4. **Player Health & Death System** — tracks player HP and death state; receives damage events from Hit Detection
5. **Boss Health System** — tracks boss HP across phases; fires phase-threshold events that Boss State Machine listens to

### Core Layer (depends on Foundation)

1. **Player Controller** — depends on: Input System
2. **Boss State Machine** — depends on: Boss Health System, Game Loop / Scene Manager
3. **Hit Detection** — depends on: Player Controller
4. **Boss Attack Pattern System** — depends on: Boss State Machine, Audio Manager
5. **Attack Telegraph System** — depends on: Boss Attack Pattern System, Audio Manager
6. **Rhythmic Parry System** — depends on: Input System, Hit Detection
7. **Stance Meter System** — depends on: Rhythmic Parry System

### Feature Layer (depends on Core)

1. **Counter Ability System** — depends on: Stance Meter System, Boss Health System
2. **Run State Manager** — depends on: Game Loop / Scene Manager
3. **Modifier Card System** — depends on: Run State Manager; modifies Rhythmic Parry System, Stance Meter System, Counter Ability System at runtime

### Presentation Layer (depends on Features)

1. **Parry Feedback System** — depends on: Rhythmic Parry System, Audio Manager
2. **Stance Meter UI** — depends on: Stance Meter System
3. **Boss Health UI** — depends on: Boss Health System, Boss State Machine
4. **Player Health UI** — depends on: Player Health & Death System
5. **HUD System** — depends on: Parry Feedback System, Stance Meter UI, Boss Health UI, Player Health UI
6. **Modifier Card Selection Screen** — depends on: Modifier Card System

### Polish Layer

1. **Main Menu & Settings** — depends on: Game Loop / Scene Manager

---

## Recommended Design Order

Foundation systems first, then Core, then Feature, then Presentation. Independent systems at the same layer can be designed in parallel. Design order follows dependency layer first, priority tier second.

| Order | System | Priority | Layer | Est. Effort |
|-------|--------|----------|-------|-------------|
| 1 | Input System | MVP | Foundation | S |
| 2 | Audio Manager | MVP | Foundation | S |
| 3 | Game Loop / Scene Manager | MVP | Foundation | S |
| 4 | Player Health & Death System | MVP | Foundation | S |
| 5 | Boss Health System | MVP | Foundation | S |
| 6 | Player Controller | MVP | Core | M |
| 7 | Boss State Machine | MVP | Core | M |
| 8 | Hit Detection | MVP | Core | S |
| 9 | Boss Attack Pattern System | MVP | Core | L |
| 10 | Attack Telegraph System | MVP | Core | M |
| 11 | Rhythmic Parry System | MVP | Core | L |
| 12 | Stance Meter System | MVP | Core | M |
| 13 | Counter Ability System | MVP | Feature | M |
| 14 | Parry Feedback System | MVP | Presentation | M |
| 15 | Stance Meter UI | MVP | Presentation | S |
| 16 | Boss Health UI | MVP | Presentation | S |
| 17 | Player Health UI | MVP | Presentation | S |
| 18 | HUD System | MVP | Presentation | M |
| 19 | Run State Manager | Vertical Slice | Feature | S |
| 20 | Modifier Card System | Vertical Slice | Feature | L |
| 21 | Modifier Card Selection Screen | Vertical Slice | Presentation | M |
| 22 | Main Menu & Settings | Polish | Polish | M |

*Effort: S = 1 session, M = 2–3 sessions, L = 4+ sessions.*

---

## Circular Dependencies

None found.

---

## High-Risk Systems

| System | Risk Type | Risk Description | Mitigation |
|--------|-----------|-----------------|------------|
| Rhythmic Parry System | Design | Parry window size is the core feel variable — too tight = unfair, too loose = trivial. Wrong tuning invalidates everything downstream. | Instrument frame data from day one; plan a dedicated tuning pass with external playtesters before committing to final window values |
| Hit Detection | Technical | Unity 2D hitbox/hurtbox precision must feel exact without feeling punishing — requires correct physics layer setup and consistent frame timing | Spike this early; use FixedUpdate-based detection, not Update; validate frame timing in isolation before connecting to parry logic |
| Parry Feedback System | Design | The crunch, flash, and hit-freeze are what make parrying feel rewarding. Under-investing here makes the core verb feel hollow even if the logic is correct. | Treat as equal-priority to parry logic in the MVP sprint; assign dedicated polish time |
| Boss Attack Pattern System | Design | Attacks must feel readable and rhythmic without being music-synced. Bad pattern design breaks both Pillar 2 and Pillar 3 simultaneously. | Design boss patterns on paper first (attack sequence charts) before implementation; validate readability with blind playtesters |
| Modifier Card System | Scope | Card interactions multiply the QA surface — a card that modifies multiple systems creates combinatorial edge cases. | Hard cap: each card modifies exactly one system; 3 card types for MVP, 12–15 for full vision |

---

## Progress Tracker

| Metric | Count |
|--------|-------|
| Total systems identified | 22 |
| Design docs started | 2 |
| Design docs reviewed | 0 |
| Design docs approved | 0 |
| MVP systems designed | 2 / 16 |
| Vertical Slice systems designed | 0 / 3 |
| Polish systems designed | 0 / 1 |

---

## Next Steps

- [ ] Run `/design-system input-system` — first in design order
- [ ] Run `/design-system` for each MVP Foundation system (orders 1–5 can be done in parallel)
- [ ] Run `/design-review design/gdd/[system].md` after each GDD is authored
- [ ] Run `/gate-check systems-design` when all MVP GDDs are complete
- [ ] Run `/vertical-slice` to validate the full loop before committing to Production sprints
