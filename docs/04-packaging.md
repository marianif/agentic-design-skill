# 04 — Packaging

## Format

The skill is a standard Agent Skill folder: `SKILL.md` at the root with YAML frontmatter (`name`, `description`), plus on-demand `references/` and `examples/`. It uses no harness-specific tools, scripts or API calls, so it loads in any harness that reads `SKILL.md` skills; the primary target is Open Design.

## Frontmatter and triggers

- `name`: `agentic-design`.
- `description` (owned by `SKILL.md`, not repeated here): says what the skill does and when to use it. It must include the triggers — designing or prototyping an agentic product or feature, an AI assistant, copilot or task agent, a surface where an agent acts for the user. The exact string lives only in the `SKILL.md` frontmatter.

## Progressive disclosure and budget

- `SKILL.md` is always loaded and holds the loop, the critic gates and the output order. Target under 200 lines.
- `references/interaction-contract.md` is read at step 2.
- `references/patterns.md` is read at step 3.
- `examples/worked-example.md` is an optional illustration after or alongside the loop.
- Repo-only material (`README.md`, `PRODUCT.md`, `docs/`, `specs/`, `scripts/`, CI) is not needed at runtime.

## Install

- **Primary path:** the skills CLI, open-sourced by Vercel Labs. `npx skills add marianif/agentic-design` installs into the detected agent (or one chosen with `-a`); `--list` previews discovery without installing. The CLI resolves the root `SKILL.md` from the public repo and lists the skill on skills.sh.
- **Manual path:** copy or symlink the folder as `agentic-design` into the harness's skills directory — OpenCode uses `~/.config/opencode/skills/agentic-design`, Claude Code uses `~/.claude/skills/agentic-design` — and start a new session so the skill is discovered. In Open Design, load the folder through the harness's skill setting.

Then ask for design help on an agentic product; the skill triggers from its description.

## Licence boundary

Repo code and original text are MIT (see `LICENSE`). Third-party concepts are paraphrased and cited in [`03-vocabulary.md`](03-vocabulary.md); no external descriptions are redistributed. Shape of AI is CC-BY-NC-SA.