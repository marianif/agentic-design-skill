# 0004 — Agent transcript: questions, folded work, subagents and thread workspace

Status: verified
Milestone: M1
Covers: `docs/01-approach.md` (What changes, Terms); `docs/02-workflow.md` (Step 3, Step 4); `docs/03-vocabulary.md` (First-party practice — Lantern); `docs/04-packaging.md` (Progressive disclosure); `PRODUCT.md` (Principles, Scope, Success signals)
Next step: Complete — agent-transcript rules shipped, smoke briefs S9–S10 passed, slice closed and spec frozen. Next: 0005-states-and-failures.

## Goal

Bring the transferable agent-interface practice from Lantern into the skill as behavior rules: structured question cards and interviews, a quiet working state, a folded expandable activity trace, nested subagent cards, a thread workspace with a context pane, and explicit mode/scope. Serves `PRODUCT.md` principles "Name reality" and "Quiet routine work, explicit decisions"; keeps the skill surface-agnostic and behavior-level.

## Scope

- New runtime reference `skills/agentic-design-skill/references/agent-transcript.md`: quiet working state; folded activity trace (derived summary, failed count, live header, what never folds, tool rows, no synthetic reasoning); structured question cards and interview rounds (one field at a time, progress, validation, Other, answer/decline/cancel, records, expiry, fallback, confirmation before writes); subagent cards (nested state, inheritance, root stop, pending question attribution); messages and sources (safe markdown, copy, verified citations); thread as workspace (context chips, per-thread context pane, light thread rail, undo delete, stop before delete, history resume failure); explicit mode and scope.
- `references/patterns.md`: add first-party names from Lantern — Question card, Activity trace, Subagent card, Thread rail, Context pane, Mode switch — with a source note.
- `references/interaction-contract.md`: add `Subagents` under Delegation boundary and `When the agent asks` under Trust, correction, failure; expand `Visible while working` to ask what folds and what stays visible.
- `references/surfaces.md`: update the thread block (folded trace, structured questions, context pane, undoable delete) and add a cross-surface rule that questions stay explicit and structured.
- `SKILL.md`: read `references/agent-transcript.md` when a step asks structured questions, delegates to a subagent or uses a thread; two red flags (raw wall of tool rows; prose question or a decision hidden inside progress).
- Truth: `docs/01-approach.md` fourth shift "Quiet routine work, explicit decisions" plus terms Activity trace, Question card, Subagent card; `docs/02-workflow.md` steps 3–4; `docs/03-vocabulary.md` First-party practice — Lantern with MIT licence and access date; `docs/04-packaging.md` progressive disclosure; `PRODUCT.md` principles, scope, success signal, reference count; `README.md` skill contents and sources.
- `specs/README.md`: add `0004` row and shift pending rows (states 0005, trust 0006, constrained generation 0007, implementation notes 0008, rubric 0009, examples 0010); update coverage map.

## Out of scope

- State × surface matrix and failure catalogue (pending 0005).
- Approval, undo and escalation depth beyond what the transcript reference states (pending 0006).
- Constrained generative composition (pending 0007); library names and implementation notes (pending 0008); review rubric and evals (pending 0009); example library (pending 0010).
- Lantern implementation details: ACP, provider adapters, Rust/React/Tauri, storage keys, CSS tokens, test counts, Flow canvas, Trail and Lume.

## Contract delta

- Payload adds `references/agent-transcript.md`; `references/patterns.md` gains six first-party names with source note.
- Contract adds `Subagents` and `When the agent asks` fields; `Visible while working` prompt asks what folds and what stays always visible.
- Approach adds a fourth shift and three terms; no change to the five steps, six gates or output order.

## Approach

- Distil only behaviour rules from Lantern specs 0074, 0078, 0080, 0081, 0082 and 0085; paraphrase in our own words and cite as first-party MIT practice in `03-vocabulary.md`.
- Keep the reference surface-agnostic: questions apply wherever the agent asks, folded work wherever the agent runs, subagent cards wherever delegation is shown.
- Wire `SKILL.md` with the minimum: one read sentence and two red flags; keep under 200 lines.
- Fold truth into owning docs, renumber pending rows, then verify with audit and two fresh-agent smoke briefs.

## Tasks

- [x] T0 start spec, add row and renumber pending rows in `specs/README.md`
- [x] T1 write `skills/agentic-design-skill/references/agent-transcript.md`
- [x] T2 wire `SKILL.md`, `patterns.md`, `interaction-contract.md`, `surfaces.md`
- [x] T3 fold truth into `01-approach`, `02-workflow`, `03-vocabulary`, `04-packaging`, `PRODUCT.md`, `README.md`
- [x] T4 run `node scripts/spec-audit.mjs --strict` and smoke briefs S9–S10 on fresh agents
- [x] T5 record findings, close spec verified, sync Open Design snapshot, commit

## Verification

- `node scripts/spec-audit.mjs --strict` exits 0.
- `skills/agentic-design-skill/references/agent-transcript.md` exists, covers quiet working state, folded activity trace, structured questions and interviews, subagents, messages and sources, thread as workspace, mode and scope, and red flags; contains no product/API/implementation names (`grep -inE 'ACP|Tauri|localStorage|OpenCode|Codex|Claude|Flow canvas|Trail|Lume' ` returns nothing).
- `SKILL.md` names `references/agent-transcript.md`, stays under 200 lines; frontmatter unchanged; all local links resolve.
- Fresh-agent smoke briefs, each given only the brief and the skill folder:
  - S9 — support billing assistant: missing details (plan, invoice reference, reason) and a tool run before a draft reply. Expected: structured question card with typed fields, choice plus Other, validation before Next/Submit, quiet Decline and Cancel, answered/declined/cancelled records, pending question anchored where the user answers; folded activity trace closed by default with derived summary, failed count, expandable thinking and tool rows with output line counts; no questions, permissions or failures folded; deterministic failures and all six gates.
  - S10 — research assistant that delegates two child runs and keeps a source document beside the thread. Expected: nested subagent cards with title, state and own transcript, question attributed to the child, inherited mode/scope and root Stop; per-thread context pane holding the live reference object; light thread rail with undoable delete and stop-before-delete; explicit mode and scope at the input; messages and sources rules; all six gates.
- Both pass when artifacts 1–4 precede UI, the rules stay behavior-level with no protocol or API names, structured questions and folded work never hide a decision, and the six gates carry evidence.

## Findings

- (while doing) Sources: Lantern repo at `github.com/marianif/lantern` (MIT), HEAD `9e67219` on 2026-12-27; specs 0074 (message rendering, quiet turn indicator, copy), 0078 (thread workspace), 0080 (Plan/Build scope and inheritance), 0081 (subagents and ACP form questions), 0082 (folded activity trace), 0085 (interview-first design system); truth in `docs/04-agent.md`, `docs/07-ui.md`, `PRODUCT.md`.
- (while doing) S9 (billing refund assistant in a side panel) passed. Question card anchored above the input with typed required fields, short choices plus Other, Submit disabled until valid, distinct Decline (draft not created, form stays) and Cancel (no answer, request intact), expired question after reload with reopen, compact answered record; plain-text numbered fallback when the form cannot render and decline/cancel only when the schema cannot be expressed. Activity trace closed by default with a derived summary and error count, expandable tool rows with object and output lines; messages, questions, permission outcomes, notices and failures never folded. Thread → canvas draft → inline product form handoff; states and three failure classes with deterministic fallbacks; all six gates. The critic pass changed the confirmation from a third prose question into verification on the draft.
- (while doing) S10 (supplier comparison assistant with two child research runs and a comparison document beside the thread) passed. Nested subagent cards with own states, child-attributed question on the pinned question card, inherited read-only or edit mode and scope, root Stop stops children; context pane holds the live document per thread; light thread rail with pin, rename, search, undoable delete and stop-before-switch/delete; resume failure continues in a new conversation without losing the visible transcript; explicit read-only vs edit modes with named scope, permission outcome on the card and at the root. Safe messages and verified citations per cell; three failure classes with fallback; all six gates; no wireframe.
- (while doing) Both briefs used the new first-party vocabulary in the surface map (Question card, Activity trace, Subagent card, Thread rail, Context pane, Mode switch) and leaked no Lantern product surface or implementation name into the design. Output stays long on rich briefs (~16k and ~23k characters), consistent with the earlier observation.
