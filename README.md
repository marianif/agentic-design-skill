# Agentic Design

A portable design skill for agents that design **agentic products** — products where an AI agent acts for the user.

Most design agents start with screens. This skill makes them start with the decisions screens usually hide: what is delegated, what the user can see, stop, correct and undo, and what happens when the agent is blocked or fails. Only then comes the wireframe.

## What changes

1. **Contract before screens** — a one-page Interaction Contract is the first artifact.
2. **Surface per step, not per app** — thread, canvas, inline control or ambient, each chosen for the user's job.
3. **States are the design** — six plain states, three concrete failures, deterministic fallbacks, then a six-question critic pass.

See it run end to end on one small brief: [`examples/worked-example.md`](examples/worked-example.md).

## Install

Install with the open skills CLI (Claude Code, OpenCode, Codex, Cursor and other supported agents):

```bash
npx skills add marianif/agentic-design
```

Preview without installing: `npx skills add marianif/agentic-design --list`. The skills CLI resolves the root `SKILL.md` of this public repo and lists the skill on [skills.sh](https://www.skills.sh/marianif/agentic-design).

Or clone straight into your agent's skills directory:

```bash
git clone https://github.com/marianif/agentic-design ~/.config/opencode/skills/agentic-design
```

Or copy or symlink an existing checkout as `agentic-design` into your skills directory and start a new session:

- **OpenCode:** `~/.config/opencode/skills/agentic-design`
- **Claude Code:** `~/.claude/skills/agentic-design`
- **Open Design:** load the folder through the harness's skill setting

Then ask your agent to design or prototype an agentic feature. The skill triggers from its description and works in any harness that loads `SKILL.md` skills.

## What's in the skill

| File | Role |
|---|---|
| [`SKILL.md`](SKILL.md) | The loop, critic gates and output order the agent loads. |
| [`references/interaction-contract.md`](references/interaction-contract.md) | Fill-in template for step 2. |
| [`references/patterns.md`](references/patterns.md) | Step 3 vocabulary: six pattern families, paraphrased from The Shape of AI. |
| [`examples/worked-example.md`](examples/worked-example.md) | One complete run on a weekend-trip agent brief. |

Everything else (`PRODUCT.md`, `docs/`, `specs/`, `scripts/`, CI) is repo maintenance under the Lean Spec Kit: `docs/` is truth, `specs/` is work.

## Scope and sources

MVP scope is behavior-level design. Deferred: deeper state lifecycle and delivery/accessibility mechanics, trust and reversibility reference, constrained generative composition, scored review rubric and evals, example library — pending in [`specs/README.md`](specs/README.md).

Vocabulary is paraphrased and cited from The Shape of AI (Emily Campbell, CC-BY-NC-SA); small anchors come from Apple HIG Machine Learning and the Microsoft HAX Toolkit. Sources and licence boundaries: [`docs/03-vocabulary.md`](docs/03-vocabulary.md). Repo code and original text are MIT ([`LICENSE`](LICENSE)).