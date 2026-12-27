# Surface playbooks

Step 3 lookup, read alongside [`patterns.md`](patterns.md). Each delegated step gets one primary surface — thread, canvas, inline control or ambient — chosen for the user's job. This file says what each surface is for, when it loses to another, and what its part of the state sheet must cover. Use the surface's own verbs; do not import thread habits into inline, canvas or ambient.

## Thread

The default when the job is a conversation: shaping intent, asking for missing detail, negotiating, asking why.

- **Wins when** the request is open or thin, the user needs back-and-forth, or the work has no object on screen to act on.
- **Loses to** inline when the change applies to content already on screen; canvas when the user must inspect, compare or manipulate a result; ambient when the job is long-running or starts without the user.
- **Entry and scope** open input; suggestions only to show what is possible; attachments and context show as removable chips; a thread can keep the object it refers to in a context pane beside it.
- **While it works** routine thinking and tool steps fold into one collapsed, expandable trace with a derived summary, a failed count and the live action; messages, questions, permission outcomes, notices and subagent runs never fold; a partial answer stays in place; stop and redirect are always reachable.
- **Correction and undo** edit or retry the request; keep the previous result reachable instead of overwriting it; if alternatives branch, the old path survives. Deleting a thread is undoable; a running thread is stopped before it is deleted.
- **Exit** when the result becomes an object, hand it to a canvas or apply it inline; do not trap the result in the transcript.
- **Fallback** keep the user's input and the partial answer; offer retry or a manual path; never answer a failure with only an apology.

## Inline control

An AI action attached to content already on screen: a selection, field, row or draft.

- **Wins when** the change is local to existing content and the user wants to see it in place before keeping it.
- **Loses to** thread when the intent needs clarification or several steps; canvas when comparing options or changing many elements; ambient when the action is long or should run later.
- **Entry and scope** the control sits next to the content it affects; the selection defines the scope; preview the change on the content, not in a separate window.
- **While it works** show a local busy state without blocking the rest of the page; present generated text as a draft distinct from real content; for multi-part changes use a reviewable diff.
- **Correction and undo** accept or reject change by change or all at once; suggest guided alternatives before freeform rewriting; after accept the result is ordinary editable content and undo stays reachable.
- **Exit** after accept or reject the AI affordance recedes; move to thread only if the user keeps asking for more than a local change.
- **Fallback** leave the original content untouched; show the failure next to the action; the manual path is the original content.

## Canvas

A persistent object the user and agent work on: document, board, layout, table, map, image.

- **Wins when** the user must inspect, compare or directly manipulate the result, or compare alternatives side by side.
- **Loses to** thread for clarification and negotiation; inline for a small change to existing content. A yes/no approval belongs on the artifact, not in a separate workspace.
- **Entry and scope** opening the canvas names what part of it the agent acts on; selection narrows the scope; user and agent use the same controls.
- **While it works** the artifact updates visibly; mark activity on the object being changed, not only in a side log; keep finished parts usable while others are still in progress.
- **Correction and undo** correct with the same controls the user touches; version history states what it can and cannot restore; after the run ends the artifact becomes a normal editable object and the AI mode ends explicitly.
- **Exit** hand back to manual editing; a move to thread for negotiation is a handoff, not a failure.
- **Fallback** keep the canvas and the previous version; fall back to text or manual controls; never blank the artifact.

## Ambient

Work that runs without the user watching: scheduled, triggered, long-running or monitoring, with the outcome arriving later.

- **Wins when** the agent acts while the user is elsewhere and the moment to interrupt is separate from the moment it works.
- **Loses to** thread, canvas or inline when the user is actively working on the task and needs to steer step by step.
- **Entry and scope** state what is watched or acted on, the trigger and the stop condition; the user confirms automatic actions before the first run.
- **While it works** keep to the attention budget: a compact status line, not a streaming log; detail on demand; routine progress does not interrupt; batch non-urgent updates into a digest.
- **Interruption** three levels: FYI, decision required, blocked. Only the last two may notify, and a decision arrives with enough context and a one-tap answer; the user picks the channel.
- **Waiting for you** a run paused on an approval stays findable where the user looks for pending work, not buried in a thread.
- **Return** after an absence, show a return summary with pending decisions and failures first, what changed while away, and mark stale results.
- **Stop and undo** the run can be stopped from wherever the user is; undo and checkpoints state their limits.
- **Fallback** a failed or missed run says so where it matters, keeps its state and can be retried; work beyond the agent's authority escalates to a named person with context.

## Across surfaces

- **One run, several surfaces.** A step may start on thread, be confirmed inline, continue on canvas and report back ambient. Name the handoff: thread → inline apply, canvas → approval on the artifact, run → return summary.
- **State belongs to the artifact or the run, not the conversation.** Resuming on another surface or after a break shows the same state.
- **Verbs stay native.** Do not simulate a thread inside a notification or a canvas; a compact summary with a decision is enough.
- **Questions stay explicit and structured.** Where the user answers, a question is a form with answer, decline and cancel; never fold a pending question into progress or bury it in the transcript.
- **Decisions live where the user is.** A pending approval, question or failure is reachable and answerable from the surface the user is already on.
- **Density follows attention.** Live detail on the surface the user is watching; a status line and a return summary everywhere else.
