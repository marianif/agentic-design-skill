# 0001 — Skill MVP: contract-first agentic design

Status: doing
Milestone: M0
Covers: `PRODUCT.md` (What it is, Principles, Success signals); `docs/01-approach.md`; `docs/02-workflow.md`; `docs/03-vocabulary.md`; `docs/04-packaging.md`
Next step: Run smoke briefs S1–S3 with a fresh agent, then close and fold back.

## Goal

Ship the first usable version of the `agentic-design` skill so an agent — primarily in Open Design — visibly changes its approach before touching screens: a contract, surfaces per step, named states and failures, a critic pass. Serves `PRODUCT.md` "What it is" and the principle "Contract before screens".

## Scope

- `SKILL.md`: frontmatter with triggers, the five-step loop, six critic gates, output order, red flags.
- `references/interaction-contract.md`: one-page fill-in template for step 2.
- `references/patterns.md`: curated vocabulary of the six Shape of AI families, paraphrased with attribution.
- `examples/worked-example.md`: one complete run on a weekend-trip agent brief.
- Repo packaging: `README.md`, `LICENSE` (MIT), `.gitignore`, Lean Spec Kit truth docs, `AGENTS.md`, `specs/`, audit script and CI workflow.

## Out of scope

- Deep state lifecycle, delivery and accessibility mechanics (pending 0002).
- Trust and reversibility reference (pending 0003).
- Constrained generative composition (pending 0004).
- Scored review rubric and evals (pending 0005).
- Example library (pending 0006).
- Publishing to GitHub, installing the skill into a harness for the user, changing `design-brief-for-agent`.

## Contract delta

None. Truth docs land in this bootstrap slice.

## Approach

- Write the truth docs and `AGENTS.md` first, so the loop and vocabulary have an owning source.
- Write the runtime payload so `SKILL.md` is self-sufficient and points to the two references only at the steps that need them.
- Add the worked example as the proof that the loop reads well in one pass.
- Wire the audit script and CI workflow, run `node scripts/spec-audit.mjs --strict`.
- Smoke-test three briefs with a fresh agent carrying the skill; close only after they pass.

## Tasks

- [x] T1 bootstrap truth docs, `PRODUCT.md`, `AGENTS.md`, `README.md`, licence
- [x] T2 write `SKILL.md`, `references/interaction-contract.md`, `references/patterns.md`
- [x] T3 write `examples/worked-example.md`
- [x] T4 wire `scripts/spec-audit.mjs` and CI workflow, run the audit
- [ ] T5 run smoke briefs S1–S3 with a fresh agent and record results

## Verification

- `node scripts/spec-audit.mjs --strict` exits 0.
- Skill payload is self-contained: `SKILL.md` frontmatter has `name` and `description`; every path it names exists; `examples/worked-example.md` follows the five steps and output order.
- Smoke briefs, each run on a fresh agent with the skill loaded:
  - S1 — customer-support AI inside an existing SaaS: produces contract first; places surfaces per step; includes blocked/failed states.
  - S2 — background task agent that acts on user files: surfaces approval, permissions, reversibility and consent; covers the three failures.
  - S3 — single-question copy helper: keeps the surface as thread/inline and does not add a canvas or control bloat.
- Each brief passes when artifacts 1–4 appear before any UI; each surface has a job-based why; six states and at least three failures with deterministic fallback exist; all six gates are answered; vocabulary is used, not padded.

## Findings

- (while doing) Post-publish check: the skills CLI resolves the repo's root `SKILL.md` (`npx skills add marianif/agentic-design --list` reports one skill, `agentic-design`) and a test install succeeds. Install paths are now owned by `docs/04-packaging.md`; the public listing is at https://www.skills.sh/marianif/agentic-design.