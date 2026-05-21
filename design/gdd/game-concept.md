# Game Concept: Parry Me

*Created: 2026-05-20*
*Status: Draft*

---

## Elevator Pitch

> A sidescrolling boss rush where every fight is a rhythmic parry duel — read the beat, time the counter, build your stance, and unleash when the moment is right. Die, learn the pattern, come back sharper.

---

## Core Identity

| Aspect | Detail |
| ---- | ---- |
| **Genre** | Action / Boss Rush / Roguelite |
| **Platform** | PC (Steam / itch.io) |
| **Target Audience** | Hardcore action game players who love precision combat and mastery loops |
| **Player Count** | Single-player |
| **Session Length** | 30–90 minutes per run |
| **Monetization** | Premium (one-time purchase) |
| **Estimated Scope** | Medium (4–6 months, solo developer) |
| **Comparable Titles** | Nine Sols, Dead Cells, Sekiro: Shadows Die Twice |

---

## Core Fantasy

You are the warrior who earns every victory through understanding. A boss that seemed impossible — chaotic, overwhelming, unfair — reveals itself over time as a perfectly readable rhythm. You don't outlevel it. You don't grind until you outstat it. You *listen* to it. You learn its beat. And on the run where it finally clicks, you parry every hit in the chain, your stance meter fills, and you release everything at the moment of perfect pressure.

That is the fantasy: not power, but *comprehension*. The surgeon feeling — when a 10-hit combo becomes a rhythm you execute like muscle memory.

---

## Unique Hook

Like Sekiro *AND ALSO* a roguelite boss gauntlet with a stance-builder system — every parry you land fills a meter that unlocks your most powerful counters, and each run's modifier cards change *how* you express that power. You're not building a character; you're building an understanding of a fight.

---

## Visual Identity Anchor

**Direction**: Dark Pixel Duelists

**One-line visual rule**: Every visual element serves combat readability — backgrounds are atmospheric but never distracting; bosses are the visual centerpiece.

**Supporting visual principles**:

1. **Silhouette identity**: Each boss has a unique silhouette and signature accent color — recognizable at a glance.
   *Design test*: Can a player identify a boss from their silhouette alone, without color or detail?

2. **Telegraph clarity**: Attack animations are visually distinct from idle and ambient animations in a single frame.
   *Design test*: Remove all audio — is the incoming attack still readable from animation alone?

3. **Peripheral UI**: The stance meter uses a warm accent color and prominent placement, readable without looking away from the boss.
   *Design test*: Can a player track their stance level using only peripheral vision during an active fight?

**Color philosophy**: Dark neutral backgrounds (near-black with color temperature per boss arena), high-saturation accent colors per boss (one signature color each), warm UI accent for stance and parry feedback. Backgrounds recede; bosses demand attention.

---

## Player Experience Analysis (MDA Framework)

### Target Aesthetics (What the player FEELS)

| Aesthetic | Priority | How We Deliver It |
| ---- | ---- | ---- |
| **Sensation** (sensory pleasure) | 2 | Audio crunch of a perfect parry, visual flash of stance release, pixel art boss animations |
| **Fantasy** (make-believe, role-playing) | 4 | The powerful duelist who reads enemies like music |
| **Narrative** (drama, story arc) | N/A | No story-delivery system (see anti-pillars) |
| **Challenge** (obstacle course, mastery) | 1 | Parry windows, stance timing, boss pattern mastery |
| **Fellowship** (social connection) | N/A | Single-player, no co-op or social systems |
| **Discovery** (exploration, secrets) | 3 | Decoding boss rhythmic attack language; modifier synergies |
| **Expression** (self-expression, creativity) | 5 | Modifier card selection shapes playstyle per run |
| **Submission** (relaxation, comfort zone) | N/A | Deliberately excluded — this game demands focus |

### Key Dynamics (Emergent player behaviors)

- Players will mentally count and name boss attack sequences ("that's the triple-beat into a sweep")
- Players will experiment with stance release timing — early for safety, late for maximum damage
- Players will discuss boss patterns and modifier combos in community spaces
- Players will pursue no-hit runs and challenge-modifier combinations after clearing the base game
- Players will develop audio shortcuts — listening for the attack beat rather than watching animations

### Core Mechanics (Systems we build)

1. **Rhythmic parry system** — timed parries that sync with boss attack beats, with audio-visual confirmation and a grace window calibrated for challenge without unfairness
2. **Stance meter and release** — successful parries fill a stance meter; when full (or at chosen threshold), player triggers a powerful counter ability with meaningful impact
3. **Roguelite modifier cards** — 3 modifier options offered between boss encounters; modifiers alter parry feel, stance behavior, or counter type — not raw stats
4. **Boss phase escalation** — each boss has 2–3 phases with distinct rhythmic patterns and a visual/audio shift on phase transition

---


## Player Motivation Profile
### Primary Psychological Needs Served

| Need | How This Game Satisfies It | Strength |
| ---- | ---- | ---- |
| **Autonomy** (freedom, meaningful choice) | Modifier card selection between bosses; stance release timing is a micro-decision every fight | Supporting |
| **Competence** (mastery, skill growth) | Every run teaches something concrete; failure is instructive not random; no-hit runs reward expert play | Core |
| **Relatedness** (connection, belonging) | Bosses have distinct identities that players invest in even without narrative dialogue | Minimal |

### Player Type Appeal (Bartle Taxonomy)

- [x] **Achievers** — Clearing the gauntlet, pursuing clean runs, unlocking harder modifier combinations
- [x] **Explorers** — Decoding boss rhythm language, discovering modifier synergies, finding optimal stance release windows
- [ ] **Socializers** — Not a social game; minimal co-op or community hooks built in
- [x] **Competitors** — Speedrun potential, no-hit run prestige, community challenge comparisons

### Flow State Design

- **Onboarding curve**: The first boss is a tutorial through design — fewer attack types, generous telegraph windows, forgiving parry timing. Players learn the system by playing, not reading.
- **Difficulty scaling**: Each boss introduces new rhythmic complexity. Modifier cards let skilled players self-handicap (or self-buff) for replayability.
- **Feedback clarity**: Stance meter fills visibly with each parry; missed parries break the audio rhythm (audible wrongness); successful chains produce escalating sounds and visual effects.
- **Recovery from failure**: Instant death → immediate retry. No menus, no loading screens between death and next attempt. Death costs nothing but time.

---

## Core Loop

### Moment-to-Moment (30 seconds)
Boss telegraphs an attack via animation and audio beat cue → player parries at the rhythm → stance meter fills → player manages when to trigger the counter ability (at full meter for max impact, or early for safety) → boss responds, pattern escalates, repeat.

### Short-Term (5–15 minutes)
One boss encounter. The boss has 2–3 phases; each phase introduces a new rhythmic pattern or variation on an existing one. Death sends the player back to the start of the encounter with new pattern knowledge. "One more try" psychology is strong because each death reveals exactly what to do differently.

### Session-Level (30–90 minutes)
One run: attempt to clear 3–4 bosses in sequence. After each boss cleared, select one of three modifier cards that changes the next encounter's feel. Natural stopping points: after each boss, after a run ends. The mental hook between sessions: "I know boss 3's second phase now — I just need to not fumble the stance release."

### Long-Term Progression
Growth is knowledge, not stats. No character levels, no permanent upgrades. The player becomes stronger by internalizing boss patterns across runs. Long-term goal: clear all bosses in one clean run, then tackle harder modifier combinations. The game is "complete" when the core loop is mastered — not when content is exhausted.

### Retention Hooks
- **Curiosity**: What does the next boss's rhythm sound like? What modifiers haven't been tried?
- **Investment**: The skill the player has built — "I can now parry phase 2 clean"
- **Social**: Minimal by design; community discussion of patterns is organic
- **Mastery**: No-hit runs, challenge modifier combinations, personal best times

---

## Game Pillars

### Pillar 1: Power Earned, Not Given
The player becomes stronger through skill and knowledge, not stat grinding. Roguelite modifiers add variety and expression, not power creep. A skilled player with no modifiers beats an unskilled player with every modifier.

*Design test*: Does this modifier reward knowing what you're doing, or does it bail out bad play? If it bails, it's too strong.

### Pillar 2: Each Boss Is a World
Every boss has a distinct identity — visual language, musical theme, emotional tone, and rhythmic personality. Fighting boss 2 should feel completely different from fighting boss 1, not just "more HP and faster."

*Design test*: If we described this boss to someone who'd never seen the game, would they immediately picture it? If not, it needs more identity.

### Pillar 3: Well-Telegraphed Attacks
Every enemy attack must be readable before it lands. Clear telegraphing through animation, audio, visual effects, or other cues — if the player couldn't see it coming, the design failed, not the player.

*Design test*: Can the player identify the attack type, approximate timing, and correct response before damage hits? If any of those are unclear, we improve the telegraph — we don't just reduce the damage.

### Anti-Pillars (What This Game Is NOT)

- **NOT an RPG**: No stat screens, no equipment slots, no level-up menus. An RPG layer would undermine Pillar 1 and bloat scope for a first game.
- **NOT a platformer**: Movement exists to reposition for combat, not as a challenge in itself. No precision jump puzzles — that's a different game.
- **NOT a story-delivery system**: Lore can exist in the world, but the game doesn't stop to tell it. No cutscene dumps, no reading walls of text. Story lives in combat and environment.
- **NOT a grind**: If players need 20 runs just to unlock tools to succeed, the design failed. Every run should be beatable in theory with skill alone.

---

## Inspiration and References

| Reference | What We Take From It | What We Do Differently | Why It Matters |
| ---- | ---- | ---- | ---- |
| Nine Sols | Parry-centric 2D combat as the primary design language; emotional weight in boss design | Roguelite structure instead of linear; rhythm-driven parry instead of reaction-window only | Proves parry-focused 2D action can be a core mechanic with mainstream appeal |
| Dead Cells | Boss rush roguelite loop; between-run modifier selection; instant respawn and low death friction | Stance builder adds strategic depth to combat; parry is the only real tool, not one of many | Proves boss rush roguelite works commercially and that low-friction death respects player time |
| Sekiro: Shadows Die Twice | Parry as the core verb; posture/stance system that breaks on sustained pressure; "deflect to win" philosophy | 2D perspective; musical/rhythmic audio design instead of pure visual telegraphs; shorter run structure | Proves parry mastery is a market-viable primary mechanic with a massive audience |
| Slay the Spire | Strategic modifier/build selection between encounters; high skill ceiling that rewards game knowledge over raw reaction | Real-time action not turn-based; fewer but deeper encounters | Proves players love making meaningful choices between challenge rooms |
| Clair Obscur: Expedition 33 | Parry and dodge as active defense that rewards engagement; bosses as spectacular set-piece events | 2D sidescroller not 3D; rhythmic parry system not reaction-based; minimal narrative dependency | Proves parry/dodge as active defense feels fresh and is commercially viable in 2025 |

**Non-game inspirations**: Martial arts choreography (the duet quality of a sparring match — two people reading each other's rhythms); jazz improvisation (building on a structure, then departing from it); percussion music (attack patterns as rhythmic compositions the player learns to play along with).

---

## Target Player Profile

| Attribute | Detail |
| ---- | ---- |
| **Age range** | 18–30 |
| **Gaming experience** | Mid-core to hardcore |
| **Time availability** | 30–90 minute sessions; willing to replay encounters many times |
| **Platform preference** | PC (Steam) |
| **Current games they play** | Sekiro, Nine Sols, Hades, Dead Cells, Clair Obscur: Expedition 33 |
| **What they're looking for** | A parry-focused boss rush that rewards genuine skill and pattern mastery — not luck or grinding |
| **What would turn them away** | Cheap deaths with unclear telegraphs; grinding for power; excessive cutscenes interrupting flow; random elements that feel unfair |

---

## Technical Considerations

| Consideration | Assessment |
| ---- | ---- |
| **Engine** | Unity (C#) — chosen by developer familiarity; strong 2D toolset, extensive action game community resources |
| **Key Technical Challenges** | Parry timing feel (hitbox windows, input buffering, perceived fairness); rhythmic attack timing synchronized with audio beats; phase transition polish |
| **Art Style** | Pixel art 2D — realistic for a solo first game; high-contrast per-boss identity achievable with Aseprite |
| **Art Pipeline Complexity** | Medium — custom 2D pixel art per boss with animated attack sequences; background per arena; UI elements |
| **Audio Needs** | Music-heavy / Adaptive — boss music is integral to rhythm design; each boss needs a distinct musical theme that encodes attack timing |
| **Networking** | None |
| **Content Volume** | 3–4 bosses, 12–15 modifier cards, ~2–5 hours of gameplay per playthrough for a learning player; 15–20 min for a skilled player |
| **Procedural Systems** | Modifier card selection (random draw from pool) — no procedural generation of arenas or boss patterns |

---

## Risks and Open Questions

### Design Risks
- Parry window calibration: too tight = feels unfair and discourages new players; too loose = trivial and unrewarding. Requires extensive playtesting with fresh eyes.
- Rhythmic attack design depends on synchronized audio — if music composition and attack timing aren't designed together, the rhythm pillar fails.
- Without narrative hooks, long-term retention depends entirely on modifier variety and player-set challenges. Small content pool may limit replayability for hardcore players.

### Technical Risks
- Input buffering and frame-perfect parry windows in Unity 2D — "game feel" for parry is notoriously hard to tune and subjective.
- Audio synchronization: attack telegraphs must align with musical beats, which constrains boss design to musical time signatures.
- Stance meter UX — the meter must be readable without requiring a look away from the boss during active combat.

### Market Risks
- Boss rush genre has strong competition (Hades, Dead Cells, Nine Sols) — differentiation must be felt in the first 10 minutes.
- Parry-only combat (no dodge, no block) may feel restrictive to players expecting full action game freedom.
- Small content scope may receive criticism from players expecting a full game at paid price — price and framing matter.

### Scope Risks
- First-game time estimation gap: add 50% to all estimates. Six months can easily become nine.
- Pixel art per boss (multiple phases, attack animations) is more labor-intensive than it appears. A single boss may require 30–50 unique animation frames.
- Audio production (unique music per boss with encoded attack timing) requires either collaboration or significant solo audio work.

### Open Questions
- **Is the rhythmic parry system fun in isolation?** → Answered by MVP prototype: one boss, full system, playtest with 3–5 people.
- **What parry window (in frames) feels satisfying without feeling arbitrary?** → Prototype tuning with frame data tracking.
- **Can pixel art convey clear attack telegraphs at a sidescroller scale?** → First boss art pass will answer this.
- **Is 3 bosses enough for a paid release, or does the game need 4–5?** → Player feedback after MVP playtest.

---

## MVP Definition

**Core hypothesis**: Players find the rhythmic parry + stance meter system engaging for 20+ minutes with a single boss, and death feels instructive rather than frustrating.

**Required for MVP**:
1. One complete boss with 2 phases, distinct rhythmic attack patterns, and audio-synchronized telegraphs
2. Working parry → stance meter → counter ability system with satisfying feedback
3. Three modifier cards that demonstrably change how the fight feels
4. Instant death → respawn loop with zero friction

**Explicitly NOT in MVP**:
- Additional bosses (validate the system first)
- Main menu, settings, or UI polish
- Modifier card variety beyond 3
- Sound design beyond the boss's audio
- Lore or environmental storytelling

### Scope Tiers

| Tier | Content | Features | Timeline |
| ---- | ---- | ---- | ---- |
| **MVP** | 1 boss | Parry + stance + 3 modifiers, instant respawn | 6–8 weeks |
| **Vertical Slice** | 2 bosses | Full combat system, modifier selection screen, basic UI | 10–12 weeks |
| **Alpha** | 3–4 bosses (placeholder art OK) | All features implemented, rough polish | 4 months |
| **Full Vision** | 3–4 bosses (polished pixel art) | All features polished, full audio, menus, itch.io/Steam release | 4–6 months |

---

## Next Steps

- [ ] Run `/setup-engine` to configure Unity in CLAUDE.md and populate technical preferences
- [ ] Run `/art-bible` to develop visual identity before writing any GDDs — required before Technical Setup gate
- [ ] Run `/prototype parry-stance-system` to validate the core loop is fun before investing in full design
- [ ] If prototype PROCEEDS: Run `/map-systems` to decompose concept into individual systems
- [ ] Author per-system GDDs with `/design-system` using prototype learnings
- [ ] Run `/create-architecture` to produce the master architecture blueprint
- [ ] Run `/architecture-review` to bootstrap TR registry
- [ ] Run `/gate-check` before committing to production sprints
