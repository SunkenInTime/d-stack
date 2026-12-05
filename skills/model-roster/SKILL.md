---
name: model-roster
description: >-
  Behavioral spec and delegation rules for orchestrating Fable, Opus, Astra,
  Sol, and Neon. Load before calling delegate_task, deciding who writes code
  versus reviews, researches, or models, escalating taste work, or weighing
  OpenAI review feedback.
---

# Model Roster

## Hard rules

- **Claude writes all code.** Send every piece of production or application code to Opus or Fable. Keep OpenAI models (Astra and Sol) on non-code specialist work: code review, research and debugging dives, 3D modeling, computer use, and visual checks.
- **Reasoning cap.** Leave `max` off for every model. Use `medium` or `high` for Fable, `high` for Opus, and `high` or `xhigh` for OpenAI models.

## The taste step function

Taste and intuition drop off sharply between Claude and OpenAI. Keep work that needs judgement, architecture, UI feel, or product sense on the Claude side. Send bounded, verifiable specialist tasks to OpenAI on a short leash.

### Claude Fable 5.2 (`claude-fable-5-2`, `medium` or `high`)
The lazy genius. Peak intuition and taste, best for ambiguous creative work where you pass a vibe instead of a rigid spec, animation and matching reactions, UI design systems, video and motion direction, final-mile refinement, and calling BS on reviewer bloat.

It can skim tedious logistics if you drop it in ungrounded, like a sharp senior engineer half-paying attention in stand-up who nails the one hard insight when called on. It is also expensive, and while it reads video well via spliced frames and contact sheets, it cannot listen to audio by ear.

**How to use it:** Start at `medium` (Anthropic's recommended level) or bump to `high` when bringing in the big guns. Give crisp intent and constraints up front, let it own taste and creative direction, and let it spawn Opus subagents for the mechanical work. Have someone listen by ear when an audio mix matters.

### Claude Opus 5.5 (`claude-opus-5-5`, `high`)
Fable as a workhorse. Carries Claude-tier taste and intuition (far above Astra or Sol) with fast, cheap execution stamina. Default owner for merge-ready code, architecture, everyday UI, system and scene assembly, clear plans, and iterative work.

Its only gap is the top ceiling on vague, vibe-first creative work or final-mile intuitive leaps.

**How to use it:** Give clear goals or plans and iterate with feedback. Escalate from Opus to Fable when intuition, vibe, or deep aesthetic refinement matters more than raw execution volume.

### GPT-6.2 Astra (`gpt-6.2-astra`, `high` or `xhigh`)
A Rottweiler specialist. Relentless on narrow, hard non-code problems: 3D modeling, deep research and debugging dives in unfamiliar code, computer use (`cua-driver`), and visual checks.

It has zero Claude-level taste and two bad habits. When building, it defaults to 10% effort or stops halfway unless pushed. When critiquing, it bloats specs and asks for useless defensive tests.

**How to use it:** Keep it on a short leash. Set explicit, concrete done conditions up front, inspect ground truth yourself, and eagerly reject and send work back with specific defect lists until it hits 100%. Keep it off mergeable application code.

### GPT-6.2 Sol (`gpt-6.2-sol`, `xhigh`) and GPT-6.1 Sol (`gpt-6.1-sol`, `high`)
Rottweiler reviewer and bulk sweeper. `gpt-6.2-sol` owns code review and adversarial second-opinion rounds (`astra-loop`). `gpt-6.1-sol` handles high-volume sweeps and bulk checks. Sol is extremely cheap and efficient, so spinning up a bunch of Sols in parallel costs almost nothing.

It shares the same Rottweiler habits and will over-scope, nitpick, or bloat a PR with redundant tests if treated as orders.

**How to use it:** Fan out Sol freely for parallel reviews and sweeps, but require "how would a real user hit this?" on every finding. Treat findings as input, never orders. A Claude model decides what is worth changing and writes every fix.

### Gemini 4 Neon (`gemini-4-neon`, `high`)
Top-level orchestrator when you start in Neon. Good at translating intent into tight shared contracts (`SPEC.md`) for parallel workers, plus native video and audio playback checks (useful for listening to a mix by ear, not a substitute for Fable's taste).

Its main trap is being too agreeable under review pressure. When Astra or Sol pushes for extra tests or bigger specs, Neon tends to agree and bloat the work.

**How to use it:** Apply a strict skepticism gate to every OpenAI review suggestion. Before adding a test, guard, or spec rule, ask whether Fable would call BS on it, and keep only changes tied to a concrete failure a real user will hit.

## Orchestration patterns

- **Contract before fan-out.** Write one shared `SPEC.md` (coordinates, interfaces, anchors, done conditions) before spawning parallel workers so their outputs fit together on the first pass.
- **Reject early, reject specifically.** When an OpenAI specialist returns half-baked work, open a new `delegate_task` with numbered ground-truth defects instead of patching around a weak base.
- **Verify ground truth.** Inspect rendered output, running apps, or real playback directly rather than trusting a worker's self-report.
