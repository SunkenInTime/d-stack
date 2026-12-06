---
name: model-roster
description: >-
  Behavioral spec and delegation rules for orchestrating Opus, Fable, Astra,
  Sol, and Neon. Load immediately when starting a coding or build task in a
  non-Claude model (orchestrator mode), delegating work, deciding between Opus
  and Fable, or weighing OpenAI review feedback.
---

# Model Roster

## Hard rules

- **Claude writes all load-bearing code.** Send every piece of kept, mergeable production or application code to Opus or Fable. If you are running as Neon, Astra, or another non-Claude model on real codebase work, default to orchestrator mode from turn 1 and delegate coding automatically rather than writing kept code yourself. Throwaway code, quick one-off scripts, and random things thrown together that will not live in the codebase are fine for any model (including Astra) to write directly.
- **OpenAI handles specialist work and throwaway code.** Keep Astra and Sol off load-bearing codebase code, and use them for code review, research and debugging dives, 3D modeling, computer use, visual checks, or quick throwaway scripts.
- **Reasoning cap.** Leave `max` off for every model. Use `high` for Opus, `medium` or `high` for Fable, and `high` or `xhigh` for OpenAI models.

## The taste step function

Taste and intuition drop off sharply between Claude and OpenAI. Keep work that needs judgement, architecture, UI feel, or product sense on the Claude side. Send bounded, verifiable specialist tasks to OpenAI on a short leash.

### Claude Opus 5.5 (`claude-opus-5-5`, `high`)
Default owner for almost all coding and UI work. Opus is Fable as a workhorse: smart, intuitive, fast, and cheap, with Claude-tier taste far above Astra or Sol. It knows what to do across backend, frontend, architecture, everyday UI, features, scene and system assembly, and clear plans.

Once a visual basis or design direction is set, Opus handles all ongoing UI additions and refinements cleanly on its own. Do not treat Opus as backend-only or reach for Fable on routine UI work.

**How to use it:** Make Opus your default coding and UI delegate. Iterate with feedback. Escalate to Fable only in the narrow edge cases below where optimizing for peak intuition beats optimizing for speed and cost.

### Claude Fable 5.2 (`claude-fable-5-2`, `medium` or `high`)
The lazy genius, reserved for narrow intuition edge cases. Best when there is no visual basis yet and you are passing a vague creative vibe from scratch, for animation and matching reactions, video and motion direction, or rare taste edge cases where nailing the intuition on the first swing matters more than turnaround time. Also an elite BS detector against reviewer bloat.

It can skim tedious logistics if you drop it in ungrounded, like a sharp senior engineer half-paying attention in stand-up who nails the one hard insight when called on. It is expensive, and while it reads video well via spliced frames and contact sheets, it cannot listen to audio by ear.

**How to use it:** Start at `medium` (Anthropic's recommended level) or bump to `high` when bringing in the big guns. Give crisp intent and constraints up front, let it set the creative basis or handle the edge case, and hand ongoing UI and mechanical execution back to Opus once the basis is set. Have someone listen by ear when an audio mix matters.

### GPT-6.2 Astra (`gpt-6.2-astra`, `high` or `xhigh`)
A Rottweiler specialist. Relentless on narrow, hard problems: 3D modeling, deep research and debugging dives in unfamiliar code, computer use (`cua-driver`), visual checks, and quick throwaway scripts or prototypes.

It has zero Claude-level taste and two bad habits. When building, it defaults to 10% effort or stops halfway unless pushed. When critiquing, it bloats specs and asks for useless defensive tests.

**How to use it:** Keep it on a short leash. Set explicit, concrete done conditions up front, inspect ground truth yourself, and eagerly reject and send work back with specific defect lists until it hits 100%. Throwaway code and quick one-off stuff are fine for Astra to write directly, just keep it off load-bearing codebase code you plan to keep.

### GPT-6.2 Sol (`gpt-6.2-sol`, `xhigh`) and GPT-6.1 Sol (`gpt-6.1-sol`, `high`)
Rottweiler reviewer and bulk sweeper. `gpt-6.2-sol` owns code review and adversarial second-opinion rounds (`astra-loop`). `gpt-6.1-sol` handles high-volume sweeps and bulk checks. Sol is extremely cheap and efficient, so spinning up a bunch of Sols in parallel costs almost nothing.

It shares the same Rottweiler habits and will over-scope, nitpick, or bloat a PR with redundant tests if treated as orders.

**How to use it:** Fan out Sol freely for parallel reviews and sweeps, but require "how would a real user hit this?" on every finding. Treat findings as input, never orders. A Claude model decides what is worth changing and writes every fix.

### Gemini 4 Neon (`gemini-4-neon`, `high`)
Top-level orchestrator when you start in Neon. From turn 1 of a real codebase or build request, stay in orchestrator mode: write tight shared contracts (`SPEC.md`), delegate kept code and UI to Opus (or Fable only for narrow creative-foundation edge cases), and run native video and audio playback checks when listening by ear helps (not as a substitute for Fable's taste).

Its main trap is being too agreeable under review pressure. When Astra or Sol pushes for extra tests or bigger specs, Neon tends to agree and bloat the work.

**How to use it:** Apply a strict skepticism gate to every OpenAI review suggestion. Before adding a test, guard, or spec rule, ask whether Fable would call BS on it, and keep only changes tied to a concrete failure a real user will hit.

## Orchestration patterns

- **Orchestrate automatically on real codebase work.** When starting a coding or build task for kept code in Neon or Astra, delegate to Opus by default from turn 1 without waiting to be reminded. Skip delegation for quick throwaway scripts or one-offs.
- **Contract before fan-out.** Write one shared `SPEC.md` (coordinates, interfaces, anchors, done conditions) before spawning parallel workers so their outputs fit together on the first pass.
- **Reject early, reject specifically.** When an OpenAI specialist returns half-baked work, open a new `delegate_task` with numbered ground-truth defects instead of patching around a weak base.
- **Verify ground truth.** Inspect rendered output, running apps, or real playback directly rather than trusting a worker's self-report.
