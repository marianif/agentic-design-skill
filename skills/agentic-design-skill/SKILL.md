---
name: agentic-design-skill
description: Design agentic product experiences with a contract-first loop. Use when asked to design or prototype a product, feature or flow where an AI agent acts for the user — an AI assistant, copilot, task agent, tool-using or generative feature, or any interface with delegation and human-in-the-loop approval — or when making an existing screen, flow or static feature agentic — before choosing screens or components.
---

# Agentic Design Skill

Agentic products put an actor between the user's intent and the outcome. Treat the interface as a negotiation surface, not a set of pages. Screens are the last artifact, not the first.

Use this skill for design and prototyping. It applies whenever AI does work for the user; skip it for static UI with no delegated or generative step.

## Starting from an existing screen or flow

If the brief is an existing screen, flow or static feature to make agentic, do not start with the contract. Read `references/retrofit.md` and produce a one-table **step ledger** first: each existing step, its disposition (leave manual, assist inline, delegate with approval, run in background), surface and why. Leave-manual is a valid answer; do not add a chat thread or an AI button unless a step's job needs it. The existing manual path becomes the fallback, and steps the agent takes over are simplified or removed, not kept beside it. Then run the loop below for delegated steps only.

## The loop

Run the five steps in order. Produce steps 1–4 as visible artifacts even if the user asked only for screens. If the scope is too big for one contract, say so and narrow it.

### 1. Frame the job (3 lines)

Answer in three short lines:

- Cost of a wrong result: critical or complementary, and why.
- Proactivity: can the agent act unasked, and how much interruption can the user take?
- Data sensitivity: does the step touch private data, money or permissions?

### 2. Write the Interaction Contract

Read `references/interaction-contract.md` and fill it in. It is one page; mark unknowns as `Assumption:`. Do not draw, list components or write code before it exists.

### 3. Choose a surface per step

Read `references/patterns.md` and `references/surfaces.md`; when a step asks structured questions, delegates to a subagent or uses a thread, also read `references/agent-transcript.md`. For each delegated step pick one primary surface — thread, canvas, inline control or ambient — and name the controls you need using the six pattern families. Put it in a table:

| Delegated step | Surface | Vocabulary | Why this surface |
|---|---|---|---|
| ... | ... | ... | ... |

Rules:

- Chat/thread is the default and a valid answer. A canvas, inline control or ambient notice must earn its place by the user's job; the surface playbook says when it wins and when it loses to another surface.
- Decide per step, not per app: a journey may switch surfaces. When it does, name the handoff (for example thread → inline apply or run → return summary).
- Describe each surface in its own verbs (`references/surfaces.md`); do not carry thread habits into inline, canvas or ambient.
- Keep only controls that change a decision in the contract. Drop decoration.
- Never invent a capability: if a pattern needs data or a permission the product does not have, say so.

### 4. State the states and failures

For each step's surface, in that surface's own terms, write what the user sees and can do in six plain states: **thinking**, **working** (a tool running), **waiting for you**, **blocked**, **done**, **failed**. Place user options where they matter: stop, redirect, correct, retry, undo, ask why.

Cover at least three concrete failures and their deterministic fallback:

- a tool timeout or outage;
- a missing permission or connection;
- an off-schema or partial result.

A fallback never shows a blank screen, preserves the user's input, and leaves a manual or partial path usable. Stay at behavior level: do not design transport, latency or announcement mechanics.

### 5. Run the critic pass

Answer six yes/no gates. Any "No" sends you back to the contract, surface map or state sheet: fix the design, not the wording, then recheck.

1. **Capability** — Can a first-time user tell what the agent can do, and how well?
2. **Control** — Can they invoke, dismiss and redirect it easily in context?
3. **Correction** — Can a wrong result be corrected easily, with a visible effect?
4. **Explanation** — Can they tell what the agent did and why, at the level the job needs?
5. **Global control** — Are memory, data and permissions managed from a visible place?
6. **Change** — If behavior changes over time, is the user told?

Show the six gates with pass or fail. Only when all six pass may you produce wireframes, flows, component specs or code — and only if requested.

## Output order

1. Step ledger (only when starting from an existing screen or flow)
2. Framing (3 lines)
3. Interaction Contract
4. Surface map (table)
5. State and failure sheet
6. Optional: wireframes, flows or code

Stop after the state sheet if the user asked only for the plan; proceed to wireframes when the brief asks for screens, a prototype or code. Write output copy in the user's language.

A complete run on a sample brief is in `examples/worked-example.md`.

## Red flags in your own output

- Jumping to a screen, component list or code before the contract exists.
- A retrofit step ledger where nothing stays manual and nothing is simplified or removed.
- A chat panel or AI button bolted onto an untouched screen.
- Picking a surface per app ("the app has a chat") instead of per step.
- A surface map row without a user job behind it.
- A happy path with no blocked or failed state, or an apology text where a fallback should be.
- A wall of raw tool rows or thinking in place of a folded, expandable trace.
- A question asked as blank prose, or a pending question or decision hidden inside routine progress.
- Nine controls where two would decide the matter.
- Padding the document with vocabulary terms instead of using them.