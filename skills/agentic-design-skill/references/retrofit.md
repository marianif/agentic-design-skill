# Agentifying an existing screen or flow

Entry lookup for briefs that start from something that already exists: a page, a form, a dashboard, a multi-screen flow or a static feature that should become agentic. Read this before the loop. The job is not to add AI to the current UI; it is to decide, step by step, where delegation helps, where it does not, and what the user sees instead.

## 1. Map today first

Rewrite the current flow as an ordered list of steps. For each step note what the user does today (screen, field, button, other tool), which judgment or decision it involves, and what data it reads or writes. Merge trivial steps. If the flow is too large, split by journey and say which one you are doing.

## 2. Fill the step ledger

The first artifact is a table, before the framing:

| Step | Today | Disposition | Surface | Why |
|---|---|---|---|---|
| ... | what happens now | leave manual / assist inline / delegate with approval / run in background | thread, canvas, inline or ambient; "—" for manual | cost of a wrong result and reversibility |

Dispositions:

- **Leave manual** — the step is fine as it is, or the judgment is the user's alone. This is a valid answer and often the right one.
- **Assist inline** — the agent proposes a local change to existing content; the user reviews it in place (`references/surfaces.md`).
- **Delegate with approval** — the agent prepares or decides, and the user confirms before anything lands.
- **Run in background** — the agent acts, watches or prepares while the user is elsewhere, and reports back later.

Justify each disposition from the cost of a wrong result and the reversibility of the action, not from what is fashionable. A step whose intent is clear and whose result is visible does not need a chat thread. A step that needs negotiation, missing detail or "why?" may deserve one.

## 3. Keep the old path as the fallback

The existing screen or flow is the deterministic fallback. For every delegated step, the user can still complete the job by hand when the agent fails, is blocked, or lacks permission. Say explicitly what stays, what becomes optional, and where the manual path lives.

## 4. Simplify what the agent takes over

Name the fields, screens or taps that disappear, merge or become optional because the agent covers them. Do not keep dead controls next to the new flow. Manual override is not the same as preserving every old step.

## 5. Contract only the delegated steps

Run the loop on steps with a delegated disposition. Steps left manual need no contract row, surface or state sheet. If no step has a delegated disposition, stop and say that the flow is fine as it is.

## Red flags in your own output

- A step ledger where every disposition is "assist inline" or "delegate" — no step left manual, none removed.
- A chat panel or prompt box added beside untouched screens.
- A "Rewrite with AI" button that opens an empty prompt and leaves the rest of the flow unchanged.
- The agent repeating a judgment the user already made, or a new step added where the old job was fine.
- An irreversible action delegated without approval; the manual path removed.
- Screens drawn before the ledger and the contract for delegated steps exist.

## Output order

Step ledger → framing (3 lines) → Interaction Contract for delegated steps → surface map → state and failure sheet → optional wireframes, flows or code. Step numbers in later artifacts refer to ledger rows.
