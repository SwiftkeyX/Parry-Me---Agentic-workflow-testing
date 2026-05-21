# Art Bible: Parry Me

*Created: 2026-05-21*
*Status: Complete*
*Completed: 2026-05-21*
*Review mode: Lean (AD-ART-BIBLE gate skipped)*

---

## 1. Visual Identity Statement

**Direction:** Dark Pixel Duelists

**One-Line Visual Rule**
> Every pixel earns its place by serving combat readability.

### Principle 1 — Silhouette Sovereignty
*(anchors Pillar 2: Each Boss Is a World)*

Each boss is defined by a unique silhouette shape and a single signature accent hue. No two bosses share either. All decoration, texture, and detail is secondary to this pair. Background palette must recede from — never compete with — the boss silhouette.

**Design test:** When two design options conflict, choose the one that maximizes silhouette distinctiveness from all other bosses. Any option that makes two bosses more visually similar is wrong.

### Principle 2 — One Frame, One Read
*(anchors Pillar 3: Well-Telegraphed Attacks)*

Every attack state must be distinguishable from every non-attack state (idle, recovery, ambient movement) in a single still frame, without audio. Animation windup is layered on top of this requirement — not a substitute for it.

**Design test:** When an attack animation frame could be mistaken for idle or another state, redesign until unambiguous. Ambiguity is a visual bug, not an aesthetic trade-off.

### Principle 3 — Earned Legibility
*(anchors Pillar 1: Power Earned, Not Given)*

Feedback for correct player action — parry confirmation, stance meter fill, counter release — must be immediately readable at the moment of execution, without requiring the player to look away from the boss. Unclear success feedback is the same failure category as an unclear attack telegraph.

**Design test:** When a parry flash or stance fill is visually ambiguous during active combat, simplify or reposition until correct execution produces an unmistakable visible signal.

---

## 2. Mood & Atmosphere

### Foundational Atmospheric Grammar

All states share this baseline:
- **Low-luminance by default.** Pure black (#000000) reserved for deep shadow cores only. Default shadow value: deep, slightly chromatic near-black (value 5–12/100, color bias set per boss arena).
- Pixel art atmospheric effects (fog, dust, parallax haze) rendered as **sparse, low-alpha dot-scatter** — never gradient blurs or soft edges.
- **Chroma contrast** between boss accent color and background must never fall below 60 HSV saturation points. If they converge, the background loses its hue first.

### State Reference Table

| State | Mood Target | Color Temp | Contrast | Energy |
|---|---|---|---|---|
| Active Combat | Pressured focus — eye of the storm | Cool-neutral | HIGH | Measured-frenetic |
| Phase Transition | Dread-tinged awe — the boss becomes more itself | Boss accent surge | EXTREME spike | Ceremonial-violent |
| Victory | Earned quiet — the exhale after the held breath | Warm-neutral | MID-LOW | Contemplative |
| Death | Clinical interruption — a data point, not a verdict | Desaturation flash → reset | Flash then reset | Zero (cut) |
| Modifier Selection | Strategic deliberation — pressure valve released | Warm-neutral | LOW-MID | Contemplative |
| Main Menu | Anticipatory stillness — before the first move | Cool-dark | LOW building | Ceremonial |

### State 1 — Active Combat

**Mood:** Pressured focus. Not panic — the silence inside fast motion. The eye of the storm.

**Lighting:** Cool-neutral (5500–6500K equivalent). HIGH contrast — shadows at value 6–10; boss lit to value 70–85; background elements capped at value 40. No fog. Particle effects sharp-edged.

**Adjectives:** razor-edged, still-tensed, unforgiving, mid-breath, surgical

**Constraint:** Background elements must not exceed 25% screen luminance. Boss silhouette is always the brightest non-UI element in the frame.

### State 2 — Phase Transition

**Mood:** Dread-tinged awe. The boss has become more itself. Climax beat within combat — spectacle and threat simultaneously.

**Lighting:** Boss's signature accent hue surges to become the dominant light source for 1.5–3 seconds. EXTREME contrast spike to near-white at boss core, then resolves back to Active Combat levels. Brief dark contraction follows the burst.

**Adjectives:** incandescent, pressurizing, irreversible, rupturing, eclipse-moment

**Constraint:** Transition must fully resolve within 2.5 seconds. Combat readability must be fully restored before new attack patterns begin.

### State 3 — Victory

**Mood:** Earned quiet. Relief, not euphoria. The player has comprehended something — this is the exhale.

**Lighting:** Warm-neutral shift (3800–4500K). MID-LOW contrast — shadow values lift to value 15–20. Subtle amber-gold wash at low intensity. Dust particles drift slowly downward.

**Adjectives:** settling-dust, aftermath-still, amber-breathed, softening, weight-released

**Constraint:** No sharp edges in victory lighting. Particle motion direction: downward drift only. No explosive upward bursts.

### State 4 — Death

**Mood:** Clinical interruption. A data point, not a verdict. One frame in the fight, the next: reset.

**Lighting:** 1–3 frame desaturation flash (near-monochrome), then immediate cut back to Active Combat baseline. No lingering death screen.

**Adjectives:** severed, blink-quick, neutral, reset, unsentimentalized

**Constraint:** Death-to-respawn transition completes within 12 frames (0.2s at 60fps). No death animation longer than 8 frames. Zero screen-hold black frames.

### State 5 — Modifier Selection

**Mood:** Strategic deliberation. Alert but decompressed. Space to think.

**Lighting:** Warm-neutral (4200–4800K). LOW-MID contrast — gentle even ambient fill, soft shadows. Interior-feeling. Slow dust motes.

**Adjectives:** candlelit-adjacent, hushed, considered, between-worlds, interior-breath

**Constraint:** No fast or unpredictable particle systems. All motion slow drift or static. Modifier card UI has highest luminance value on screen.

### State 6 — Main Menu / Loading

**Mood:** Anticipatory stillness. The room before the lights come fully up.

**Lighting:** Cool-dark (6000–7000K equivalent). LOW contrast building slowly. If ambient animation exists, it moves very slowly.

**Adjectives:** pre-dawn, withheld, composed, threshold, dormant-tension

**Constraint:** Any ambient animation loops no shorter than 8 seconds. Static is preferable to animated mediocrity.

---

## 3. Shape Language

### 3.1 Character Silhouette Philosophy

**The thumbnail test is the design contract.** Every character must be instantly distinguishable as a silhouette at 64×64 pixels, filled solid black, on any background. If the silhouette is ambiguous at thumbnail size, the design has not started yet.

**Player Character: Compressed Readiness**

Defining geometric trait: the **compressed triangle** — visual mass concentrated low, narrow top tapering wider at the base stance. Coiled, not passive.

- **Head-to-body ratio:** Slightly large head (manga proportion range, not chibi). Larger head silhouette makes peripheral position-tracking easier during active combat.
- **Stance width:** Legs set wide, knees slightly bent even in idle. Communicates "ready," not "standing."
- **Weapon geometry:** Must integrate into the silhouette, not protrude unpredictably. Never raised perpendicular to body in idle (cross-shapes conflict with hitbox indicator language).

**Boss Shape Grammar: Oppositional Geometry**

Every boss occupies a distinct position on three axes. No two bosses share all three positions.

| Axis | Option A | Option B | Option C |
|---|---|---|---|
| **Mass distribution** | Top-heavy (aerial threat) | Bottom-heavy (ground dominance) | Symmetrical (mechanical precision) |
| **Protrusion** | Concave/folded (threat hidden inside) | Convex/radiating (threat worn outside) | — |
| **Vertical proportion** | Tall-narrow | Wide-squat | Asymmetric (one side heavier) |

**Threat vs. Background Contract**

- **Threat shapes:** pointed and directional. Any forward-facing spike, blade edge, or extended limb signals danger.
- **Background shapes:** blunt, closed, non-directional. Arches, columns, rubble use rounded tops, flat bases, or symmetrical closed forms. No sharp forward-pointing edges on background elements.
- **Boss particles:** open, expanding directional shapes (wedges, elongated ovals moving outward).
- **Background particles:** closed, non-directional shapes (dots, small closed loops, slow drift).

### 3.2 Environment Geometry

**Dominant grammar: heavy vertical geometry with blunt horizontal mass at base.** Tall columns, sheer walls, narrow apertures — fill screen space without entering the horizontal combat reading plane.

- **Verticals dominate, static and recessed.** Columns and hanging chains occupy screen space without competing with left-right combat action.
- **Ground plane: flat or gentle stepped geometry.** No jagged ground-level rocks or spikes in background — they create shape confusion with ground-level hitboxes.
- **Destroyed geometry collapses downward.** Crumbling tops curve or fall down. A column breaking upward into sharp vertical shards reads as spike trap. Direction of collapse communicates "old ruin" vs. "active hazard."
- **Ceiling mass is heavy and blunt.** Vaulted ribs, stone arches, cave ceilings with stalactites — all mass pointing downward. Enclosure without directional threat in the horizontal plane.

The environmental grammar communicates: these spaces were built to contain the bosses, not to house people. The arena's geometry rhymes with its boss — a top-heavy boss occupies a high-ceilinged chamber; a wide-squat boss occupies a low-ceilinged cave.

### 3.3 UI Shape Grammar

**The UI uses a distinct grammar from the world. This is intentional.** World geometry (vertical, heavy, organic) would dissolve into the environment during combat. Clean geometric UI stays legible through phase transitions and parry flashes.

- **Health bars and stance meter:** strict rectangles, right-angle corners. No curves, no organic edges. The rectangle communicates "data container," not "world element."
- **Modifier cards:** slightly beveled rectangle (1–2 pixel chamfer). Communicates "held object" and interactability — the one UI element the player actively chooses between.
- **Parry confirmation indicator:** radiating outward wedge from impact point. Same shape family as threat shapes, but reversed direction — the threat shape bounced. The player's visual system processes this as "same class, opposite valence."
- **Boss health bar:** thin horizontal strip at top of screen. Thin because the boss should fill the visual frame; positioned at top because the player's eye stays in mid-screen combat zone.

### 3.4 Visual Weight Hierarchy

Every frame maintains this hierarchy — all three signals (luminance, shape complexity, motion) must agree simultaneously:

1. **Boss** — brightest non-UI element; most complex, information-dense silhouette; attack shapes deform directionally
2. **Player character** — smaller, but fast motion creates visual weight; must be readable at peripheral vision quality
3. **Parry feedback flash** — momentary exception: highest luminance for 3 frames max at moment of correct execution, then falls below boss luminance
4. **UI** — stable mid-luminance; readable on demand, never eye-attracting during combat
5. **Environment** — lowest weight; negative space that gives the boss its positive form

**The governing principle:** Every pixel is either advancing the boss as figure, supporting the player as secondary figure, confirming correct execution, delivering UI data, or receding as ground. A pixel that does none of these has no role and should be removed.

---

## 4. Color System

### 4.1 Primary Palette — Five Load-Bearing Colors

| Color | Hue/Value | Role |
|---|---|---|
| **Void Black** | Value 3–8, saturation 0–8% (slight chromatic lean per arena) | Ambient substrate — the dark everything reads against |
| **Stone Mid** | Neutral gray-brown, value 18–32, saturation 5–15% | Built world — passive, neutral, never exceeds value 40 |
| **Player White** | Cool white, value 75–88, saturation 5–12% | Player character — always trackable at peripheral vision quality |
| **Amber-Gold** | Hue 38–48°, value 55–72, saturation 70–85% | Earned warmth — victory state and modifier screen only |
| **Parry White** | Near-desaturated white, value 92–100, saturation 0–5% | Correct execution flash — most protected color in the system |

Adding a sixth primary color requires justifying which of these five it replaces.

**Void Black — chromatic lean rules:** Each boss arena's Void Black receives a faint chromatic lean toward that boss's accent hue (saturation 8–15%, value 5–12%). The tint must be invisible in isolation and only readable in hindsight. If a player can consciously identify the background tint without squinting, it is too strong.

### 4.2 Semantic Color Vocabulary

| Color | Hue Range | Meaning |
|---|---|---|
| Red-Orange | 0–20°, saturation 70–90% | Unparryable / damage-dealing — the alarm color. Overuse destroys signal strength. |
| Boss Accent | Variable, per-boss | Boss identity, ownership, and escalating danger |
| Amber-Gold | 38–48° | Safe moment. Player-positive. Decompression. Never during active combat. |
| Cool-Blue Highlight | 195–215°, saturation 55–75%, value 50–70% | UI interactive — available but waiting |
| Parry White | Value 92–100, near-achromatic | Correct player execution — this meaning only |
| Desaturated / Grayscale | Near-monochrome | Death state / session interruption — this meaning only |

### 4.3 Boss Accent Color System

Each boss owns one accent hue. Rules:
- **30° minimum separation** from every other assigned boss accent on the HSV wheel
- **Minimum saturation:** 70% HSV. **Minimum value (non-transition):** 55%
- **Phase transition value spike:** 88–95% for duration of burst

**Forbidden zones (not available for boss accents):**
- 0–20°: Reserved for unparryable attack indicators
- 38–48°: Reserved for Amber-Gold
- 195–215°: Reserved for UI cool-blue highlight

**Available zones:** 21–37° (orange-warm), 49–90° (yellow-green), 91–165° (green-cyan — requires UI audit), 166–194° (teal-cyan — requires UI audit), 216–290° (blue to violet), 291–359° (violet to red-violet)

**Arena tinting:** Boss accent tints the arena Void Black at saturation 8–15%, value 5–12%. The tint is subliminal — not consciously identifiable without squinting.

### 4.4 UI Palette

**UI-only colors (must never appear in the world or on bosses):**
- **UI-White** (value 85–92, saturation 0–5%): Text labels, numerical readouts. Slightly below Parry White so the parry flash is always the brightest text-range element.
- **UI-Warning-Amber** (hue 30–38°, saturation 80–90%, value 70–80, pulsing): Low-health warning only. Distinct from Amber-Gold by hue, saturation, and animation state.

**UI colors shared from world palette:** Void Black (panel backgrounds), Cool-Blue (interactive state), Amber-Gold (modifier screen only), Stone Mid (depleted/empty states).

**UI luminance contract:** UI elements maintain stable mid-luminance (value 30–50) during active combat. No UI element pulses or flashes in ways that compete with combat readability, except defined feedback events.

### 4.5 Colorblind Safety

**Required coverage targets:** Deuteranopia and protanopia (red-green, ~6% and ~2% of males respectively). Tritanopia (~0.01%) is lower priority — affected pairs (amber-gold vs. cool-blue) never occur simultaneously.

| Critical Signal | Color | Backup Cues (ALL required) |
|---|---|---|
| **Parry confirmation** | Parry White (achromatic) | SAFE BY DESIGN — also: radial wedge shape, haptic feedback, screen-edge ring |
| **Unparryable attack** | Red-orange | (1) Shape: filled solid hitbox indicator. (2) Animation: continuous inward fill. (3) Position: at attack origin, not projected impact. Color is tertiary. |
| **Stance meter state** | Cool-blue → warning amber → red-orange | (1) Value changes preserved across colorblind modes. (2) Animation frequency: healthy=static, critical=1Hz pulse, overflow=4Hz flash. (3) Bar size: 2px bloat at overflow danger. |
| **Player health** | Warning-amber pulse | Pulsing animation at 1Hz is primary signal. Fill level is always the primary readout. |
| **Boss identity** | Boss accent hue | Silhouette (primary identifier). Color is supplementary — pairs with unique silhouette so color loss alone doesn't break identification. |

### 4.6 Prohibited Color Contexts

These are absolute rules. A violation is a visual bug with the same severity as a gameplay logic bug.

| Prohibition | Rule | Consequence of Violation |
|---|---|---|
| **A — Parry White** | Value 92–100 (desaturated) must not appear outside the 3-frame parry flash | Player learns the parry signal means something else; association cannot be recovered |
| **B — Boss accent in UI** | Boss accent hue must not appear in persistent UI elements (health bar, stance meter, modifier cards) | Accent loses "boss signal" meaning; becomes environmental noise |
| **C — Amber-Gold in combat** | Hue 38–48° must not appear during active combat or phase transitions | False "safe moment" signal during dangerous moment |
| **D — Red-orange decoration** | Red-orange must not appear on non-attacking elements, scenery, or persistent decorative patterns | Alarm color signal erodes; players learn to ignore it |
| **E — Desaturation non-death** | Full-frame desaturation must not be used for any effect other than the player death flash | Any full-frame desaturation triggers death-panic response |

---

## 5. Character Design Direction

> **Note:** Parry animation beat structure (Section 5.5) is provisional — exact frame counts will need revision once the gameplay parry window timing is defined in the combat GDD. Cross-reference Section 5.5 against the parry mechanic specification before finalizing animation production.

### 5.1 Player Character Visual Archetype

**Archetype: Trespasser who belongs here.** Not a hero arriving to save something. Someone who crossed a threshold they were not meant to cross — but with preparation, not desperation. Calm defiance.

**Relationship to world:** The arenas belong to the boss. Scale and architecture are not built for the player character. The player is an intrusion — smaller than the columns, smaller than the boss — and this smallness makes successful parries feel like genuine reversals of power.

**Scaling against bosses:**
- **Motion is the player character's visual weight.** Animation arcs use generous spacing curves — large travel distances, quick peak acceleration, short holds. A small, fast-moving element holds peripheral attention without size or luminance competition.
- **Player White (value 75–88, cool)** provides luminance contrast against dark arenas without competing with boss accent hues or approaching Parry White.
- **Boss always reads larger.** Player character height targets 18–22% of screen height at standard combat framing. Boss at 40–50% of screen height will always dominate composition.
- **The player character's silhouette must survive a 3-pixel read.** At game camera distance, only the compressed-triangle silhouette, head position, and weapon integration survive. Design for what survives.

**Animation style: tight and intentional.** Each action is a considered choice, not a flowing performance. Targets:
- 4–6 frames per action loop. Each frame is a distinct, committed pose.
- No incidental secondary motion (head bob, cape flutter) unless Aseprite-achievable at low frame cost.
- Impact frames: 1-frame maximum compression held 2–3 display frames. Weight communicated by stillness, not smoothness.

### 5.2 Character Readability Rules

**Rule 1 — The Active Shape Contract:** Gameplay-relevant characters carry: an outlined silhouette with 1–2px gap from background, a non-symmetrical directional element (weapon, facing direction), and directional animation intent. Decorative figures are symmetrical, static, and blended into environment without outline gap.

**Rule 2 — Boss Identity: Accent Hue Guarantee:** A boss's accent hue appears on no other element in the arena. If something carries the boss's accent hue in a distinct, outlined, animated form, it is unambiguously boss-relevant.

**Rule 3 — Interactive Elements: The Warm Signal:** Interactive elements outside combat carry Amber-Gold (38–48°) as their primary color signal. In combat, no interactive signals are present — the only decision is the boss.

**Rule 4 — Boss vs. Background: The Outline Priority Rule:** Bosses receive a dark-value outline (value 3–8) against all backgrounds. Background elements do not receive outlines. Outlined form = character with agency. Non-outlined form = world element.

### 5.3 Expression and Pose Style Targets

**Register: silent film expressiveness.** Every emotional read comes from body posture and silhouette deformation, not detailed facial animation. At combat camera distance, faces are not readable — bodies are.

**Player character idle:**
- Wide-stance, knees slightly bent — "waiting for the next thing," not resting
- Slow breath cycle (2px chest rise/fall on 40–60 frame loop) — communicates life without relaxation; slow rate = calm under pressure
- Weapon at carry position, integrated into compressed-triangle silhouette
- 3–4 frames total on idle loop
- Must NOT: shift weight side-to-side, look at the boss, perform weapon flourishes

**Boss idle — three questions answered by body language:**
1. Does it notice the player? (directional orientation = arrogance vs. predatory attention)
2. How does it breathe? (slow massive = patient deep power; rapid small = coiled energy; none = non-biological)
3. What does it do with its extremities? (resting = controlled waiting; ambient weapon motion = weapon as body part; trailing motion = mass)

**Boss idle targets:** 6–10 frames on a loop of 45–90 frames. Every frame is a complete intentional pose, not a tween. Expression budget at attack moments: silhouette deformation up to 20% beyond idle proportions. No facial expression detail needed.

### 5.4 LOD Philosophy

**Design for the 3-pixel read first, add detail up to visibility limit, then stop.**

| Distance Tier | Context | Boss Pixel Height | Surviving Detail |
|---|---|---|---|
| **Tier 1 — Close** | Boss at ~40–50% screen height | 160–200px | Silhouette + value structure + accent hue blocks + limb count + directional threat indicators |
| **Tier 2 — Standard** | Boss at ~25% screen height | 100–130px | Silhouette + major anatomical landmarks + weapon geometry + idle pose states |
| **Tier 3 — Distant** | Boss backing away for ranged attacks | 60–80px | Silhouette + accent hue only |

**Tier 2 is the primary design target.** Fine pixel work is valid only if it contributes to material/surface read or accent hue distribution at Tier 2. Detail that does neither is noise at game distance.

**Recommended sprite canvas sizes:**

| Character | Canvas | Notes |
|---|---|---|
| Player character | 32×48 or 40×56px | Must read as compressed triangle + head + weapon at 50% zoom |
| Boss (standard) | 80×96 to 96×128px | Larger bosses may need 128×160px |
| Boss projectile/summon | 16×16 to 24×24px | Accent hue is the readability signal |

Use pixel clusters (2×2 or 3×3) as the smallest meaningful detail unit at Tier 2. Single-pixel details are only readable at Tier 1 close range.

### 5.5 Player Character Parry Animation Principles

> **Provisional** — exact frame counts will need cross-referencing against the combat GDD parry window timing before animation production begins.

**The parry animation is the most important animation in this game.** Four beats, approximately 10–14 frames total:

**Beat 1 — The Window (frames 1–4): Anticipation into Contact**
- Maximum-compression pose in 2–3 frames, with spacing curves accelerating into it
- Visually distinct from idle and all attack poses
- No Parry White during this beat — flash is the success confirmation, not the attempt signal

**Beat 2 — The Contact Frame (frames 5–6): Impact Hold**
- 1 frame at maximum compression held 2–3 display frames (frozen, not animated)
- Parry White flash begins here (3-frame window per Section 4.6 Prohibition A)
- Radial outward wedge emits from player character outward (not from boss)
- Flash origin = player character = player action produced the outcome

**Beat 3 — The Reversal (frames 7–10): Release**
- Player extends from compressed into open pose — visual reversal of force
- Boss receives recoil deformation in this window (back-tilt, retraction appropriate to silhouette type)
- Extension arc: 3–4 frames with easing out

**Beat 4 — Recovery (frames 11–14): Return to Readiness**
- Lowest detail, fastest frames in the sequence
- Recovery pose flows into attack anticipation pose — one connecting frame of shared geometry creates "parry into counter is one action"

**Failed parry:** No Beat 2 freeze. No Parry White. No radial wedge. Immediate hit-stun: 4–8px pushback, backward extension, 2–3 frames held. Absence of flash = failure confirmation.

**The one-artist test:** Cover the boss, HUD, and background. Can you identify from player character animation alone — attack / parry attempt / parry success / hit-stun / idle? If not, animations share too much visual language.

---

## 6. Environment Design Language

### 6.1 Architectural Style — The Containment Culture

**World premise:** These arenas were built by an absent civilization to contain the bosses — not to celebrate or worship them. The architecture is engineering, not decoration. The builders are gone. The bosses remain.

**Containment architecture grammar:**
- **Material:** Dressed stone — cut, fitted, and intentionally massive. Tight mortar lines. The craftsmanship is deliberate. These builders knew what they were doing.
- **Scale is wrong for humans.** Ceiling heights 3–5x what functional architecture requires. Doorways proportioned for the boss, not the player. The player character stands in a space not made for them.
- **Near-bilateral symmetry = control.** Containment structures use symmetry in wall geometry. Where symmetry breaks (collapsed column, cracked arch), it signals the containment has been stressed.
- **No decorative elements that don't also serve structural function.** Wall carving, where present, depicts the boss in geometric abstraction — the boss's silhouette grammar pressed into stone. Each arena's decorative vocabulary is derived from its boss's shape language.

**What this tells players without text:** The world has history. The bosses existed before the player arrived — possibly before human civilization. Someone tried to solve the boss problem through architecture and failed. The player is the latest attempt in a long history of attempts.

**Constraint:** All architectural elements are non-outlined, blunt-topped, static, and recessed. No carved element points horizontally toward the player. Downward-pointing or closed forms only.

### 6.2 Texture Philosophy — Material Honesty at Game Distance

**Principle:** Communicate what something is made of, not what it looks like up close. Apply the defocus test: blur your eyes until individual pixels disappear. The surface should still communicate its material.

| Material | Where It Appears | Pixel Technique |
|---|---|---|
| **Dressed stone** | Walls, floor, columns, ceiling | 2×2 / 3×3 value-variation clusters; horizontal mortar lines at value 2–4 below stone mid; 1px highlight row at block tops |
| **Worn metal** | Chains, gate hardware, restraint anchors | Alternating value-high/value-low 1px columns; metallic sheen = 1–2px highlight streak at consistent light angle |
| **Organic accretion** | Stains, growth, decay on stone | Irregular 1–3px scattered clusters; value shifts toward boss accent hue at saturation 5–8%; never covers more than 15% of any surface |
| **Old damage** | Cracks, crumbled edges, impact marks | Single-pixel jagged lines; vertical and ceiling surfaces only (never ground plane); terminate before the active combat floor |

**Noise prevention rules:**
- No detail smaller than 2×2 pixel cluster at game camera zoom (except intentional crack lines)
- Maximum 4-step value range per surface (lightest to darkest)
- No surface exceeds saturation 15%
- Break tile repetition: flip tiles horizontally on alternate placements, add 1 variant pixel in 1 of every 3 placements, or overlay a sparse crack/stain that crosses the tile boundary

**The 80/20 rule:** 80% base material read. 20% variation confirming the material is aged and real.

### 6.3 Prop Density Rules

**Default state: empty space is power.** The arenas were built to hold one thing. Sparse environments make the boss read louder.

| Tier | Prop Count | When Used |
|---|---|---|
| **Sparse** | 2–4 distinct props | Default — active combat zones, first-phase arenas |
| **Moderate** | 5–8 distinct props | Arenas with significant past-battle evidence; late-phase environments |
| **Dense** | 9–12 distinct props | Pre-boss entry corridor or victory aftermath only — never in core combat footprint |

**The combat footprint rule (hard rule):** Define the zone from the player character's movement range to the boss's standard attack reach. No ground-level props within this zone. Vertical props (columns, chains) are permitted if static, recessed, and non-outlined.

**Ground props** (rubble, bones, objects) are confined to the outer 20% of horizontal arena width. **Vertical props** have lower readability cost and may extend further in.

**Maximum busyness threshold:** Squint at a screenshot with boss and player removed. More than 5 distinct focal points = too dense. A resting arena should produce 1–2 focal points maximum.

### 6.4 Environmental Storytelling Guidelines

**Four things each arena communicates before the boss appears:**

1. **The boss's approximate scale** — proportional evidence: doorway heights, ceiling clearance, impact crater size, restraint anchor scale
2. **The boss's behavioral nature** — damage pattern = behavior signature: wide char burns = area fire; parallel wall gouges at consistent heights = slashing limbs; radial floor cracks = vertical slam; circular impact craters = projectile
3. **That others have come before** — fractured weapons embedded in walls (not dropped — thrown by force into stone); improvised barricades that failed; triggered trap mechanisms never reset
4. **Whether containment is holding** — intact stonework = the boss hasn't needed to try yet (more unsettling); heavy structural failure = the containment has been contested for a long time

**Ruin states (pick one per arena, no two arenas share the same state):**
- *Early ruin:* Structural elements intact but stained/pitted. Cracks visible but not failures. Recent containment.
- *Mid ruin:* One or two major failures (collapsed arch, missing column segment). Significant organic accumulation.
- *Late ruin:* Arena is losing. More structure has failed than stands. Boss has been here a very long time.

**Environmental damage direction:** All damage originates from the boss's side and propagates toward the player entry point. The arena has been attacked from within.

**Scale anomalies:** Include one deliberately wrong-scale prop — a chain link the size of a door, a handprint larger than the player character's full wingspan. The player may not consciously register it, but the subconscious scale wrongness does work.

**Evidence prop rule:** Embedded at force-height (chest level, in a wall) > lying flat on floor. Embedded = thrown by impact. Flat = placed. Force-evidence is stronger storytelling.

### 6.5 Parallax and Depth Layer Rules

**Three background layers, one governing rule:** No background layer element may produce a silhouette reading at the same value range as a foreground threat.

| Layer | Scroll | Value Range | Elements |
|---|---|---|---|
| **Layer 0 — Far Background** | 0.15–0.25x | Value 3–12 | Sky, distant void, deep atmospheric haze. Near-black only. No distinct shapes. |
| **Layer 1 — Mid Background** | 0.40–0.55x | Value 8–22 | Far wall architecture, ceiling vault silhouette. Reads as mass, not detail. |
| **Layer 2 — Near Background** | 0.70–0.80x | Value 15–32 | Rear columns, wall detail, edge props. Full Stone Mid range. |
| **Foreground — Play plane** | 1.0x | Value 18–85+ | Player, boss, ground props, dynamic elements. Full value range. |

**Value segregation rule (hard rule):** No element in Layer 0 or Layer 1 may reach value 25+. The boss (value 70–85) is always separated from background by a minimum 40-value gap.

**Background threat prevention:**
- No forward-pointing geometry in Layers 0–2 — blunt, closed, or downward-pointing only
- No moving elements in Layers 0–1
- No boss accent hue in Layers 0–2 (subliminal tint in Void Black only — saturation 8–15% max)

**Atmospheric particles:** Layer 2 only. Closed non-directional shapes (dots, small loops). Alpha ≤ 40%. Speed: 10 seconds of motion needed to detect drift direction.

**Depth legibility test:** Cover the play plane. If any remaining layer element reads as a distinct outlined figure rather than architectural mass, it has violated the layer rules.

### 6.6 Per-Boss Arena Identity

**The arena is shaped by the boss, not matched to it.** Consequence (staining, damage, residue) not decoration.

**Four-step arena identity process:**

1. **Boss physical inventory:** Accent hue + shape grammar position (3 axes) + silhouette mass distribution + dominant attack vectors
2. **Consequence mapping:** For each attack type, what physical evidence does it leave after years of containment? Document before drawing any tile.
3. **Structural rhyme:** Arena geometry proportioned for the specific boss (top-heavy = high-ceilinged; wide-squat = low-ceilinged vault; symmetrical = bilateral chamber)
4. **Accent hue as consequence only:** Boss accent appears in arena only as staining, burn, organic residue — never as flat decorative color

**Arena production checklist (all 5 must be yes before an arena is production-ready):**
1. Can the player identify the boss from environmental damage patterns alone, boss sprite removed?
2. Does ceiling clearance and width reflect the boss's physical space requirements?
3. Is the boss accent hue in the arena only as consequence, never as flat decoration?
4. Are at least two distinct "previous challenger" evidence props present outside the combat footprint?
5. Is the ground plane in the combat footprint clear of props at all ruin states?

**Arena differentiation floor (4 variables — all four must differ between arenas):**
- Ceiling profile (high vault / low pressing vault / open shaft / enclosed cavern)
- Dominant structural element (columns / gate remains / hanging chains / embedded restraints)
- Ruin state (early / mid / late)
- Damage evidence pattern derived from that boss's attack inventory

---

## 7. UI/HUD Visual Direction

> **UX open items (resolve at combat GDD phase):**
> - A: Stance meter luminance (value ≤50 soft limit — test peripheral readability in prototype)
> - B: Cumulative parry flash photosensitivity — add flash intensity option in Settings
> - C: Parry wedge vs. boss telegraph shapes — audit when boss designs begin
> - D: Active modifier in combat — add small active-modifier icon (bottom-right corner)
> - E: Phase transition attention-split — boss animation is always primary signal; HP strip is secondary confirmation

### 7.1 HUD Structure — Screen-Space, Spatially Anchored

**Decision: Screen-space HUD with positions chosen to rhyme spatially with their source.**

World-space (diegetic) meters would occupy the same visual field as boss attack telegraphs — the player cannot look away from the boss to read a meter embedded in the combat zone. Screen-space meters are fixed, peripheral, and scannable without eye movement.

```
┌──────────────────────────────────────────────┐
│  ████████████████████████████  BOSS HP BAR   │  ← 3px fill, full width, 8px from top
│                                              │
│                                              │
│              [BOSS]                          │  ← play field
│         [PLAYER]           [MOD ICON]        │  ← active modifier: bottom-right
│                                              │
│  [HP ████░░]    [STANCE ████████████░░░░]   │  ← bottom anchor, 12px from bottom
└──────────────────────────────────────────────┘
```

### 7.2 HUD Element Specifications

**Boss health bar**
- Position: top edge, 8px inset each side, 8px from top
- Size: full screen width × 5px total (3px fill + 1px border top/bottom)
- Phase notch marks: present from fight start at value 38–42 (faint); brighten to value 55–65 after each threshold is crossed. Multiple bosses may have multiple notches — all visible from the start, giving the player phase-count information before they need it.
- Phase transition flash: value 90 for 3 frames at the HP threshold, then resolves to solid notch

**Player health bar**
- Position: bottom-left, 12px from left and bottom edges
- Size: 40×7px (5px fill + 1px border × 2)
- Fill: Cool-Blue (195–215°) at healthy. Pulses at UI-Warning-Amber (hue 30–38°) at 1Hz when below 25%. No numeric readout — fill level is the primary read.

**Stance meter**
- Position: bottom-center, 12px from bottom, horizontally centered
- Size: 80×7px — wider than health bar; stance management is the primary resource
- Label: "STANCE" in 6px pixel font, UI-White, 2px above the bar
- Fill: Cool-Blue (195–215°, saturation 65%, value 55–65). At 90–100% full: 1px bloom on bar edge (value +15 outermost column). On release: clean left-to-right wipe drain in 4–6 frames, immediate snap to empty.
- Parry-fill feedback: 1px bright-edge rim pulse (value 90–92 on border) traveling left-to-right over 4 frames in sync with fill advance. Not a flash — a sweep.

**Active modifier indicator (UX Conflict D resolution)**
- Position: bottom-right corner, 12px from right and bottom edges
- Size: 16×16px icon, same pixel art style as modifier cards
- No label — icon only. Players chose it 30 seconds ago; the icon is a memory cue, not instruction.
- Dim state (value 30–40) during active combat; only scannable on demand.

### 7.3 Typography

**Register:** Structured pixel mono — data display, not decoration. Clean, monospaced, no serifs, no decorative glyph edges.

**Reference fonts:** Minogram 6, Pixel Operator, Monogram Extended. No anti-aliasing. Integer scaling only.

| Context | Size (at 1080p) | Notes |
|---|---|---|
| Phase announcement | 14–16px | Brief display at fight start and phase transition |
| Modifier card name | 10–12px | Must be readable in ~0.5s scan |
| Modifier card descriptor | 8px | 2-line max, secondary priority |
| UI label (STANCE) | 6–8px | Minimum label count — meters should be self-evident |
| Alert text | 16–20px | 1–2 word read, brief appearance |

**Color rules:** UI-White (value 85–92) on dark backgrounds. Void Black (value 3–8) on Amber-Gold card backgrounds (reverse contrast). Minimum 6px size at 1080p. No text overlapping the play field during combat.

### 7.4 Iconography — Modifier Cards

**Style:** Flat silhouette icons, 1px outline, 2-color maximum per icon.

- **Canvas:** 16×16px, 1px inner margin (14×14 max drawn content)
- **Colors:** UI-White or desaturated accent (value 55–70) as primary; Cool-Blue for effect icons, UI-Warning-Amber for risk/cost icons
- **Outline:** 1px Void Black
- **No gradients, no dithering in icon fills**

| Category | Shape | Secondary Signal |
|---|---|---|
| Offensive | Weapon/strike, forward-pointing | Cool-Blue stroke detail |
| Defensive | Shield/closed, non-directional | UI-White only |
| Stance | Radial/fill geometry | Cool-Blue |
| Risk/Reward | Split or broken motif | Warning-Amber on cost side |

**Readability test:** Icon must communicate broad category when covered to 8×8px.

**Card face:** 48×64px canvas. Beveled 1–2px corners (Section 3.3). Icon upper half, name at 10–12px, 2-line descriptor at 8px.

### 7.5 Animation Language

**Rule:** UI animation is always slower than combat animation. Combat: 4–10 frames. UI: 8–20 frames. Fast UI animation competes for the attention budget occupied by combat feedback.

| Element | Animation | Duration |
|---|---|---|
| Stance fill per parry | Ease-out advance, no overshoot | 6–8 frames |
| Stance release (drain) | Clean left-to-right wipe | 4–6 frames, instant snap to empty |
| Parry rim pulse | Border sweep left-to-right | 4 frames |
| Boss HP phase flash | Value 90 flash, resolves to notch | 3 frames |
| Health warning pulse | Value 55↔72 oscillation at 1Hz | Sustained at <25% HP |
| Modifier cards entry | Staggered slide-in from bottom | 12–16 frames, 3–4 frame stagger between cards |
| Card focus state | Brightness delta + Cool-Blue border | 4 frames |
| Card confirm | Selected card scales to 105% | 8 frames, then cut to transition |

**No ambient animation on any UI element at rest.** Idle pulse, breathing, or background motion in the peripheral field hijacks the attentional alert system continuously.

### 7.6 Modifier Selection Screen

**Layout:**
- Background: arena still visible through a dark overlay (alpha 70–80%, value 10–18 background). Players can see where they died.
- Three cards horizontally centered, vertically at 40–55% screen height (upper-center bias — uses the empty upper visual field from combat).
- Header: "CHOOSE YOUR MODIFIER" at 14px, centered
- Confirm prompt: 8px, Cool-Blue glyph/icon, bottom-center. Lowest-luminance text on screen.

**Gamepad navigation:**
- D-pad/left stick left/right cycles cards. Wrapping (right from card 3 → card 1).
- Selected card: +10–12 value, 1px Cool-Blue border. Non-selected: -8 value.
- Focus state communicates selection without color alone (value change + border shape).
- Single confirm button (South face) to lock selection.

**Transitions:**
- Combat → Modifier selection: 8-frame fade in overlay. Cards slide in.
- Modifier → Next boss: 8-frame fade out. Arena loads under fade.
- Death → Respawn (same boss): Zero UI transition. HUD reappears mid-frame. No button press required. Respawn is automatic.

### 7.7 Asset Delivery Specs

All UI assets delivered at native 1x pixel resolution, no anti-aliasing, PNG with alpha, to `assets/art/ui/`.

Naming: `ui_[element]_[variant]_[state].png`

| Asset | Canvas | Notes |
|---|---|---|
| Boss HP bar | (screen width − 16) × 5px | Scales 2x or 3x in Unity |
| Player HP bar | 40×7px | 2x display |
| Stance meter | 80×7px | 2x display |
| Modifier card | 48×64px | 2x display |
| Modifier icon | 16×16px | Embedded in card |
| Active modifier (HUD) | 16×16px | Same icon as card, dim state |

**Unity implementation notes:**
- Stance meter fill: implemented as `Slider` UI element with custom fill sprite (not scaled transform — avoids pixel-stretch).
- Phase notches: separate overlay sprites positioned at HP-fraction positions matching per-boss threshold data.
- Pulsing colors: Unity Animator animation curves, not code `Color.Lerp`.
- Pixel Perfect Camera component required. All UI canvases in "Pixel Perfect" mode.

**Accessibility requirements (for Steam release):**
- Flash intensity option in Settings (reduces Parry White to 50% value, satisfies photosensitivity disclosure requirement)
- Keyboard and gamepad remapping via Unity New Input System
- UI scale slider 50–150% (validates text readability across display sizes)
- Game must be fully pausable at any point during combat (single button, freeze all state)

---

## 8. Asset Standards

> **Technical flags (verify against Unity 6.4 docs before implementation):**
> - Sprite Atlas 2.0 exact inspector field labels
> - Runtime SpriteAtlas (6.4 feature) — may affect Addressables + SpriteAtlas pattern
> - Pixel Perfect Camera package version in Package Manager
> - `SpriteAtlasManager.atlasRequested` callback behavior with Sprite Atlas 2.0

### 8.1 File Format Rules

| Asset Type | Format | Rule |
|---|---|---|
| All pixel art sprites | PNG, 32-bit RGBA | No JPG, WebP, or lossy formats — ever. Lossy introduces sub-pixel fringing that violates the anti-aliasing prohibition. |
| Source files | `.aseprite` in `assets/source/` | Not imported by Unity. Source and exported PNG committed together. |
| Font bitmaps | PNG spritesheet | Only if pixel font — never anti-aliased TTF |

**Source file is master.** If a PNG and its `.aseprite` disagree, re-export from source. Never edit PNGs directly.

### 8.2 Naming Convention

Pattern: `[category]_[subject]_[variant]_[state].[ext]`
All lowercase, underscores as separators, numbers zero-padded (01 not 1).

| Prefix | Category |
|---|---|
| `char_` | Characters (player, boss, summons) |
| `ui_` | UI elements (HUD, menus, cards) |
| `bg_` | Parallax background layers |
| `env_` | Environment tiles and props |
| `vfx_` | Visual effects and particles |
| `fx_` | Screen-space overlays (death flash, parry flash) |
| `font_` | Font sprite sheets |

**Examples:**

| File | Meaning |
|---|---|
| `char_player_idle.png` | Player idle animation sheet |
| `char_player_parry_attempt.png` | Player parry anticipation beats |
| `char_player_parry_success.png` | Player parry contact + release |
| `char_boss01_idle.png` | Boss 01 idle (phase 1) |
| `char_boss01_ph02_idle.png` | Boss 01 idle (phase 2, distinct) |
| `char_boss01_windup_slam.png` | Boss 01 slam telegraph |
| `char_boss01_attack_slam.png` | Boss 01 slam active frames |
| `bg_arena01_layer00_void.png` | Arena 01 far background |
| `bg_arena01_layer01_mid.png` | Arena 01 mid background |
| `bg_arena01_layer02_near.png` | Arena 01 near background |
| `env_column_intact_large.png` | Large intact column prop |
| `vfx_parry_wedge_01.png` | Parry success radial wedge |
| `ui_bar_stance_fill.png` | Stance meter fill sprite |
| `ui_card_modifier_bg_focused.png` | Modifier card, focused state |
| `fx_death_desaturation.png` | Full-frame death desaturation overlay |

### 8.3 Spritesheet Organization

**Default: one spritesheet per animation state per character.**

Do not put all animations for one character on a single mega-sheet — per-state sheets load and unload independently via Addressables.

**Aseprite export settings:**
- Sheet type: Horizontal strip (one row, all frames left to right)
- Frame padding: **1px between frames** (prevents UV bleeding)
- Trim: **OFF** — uniform cell sizes required for Unity slice-by-cell
- Output: PNG + JSON (Array format) — same base name, same directory
- Compression: OFF in Aseprite (Unity handles compression at import)
- Anti-aliasing: **OFF** on all brushes

**Delivery checklist per animation sheet:**
- [ ] Canvas size matches Section 8.5 tier
- [ ] JSON data file alongside PNG, same base name
- [ ] All frames identical cell size (no trim)
- [ ] 1px inter-frame padding
- [ ] Named per Section 8.2
- [ ] Source `.aseprite` committed to `assets/source/[category]/[subject]/`

**Atlas policy:**

| Category | Packing | Reason |
|---|---|---|
| UI sprites | Unity Sprite Atlas (`atlas_ui`) | Critical for draw call budget |
| Player sprites | `atlas_player` (per character) | Always loaded; independent from boss |
| Boss sprites | `atlas_boss_[name]` (per boss) | Loaded async via Addressables per boss |
| VFX sprites | `atlas_vfx` (shared) | Always loaded at startup |
| Environment props | `atlas_env_[arena]` | Per-arena load/unload |
| Background layers | Individual PNG per layer (not atlased) | Full-screen-width assets; atlas overhead prohibitive |

### 8.4 Texture Resolution Tiers

Governing principle: **native Aseprite canvas is the texture. Unity displays at integer scale via Pixel Perfect Camera. No resampling.**

| Category | Native Canvas | Display Scale |
|---|---|---|
| Player character | 32×48 or 40×56px | 2x at 1080p |
| Boss (standard) | 80×96 to 96×128px | 2x at 1080p |
| Boss (large) | 128×160px | 2x at 1080p |
| Boss projectile / summon | 16×16 to 24×24px | 2x |
| Environment tile (cell) | 16×16px | 2x |
| Environment prop (small) | 16×16 to 32×32px | 2x |
| Environment prop (large) | 32×64 to 64×96px | 2x |
| VFX particle frame | 8×8 to 32×32px | 2x |
| UI sprites | Per Section 7.7 | 2x at 1080p, 3x at 1440p |
| Modifier card | 48×64px | 2x |
| Modifier icon | 16×16px | Embedded in card |
| Background parallax layers | Up to full arena width × height | 1x (viewport fill) |

At 1440p, Pixel Perfect Camera auto-scales 2x assets to 3x. At 4K, to 4x. No additional asset variants needed.

### 8.5 Unity 6.4 Import Settings (Hard Requirements)

| Setting | Required Value | Consequence of Violation |
|---|---|---|
| **Filter Mode** | Point (no filter) | Bilinear blurs pixel edges — aesthetic failure |
| **Generate Mipmaps** | OFF | Mipmaps select lower-res mip at any sub-integer scale; also wastes 33% memory |
| **Wrap Mode** | Clamp (atlased sprites) | Repeat causes texture bleeding at atlas boundaries |
| **Compression** | DXT5 (sprites with alpha) / DXT1 (opaque) | PVRTC removed in 6.4 — will error. Lossy artifacts on pixel edges. |
| **Max Texture Size** | Match atlas size per Section 8.6 | Unity downsampling is lossy |
| **Alpha is Transparency** | ON | |
| **Tight Packing (Atlas)** | OFF | Polygon UVs break pixel-exact rendering |
| **Allow Rotation (Atlas)** | OFF | Rotates authored pixel orientation — catastrophic |
| **Atlas Padding** | ≥ 2px | <2px causes UV bleed between sprites |

**Pixel Perfect Camera settings:**

| Setting | Value |
|---|---|
| Assets Pixels Per Unit | Project PPU (e.g. 16 — must match all sprite importers) |
| Reference Resolution | 1920×1080 |
| Upscale Render Texture | Enabled |
| Pixel Snapping | Enabled |
| Crop Frame X/Y | Crop (not stretch) |

### 8.6 Atlas Size Limits

| Atlas | Max Texture Size | Notes |
|---|---|---|
| `atlas_player` | 512×512 | 40 frames at 40×56px fits easily |
| `atlas_boss_[name]` | 2048×2048 | 120 frames at 128×160 ≈ 4M pixels; fits in one 2048 atlas |
| `atlas_env_[arena]` | 512×512 | All props for one arena |
| `atlas_background_[arena]` | 1024×1024 per layer | 3 layers; LZ4 lossless compression permitted after TA sign-off |
| `atlas_vfx` | 256×256 | All particle sprites |
| `atlas_ui` | 1024×1024 | HUD + modifier cards + fonts |

Atlas overflow is a **blocking pipeline error**. A 2048×2048 RGBA32 = 16MB; with DXT5 ≈ 4–8MB.

### 8.7 Addressables Loading Strategy

| Group | Load Trigger | Release Trigger |
|---|---|---|
| `Startup` | App launch | Never | Player atlas, VFX atlas, UI atlas, shared audio |
| `Boss_[name]` | Boss selection (before scene) | After defeat screen | Boss atlas, boss audio, arena assets |
| `Arena_[name]` | Scene load | Scene unload | Environment atlas, tilemap, ambient audio |

**Boss group is async (required).** Total boss group = 15–30MB; synchronous load causes visible frame hitch. Load with `Addressables.LoadAssetAsync<SpriteAtlas>` before transitioning to the fight scene. Zero UI transition to fight until load completes.

### 8.8 Animation System

**Mecanim Animator Controller + Animation Clips (sprite keyframes).** No legacy Animation component (deprecated in Unity 6).

- **Sample rate:** 12fps for all pixel art animation clips (1 drawn frame = 5 display frames at 60fps)
- **Exception:** Parry flash and death flash clips authored at 60fps — 3-frame timing precision required
- Player Animator Controller: discrete states for each parry beat (Parry_Anticipation, Parry_Contact, Parry_Release, Parry_Recovery) matching Section 5.5 beat structure
- Use `AnimationEvent` on clips to signal parry window open/close. Note: at 12fps clips, minimum event precision is 83ms — if parry timing needs sub-83ms precision, run parry clips at 60fps or drive timing from game code

### 8.9 Unity 6.4 Breaking Changes Affecting This Pipeline

| Change | Impact | Action |
|---|---|---|
| **PVRTC removed (6.4)** | Any legacy PVRTC compression target → import error | Audit all texture importers; replace with DXT5 |
| **URP Compatibility Mode removed (6.4)** | Custom `ScriptableRenderPass.Execute` → broken | All fullscreen passes (parry flash, phase transition) must use `RecordRenderGraph` |
| **DirectX 12 default on Windows (6.1)** | No art pipeline impact | If team member has DX12 driver issues, fallback to DX11 in Player Settings |
| **Sprite Atlas 2.0 default (6.3+)** | Legacy Sprite Atlas v1 workflow outdated | Use only Sprite Atlas 2.0 for new atlas creation |
| **`FindObjectsOfType` renamed (6.0)** | Any pipeline validation tools using old API → error | Use `Object.FindObjectsByType<T>(FindObjectsSortMode.None)` |

### 8.10 Pipeline Validation Rules

Enforce via `AssetPostprocessor` in `tools/asset-pipeline/SpriteImportValidator.cs`:

| Rule | Check | On Failure |
|---|---|---|
| Filter mode | All sprites: `FilterMode.Point` | Block atlas build |
| Mipmaps | All sprites: `mipmapEnabled = false` | Block atlas build |
| Wrap mode | All atlased sprites: `WrapMode.Clamp` | Block atlas build |
| Atlas rotation | `allowRotation = false` | Block atlas build |
| Atlas tight packing | `enableTightPacking = false` | Block atlas build |
| Atlas padding | `padding ≥ 2` | Block atlas build |
| Compression | No PVRTC targets | Build error |
| Atlas overflow | No atlas exceeds max size (Section 8.6) | Block + log offending sprites |
| PPU consistency | All sprites in same atlas: identical PPU | Block atlas build |
| Naming convention | Pattern: `[category]_[subject]*` | Warning (not block) |

---

## 9. Reference Direction

**How to use this section:** When choosing between two design options, locate the relevant axis in the decision matrix at the end. Each reference specifies what to extract and what to avoid — no two references point in the same direction. If options conflict, the governing tiebreaker is always: *Every pixel earns its place by serving combat readability.*

---

### Reference 1 — Nine Sols (Red Candle Games, 2024)

**Extract: the hard-state visual commitment of attack telegraphs and parry confirmation.**

Attack telegraphs snap into a fully committed threat pose — they do not blend or lean gradually from idle. The windup's first frame already reads as threat. Parry confirmation is a binary hard-cut: it exists at full value or does not exist at all. No fade in, no gradual brightening.

Specific techniques:
- Attack telegraph as fully committed pose from frame 1 — not a gradual lean
- Parry flash as hard-cut state change — Parry White either fires at value 92–100 or is absent
- Boss recoil as full-body directional silhouette deformation, not just a backward step

**Avoid:** Rich, atmospheric, visually dense backgrounds. Nine Sols earns this through its narrative register. Parry Me's backgrounds cap at value 32 and saturation 15% — they must recede. Over-applying Nine Sols produces environments that compete with boss silhouettes.

**Decision test:** If a boss attack animation feels ambiguous, add commitment to the windup pose's first frame before adding particle effects. Ambiguity is a pose problem, not an effects problem.

---

### Reference 2 — Dead Cells (Motion Twin, 2018)

**Extract: small-sprite visual weight through motion spacing, not pixel count.**

Dead Cells demonstrates that a sprite in the 20–32px height range dominates peripheral attention through spacing curve design rather than size or brightness. Frames at rest positions are held; frames through the travel arc are sparse; impact frames are frozen. The hold is the weight, not the speed.

Specific techniques:
- Extreme spacing curves: maximum distance per frame at travel peak, minimum at holds
- Impact freeze: hold maximum-compression frame for 2–3 display frames before release
- Distinct arc geometry per action type — parry recovery arc and attack recovery arc are geometrically different, distinguishable by motion path alone

**Avoid:** Bright, saturated environment palette — warm stone, mossy greens, torchlight ambers. Parry Me's environment is cold engineering, not an inhabitable space. An arena that could be described as "atmospheric" is probably too warm and saturated.

**Decision test:** When two animation timings feel equally correct, choose the one with the longer impact hold.

---

### Reference 3 — Blasphemous (The Game Kitchen, 2019)

**Extract: environmental storytelling through consequence geometry.**

Blasphemous communicates history without text through damage evidence, scale anomalies, and rigorous value segregation between background mass (low value, recessed) and foreground threat (high value, outlined). Background columns and vaulted ceilings read as silhouettes of mass — not surfaces of detail. Damage evidence appears at force-height, not ground level.

Specific techniques:
- Architectural elements as silhouettes of mass — design for what survives at game distance; add detail only up to the point where the silhouette reads without it
- Scale wrongness as storytelling: one deliberately wrong-scale prop per arena (per Section 6.4)
- Damage evidence at force-height (chest-level, embedded) rather than ground-level (lying flat)

**Avoid:** Dense religious iconography, decorative surface carving, hung cloth, elaborate ornament. Parry Me's Containment Culture is functional engineering, not worship. If a prop cannot exist in a purpose-built containment facility, it is wrong for this world.

**Decision test:** When considering a prop, ask: "Is this evidence of the boss's existence, or decoration?" Evidence stays. Decoration is cut.

---

### Reference 4 — Hiroshige, "One Hundred Famous Views of Edo" (1856–1858)

**Extract: near-black ground with isolated high-value focal subject as a complete compositional grammar.**

Hiroshige's night scenes — particularly "Fireworks at Ryogoku" and "Sudden Shower over Shin-Ohashi Bridge" — use near-black or deep-value grounds at 60–75% of the image plane, with a small number of high-value subjects that carry the entire visual weight. The near-black is not flat or empty — it has subtle temperature variation and spatial depth — but the value gap between ground and subject is absolute and maintained throughout.

This reference provides historical authority for a principle that is easy to second-guess in solo production: a dark-ground, isolated-subject composition is a *complete aesthetic system*, not a limitation of pixel art or budget.

Specific techniques:
- The boss as the single high-value focal subject; all other elements exist within a value range that supports rather than competes
- Near-black with chromatic lean variation, never flat fills (per Section 4.1 Void Black rules)
- Restraint as authority: when an arena feels visually thin, reduce surrounding luminance — do not add environmental detail

**Avoid:** Decorative foreground framing elements (branches, hanging fabric, architectural silhouettes at frame edges). Parry Me's frame edges are owned by the HUD. Peripheral frame space is UI territory, not environmental composition territory.

**Decision test:** Cover all elements except the boss sprite. If the boss reads strongly in isolation, reduce surroundings. If the boss reads weakly, fix the boss sprite — do not add environment to compensate.

---

### Reference 5 — Saul Bass, theatrical poster work (1954–1995)

**Extract: silhouette as complete visual argument; limited palette as hierarchy discipline.**

Bass's poster designs ("Vertigo," "Anatomy of a Murder," "The Man with the Golden Arm") demonstrate that a filled silhouette, without interior detail, can communicate character, threat, and power completely. His work establishes the thumbnail test as a professional-grade design gate, not a hobbyist shortcut. Additional colors were available to him and were routinely declined — because additional colors dilute visual hierarchy.

Specific techniques:
- Thumbnail test as the primary boss design validation step: 64×64px, solid fill, any background. If unambiguous, development may continue.
- When an element "needs" a new color to read correctly, solve the hierarchy problem first — a new color is a symptom, not a solution
- Geometric reduction: player's compressed triangle and boss 3-axis grammar are this principle applied to pixel art

**Avoid:** Diagonal composition energy in UI and environmental design. Bass's posters use high-energy diagonals for cinematic promotion. In Parry Me, diagonal belongs only to attack telegraphs and boss threat vectors — it is the visual signal that danger is present. Diagonal in UI or environment noise-floors this signal.

**Decision test:** If a boss feels visually complex but not authoritative, fill the silhouette solid at 64×64px. If the result is ambiguous, the problem is shape — not detail, not color, not animation.

---

### Cross-Reference Decision Matrix

| Design Decision | Primary Reference | Key Principle |
|---|---|---|
| Boss attack telegraph pose | Nine Sols | Hard state commitment — first frame reads as threat |
| Player animation timing | Dead Cells | Hold > motion; impact freeze is weight |
| Environmental prop inclusion | Blasphemous | Evidence of boss, not decoration |
| Boss vs. background value | Hiroshige | Hard subject/ground gap; reduce surroundings first |
| Boss silhouette validation | Bass | Thumbnail test is the gate, not the polish |
| New color in palette | All | Which of the 5 load-bearing colors does it replace? |
| Arena "feels thin" | Hiroshige | Reduce luminance around boss; do not add detail |
| Small-sprite readability | Dead Cells | Arc geometry survives where pixel count does not |
| Combat ambiguity | Nine Sols + Bass | Commit the pose; fill the silhouette; effects are secondary |
| Arena density | Blasphemous | Evidence density, not decorative density |
