---
name: project-parry-me-ux-context
description: UX constraints, HUD direction, and interaction requirements established for Parry Me
metadata:
  type: project
---

Game: Parry Me — 2D dark pixel art sidescrolling boss rush, PC only (keyboard/mouse + gamepad, primary: gamepad).

**Established visual/UX constraints from art direction:**
- Visual weight hierarchy: Boss > Player > Parry feedback > UI > Environment
- UI luminance: value 30–50 during active combat (never competes with boss)
- Stance meter: peripheral vision readable, warm accent color, prominent placement — core design requirement
- Parry confirm: white flash value 92–100, 3 frames max — most protected signal in color system
- HUD shapes: strict rectangles (health/stance), beveled card (modifiers), radiating wedge (parry confirm)
- Boss health: thin strip at top of screen

**Core loop UX demands:**
- Player must simultaneously watch boss (telegraph), track own position, and monitor stance meter
- Parry system: timed window, visual + audio confirmation on success
- Stance meter: fills per parry, player decides when to release (strategic micro-decision)
- Modifier cards: 3 options between bosses, gamepad navigable — not during combat
- Death: instant → immediate respawn, zero friction, no menus

**Why:** The game's core fantasy is comprehension and rhythm mastery. UI that demands direct attention breaks the flow state. All HUD elements must serve without interrupting.

**How to apply:** Prioritize peripheral-safe placement patterns. Flag any UI proposal that adds cognitive load during active combat. Modifier screen is the only moment of full UI attention — design it with care but it has a relaxed budget.
