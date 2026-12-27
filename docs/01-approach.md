# 01 — Approach

## The gap

Classic UI design assumes deterministic software: a job maps to a screen, the path is known, and states are edge cases. An agentic product inserts an actor between intent and outcome. The surface must carry negotiation, delegation, visible state, recovery and reversibility. A design agent without guidance jumps to screens and components; the result is a chat box glued onto a static UI and silence when a tool fails.

## What changes

Four shifts define the approach. They are the thing a user of the skill should notice first.

1. **Screens come last.** The order is Interaction Contract → surface map → state and failure sheet → wireframe or code (only if asked). No UI artifact is shown before the decisions exist.
2. **Surface per step, not per app.** A single delegated journey can use a thread to ask, a canvas to compare, an inline control to approve and an ambient notice to follow up later. Chat stays the default; any richer surface has to earn its place by a user's job. Each surface has a playbook that says when it wins, when it loses to another and what its state sheet covers.
3. **States are the design.** What the user sees while the agent thinks, runs a tool, waits for them, is blocked, fails or finishes — and what they can do there — is the substance, not a checklist added afterwards.
4. **Quiet routine work, explicit decisions.** Thinking and tool steps fold into one collapsed, expandable trace with a derived summary and a visible failed count. Questions, permission outcomes, failures, notices and delegated sub-runs never fold; the user can always see what needs them.

Agentifying an existing screen or flow starts from its current steps. Every step is left manual, assisted inline, delegated with approval or moved to the background; the old manual path stays as the fallback, and steps the agent takes over are simplified rather than kept beside it.

## What the user receives

The skill's outputs are artifacts in order: a three-line framing, the Interaction Contract, the surface map and the state and failure sheet. The contract records the job, the delegation boundary, the reversibility of each action, how the user will correct or recover, and the success signal; its fill-in template lives in [`references/interaction-contract.md`](../skills/agentic-design-skill/references/interaction-contract.md). Only after the six-question critic pass in [`02-workflow.md`](02-workflow.md) may wireframes or code follow.

## When to use it

- A brief asks for a product, feature or flow where an AI agent acts for the user: assistant, copilot, task agent, automation, generative feature, tool use.
- The brief starts from an existing screen, flow or static feature and asks to make it agentic.
- Someone wants a prototype or screen design for that kind of product.
- A general coding agent has to design an AI-facing surface before building it.

## When not to use it

- Static UI with no delegated or generative work.
- Generic brand, marketing-page or visual-system work.
- Brief writing for a design agent where agentic behaviour is not involved (that is a different workflow).
- Deep implementation tasks such as streaming transport, latency tuning or accessibility engineering; the MVP stays at behavior level.

## Terms used across the skill

- **Delegated step** — one unit where the agent does something for the user; the unit of design.
- **Interaction Contract** — the one-page record of what is delegated, how it can fail and what success looks like.
- **Surface** — thread, canvas, inline control or ambient notice; chosen per step and described in its own verbs.
- **Surface playbook** — the per-surface rules in [`references/surfaces.md`](../skills/agentic-design-skill/references/surfaces.md): when it wins and loses, and what its state sheet covers.
- **Step ledger** — the table of an existing flow's steps and their dispositions, surface and reason; the first artifact of a retrofit.
- **Activity trace** — the collapsed, expandable record of routine thinking and tool steps in a run, with a derived summary and failed count.
- **Question card** — a structured form the agent uses to ask for missing input; answer, decline and cancel are distinct acts.
- **Subagent card** — a nested, expandable child run with its own state, transcript and inherited limits.
- **State and failure sheet** — the plain six states and the fallbacks the user experiences.
- **Critic pass** — six yes/no gates that must pass before any screen.

The pattern vocabulary that names surfaces and controls lives in [`03-vocabulary.md`](03-vocabulary.md).

## Non-goals (MVP)

The skill is not an encyclopedia of patterns, not a scored audit rubric, not an accessibility or latency implementation guide, and not a replacement for a visual design system. The scope boundary is owned by [`PRODUCT.md`](../PRODUCT.md); future slices are rows in [`specs/README.md`](../specs/README.md).