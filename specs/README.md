# Specs — the work

**`PRODUCT.md` and `docs/` are truth. `specs/` is the work to get there.**

`PRODUCT.md` and `docs/NN-name.md` describe what is true about Agentic Design and never repeat each other. A spec is a **vertical slice of work**: it links the truth it implements, and records only what the truth does not say — this slice's scope, contract deltas, implementation approach, tasks, verification, findings.

## Rules

1. **One spec per increment, written when the increment starts.** Future increments exist here only as `pending` rows in the index. No spec is written for a later increment before the previous one closes.
2. **Specs never restate truth.** They cite the owning document and section; if a fact belongs to a doc, the spec links to it.
3. **Only the current spec is `approved` or `doing`.** One active spec at a time. Status lifecycle: `draft → approved → doing → verified` (or `dropped` with a reason).
4. **Findings are append-only during work.** What was learned, what the docs must say instead goes under `Findings` while the spec is `doing`.
5. **Fold back before closing.** Any durable fact (behavior, schema, UI copy, flags, versions) is updated in the owning document in the same commit as the work; then the spec is set to `verified` and frozen. A verified spec is history and is not edited again.
6. **Contract delta is explicit.** If nothing changes in the contracts, the spec says `None`. If something changes, the owning doc is updated at fold-back.
7. **ADR only for hard-to-reverse decisions.** A choice that is expensive to undo goes to `docs/adr/NNNN-slug.md`; everything else stays in the spec.
8. **Everything in specs is English**, like the rest of the repository.

## Index

| Spec | Status | Milestone | Covers |
|---|---|---|---|
| [0001-skill-mvp.md](0001-skill-mvp.md) | verified | M0 | `PRODUCT.md`; `docs/01-approach.md`; `docs/02-workflow.md`; `docs/03-vocabulary.md`; `docs/04-packaging.md` |
| [0002-surface-playbooks.md](0002-surface-playbooks.md) | verified | M1 | `docs/01-approach.md`; `docs/02-workflow.md`; `docs/03-vocabulary.md`; `docs/04-packaging.md`; `PRODUCT.md` |
| [0003-agentify-existing-flows.md](0003-agentify-existing-flows.md) | verified | M1 | `docs/01-approach.md`; `docs/02-workflow.md`; `docs/04-packaging.md`; `PRODUCT.md` |
| [0004-agent-transcript.md](0004-agent-transcript.md) | verified | M1 | `docs/01-approach.md`; `docs/02-workflow.md`; `docs/03-vocabulary.md`; `docs/04-packaging.md`; `PRODUCT.md` |
| 0005-states-and-failures | pending | M1 | `docs/02-workflow.md` step 4 depth |
| 0006-trust-and-reversibility | pending | M1 | `docs/02-workflow.md` step 2 and step 4 depth |
| 0007-constrained-generation | pending | M2 | `docs/03-vocabulary.md` additions |
| 0008-implementation-notes | pending | M2 | `docs/04-packaging.md`; `docs/03-vocabulary.md` sources |
| 0009-review-rubric-and-evals | pending | M2 | `docs/02-workflow.md` step 5 depth |
| 0010-example-library | pending | M2 | `docs/02-workflow.md` boundaries; `skills/agentic-design-skill/examples/` |

Pending rows become files when their milestone starts. The index is the thread: status here and `Next step` in the active spec say what happens next.

## Coverage map (truth → specs)

| Truth | Covered by |
|---|---|
| `PRODUCT.md` all | 0001, 0002, 0003, 0004 |
| `docs/01-approach.md` all | 0001, 0002, 0003, 0004 |
| `docs/02-workflow.md` steps 1–2 and 5, output order | 0001 |
| `docs/02-workflow.md` step 3 surface map | 0002, 0004 |
| `docs/02-workflow.md` existing screen or flow entry | 0003 |
| `docs/02-workflow.md` agent transcript in steps 3–4 | 0004 |
| `docs/02-workflow.md` step 4 depth | 0005 (pending) |
| `docs/02-workflow.md` step 2 and step 4 depth | 0006 (pending) |
| `docs/02-workflow.md` boundaries and later slices | 0007 (pending), 0008 (pending), 0009 (pending), 0010 (pending) |
| `docs/03-vocabulary.md` six families and sources | 0001, 0002, 0004 |
| `docs/03-vocabulary.md` selection rule, future additions | 0007 (pending) |
| `docs/04-packaging.md` all | 0001, 0002, 0003, 0004, 0008 (pending), 0010 (pending) |

A section of truth with no spec in this table is either not yet planned or a gap: add it to the right spec before closing that spec.

## Template

Copy [TEMPLATE.md](TEMPLATE.md) to `NNNN-slug.md`, fill it, add a row to the index.
