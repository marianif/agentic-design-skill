# Pattern vocabulary

Step 3 lookup. Pattern names and short definitions are paraphrased from *The Shape of AI* by Emily Campbell (<https://www.shapeof.ai/>, accessed 2026-12-18; CC-BY-NC-SA). The library is the source for the full catalog; this file is a working subset in our own words. Use the names to make a surface map row concrete, not as a shopping list. A closing section adds a few first-party names from our own Lantern workbench practice.

## Pick by need

| If the user needs to... | Look in |
|---|---|
| start, shape or repair a request | Wayfinders |
| direct an action on content | Inputs |
| scope context, sources or style | Tuners |
| stay in charge of what the agent does | Governors |
| judge trust, limits or data use | Trust builders |
| recognise the AI actor | Identifiers |

## Wayfinders — start, shape or recover a request

- **Initial CTA** — one open input that invites the first request.
- **Suggestions** — a few starter prompts that show what is possible.
- **Templates** — a structured prompt the user fills in, or the AI pre-fills.
- **Example gallery** — real sample prompts and results to seed ideas.
- **Nudges** — pointers to an AI action the user may not know exists.
- **Follow up** — the agent asks for missing detail when the request is thin.
- **Prompt details** — reveal what the request uses or does behind the scenes.

## Inputs — direct actions on content

- **Open input** — free-form natural language as the main prompt.
- **Inline action** — an AI action attached to content already on the page.
- **Describe** — turn a rough idea or reference into a fuller prompt or brief.
- **Expand** — add depth, detail or length to existing content.
- **Restructure** — rework existing material into another organisation.
- **Restyle** — change tone, style or look while keeping the underlying structure.
- **Regenerate** — produce another response to the same request.
- **Summary** — compress a resource or topic to its essentials.
- **Synthesis** — merge or reorganise complicated material into a simpler picture.
- **Transform** — change the modality of content (for example text to table or image).
- **Auto-fill** — the AI fills several fields from one prompt.
- **Chained action** — one request that starts a sequence of AI actions.

## Tuners — scope the response

- **Attachments** — pin a specific file or reference to anchor the response.
- **Connectors** — let the agent pull from external data or systems.
- **Filters** — constrain inputs or outputs by source, type or modality.
- **Modes** — switch preset behaviour or persona for a context.
- **Parameters** — explicit constraints the response has to respect.
- **Preset styles** — default aesthetic or tone options.
- **Saved styles** — user-defined presets kept for reuse.
- **Model management** — let the user pick which model handles the request.
- **Voice and tone** — keep output aligned with the user's or brand's voice.

## Governors — keep the user in charge

- **Action plan** — show the steps the agent intends to take before it takes them.
- **Verification** — ask the user to confirm an agent decision or action before it lands.
- **Controls** — pause, stop or adjust the agent while it runs.
- **Branches** — try an alternative direction while keeping the original path.
- **Variations** — generate several versions side by side and let the user choose.
- **Stream of thought** — show the agent's steps, tool use and reasoning at a useful level.
- **Shared vision** — show the agent working live in a shared canvas or workspace.
- **Citations** — attach inline sources to claims in the output.
- **References** — list the sources the agent used and let the user manage them.
- **Memory** — show and edit what the agent remembers about the user.
- **Draft mode** — explore cheaply and iteratively before the final run.
- **Cost estimates** — show what an action will cost before the user triggers it.

## Trust builders — make limits and data use legible

- **Caveat** — say where the model can be wrong or the result is uncertain.
- **Disclosure** — mark content or interactions produced by AI.
- **Data ownership** — explain and let the user manage how data is stored and used.
- **Consent** — ask before capturing data from or about others.
- **Incognito mode** — let the user work outside the agent's memory.
- **Footprints** — let the user trace how a result was produced, step by step.
- **Watermark** — an identifier on generated content readable by people or software.

## Identifiers — how the AI actor is presented

- **Name** — what the agent is called across the product.
- **Avatar** — the visual representation of the agent.
- **Personality** — the character and manner the agent projects.
- **Color** — visual cues that mark AI features or content.
- **Iconography** — icons that mark AI-backed actions.

## Agent-interface names (first-party practice)

A small set of names from our own Lantern workbench practice (MIT; see `docs/03-vocabulary.md` in the repo). Use them only when a sentence would otherwise be vaguer.

- **Question card** — a structured form the agent uses to collect missing input, with answer, decline and cancel as distinct acts.
- **Activity trace** — the collapsed, expandable record of routine thinking and tool steps, with a derived summary and failed count.
- **Subagent card** — a nested, expandable child run with its own state, transcript and inherited limits.
- **Thread rail** — the light list of threads with pin, sort, rename, search and undoable delete.
- **Context pane** — a per-thread side pane that keeps the live object a thread is about beside the thread.
- **Mode switch** — an explicit selector for how much the agent may do (for example plan vs act), naming the scope.

## Using the list

- One to three named controls per step is usually enough.
- If a name does not clarify the user's job, drop it and say the thing plainly.
- Do not copy source descriptions into outputs; use the names and your own words.