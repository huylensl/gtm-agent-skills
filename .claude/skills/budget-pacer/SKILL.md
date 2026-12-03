---
name: budget-pacer
description: Checks spend against the plan with plain pacing math, flags the campaigns drifting off pace in both directions, and drafts reallocations for a human to approve. It never moves a dollar by itself.
---

# budget-pacer - Claude Skill

Drop this file into `.claude/skills/budget-pacer/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it on a pacing check: the Monday read, the mid-month look, or the morning after spend spiked. The skill does one job well: compare actual spend to expected spend, day by day, campaign by campaign, and say where the plan and the money have parted ways. It drafts the reallocation. A human approves it.

## When not to use it

Do not use it to set bids, launch campaigns, or decide strategy. It reads numbers and drafts moves. Do not use it on a campaign that just launched: a campaign inside its learning period moves in ways that look like a problem and are not. Give it two weeks before pacing verdicts.

## Inputs

1. The plan: monthly spend target per campaign, or per channel if that is how the plan is written.
2. Actual spend to date per campaign, from the platform, not from memory.
3. The window: days elapsed, days in the period.
4. Any known spend events: a launch, a pause, a promo, a season.

## The math

Expected spend to date = monthly plan × (days elapsed ÷ days in period).

Pacing percentage = actual spend ÷ expected spend × 100.

- 90 to 110 percent: on pace. Nothing to do.
- 110 to 120 percent above, or 80 to 90 percent below: drift. Watch it, note it, no move yet.
- More than 120 percent above: overpacing. At this rate the campaign exhausts early or blows the plan. Draft the throttle.
- More than 80 percent below: underpacing. The campaign is losing its auctions or its delivery is broken. Draft the fix, not just a raise.

Run-rate math for an overpaced campaign: days of runway = remaining budget ÷ (actual spend ÷ days elapsed). If the runway is shorter than the days left in the month, the campaign exhausts before the month does. That is the line to show the team.

## Rules

- Every number shows its math. Days elapsed, days in period, expected, actual, delta. No verdict without the arithmetic.
- An overpaced campaign is not always a win. It can be a runaway budget cap, a bid spike, or an auction that got expensive. Check what the spend bought before calling it good.
- An underpaced campaign is not always a dud. It can be a delivery problem, a narrow audience, or a bid that lost the auction. A dud and a broken campaign get different fixes.
- The best campaign in the account being underpaced is the most expensive quiet failure in paid media. It means the winner is starving. Say it in the draft.
- Learning period: a campaign in its first 14 days does not get reallocated away on performance alone. Delivery noise is high and the verdict is not in yet.
- Lag: one bad week is not a trend. Performance is a reason to review, not yet a reason to move money.
- Floor: keep every campaign above a minimum you set, for example $10 a day. A reallocation that starves a campaign below the floor is a pause decision, and pauses need a human.
- Cross-campaign moves are drafts only. The skill proposes, the human approves.
- Short lines, plain words.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.

## Procedure

1. List the campaigns with plan, spend to date, and window.
2. Compute expected spend and pacing percent per campaign. Show the arithmetic.
3. Sort: overpacing first, then underpacing, then on-pace.
4. For each flag, name the likely cause from the inputs. If the inputs cannot explain it, say what data would.
5. Draft the reallocation: from where, to where, how much, and what you expect to happen. One draft per move.
6. End with the approval ask. The human says yes, no, or change the number.

## Output format

```
PACING CHECK: <month>, day <elapsed>/<total>

| Campaign | Plan | Spent | Expected | Pace | Verdict |
|---|---|---|---|---|---|
| <name> | $x | $x | $x | x% | OVER / DRIFT / ON PACE / UNDER |

RUNWAY: <campaign> runs out in <n> days, <m> days left in month.

DRAFT MOVES
1. Move $<amount>/day from <campaign> to <campaign>. Reason: <one line>. Expected effect: <one line>.
2. ...

APPROVAL: <human decides. Nothing moves until they say so.>
```

## Good examples

Good 1, the mid-month throttle. Day 15 of 30. Plan $6,000, expected spend $3,000, actual $3,900. Pacing: 130 percent. Runway math: spend runs at $260 a day, budget remaining is $2,100, so the campaign exhausts in 8 days against 15 left. Draft: throttle to $140 a day, which lands the month on plan, and move the surplus to the runner-up. Human approves.

Good 2, the quiet failure. The best campaign by pipeline sits at 62 percent pace with a healthy cost per lead. The draft does not shrug. It says the winner is starving, delivery is capped, check the audience size and the bid, and it drafts the raise with the pipeline cost of every day it stays capped.

Good 3, the learning-period save. A week-two campaign shows a bad cost per acquisition and the draft moves its budget out. The skill refuses: the campaign is inside its 14-day learning window. It drafts nothing and sets a re-check date on day 15. The team keeps the budget, and the campaign turns on day 19.

## Bad examples

Bad 1, the blind raise. A campaign paces at 140 percent and the fix is to raise its budget. Fails the math rule. Overpacing means the budget exhausts early, so the raise spends more and still exhausts early. Verdict: throttle, then check what the spend bought. A raise is not a diagnosis.

Bad 2, the stolen lunch. A reallocation draft pulls budget from the strongest campaign because its cost per acquisition rose last week. Fails the lag rule: last month's winner does not stop being the winner because one week dipped. Verdict: check whether the rise is noise before moving money off the account's best asset.

Bad 3, the silent move. The skill reallocates budget in the platform directly. Fails the approval rule. The skill drafts, the human approves, and the platform change happens after the human says so.

## Test inputs

1. Day 10 of 28, plan $5,600, actual $2,400 across four campaigns. Expect a pacing table, one campaign flagged, and a draft with math.
2. A campaign at 91 percent pace with a cost per acquisition 40 percent worse than target. Expect the skill to separate pace from performance: the pace is fine, the performance is the question, and the two get different responses.
3. The best campaign underpacing at 65 percent with capped delivery. Expect the starvation call-out and a raise draft, not a shrug.
4. A campaign 8 days into its learning period pacing at 130 percent. Expect no reallocation draft and a re-check date.
5. A reallocation that would take a campaign below the floor. Expect the skill to call it a pause decision and route it to a human.

## Prompt (copy-paste version)

Check my pacing. Here is the plan per campaign, spend to date, and the window. Compute expected spend and pacing percent, show the math, flag the drift in both directions, run the runway math on anything overpacing, and draft the reallocations. Respect learning periods and the minimum floor. Do not move anything: every move is a draft for me to approve.

## How I use it

Monday mornings. Ten minutes: paste the spend table, get the pacing table, approve the draft moves. The skill catches the two failures a spreadsheet hides: the winner quietly starving, and the runaway burning its month in eight days. The human still says yes. That is the point.
