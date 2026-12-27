# Agentic Design Skill

A portable design skill for agents that design **agentic products** — products where an AI agent acts for the user.

Most design agents start with screens. This skill makes them start with the decisions screens usually hide: what is delegated, what the user can see, stop, correct and undo, and what happens when the agent is blocked or fails. Only then comes the wireframe.

## What changes

1. **Contract before screens** — a one-page Interaction Contract is the first artifact.
2. **Surface per step, not per app** — thread, canvas, inline control or ambient, each chosen for the user's job.
3. **States are the design** — six plain states, three concrete failures, deterministic fallbacks, then a six-question critic pass.

See it run end to end on one small brief: [`skills/agentic-design-skill/examples/worked-example.md`](skills/agentic-design-skill/examples/worked-example.md).

## Install

Install with the open skills CLI (Claude Code, OpenCode, Codex, Cursor and other supported agents):

```bash
npx skills add marianif/agentic-design-skill
```

Preview without installing: `npx skills add marianif/agentic-design-skill --list`. The CLI finds the skill at `skills/agentic-design-skill/SKILL.md` and installs only that folder — not the docs, specs or scripts around it. The skill is listed on [skills.sh](https://www.skills.sh/marianif/agentic-design-skill).

Or clone the repo and symlink only the skill folder into your agent's skills directory, then start a new session:

```bash
git clone https://github.com/marianif/agentic-design-skill ~/src/agentic-design-skill
ln -s ~/src/agentic-design-skill/skills/agentic-design-skill ~/.config/opencode/skills/agentic-design-skill
```

Manual target directories:

- **OpenCode:** `~/.config/opencode/skills/agentic-design-skill`
- **Claude Code:** `~/.claude/skills/agentic-design-skill`
- **Open Design:** load `skills/agentic-design-skill/` through the harness's skill setting

Copy or symlink the `skills/agentic-design-skill/` folder itself; the rest of the repo is maintenance.

Then ask your agent to design or prototype an agentic feature. The skill triggers from its description and works in any harness that loads `SKILL.md` skills.

## What's in the skill

All paths live under `skills/agentic-design-skill/`, the only folder the skills CLI installs.

| File | Role |
|---|---|
| [`SKILL.md`](skills/agentic-design-skill/SKILL.md) | The loop, critic gates and output order the agent loads. |
| [`references/interaction-contract.md`](skills/agentic-design-skill/references/interaction-contract.md) | Fill-in template for step 2. |
| [`references/patterns.md`](skills/agentic-design-skill/references/patterns.md) | Step 3 vocabulary: six pattern families, paraphrased from The Shape of AI. |
| [`references/surfaces.md`](skills/agentic-design-skill/references/surfaces.md) | Step 3 playbooks for thread, inline control, canvas and ambient: when each wins and loses, its own verbs, state-sheet coverage. |
| [`references/agent-transcript.md`](skills/agentic-design-skill/references/agent-transcript.md) | Agent-interface rules: structured questions and interviews, quiet working, folded activity trace, subagent cards, thread workspace, mode and scope. |
| [`references/retrofit.md`](skills/agentic-design-skill/references/retrofit.md) | Entry for making an existing screen, flow or static feature agentic: step ledger, dispositions, existing path as fallback. |
| [`examples/worked-example.md`](skills/agentic-design-skill/examples/worked-example.md) | One complete run on a weekend-trip agent brief. |

Everything outside `skills/agentic-design-skill/` (`PRODUCT.md`, `docs/`, `specs/`, `scripts/`, CI) is repo maintenance under the Lean Spec Kit: `docs/` is truth, `specs/` is work.

## Scope and sources

MVP scope is behavior-level design. Shipped: the contract-first loop, the four surface playbooks, the pattern vocabulary, the retrofit entry and the agent-transcript rules. Deferred: state lifecycle and failure catalogue, trust and reversibility reference, constrained generative composition, implementation notes naming concrete libraries, scored review rubric and evals, example library — pending in [`specs/README.md`](specs/README.md).

Vocabulary is paraphrased and cited from The Shape of AI (Emily Campbell, CC-BY-NC-SA); small anchors come from Apple HIG Machine Learning and the Microsoft HAX Toolkit; agent-transcript rules come from our first-party Lantern workbench (MIT). Sources and licence boundaries: [`docs/03-vocabulary.md`](docs/03-vocabulary.md). Repo code and original text are MIT ([`LICENSE`](LICENSE)).