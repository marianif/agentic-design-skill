# 0001 — Skill MVP: contract-first agentic design

Status: verified
Milestone: M0
Covers: `PRODUCT.md` (What it is, Principles, Success signals); `docs/01-approach.md`; `docs/02-workflow.md`; `docs/03-vocabulary.md`; `docs/04-packaging.md`
Next step: Complete — smoke briefs S1–S3 passed; slice closed and spec frozen.

## Goal

Ship the first usable version of the `agentic-design-skill` skill so an agent — primarily in Open Design — visibly changes its approach before touching screens: a contract, surfaces per step, named states and failures, a critic pass. Serves `PRODUCT.md` "What it is" and the principle "Contract before screens".

## Scope

- `skills/agentic-design-skill/SKILL.md`: frontmatter with triggers, the five-step loop, six critic gates, output order, red flags.
- `skills/agentic-design-skill/references/interaction-contract.md`: one-page fill-in template for step 2.
- `skills/agentic-design-skill/references/patterns.md`: curated vocabulary of the six Shape of AI families, paraphrased with attribution.
- `skills/agentic-design-skill/examples/worked-example.md`: one complete run on a weekend-trip agent brief.
- Repo packaging: `README.md`, `LICENSE` (MIT, copied into the skill folder), `.gitignore`, Lean Spec Kit truth docs, `AGENTS.md`, `specs/`, audit script and CI workflow.
- Public GitHub repo, first release, skills.sh listing and `npx skills add marianif/agentic-design-skill` installing only the `skills/agentic-design-skill/` payload.

## Out of scope

- Deep state lifecycle, delivery and accessibility mechanics (pending 0002).
- Trust and reversibility reference (pending 0003).
- Constrained generative composition (pending 0004).
- Scored review rubric and evals (pending 0005).
- Example library (pending 0006).
- Installing the skill into the user's harness, changing `design-brief-for-agent`.

## Contract delta

None. Truth docs land in this bootstrap slice.

## Approach

- Write the truth docs and `AGENTS.md` first, so the loop and vocabulary have an owning source.
- Write the runtime payload under `skills/agentic-design-skill/` so `SKILL.md` is self-sufficient, points to the two references only at the steps that need them, and the skills CLI installs only that folder.
- Add the worked example as the proof that the loop reads well in one pass.
- Wire the audit script and CI workflow, run `node scripts/spec-audit.mjs --strict`.
- Smoke-test three briefs with a fresh agent carrying the skill; close only after they pass.

## Tasks

- [x] T1 bootstrap truth docs, `PRODUCT.md`, `AGENTS.md`, `README.md`, licence
- [x] T2 write `skills/agentic-design-skill/SKILL.md` and the two references
- [x] T3 write `skills/agentic-design-skill/examples/worked-example.md`
- [x] T4 wire `scripts/spec-audit.mjs` and CI workflow, run the audit
- [x] T5 run smoke briefs S1–S3 with a fresh agent and record results

## Verification

- `node scripts/spec-audit.mjs --strict` exits 0.
- Skill payload is self-contained under `skills/agentic-design-skill/`: `SKILL.md` frontmatter has `name` and `description`; every path it names exists; `examples/worked-example.md` follows the five steps and output order; `npx skills add marianif/agentic-design-skill --list` finds one skill and an install copies only that folder.
- Smoke briefs, each run on a fresh agent with the skill loaded:
  - S1 — customer-support AI inside an existing SaaS: produces contract first; places surfaces per step; includes blocked/failed states.
  - S2 — background task agent that acts on user files: surfaces approval, permissions, reversibility and consent; covers the three failures.
  - S3 — single-question copy helper: keeps the surface as thread/inline and does not add a canvas or control bloat.
- Each brief passes when artifacts 1–4 appear before any UI; each surface has a job-based why; six states and at least three failures with deterministic fallback exist; all six gates are answered; vocabulary is used, not padded.

## Findings

- (while doing) Post-publish check: the skills CLI resolves the repo's root `SKILL.md` (`npx skills add marianif/agentic-design --list` reports one skill, `agentic-design`) and a test install succeeds. Install paths are now owned by `docs/04-packaging.md`; the public listing is at https://www.skills.sh/marianif/agentic-design.
- (while doing) Payload layout: with `SKILL.md` at the repo root, the skills CLI copied the whole repo (docs, specs, scripts) into the skill folder. Runtime payload moved to `skills/agentic-design/` (`SKILL.md`, `references/`, `examples/`, `LICENSE`); `npx skills add` now discovers `skills/agentic-design/SKILL.md` and installs only that folder. Repo docs and links point at the new payload paths.
- (while doing) Indexing/name: the skill, folder and repo are now named `agentic-design-skill` (`marianif/agentic-design-skill`), with frontmatter name matching the folder; install commands, docs, links and listing URLs updated. The GitHub repo was renamed, so old URLs redirect.
- (while doing) Clean payload verified after the rename: `npx skills add marianif/agentic-design-skill --list` reports one skill (`agentic-design-skill`), and a test install copies only `LICENSE`, `SKILL.md`, `examples/worked-example.md`, `references/interaction-contract.md` and `references/patterns.md` into `agentic-design-skill/`. skills.sh serves https://www.skills.sh/marianif/agentic-design-skill (at check time the page also listed the old `agentic-design` entry from the v0.1.0 indexing).
- (while doing) T5 smoke briefs S1–S3 passed on fresh child agents. S1 (support reply assistant): framing → contract → surface map → state/failure sheet → critic before screens; inline-only, six states per surface, four failures, all six gates. S2 (background folder organiser): plan approval, folder permissions, per-item undo and reversibility, on-device scope with data controls, four failures incl. live-edit collision, all six gates. S3 (copy rewriter): inline-only, no chat thread or canvas added, three failures, all six gates. No truth-doc change needed; spec closes.
