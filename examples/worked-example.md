# Worked example — a weekend-trip agent

A full run of the five steps on a small brief:

> Add an agent to our travel app. The user describes a weekend trip; the agent searches flights and hotels, proposes an itinerary, books after approval, and can watch prices in the background.

## Step 1 — Frame the job

- **Cost of a wrong result:** complementary for suggestions, critical for booking and payment.
- **Proactivity:** acts when asked; price watch is opt-in after a plan exists. Low interruption tolerance outside one alert when a watched price hits the threshold.
- **Data sensitivity:** high — dates, preferences, card and calendar.

## Step 2 — Interaction Contract

**Job**

- **User:** a busy traveler booking a two-night weekend within a few weeks.
- **Job to be done:** get a workable trip planned and booked without juggling tabs.
- **Agent's role:** searches flights and hotels, assembles an itinerary, books only after explicit approval.
- **Done looks like:** confirmed bookings with codes in the itinerary and a total the user approved.

**Context**

- **Cost of a wrong result:** critical at booking, complementary during search.
- **Proactivity and interruption:** on request, plus optional price watch between visits; one notification when the threshold is reached.
- **Data and permissions:** dates, budget, card and calendar — high sensitivity, explicit consent.

**Delegation boundary**

- **Agent decides alone:** search providers, candidate flights and hotels, draft itinerary.
- **Proposes, user confirms:** final itinerary, price and booking.
- **Agent never:** books or charges without explicit approval; shares card details with providers not listed at approval.
- **Autonomy:** act on request, plus opt-in price watch.
- **Reversibility:** search and draft are undoable; booking is reversible only with fees and manual cancellation, so it needs approval; watch can be stopped any time.

**Trust, correction, failure**

- **Visible while working:** which searches are running; provider prices and timestamps; assumptions (dates, airport).
- **Correction:** edit dates in place, swap any flight or hotel, keep the original branch to compare.
- **Explanation level:** why and sources — price, provider and cancellation terms on every booking item.
- **Three failures:** provider timeout during search; missing payment or calendar permission; partial or off-schema provider result.
- **Deterministic fallback:** the partial plan stays editable with the unverified leg marked and excluded from the total; inline connector for a missing permission without losing the draft; manual provider links for any leg; the card is never charged without approval.

**Success and limits**

- **Success signal:** the user reaches confirmed bookings in one session, with no surprise in the total.
- **Limits:** single destination, two to four nights, no changes after booking yet; stated in the plan.
- **Open assumptions:** `Assumption:` prices in the user's currency, one traveler.

## Step 3 — Surface map

| Delegated step | Surface | Vocabulary | Why this surface |
|---|---|---|---|
| Describe the trip | Thread | Wayfinders: Initial CTA, Follow up, Prompt details | The request arrives in natural language; the agent needs one or two clarifying questions. |
| Review the plan | Canvas | Governors: Stream of thought; Tuners: Filters | Comparing flights and hotels needs room, visible sources and side-by-side legs. |
| Approve booking and payment | Inline control | Governors: Verification, Cost estimates, Controls; Trust builders: Disclosure | The decision belongs to the plan the user is looking at; approval is one action, not a retyped "yes". |
| Try an alternative | Canvas | Inputs: Inline action, Restructure; Governors: Branches | Editing a leg in place and keeping the original branch visible beats overwriting it. |
| Watch prices | Ambient + inline | Trust builders: Consent; Governors: Controls, Memory | Runs after the user leaves: opt-in, one threshold alert, threshold and stop controls back in the plan. |
| Recover from a failure | Inline in canvas | Trust builders: Caveat; Governors: Controls; Wayfinders: Prompt details | The failure belongs next to the affected leg, with the next step within reach. |

## Step 4 — State and failure sheet

| Step | Thinking | Working (tool) | Waiting for you | Done | Blocked | Failed | User can |
|---|---|---|---|---|---|---|---|
| Describe | "Reading your request" | — | Follow-up question in the thread when dates or airport are unclear | Brief summarised back in one line | — | Could not parse the request: example prompts offered | Answer, edit the request, start over |
| Plan | "Finding flights and hotels" | Provider status rows: flight search, hotel search | — | Plan ready; each leg has price, provider, timestamp | Payment not connected: inline connector on the approval row, plan still editable | Provider timeout: leg marked "Not verified", retry that leg only; incomplete provider data: leg marked "Not verified", excluded from total, manual link offered | Stop, redirect, swap a leg, edit dates, retry, undo draft |
| Approve | "Preparing booking" | Rechecking availability and total | Summary with total, cancellation terms, card last four | Bookings confirmed; codes appear in the itinerary | Card declined: reason shown, no booking made, try another method | Provider rejects the booking: no charge, conflict shown, alternative offered | Approve, cancel, choose alternative, return to plan |
| Watch | — | Monitoring the saved trip's price | Opt-in line: "Tell me if the price drops below..." | One alert when the threshold is reached | — | Feed stale: "Last checked 2 h ago" beside the threshold; alert delivery fails: shown in-app at next visit, never silently dropped | Set threshold, pause, stop |
| Compare | "Building the alternative" | Rebuilding the changed leg | — | Branch chosen; the original stays available | — | — | Choose a branch, restore original, edit |

## Step 5 — Critic pass

| Gate | Result | Evidence |
|---|---|---|
| Capability | Pass | Contract states the role and limits (single destination, two to four nights); limits appear in the plan. |
| Control | Pass | Stop, redirect and swap in the canvas; watch can be paused or stopped; approval is explicit. |
| Correction | Pass | Edit dates and swap legs before booking; branches keep the original. |
| Explanation | Pass | Every leg shows provider, price, timestamp and cancellation terms; search progress shows sources. |
| Global control | Pass | Payment consent at approval; memory and stop for price watch; calendar and payment connected only when needed. |
| Change | Pass | No adaptive behavior in scope; any change to watch rules or data use is shown in the plan. |

All six pass, so a wireframe may follow if the brief asks for one. This example stops at the artifacts.

## What the loop prevented

The default answer was a chat thread with a "Book now" button. The loop surfaced the irreversible step that needed approval, the permissions that can be missing mid-task, the provider failures that have to degrade into an editable partial plan, and price watching as a separate opt-in surface instead of another chat message.