# 0003 — Agentify an existing screen or flow

Status: verified
Milestone: M1
Covers: `docs/01-approach.md` (What changes, When to use it, Terms); `docs/02-workflow.md` (Existing screen or flow, Output order); `docs/04-packaging.md` (Frontmatter and triggers, Progressive disclosure); `PRODUCT.md` (Scope, Success signals)
Next step: Complete — retrofit entry shipped, smoke briefs S7–S8 passed, slice closed and spec frozen. Next: 0004-states-and-failures.

## Goal

Real briefs usually start from a screen or flow designed the old way, not from a blank agentic product. Give the skill an explicit entry for retrofits: map today's steps, choose per step among leave manual, assist inline, delegate with approval or run in background, and keep the existing flow as the fallback — without bolting a chat panel or an AI button onto an untouched screen. Serves `PRODUCT.md` principle "Surface per step, not per app" and "Contract before screens".

## Scope

- New runtime reference `skills/agentic-design-skill/references/retrofit.md`: read before the loop when the brief is an existing screen, flow or static feature; defines the step ledger and its dispositions, the leave-manual option, keeping the old path as fallback, simplifying what the agent takes over, contract only for delegated steps, and red flags against bolt-on AI.
- `skills/agentic-design-skill/SKILL.md`: trigger phrase in the description for retrofits; a short "Starting from an existing screen or flow" section pointing to the reference; step ledger first in output order; two retrofit red flags.
- Truth updates: `docs/01-approach.md` retrofit sentence and `Step ledger` term; `docs/02-workflow.md` retrofit entry and output order; `docs/04-packaging.md` trigger and progressive disclosure; `PRODUCT.md` scope, reference count, success signal; `README.md` skill contents row.
- `specs/README.md`: add `0003` row and shift pending rows (states 0004, trust 0005, constrained generation 0006, implementation notes 0007, rubric 0008, examples 0009); update coverage map.

## Out of scope

- State × surface matrix and failure catalogue (pending 0004).
- Approval, undo, escalation depth (pending 0005).
- Generative UI freedoms and catalogue rules (pending 0006).
- Library names and implementation notes (pending 0007).
- Review rubric and evals (pending 0008); worked examples per surface and a retrofit example (pending 0009).

## Contract delta

- Payload adds `references/retrofit.md`; for retrofit briefs the output order gains a leading step ledger before the framing.
- Frontmatter description adds the retrofit trigger; no contract fields or gates change.

## Approach

- Write the retrofit reference as a short behavior playbook: map today, step ledger with four dispositions, old path as fallback, simplify taken-over steps, contract only for delegated steps.
- Wire `SKILL.md` with the minimum entry section, output-order item and red flags; keep under 200 lines.
- Fold truth into owning docs, renumber pending rows, record sources already owned by `03-vocabulary.md`.
- Verify with two fresh-agent smoke briefs written as legacy UI descriptions: one screen (S7) and one multi-screen flow (S8).

## Tasks

- [x] T0 start spec, add row and renumber pending rows in `specs/README.md`
- [x] T1 write `skills/agentic-design-skill/references/retrofit.md`
- [x] T2 wire `SKILL.md` entry, output order, red flags, trigger
- [x] T3 fold truth into `01-approach`, `02-workflow`, `04-packaging`, `PRODUCT.md`, `README.md`
- [x] T4 run `node scripts/spec-audit.mjs --strict` and smoke briefs S7–S8 on fresh agents
- [x] T5 record findings, close spec verified, sync Open Design snapshot, commit

## Verification

- `node scripts/spec-audit.mjs --strict` exits 0.
- `skills/agentic-design-skill/references/retrofit.md` exists, defines the step ledger with the four dispositions, leave-manual and fallback rules and red flags; contains no vendor or API names.
- `SKILL.md` has the retrofit trigger in frontmatter, the entry section, step ledger in output order and stays under 200 lines.
- Fresh-agent smoke briefs with legacy briefs only:
  - S7 screen — CRM Lead page (filters table, contact card, "Assign seller" button): output starts with a step ledger; at least one step stays manual or is removed/simplified; list all four dispositions where relevant; no chat thread or prompt box unless negotiation is justified; existing page remains the manual fallback; delegated steps get contract, surface, states and failures; all six gates.
  - S8 flow — four-screen returns flow (choose order, reason, photos, refund method, confirm): output starts with a step ledger; steps are merged or eliminated where the agent takes over; refund above a threshold requires approval; photos and reason handled without per-field AI buttons; manual fallback path stays; delegated steps get contract, surface, states and failures; all six gates.
- Both briefs pass when the old static screen is not left untouched with an added AI panel, every disposition has a reason from cost of error and reversibility, and artifacts precede any wireframe.

## Findings

- (while doing) Started after user review asked for smoke tests in the "old interface brief → how would you make it agentic" direction, at full-screen and multi-screen flow scope, not only small additions to an existing UI.
- (while doing) S7 (CRM Lead page) passed. Step ledger first: search and note-editing left manual; today's queue as canvas on the table itself; contact summary inline with clickable sources; assignment inline with recommended seller, confirmation and manual dropdown fallback; cooling-lead watch ambient opt-in. Thread explicitly not used and the output says why; six states per surface; three failure classes with deterministic fallbacks; all six gates, with the critic pass moving the seller proposal into the card, adding citations, adding a controls panel and declaring limits.
- (while doing) S8 (four-screen returns flow) passed. Step ledger first: order choice left manual; reason/note and photos as inline assistance (the reason suggested from a sentence, photo checklist only for what the policy requires, missing shot requested in place); method and confirmation inline on the summary with explicit approval for the irreversible send. No background step, with the reason stated. Simplifications named: mandatory note for everyone dropped, fixed 1–3 photo obligation replaced by policy-required shots, blind refund options replaced by verified availability. Fallback reopens the original four-screen flow preserving input; states, failure table and all six gates pass.
- (while doing) Observation: both agents added the optional wireframe after the gates even though the legacy brief only said to make the flow agentic; artifacts still came in order. Accepted as a design request; if wireframes must stay strictly opt-in, tighten the closing line in a later slice.
