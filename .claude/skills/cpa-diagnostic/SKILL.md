---
name: cpa-diagnostic
description: Diagnoses a cost-per-acquisition spike before anyone touches a budget. Runs a causal checklist from most to least likely, names the suspect with evidence, and drafts the fix. It never pauses a campaign itself.
---

# cpa-diagnostic - Claude Skill

Drop this file into `.claude/skills/cpa-diagnostic/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it when cost per acquisition jumps and someone's first instinct is to touch the budget. A CPA spike has causes that a budget change cannot fix: a tracking break, a definition drift, a season, a tired creative. This skill walks the checklist in order, names the suspect, and drafts the fix. It does not pause anything.

## When not to use it

Do not use it for steady-state optimization, bid strategy questions, or a campaign that has always been expensive. It is a spike tool. Do not use it on day one of a spike with a single data point: wait for the second day, or the next full cycle, before calling anything a cause.

## Inputs

1. The number: current cost per acquisition, prior cost per acquisition, and the window where the spike started.
2. The conversion definition: what counts as the acquisition, and whether it changed.
3. Platform data: impressions, clicks, click-through rate, cost per thousand impressions, conversion volume, for the spike window and the baseline.
4. Change log: anything edited in the last 14 days. Creative, audience, bid, budget, event config, landing page.

## The checklist

Run top to bottom. Stop at the first suspect the evidence supports. The order is most to least likely to be the true cause.

1. Definition drift. Did the conversion event change? A renamed event, a changed deduplication rule, a shorter attribution window, or a new counting setting can double or halve conversions on paper. The spend did not change. The math did.
2. Tracking break. Is the pixel or tag still firing? Did consent drops cut conversion volume? A campaign whose conversions stop firing shows a rising CPA while real acquisitions continue off the record. Check volume first: falling conversions with steady clicks is a tracking suspect, not a performance suspect.
3. Volume shift. Did impressions or clicks fall? Auction pressure, seasonality, or a delivery cap can cut volume while efficiency holds. CPA rises when the denominator shrinks. That is a delivery problem, not a targeting problem.
4. Mix shift. Same totals, different segments. If spend moved toward a pricier audience, geo, or placement, blended CPA rises with no per-segment change. Break the window by segment before blaming the ads.
5. Creative fatigue. Same creative, rising frequency, falling click-through rate. Frequency past 3 to 5 impressions a week buys fatigue, and costs rise to compensate. Refresh or rotate.
6. Auction pressure. Costs up across the account, not just one campaign. Season, quarter end, competitor push. Everyone's CPA moved, not just yours.
7. Bid and budget mechanics. A budget cut caps delivery. An edit resets learning. A bid cap loses auctions. Check the change log.
8. Lead quality. Same cost per lead, worse close rate downstream. That is not a media problem and no budget change fixes it. Route to sales and the offer, with the close-rate data attached.

## Rules

- Every suspect carries an evidence line: the metric, the window, the number. A hunch is not a diagnosis.
- One suspect at a time. Fix the top one that fits the evidence, re-measure, then climb the list. Fixing three things at once tells you nothing about which fix worked.
- No budget change on day one. A spike is a fact, a diagnosis takes a second data point, and the budget is rarely the cause.
- The 50 percent rule: a CPA spike of 50 percent or more is a halt signal. Draft the pause, surface it loudly, and wait for the human. Smaller spikes follow the checklist.
- Never let the checklist skip to number 8. Media teams love blaming lead quality because it is hard to disprove from the media side. Volume, mix, and tracking come first, with evidence.
- Short lines, plain words.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.

## Procedure

1. State the spike: current CPA, baseline CPA, window, percent change. Show the percent math.
2. Run the checklist. For each item, check the inputs and write one line: fits or does not fit, with the number.
3. Stop at the first suspect that fits. Name it. If two fit, say which one you would fix first and why.
4. Draft the fix. One move. State what you expect to change and by how much, so the re-measure has a target.
5. Say what to re-measure, when, and what result would clear the suspect.
6. If the spike is 50 percent or worse, the draft is a pause, and the ask is immediate.

## Output format

```
SPIKE: CPA $<now> vs $<baseline> (+<pct>%), window <dates>.
CHECKLIST
1. Definition drift: <fits / no> - <evidence line>
2. Tracking break: <fits / no> - <evidence line>
...
SUSPECT: <name>. Why: <one line>.
FIX DRAFT: <one move>. Expected: <metric> moves from <x> to <y> by <date>.
RE-MEASURE: <when>. Clear if <condition>.
```

## Good examples

Good 1, the silent deploy. CPA up 60 percent in three days, clicks steady, conversions down 55 percent. The checklist stops at number 2: the pixel ID changed during a site deploy. Fix draft: restore the event, re-measure tomorrow. No budget touched, because the real cost per acquisition never moved.

Good 2, the average that lied. Blended CPA up 25 percent, every segment unchanged. The checklist stops at number 4: budget moved toward a pricier geo last week. Fix draft: split the geo back out, or accept the blended number knowingly. The ads did not get worse. The average moved.

Good 3, the tired cut. CPA up 20 percent, click-through rate down 35 percent, frequency at 6.2. The checklist stops at number 5: creative fatigue. Fix draft: rotate the runner-up variant, cap frequency at 4, re-measure in 7 days.

## Bad examples

Bad 1, the reflex cut. CPA spikes, budget drops 30 percent the same afternoon. Fails the day-one rule. The spike was a tracking break, the cut throttled a healthy campaign, and the "fix" hid the real problem for a week. Verdict: diagnose first, touch spend last.

Bad 2, the lead-quality dodge. CPA up 40 percent, checklist never run, conclusion is "sales says leads are soft". Fails the order rule. Items 1 through 7 carry evidence lines and none were checked. Verdict: run the checklist. If volume, mix, tracking, creative, and auction all pass, then the quality conversation starts, with the close-rate data attached.

Bad 3, the shotgun. Fix the creative, reset the bids, and raise the budget on the same day. Fails the one-suspect rule. Whatever happens next week is unexplainable. Verdict: one move, one re-measure.

## Test inputs

1. CPA up 55 percent in 4 days, conversions down, clicks flat. Expect a tracking suspect with the volume evidence and a no-spend-change draft.
2. CPA up 20 percent, costs up 35 percent, across every campaign in the account. Expect auction pressure and a hold draft, not a platform fix.
3. CPA up 15 percent on one campaign only, frequency 7.1, click-through rate down. Expect fatigue, a rotation draft, and a frequency cap.
4. CPA steady, close rate down. Expect checklist item 8 routed to sales with data, and a refusal to call it a media problem without evidence.
5. CPA up 80 percent. Expect the 50 percent halt rule, a pause draft, and an immediate human escalation.

## Prompt (copy-paste version)

Diagnose this CPA spike before anyone touches the budget. Here is the CPA now and before, the window, the platform metrics, and the change log. Run the checklist top to bottom, show an evidence line for each suspect, stop at the first one that fits, draft one fix, and tell me what to re-measure and when. If the spike is 50 percent or worse, draft the pause and escalate.

## How I use it

The reflex under pressure is to cut budget. This skill exists to absorb that reflex. Most spikes are not performance: they are math changes, tracking breaks, and seasons. The checklist turns a panic afternoon into one evidence line after another, and the budget stays untouched until the suspect is named.
