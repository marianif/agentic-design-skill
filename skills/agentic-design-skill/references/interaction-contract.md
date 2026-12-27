# Interaction Contract

Step 2 of the Agentic Design loop. Fill this before any screen, component list or code. Keep it to one page: if it does not fit, narrow the scope rather than growing the form. Replace every placeholder; when something is unknown, write an `Assumption:` line instead of leaving a silent gap.

## Job

- **User:** <who this is for>
- **Job to be done:** <one line>
- **Agent's role:** <one sentence: what the agent does, not how the UI looks>
- **Done looks like:** <observable outcome from the user's side>

## Context

- **Cost of a wrong result:** <critical | complementary> — <why>
- **Proactivity and interruption:** <reactive on request | opportunistic | watch in background> — <interruption tolerance and notice>
- **Data and permissions:** <private data, money or permissions involved; sensitivity>

## Delegation boundary

- **Agent may decide and act alone:** <list>
- **Agent proposes, user confirms:** <list>
- **Agent never does:** <list>
- **Autonomy:** <suggest | act on request | proactive with notice>
- **Subagents:** <does the agent delegate part of the run? If so, how a child run appears, what it inherits and how the user sees it>
- **Reversibility per action:** <undoable | reversible with effort (say how) | irreversible, needs approval>

## Trust, correction, failure

- **Visible while working:** <what the user can see of progress, sources and assumptions; what folds into a summary and what stays always visible>
- **When the agent asks:** <structured question form: fields, required or optional, choices and Other; what decline and cancel do; where a pending question lives>
- **Correction:** <how the user fixes a wrong result and sees that it took effect>
- **Explanation level:** <none | outcome only | why and sources | full action log>
- **Three failures to design for:** <tool timeout | missing permission | off-schema or partial result — adapt to this job>
- **Deterministic fallback:** <what stays usable when the agent fails; what is preserved>

## Success and limits

- **Success signal:** <observable, user-side, matches "Done looks like">
- **Agent limits and non-goals:** <what it cannot do, stated to the user>
- **Open assumptions:** <Assumption: ...>

If the contract does not fit on one page, the scope is too big: split the design instead of shrinking the font.