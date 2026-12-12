---
name: model-roster
description: >-
  Optional reference for multi-model orchestration when you are explicitly
  orchestrating across models (such as from Neon) or deciding how to split
  specialist work. Do not load for normal single-agent tasks.
---

# Model Roster (Optional Reference)

## When to use this (non-binding)

- **Default to doing the work directly.** Only orchestrate or delegate when the user asks for it, when running in Neon on a multi-step build that wants an orchestrator, or when a task genuinely needs another model's specialty (like desktop computer use, 3D modeling, or an independent review).
- **Treat this as loose heuristics, not hard rules.** New models drop often and may supersede the older model names and habits listed below. Call `orchestrator_capabilities` to see what models are actually available instead of forcing stale IDs.
- **Reasoning cap.** Leave `max` off unless the user asks for it.

## Rough model-family tendencies

### Claude workhorse models (e.g. Opus tier, `high`)
Strong default for coding, architecture, and ongoing UI work when orchestrating. Smart, fast, and good at taking feedback. Once a visual direction is set, it handles ongoing UI additions and refinements cleanly without needing a heavier model.

### Claude high-taste / creative models (e.g. Fable tier, `medium` or `high`)
Useful for narrow creative-foundation edge cases when there is no visual basis yet, vague creative direction from scratch, animation/motion direction, or calling BS on bloated review feedback. Expensive and slower; hand ongoing execution back to a workhorse model once the direction is set.

### OpenAI specialist models (e.g. Astra tier, `high` or `xhigh`)
Strong on bounded, verifiable tasks: deep debugging dives, 3D modeling, desktop computer use (`cua-driver`), visual checks, and quick throwaway scripts. Works best with explicit, concrete done conditions and direct ground-truth checks rather than open-ended taste calls.

### OpenAI reviewer / sweeper models (e.g. Sol tier, `high` or `xhigh`)
Cheap and efficient for parallel code reviews and bulk sweeps. Can over-scope or ask for redundant defensive tests if treated as orders, so require "how would a real user hit this?" on every finding and treat findings as input, not orders.

### Gemini orchestrator models (e.g. Neon tier, `high`)
Good top-level orchestrator when you actually want orchestration: write a tight shared `SPEC.md` before fanning out workers, delegate coding/specialist work as needed, and run native video/audio playback checks when listening by ear helps. Watch out for being too agreeable under review pressure and bloating scope.

## Useful orchestration habits (when orchestrating)

- **Contract before fan-out.** Write one shared `SPEC.md` (interfaces, coordinates, done conditions) before spawning parallel workers so outputs fit together.
- **Reject early, reject specifically.** If a delegated worker returns incomplete work, re-delegate with concrete ground-truth defects instead of patching around a weak base.
- **Verify ground truth.** Check rendered output, running apps, or real playback directly rather than trusting a worker's self-report.
