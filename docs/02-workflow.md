# 02 — Workflow

The skill runs one loop before any screen exists. Steps 1–4 produce artifacts even when the user asked only for the final screens; step 5 decides whether UI work may start.

## Trigger

An agent loads the skill when the user asks to design or prototype an agentic product or feature (an AI assistant, copilot, task agent or flow where the agent acts for the user), or asks how such a surface should work. The frontmatter description carries these triggers; packaging rules are in [`04-packaging.md`](04-packaging.md).

## Existing screen or flow (retrofit)

When the brief starts from an existing screen, flow or static feature to make agentic, the first artifact is a **step ledger**: each existing step, what happens today, its disposition (leave manual, assist inline, delegate with approval, run in background), its surface and why. The rules live in [`references/retrofit.md`](../skills/agentic-design-skill/references/retrofit.md):

- Map today's flow before proposing anything; leave-manual is a valid disposition.
- Justify each disposition from cost of a wrong result and reversibility, not from a preference for chat or AI.
- Keep the existing manual path as the deterministic fallback; simplify or remove steps the agent takes over.
- Write the Interaction Contract, surface map and state sheet only for delegated steps; if none is delegated, stop.

## Loop

### Step 1 — Frame the job

Ask three questions, adapted from Apple's ML role axes, and keep the answers to three lines:

- **Cost of a wrong result** — is the AI feature critical or complementary? This sets tolerance for errors.
- **Proactivity** — does the agent act without being asked, and how much interruption can the user accept?
- **Data sensitivity** — does the step touch private data, money or permissions, and how much control does that demand?

### Step 2 — Interaction Contract

Fill [`references/interaction-contract.md`](../skills/agentic-design-skill/references/interaction-contract.md) before any screen, component list or code. The contract stays within one page; when the scope does not fit, split the design or cut scope rather than growing the form. Unknowns are written as explicit `Assumption:` lines, not skipped.

### Step 3 — Surface map

For each delegated step choose one primary surface — **thread**, **canvas**, **inline control** or **ambient** — and name its controls with the vocabulary in [`03-vocabulary.md`](03-vocabulary.md) (lookups: [`references/patterns.md`](../skills/agentic-design-skill/references/patterns.md) and [`references/surfaces.md`](../skills/agentic-design-skill/references/surfaces.md)). The surface playbooks state what each surface is for, when it loses to another and what its part of the state sheet covers. Each row states the user's job and why that surface serves it. Rules:

- Chat/thread is a legitimate default; a canvas, inline control or ambient surface must earn its place by the user's job, and its playbook names when it would lose to another surface.
- Pick per step, not per app: one journey can use several surfaces. When the journey hands off, name the handoff.
- Describe a surface in its own verbs; do not simulate thread habits inside a notification, an inline action or a canvas.
- Pick only controls that change a decision in the contract; drop the rest.
- When a step uses a thread, asks structured questions or delegates to a subagent, apply [`references/agent-transcript.md`](../skills/agentic-design-skill/references/agent-transcript.md): questions as forms anchored to the answer place, folded routine work, visible sub-runs, and the thread's reference object kept in view.

### Step 4 — State and failure sheet

For each step's surface, in that surface's own terms, state what the user sees and can do in six plain states: **thinking**, **working** (a tool running), **waiting for you**, **blocked**, **done**, **failed**. Routine thinking and tool steps may fold into one expandable trace with a derived summary; questions, permission outcomes, failures, notices and subagent runs are never folded. User options to allocate where they belong: stop, redirect, correct, retry, undo, ask why. Always cover at least three concrete failures — a tool timeout, a missing permission or connection, and an off-schema or partial result — each with a deterministic fallback: the screen never goes blank, the user's input survives, and a manual or partial path stays usable. This MVP stays in plain behavior language; delivery mechanics (transport, latency budgets, announcement behavior) are out of scope.

### Step 5 — Critic pass

Before wireframes, components or code, answer six yes/no gates. The gates are plain-language distillations of selected Microsoft HAX guidelines. A "no" sends the agent back to the contract, surface map or state sheet; rerun the failed gate after the fix.

| Gate | Question | HAX source |
|---|---|---|
| Capability | Can a first-time user tell what the agent can do, and how well? | G1, G2 |
| Control | Can they invoke, dismiss and redirect it easily in context? | G7, G8 |
| Correction | Can a wrong result be corrected easily, with a visible effect? | G9 |
| Explanation | Can they tell what the agent did and why, at the level the job needs? | G11 |
| Global control | Are memory, data and permissions managed from a visible place? | G17 |
| Change | If behavior changes over time, is the user told? | G18 |

Only when all six pass may wireframes, flows or code follow — and only if the user asked for them. The MVP uses yes/no gates, not a numeric score.

## Output order

For a retrofit the step ledger comes first. The agent delivers: framing (3 lines) → Interaction Contract → surface map table → state and failure sheet → then, optionally, wireframes/flow/code. A full run is shown in [`examples/worked-example.md`](../skills/agentic-design-skill/examples/worked-example.md).

## Boundaries

The loop is complete for the MVP at behavior level. Depth is deliberately deferred to later slices: detailed state lifecycle and delivery/accessibility mechanics, trust and reversibility reference, constrained generative composition, scored review rubric and evals, example library. The scope itself is owned by [`PRODUCT.md`](../PRODUCT.md); pending work is indexed in [`specs/README.md`](../specs/README.md).