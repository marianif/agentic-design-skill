# PRODUCT.md

## What it is

Agentic Design Skill is a portable design skill for agents. It changes how an agent approaches products where an AI agent acts on the user's behalf: before drawing screens it writes a short interaction contract, chooses a surface per job, names the states and failures the user will live through, and only then wireframes. The skill ships as `SKILL.md` plus five references and one worked example, and works in any harness that loads `SKILL.md` skills, with Open Design as the primary target.

## Why

Design skills and agents default to a static-UI habit: pages, components, a chat box attached. Agentic products fail differently. The interface has to make delegation legible, show what the agent is doing, let people correct or stop it, and degrade cleanly when a tool fails or a permission is missing. Most design agents jump straight to screens and never write those decisions down. This skill exists to force a different order of work, not to teach a large taxonomy.

## For whom

- Design agents in a harness, primarily Open Design, asked to design an agentic product or feature from a brief.
- Any general coding agent that loads `SKILL.md` skills and is about to design or prototype an AI or agent surface.
- People installing the skill into their agent who want to grasp the approach quickly.

## Scope

- **In now:** MVP 0001 — the contract-first loop, surface choice per step with a compact Shape of AI vocabulary, plain-language states and failures, a six-question critic pass, one worked example, Agent Skill packaging. 0002 — surface playbooks for thread, inline control, canvas and ambient: when each wins and loses, its own verbs and its state-sheet coverage. 0003 — agentifying an existing screen or flow: step ledger, leave-manual option, existing path as fallback, no bolt-on AI. 0004 — agent transcript: structured question cards and interviews, quiet working state, folded expandable activity trace, nested subagent cards, thread workspace with context pane, explicit mode and scope.
- **Not now:** state × surface matrix and failure catalogue (0005), trust and reversibility reference (0006), constrained generative composition (0007), implementation notes naming concrete libraries (0008), scored review rubric and evals (0009), an example library (0010). Kept as pending rows in [`specs/README.md`](specs/README.md).

## Principles

- **Contract before screens.** No wireframe, component list or code until the Interaction Contract exists.
- **Surface per step, not per app.** Chat is a legitimate default; a canvas, inline control or ambient notice must earn its place with a user's job.
- **Name reality.** Every step names what the user sees while the agent works, waits, is blocked or fails, and what they can do about it.
- **Quiet routine work, explicit decisions.** Thinking and tool steps fold into an expandable trace; questions, permission outcomes, failures and subagent runs never hide inside routine progress.
- **Explain the approach, don't compile an encyclopedia.** If a rule needs a paragraph of engineering, it is out of the MVP. One decision point beats ten terms.
- **Borrow vocabulary, never text.** Third-party patterns are paraphrased and cited, with their licence respected.

## Success signals

- A fresh agent given a brief and the skill produces an Interaction Contract before any UI artifact, in three smoke briefs out of three.
- Each chosen surface is justified by the user's job; at least one brief legitimately keeps chat as its only surface.
- State and failure coverage names the six plain states and at least three concrete failures (tool timeout, missing permission, off-schema or partial result).
- Surface choices hold: inline, canvas and ambient briefs are answered without falling back to a chat thread.
- Retrofit briefs produce a step ledger before the contract, keep at least one step manual or removed, and never bolt a chat thread onto an untouched screen.
- Agent-transcript briefs turn missing input into a structured question with decline and cancel, and fold routine work without hiding a question, permission or failure.
- `node scripts/spec-audit.mjs --strict` passes.
- A newcomer reading [`README.md`](README.md) can state the difference in under two minutes.

## Constraints and risks

- **Source licences:** Shape of AI is CC-BY-NC-SA (paraphrase with attribution, no copied descriptions); Microsoft HAX, Google PAIR and Apple HIG are cited only; Lantern is first-party MIT practice and only behaviour patterns are paraphrased.
- **Over-prescription:** too many gates turn the skill into a form. Keep the loop to five steps and six gates in the MVP.
- **Technical creep:** accessibility mechanics, latency thresholds and evaluation scoring are deliberately deferred.
- **Overlap:** `design-brief-for-agent` already covers brief → prototype → review; this skill is a companion layer for agentic surfaces, not a fork of that workflow.