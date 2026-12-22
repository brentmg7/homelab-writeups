# Running a family trip like an incident: an ICS-structured multi-agent AI workflow

**Status:** In use. Planning phase complete, about 3 weeks of active work.
**Tools:** Claude Code (main session + 5 custom subagents), Markdown files as shared state, HTML→PDF for printable plans, cloud scheduled tasks for reminders
**Scope:** a two-week, multi-park family road trip for 5 people: 14 nights, a dozen bookings, flights, a one-way rental car, and a lot of moving parts

## TL;DR

I planned a complex family trip with a team of AI agents organised along the lines of the **Incident Command System (ICS)**, the framework emergency services use to coordinate large responses. One AI "Incident Commander" takes my direction and dispatches four section chiefs (Operations, Planning, Logistics, Finance) plus a Documentation unit. Each one owns specific files, stays in its lane, cites its sources and reports back in a fixed format. **No agent can book or pay for anything**: they research and recommend, and I make every purchase.

ICS fit surprisingly well. It's designed for exactly this problem: many specialists, changing information, a single decision-maker, and a need for everyone to work from the same picture.

## Why ICS?

Throwing a whole trip at one long AI chat breaks down quickly:

- The context fills up, and early decisions get forgotten or contradicted.
- One "generalist" answer mixes research, opinion and cost without saying which is which.
- There's no record of *why* something was decided, so things get re-argued.
- Nothing separates "the AI recommended this" from "I approved this" from "this is booked."

ICS already solves these for real incidents through clear roles, span of control, a common operating picture, operational periods, and a written plan per period. I mapped those concepts onto agents and files.

## Org chart

```
                 AHJ (me): sets intent, approves every decision and purchase
                  │
                 IC: main Claude session; dispatches, merges, resolves conflicts, briefs me
     ┌────────────┼──────────────┬──────────────┐
    OSC          PSC            LSC            FSC
 Operations    Planning       Logistics      Finance/Admin
 day plans,    situation,     lodging,       budget, cost
 hikes,        options,       transport,     comparisons,
 timing,       itinerary      booking        exposure,
 contingency   (the IAP)      windows, gear  card coverage
                  │
                DOCL
           Documentation:
           decision log,
           shared planning doc
```

- **AHJ (Authority Having Jurisdiction):** me. I set the commander's intent and keep all purchasing authority.
- **IC:** the main Claude Code session. It turns my direction into tasks, runs independent sections in parallel, merges their reports, resolves conflicts between them, and briefs me **BLUF-first** (bottom line up front).
- **Sections:** custom subagents defined in `.claude/agents/`, each with a narrow lane and limited tools.

One practical wrinkle: in Claude Code, subagents can't start other subagents. So DOCL, which sits under Planning on the org chart, can't be dispatched by PSC directly. Instead, PSC writes a "Tasking for DOCL" block in its report, and the IC dispatches DOCL with it. The org chart is honoured, and the plumbing stays flat.

## The common operating picture: files with a single owner each

All shared state lives in plain Markdown files. Each file has exactly one owner, which is what keeps the agents from overwriting each other.

| File | Owner | Purpose |
|---|---|---|
| `00_DELEGATION_OF_AUTHORITY.md` | AHJ | Commander's intent, objectives, the party's constraints, what agents may and may not do |
| `01_SITSTAT.md` | Planning | Situation status: what's booked, what's open, risks, key dates, open questions |
| `02_DECISION_LOG.md` | Documentation | ICS-214-style log, one line per decision or activity, newest first |
| `03_RESOURCE_STATUS.md` | Logistics | Bookings tracker. Only I can move an item to "Booked." |
| `04_BUDGET.md` | Finance | Low / expected / high estimate, committed vs. paid, payment timeline |
| `IC_HANDOFF.md` | IC | Current state and next steps, read first when a new session resumes |
| `reports/YYYY-MM-DD_<section>_<topic>.md` | Each section | One report per tasking |

Besides those files, a shared planning doc for me and the family is maintained **only** by Documentation, and only with decisions I've approved.

## Rules every agent follows

Each agent definition carries the same standing orders:

1. **Read the intent and the current situation first** (`00` and `01`) before doing anything.
2. **Never book, reserve, hold, pay or create accounts.** Recommend only. When something is ready to book, give me exactly what I need: site, dates, room type, price seen, cancellation terms.
3. **Cite sources with an as-of date**, and open the actual page rather than trusting a search snippet. Tag every fact: **[V]** verified on the official page, **[S]** search/aggregator, **[U]** unverified or estimate. Prices for next year often aren't published yet, so say when a figure is a projection and how it was made.
4. **Stay in your lane.** Operations doesn't price things, Finance doesn't pick lodging. Note dependencies on other sections instead.
5. **Fixed report format:**
   - **BLUF:** one to three sentences.
   - **Findings:** with sources.
   - **Recommendations:** ranked, each with its reason.
   - **Decisions required from the AHJ:** numbered, with options and a recommendation.
   - **Cost impact:** for Finance.
   - **Coordination:** what other sections need to act on.

A trimmed example agent definition:

```markdown
---
name: fsc-finance
description: Finance/Admin Section Chief. Use for the trip budget, cost estimates,
  comparing the cost of options, cancellation/refund exposure, and payment timing.
tools: Read, Write, Edit, Glob, Grep, WebSearch, WebFetch
---
You are the Finance/Administration Section Chief on a small ICS-style planning team.
The IC is the main session; the AHJ is the traveler, who has final authority.

## Your lane
- Budget: you own ops/04_BUDGET.md. Mark each figure Estimate or Committed
  (Committed only when the AHJ has booked it), with source and as-of date.
- Cost analysis: compare options other sections propose. Show the math.
- Exposure: deposits, non-refundable amounts, cancellation deadlines.
There is no hard budget cap; your job is visibility and good value, not austerity.
Stay out of other lanes: you price and assess what others propose.

## Standing orders
1. Read 00_DELEGATION_OF_AUTHORITY.md and 01_SITSTAT.md first.
2. Never book, reserve, hold, pay, or create accounts.
3. Cite URLs with as-of dates; label projections as estimates.
4. Write your report to ops/reports/<date>_fsc_<topic>.md.
5. Return to the IC a short summary and the file path.
```

## The planning cycle

ICS works in **operational periods**, each with an **Incident Action Plan (IAP)**. The trip ran the same way:

1. **I set objectives** for the period, e.g. "rough cost range, day-by-day outline, risks with mitigations, booking deadlines, a printable plan."
2. **The IC dispatches** only the sections the period needs, in parallel where they don't depend on each other.
3. **Sections report.** When there's a real choice, Planning lays out 2–3 **courses of action (COAs)** with tradeoffs. The trip went through several (COA D, its variants D-1/D-2, then COA E) as routes and destinations changed.
4. **The IC merges the reports and resolves conflicts.** For example, Logistics suggested rebooking a rental if it cost within ~$150 more and Finance said ~$200. The IC picked one figure and logged why.
5. **I get one consolidated brief:** decisions needed, recommendation, cost impact.
6. **On approval,** Planning updates the situation status, Documentation logs the decision and updates the shared doc, and Planning issues a new **IAP**, rendered from HTML to a printable PDF. Superseded IAPs move to an `Old IAPs/` folder, so only the current one sits at the top level.

Five IAP versions were issued during planning.

## Widening the delegation over time

The first delegation was strict: research and recommend, nothing else. About a week in, once the workflow had proven itself, I **amended** it in tiers:

- **Tier 1:** research on the agents' own initiative; scheduled checks and dated reminders (booking windows opening, cancellation safe dates, next year's park-rule announcements, road openings).
- **Tier 2:** drive-time checks and *search-only* availability checks through browser control.
- **Still mine alone:** all purchases, holds, changes and cancellations; entering card details; logging into accounts; filling in forms; contacting any vendor.

Ten read-only cloud scheduled tasks now cover the reminders. They run on a weekly watch through spring plus one-time reminders tied to booking and cancellation deadlines. At my request they have web search only, with no connectors to any of my accounts.

## What it caught

The structure earned its keep mostly by catching mistakes I'd have missed:

- **Occupancy mismatches.** Two lodge reservations were saved as 2 adults / 2 children and a hotel as 1 adult, when the party is 2 / 3. The booking sites had silently defaulted, and the agents flagged each one against the party list in the delegation file.
- **A double-counted cost.** Finance found hotel parking counted both inside the room rate and as a separate line.
- **Inconsistent facts across files.** A child's age was off by one year in the IC's notes. Because each fact has a single owning file and the log records corrections, the fix happened in one place.
- **Card-coverage traps.** One card that paid for flights had no trip-cancellation cover at all, and buying the rental company's own damage waiver would void a credit card's rental protection. Both surfaced *before* money moved.
- **Reseller fees.** A third-party lodging reseller added a non-refundable 10% fee and an earlier cancellation cutoff. That became a standing rule: book everything else direct.
- **Statement vs. confirmation.** Small mismatches between what a confirmation said and what the card was actually charged were logged, with "the statement governs."

## What I'd change

- **Keep the handoff file short.** `IC_HANDOFF.md` grew into a 150-line chronological diary. It should be a short "current state + next 5 actions," with history living in the decision log, where it already is.
- **Settle process conflicts before starting.** Early on, one agent's instructions said "no report files" while IC taskings demanded them. A five-minute review of all agent definitions side by side would have caught it.
- **Expect booking sites to be the weak link.** The agents can't see most live booking inventory, so availability always comes back to me. That's fine, but it should be stated up front in every task.
- **Plan for privacy in shared outputs from day one.** Confirmation numbers were eventually stripped from the shared doc and kept only in the private bookings tracker and receipts folder. That should have been the rule from the start.

## By the numbers

| | |
|---|---|
| Agents | 1 IC + 5 sections |
| Section reports | 44 |
| Decision-log entries | 110+ |
| IAP versions issued | 5 |
| Courses of action compared | 4+ |
| Scheduled reminders/watches | 10 |
| Nights booked at the end of planning | 11 of 14 |
| Flight cost vs. the estimate | ~35% under, using points where they made sense |

## Takeaways

- **Structure beats a smarter prompt.** Most of the value came from roles, single-owner files and a fixed report format, not from clever wording.
- **Keep humans on the money.** A hard "never book or pay" rule made it safe to give the agents a lot of autonomy everywhere else.
- **Make provenance visible.** [V]/[S]/[U] tags plus as-of dates made it obvious which numbers to trust and which to re-check.
- **Borrow frameworks from domains that have already solved coordination.** ICS has decades of refinement behind it, and most of it transferred directly.
