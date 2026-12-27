# Agent transcript

Read this when a step uses a thread, asks the user a structured question or delegates work to a subagent. These are behaviour rules for how an agent shows its work, asks for missing input and exposes delegated runs without drowning the user in logs or hiding decisions. First-party patterns distilled from the Lantern workbench (MIT); sources are recorded in `docs/03-vocabulary.md` in the repo.

## Quiet working state

- While a turn runs, show one quiet working row at the end of the transcript — animated dots and a short "<actor> is working…" line — not a banner.
- Keep motion minimal and use a static form under reduced motion.
- Stop and redirect stay reachable without leaving the turn's context; the row disappears when the turn settles.

## Folded activity trace

Routine thinking and tool steps are not a wall of rows.

- Consecutive thinking and tool steps collapse into one trace, closed by default, with a derived summary (for example "2 commands · 1 read · thinking") and a visible failed count when any step failed.
- While the run is live, the closed header shows a spinner, the current action and the step count. A trace the user opened stays open as steps arrive and settles back to its summary.
- Expanded, the trace shows thinking rows as muted text and tool rows with the verb (Execute, Read, Edit, Search, Fetch, Tool), the path or a single-line command, the status (running, failed, pending) and the output size as a line count. Tool output bodies are not needed in the trace.
- Never fold messages, questions, permission outcomes, notices, failures or subagent runs. A safety or system item breaks the group so it cannot hide inside routine work.
- Derive the summary from what actually happened. Do not invent or synthesise reasoning the model did not send; a tool-only run shows a tool-only trace.
- Keep the trace rail neutral and flat: it is a disclosure, not another card.

## Structured questions

When the agent lacks input, it asks with a form, not with blank prose.

- Anchor the question where the user answers it — above the input for a conversation, next to the field for an inline action. It does not auto-submit and does not disappear into the transcript.
- Ask one question at a time, or one small form. Each field has a type (single choice, multiple choice, text, number, yes or no), a label, optional help text and a required or optional mark. A choice list is short, concrete and always offers an Other free-text path.
- A multi-field form shows progress (for example 2 / 4), allows Back and Next, and keeps Next disabled until the current required field is valid; a final submit revalidates everything and jumps to the first invalid field.
- Answer, decline and cancel are three distinct acts: answer submits; decline is quiet and says what happens next; cancel closes without an answer. All three resolve the pending question.
- Decided questions become compact records in the transcript (what was asked, what was answered or declined). A pending question does not outlive a reload or the end of the run in silence: it is cancelled or marked expired.
- A question raised by a subagent names which subagent is asking; the answer returns to that run.
- If the product cannot render the form, fall back to numbered plain text; if it cannot express the schema, offer only decline or cancel rather than a broken form.
- Do not ask what the brief, attachments or earlier answers already resolved. Before an answer writes or sends something, show a short summary and ask for confirmation.
- For an interview across rounds: ask consent first, use one round of a few questions per step, skip what is already known, and let decline propose a direction instead of doing nothing; cancel stops without writing.

## Subagents

When the agent delegates part of a run to a child run:

- Show each child as a nested, expandable card with a title, a one-line description, its own state (running, needs you, idle, done, failed, cancelled) and its own transcript of messages, tools, permissions and questions.
- Attribute the child's questions and tool steps to the child, and show parent and child notes where they belong.
- A child inherits the parent run's mode and permissions and cannot gain more access than its parent. A question inside a child pauses the child and is visible both on the card and at the root.
- The root Stop ends the whole run including children. A child waiting for an answer says it needs the user. After a reload or a finished turn, a formerly running child is shown as idle or done, never still running.
- Keep nesting bounded (a few levels) and keep the card a summary of the child, not a full duplicate log.

## Messages and sources

- Render assistant replies as safe markdown: headings, lists, tables, quotes and code blocks with a language label and Copy code. Never execute raw HTML.
- Every message can be copied (the assistant's raw markdown, the user's text) with visible Copied or Copy failed feedback.
- Citations become clickable only when they resolve to a real source; unresolved path-like or citation tokens stay visibly flagged. User messages stay plain text.

## Thread as workspace

- Context is attached explicitly: attachments and context appear as visible removable chips on the input and travel as a fenced block with the request; removing a chip removes the context.
- A thread can keep the object it refers to in a context pane beside it — the live reference surface, with its open state and tab remembered per thread. A context pane is not a second chat: it holds the object, while the thread holds the conversation about it.
- Long threads get a light rail: title, state (idle, working, draft), model or actor summary where relevant, with pin, sort, rename and search. Run one turn at a time; switching to or deleting a running thread is disabled until it is stopped.
- Deleting a thread offers Undo. Deleting a running thread asks to stop and delete first. New starts a fresh thread without deleting history; Clear or delete removes only the current one.
- When a saved session cannot be resumed, say so and continue in a new session without losing the visible transcript.
- Controls the product or model does not support are hidden, not faked.

## Mode and scope

- Make the autonomy mode explicit where the user invokes the agent (for example plan vs act), defaulting to the safer one. An action mode is selectable only when the product has registered what the agent may touch; name that scope in or next to the control (which repository, folder, account or object).
- Show permission outcomes where they happen: what was allowed or blocked and why. Never hide a refusal inside the folded trace.
- A delegated or child run inherits the parent mode and scope and cannot escalate it.

## Red flags in your own output

- A wall of raw tool rows or streamed reasoning as the main transcript.
- A question asked as blank prose, or a form that cannot be declined or cancelled.
- A permission, failure, notice, question or child run folded inside routine progress.
- "Thinking" invented or summarised where the model never produced it.
- A thread with no way to keep the object it refers to in view, or a mode control that does not name what the agent may touch.
- Deleting a thread or closing a question with no record and no way back.
