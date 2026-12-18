# 0002 — Surface playbooks: thread, inline, canvas, ambient

Status: verified
Milestone: M1
Covers: `docs/01-approach.md` (What changes, Terms); `docs/02-workflow.md` (Step 3); `docs/03-vocabulary.md` (Surface research); `docs/04-packaging.md` (Progressive disclosure); `PRODUCT.md` (Scope, Success signals)
Next step: Complete — playbooks shipped, baseline smoke briefs S4–S6 passed, slice closed and spec frozen. Next: 0003-agentify-existing-flows.

## Goal

Keep the skill surface-agnostic. Chat-first library research showed how easily an agentic design turns into "design a chat thread"; each of the four surfaces gets its own playbook, and the loop asks for the surface's own verbs. Serves `PRODUCT.md` principle "Surface per step, not per app" and `docs/01-approach.md` change 2.

## Scope

- New runtime reference `skills/agentic-design-skill/references/surfaces.md`: one block per surface — thread, inline control, canvas, ambient — covering wins when, loses to, entry and scope, while it works, correction and undo, exit, fallback; plus cross-surface rules (handoffs, state lives in the artifact or run, native verbs, decisions where the user is, attention density).
- `skills/agentic-design-skill/SKILL.md`: step 3 reads the playbook and adds rules (argue the surface, name handoffs, own verbs); step 4 asks for the surface's own terms.
- Truth updates: `docs/01-approach.md` term "Surface playbook" and approach point; `docs/02-workflow.md` step 3 rules; `docs/03-vocabulary.md` surface research sources and licence notes; `docs/04-packaging.md` progressive disclosure; `PRODUCT.md` scope, deliverable count and success signal; `README.md` skill contents.
- `specs/README.md`: reorder pending rows around the surface-first sequence (states 0003, trust 0004, constrained generation 0005, implementation notes 0006, rubric 0007, examples 0008).

## Out of scope

- State × surface matrix and failure catalogue (pending 0003).
- Approval, undo, escalation depth (pending 0004).
- Generative UI freedoms and catalogue rules (pending 0005).
- Library names and implementation notes (pending 0006).
- Review rubric and evals (pending 0007); worked examples per surface (pending 0008).
- Vendor names, APIs and delivery mechanics in the runtime payload.

## Contract delta

- Payload adds `references/surfaces.md`; the step 3 surface map table and the contract fields stay unchanged.
- Step 3 of the loop now requires the surfaces reference, and step 4 requires the surface's own verbs.

## Approach

- Write the playbook as behavior rules only, drawing on non-chat research (HAX, Apple HIG, PAIR, Agentic UX, Yocco, product docs) and paraphrasing; no vendor or API names.
- Wire `SKILL.md` with the minimum: one extra read and three rules; keep it under 200 lines.
- Update owning truth docs and README in the same change; record sources in `03-vocabulary.md`.
- Verify with three fresh-agent smoke briefs whose natural surface is not thread, plus the audit.

## Tasks

- [x] T0 start spec, reorder pending rows in `specs/README.md`
- [x] T1 write `skills/agentic-design-skill/references/surfaces.md`
- [x] T2 wire `SKILL.md` step 3 and step 4
- [x] T3 fold truth into `01-approach`, `02-workflow`, `03-vocabulary`, `04-packaging`, `PRODUCT.md`, `README.md`
- [x] T4 run `node scripts/spec-audit.mjs --strict` and surface smoke briefs S4–S6 on fresh agents
- [x] T5 record findings, close spec verified, sync Open Design snapshot, commit

## Verification

- `node scripts/spec-audit.mjs --strict` exits 0.
- `skills/agentic-design-skill/references/surfaces.md` exists, has all four surface blocks with the seven aspects and the cross-surface rules; contains no vendor or API names (`grep -inE 'assistant-ui|useChat|copilot|vercel|openui|a2ui'` returns nothing).
- `SKILL.md` names the playbook at step 3, stays under 200 lines, frontmatter unchanged.
- All local links resolve (audit); payload still self-contained.
- Fresh-agent smoke briefs, each given only the brief and the skill folder:
  - S4 inline — an AI rewrite control on an existing field: primary surface inline only; no thread; state sheet in inline verbs; failure keeps the original.
  - S5 canvas — an AI workspace that compares campaign variants: canvas primary; handoff named where the user negotiates in thread; approvals on the artifact.
  - S6 ambient — a price-watch agent with a weekly digest: ambient primary; FYI/decision/blocked levels; paused approval findable; return summary.
- Each brief passes when artifacts 1–4 precede UI, the chosen surface fits the job and its "loses to" case is respected, the state sheet uses that surface's verbs, failures have deterministic fallbacks, and all six gates are answered.

## Findings

- (while doing) Started after an explicit anti-chat-bias review: chat-first library research (assistant-ui, AI SDK UI, CopilotKit, OpenUI/A2UI) was balanced with non-chat research (HAX, Apple HIG, PAIR, Agentic UX, Yocco, product docs) before any runtime change.
- (while doing) S4–S6 regression baseline on fresh agents passed with the playbook wired. S4 (inline rewrite control on a Description field): inline-only surface map, no thread, six states in inline verbs, blocked covers missing permission and unconsented AI, original text kept on every failure, all six gates. S5 (three landing-page variants board): canvas primary, thread only for the brief, approval on the artifact, manual editing declared as no-AI-pattern with the AI affordance withdrawn, handoffs named, four deterministic fallbacks, all six gates. S6 (price watch + weekly digest): ambient for daily check and digest, governance board, inline approval on the proposal, thread only for why/negotiation, notifications only for decision or blocked, paused proposal findable and retryable, partial list-update/send failure explicit, all six gates.
- (while doing) Observation for later slices: richer briefs produce long outputs (S5 ~19k characters, S6 ~24k; 7–8 map rows). Criteria still pass, but a future example or guidance pass may want one line asking to map only steps that change the contract and to merge manual steps. Not added to 0002 after verification.
