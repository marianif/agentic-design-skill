# AGENTS.md

## This repo

A portable Agent Skill. The runtime payload an installing harness loads lives in `skills/agentic-design-skill/`: `SKILL.md`, `references/`, `examples/` and a copy of `LICENSE`. `README.md`, `PRODUCT.md`, `docs/`, `specs/`, `scripts/` and CI are for people and maintenance, and the skills CLI does not install them. Format, triggers and install rules are owned by `docs/04-packaging.md`. Everything in this repository is in English.

When a change alters the skill's behavior, update the owning truth doc in `docs/` and the runtime file (`skills/agentic-design-skill/SKILL.md`, a reference or the example) in the same commit, then follow the fold-back rules in `specs/README.md`. Never copy a fact from `docs/` into `SKILL.md` prose; link or apply it.

## Reading the docs

One fact, one file:

| Topic | File |
|---|---|
| what/why/for whom/scope/principles/metrics/risks | [`PRODUCT.md`](PRODUCT.md) |
| the approach, terms, when to use, non-goals | [`docs/01-approach.md`](docs/01-approach.md) |
| the five-step loop, output order, critic gates, boundaries | [`docs/02-workflow.md`](docs/02-workflow.md) |
| pattern families, sources, attribution and licences | [`docs/03-vocabulary.md`](docs/03-vocabulary.md) |
| skill format, triggers, progressive disclosure, install | [`docs/04-packaging.md`](docs/04-packaging.md) |
| runtime skill payload | [`skills/agentic-design-skill/SKILL.md`](skills/agentic-design-skill/SKILL.md), [`skills/agentic-design-skill/references/`](skills/agentic-design-skill/references/), [`skills/agentic-design-skill/examples/`](skills/agentic-design-skill/examples/) |
| specs: workflow, index, coverage, active slice | [`specs/README.md`](specs/README.md) |

Keep only the rows for files that exist. If a fact changes, update its owning
document; the others link to it, never copy it.

## Spec-driven work (lean)

- **`PRODUCT.md` and `docs/` are truth, `specs/` is work.** Read
  `specs/README.md` for the rules, index and coverage map; start from the active
  spec or the first `pending` row.
- One spec per increment, written when the increment starts; later increments are
  `pending` rows in the index only. Only one spec is `approved` or `doing` at a
  time.
- Specs link truth (`Covers`) and never restate it. Contract deltas and approach
  live in the spec; tasks are checked off while working; `Findings` is
  append-only.
- Before closing a spec, fold every durable fact into the owning doc in the same
  commit, set the spec `verified`, update the index/coverage. A verified spec is
  frozen history.
- Hard-to-reverse choices go to `docs/adr/NNNN-slug.md`; nothing else needs an
  ADR.
- Everything in specs is English, like the rest of the repository.