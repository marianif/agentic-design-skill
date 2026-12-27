# 03 — Vocabulary and sources

Vocabulary gives the agent one or two words for a surface or control. It is a naming aid, not a checklist: from step 3, only controls that serve a decision in the contract survive.

## Primary source — The Shape of AI

- **Source:** *The Shape of AI*, Emily Campbell — <https://www.shapeof.ai/> (accessed 2026-12-18).
- **Licence:** CC-BY-NC-SA. The repo does not copy their descriptions; it paraphrases short definitions in its own words and links to the library. The repo's MIT licence does not cover their material.
- **Use:** the six families of UX patterns and a selected set of pattern names. The lookup the agent reads is [`references/patterns.md`](../skills/agentic-design-skill/references/patterns.md).

| Family | What it helps with |
|---|---|
| Wayfinders | Starting, shaping and recovering a request when the canvas is blank or the intent is thin. |
| Inputs | Directed actions on content: generate, transform, restructure, extend. |
| Tuners | Scoping the response with references, context, constraints and modes. |
| Governors | Keeping the user in charge of what the agent is doing: plans, controls, checking, memory. |
| Trust builders | Making limits, provenance, consent and data use legible. |
| Identifiers | How the AI actor itself is presented — name, persona, visual cues. |

## Secondary anchors used in the MVP

Only small, decision-making insertions were taken, all paraphrased:

- **Apple HIG — Machine Learning** (<https://developer.apple.com/design/human-interface-guidelines/machine-learning>, accessed 2026-12-18): the role axes are reduced to three framing questions in step 1 — error cost (critical/complementary), proactivity and interruption (proactive/reactive), data sensitivity (private/public).
- **Microsoft HAX Toolkit — Guidelines for Human-AI Interaction** (<https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/>, accessed 2026-12-18; guidelines from Amershi et al., CHI 2019): the guidelines behind the six critic gates (G1–G2, G7–G9, G11, G17–G18) are restated as plain yes/no questions in [`02-workflow.md`](02-workflow.md).
- **Google PAIR — People + AI Guidebook** (<https://pair.withgoogle.com/guidebook>, accessed 2026-12-18) and **Apple HIG — Generative AI**: background for the approach only; no content is used directly in the MVP.

## Surface research

Surface playbooks (`references/surfaces.md`) and later depth slices draw on design guidance and product documentation, all accessed 2026-12-18. No text is copied; behaviours are restated in our own words and no vendor UI names or APIs enter the runtime payload.

- **Microsoft HAX Toolkit — Guidelines for Human-AI Interaction** and **Apple HIG — Machine Learning / Generative AI** — already cited above; HAX guidelines on timing by context and conveying consequences, and Apple's notes on inline correction, editing controls and proactive limits, inform the inline, canvas and ambient rules.
- **Google PAIR — People + AI Guidebook** — background only; feedback and paths forward from failure.
- **Agentic UX framework** (<https://agentic-ux.com/framework>, accessed 2026-12-18) — surface split between thread, canvas, inline and ambient; a single-curator framework used as research input, no explicit licence found.
- **Victor Yocco, Smashing Magazine (2026)** — agentic UX and transparency series (<https://www.smashingmagazine.com/2026/02/designing-agentic-ai-practical-ux-patterns/>, <https://www.smashingmagazine.com/2026/05/practical-interface-patterns-ai-transparency/>, accessed 2026-12-18); © Smashing Magazine, cited only.
- **Product documentation** — GitHub Copilot (<https://docs.github.com/en/copilot>), Claude Code (<https://code.claude.com/docs>), Cursor (<https://cursor.com/docs>), ChatGPT scheduled tasks (<https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt>), Figma (<https://help.figma.com/hc/en-us/articles/23955143044247>), Notion AI (<https://www.notion.com/help/notion-ai-faqs>), Linear agents (<https://linear.app/docs/agents-in-linear>), Zapier (<https://help.zapier.com>), all accessed 2026-12-18; vendor-owned docs cited only and treated as claims about behaviour, not measured evidence.

## First-party practice — Lantern

A few agent-interface rules and names come from our own Lantern workbench (first-party; <https://github.com/marianif/lantern>, MIT; accessed 2026-12-27, checked at commit `9e67219`; specs 0074, 0078, 0080, 0081, 0082 and 0085 in that repo).

- **Used in the skill:** quiet working state; folded, expandable activity trace with derived summary and failed count; structured question cards (one field at a time, progress, validation, answer/decline/cancel, records) and multi-round interviews; nested subagent cards with inherited mode and scope; thread workspace with a light thread rail, undoable delete and per-thread context pane; explicit mode and scope; missing capability hidden, never faked.
- **Boundary:** only these behaviour patterns are paraphrased into [`references/agent-transcript.md`](../skills/agentic-design-skill/references/agent-transcript.md) and a few names in `references/patterns.md` (Question card, Activity trace, Subagent card, Thread rail, Context pane, Mode switch). Lantern's product surfaces (Trail, Flow canvas, Lume), provider names, protocol details, storage keys and styling never enter the payload.

## Selection rule

A pattern name enters [`references/patterns.md`](../skills/agentic-design-skill/references/patterns.md) only if it helps name a surface or control the loop would otherwise describe in a sentence. When adding one, keep the source and access date here, paraphrase, and check whether a truth doc changes. The MVP list maps one-to-one to the six families.