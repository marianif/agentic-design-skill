# 04 — Packaging

## Format

The skill is a standard Agent Skill folder at `skills/agentic-design-skill/`: `SKILL.md` at that folder's root with YAML frontmatter (`name`, `description`), plus on-demand `references/` and `examples/`, and a copy of the MIT `LICENSE`. It uses no harness-specific tools, scripts or API calls, so it loads in any harness that reads `SKILL.md` skills; the primary target is Open Design. Everything else in the repo is maintenance and stays outside the skill folder, so the skills CLI installs only the payload.

## Frontmatter and triggers

- `name`: `agentic-design-skill`, matching the folder name.
- `description` (owned by `skills/agentic-design-skill/SKILL.md`, not repeated here): says what the skill does and when to use it. It must include the triggers — designing or prototyping an agentic product or feature, an AI assistant, copilot or task agent, a surface where an agent acts for the user, or making an existing screen, flow or static feature agentic. The exact string lives only in the `SKILL.md` frontmatter.

## Progressive disclosure and budget

Paths are relative to `skills/agentic-design-skill/`:

- `SKILL.md` is always loaded and holds the loop, the critic gates and the output order. Target under 200 lines.
- `references/retrofit.md` is read before the loop when the brief starts from an existing screen, flow or static feature.
- `references/interaction-contract.md` is read at step 2.
- `references/patterns.md` and `references/surfaces.md` are read at step 3.
- `references/agent-transcript.md` is read at step 3 when a step asks structured questions, delegates to a subagent or uses a thread.
- `examples/worked-example.md` is an optional illustration after or alongside the loop.
- Repo-only material (`README.md`, `PRODUCT.md`, `docs/`, `specs/`, `scripts/`, CI) sits outside the skill folder and is not needed at runtime or installed by the skills CLI.

## Install

- **Primary path:** the skills CLI, open-sourced by Vercel Labs. `npx skills add marianif/agentic-design-skill` finds `skills/agentic-design-skill/SKILL.md` through standard `skills/` discovery and installs only that folder into the detected agent (or one chosen with `-a`); `--list` previews discovery without installing. The repo is public and the skill is listed on skills.sh.
- **Manual path:** copy or symlink `skills/agentic-design-skill/` as `agentic-design-skill` into the harness's skills directory — OpenCode uses `~/.config/opencode/skills/agentic-design-skill`, Claude Code uses `~/.claude/skills/agentic-design-skill` — and start a new session so the skill is discovered. In Open Design, load `skills/agentic-design-skill/` through the harness's skill setting.

Then ask for design help on an agentic product; the skill triggers from its description.

## Licence boundary

Repo code and original text are MIT (see `LICENSE`; the same licence text ships inside `skills/agentic-design-skill/LICENSE`). Third-party concepts are paraphrased and cited in [`03-vocabulary.md`](03-vocabulary.md); no external descriptions are redistributed. Shape of AI is CC-BY-NC-SA.