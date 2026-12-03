---
name: campaign-forensics
description: Takes a table of ad campaigns with spend and conversions, finds the ones burning money, ranks them by wasted spend, and drafts a pause list with exact numbers. Never pauses anything itself. Flags learning-period campaigns as untouchable.
---

# campaign-forensics - Claude Skill

Drop this file into `.claude/skills/campaign-forensics/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it on any campaign table with spend. Every paid account has campaigns that look alive and produce nothing. This skill finds them, ranks them by how much they waste, and drafts the pause list. It turns a feeling ("something is off with our spend") into a table with numbers.

## When not to use it

Do not use it on a single campaign you already decided to pause. Do not use it to judge awareness campaigns on cost per lead: awareness campaigns buy attention, not form fills, and judging them on CPA is how good campaigns get killed. Do not use it to take action. It drafts recommendations. A human approves every pause.

## Inputs

Give it the campaign table, one row per campaign. Minimum columns:

1. Campaign name.
2. Platform (Google Ads, LinkedIn, StackAdapt, Reddit, Meta, or other).
3. Spend (any currency, consistent).
4. Clicks.
5. Conversions (or deals, or leads, whatever the account's action is).
6. Age in days, or launch date so you can compute it.

Optional columns that make the output sharper: impressions (enables CTR), funnel stage (TOFU, MOFU, BOFU), product or audience, region.

## Procedure

1. Compute per row: CPA (spend divided by conversions), CVR (conversions divided by clicks), CTR (clicks divided by impressions) when impressions exist. Show the math in the table, not just the verdict.
2. Classify each row:
   - PAUSE CANDIDATE: spend above the account's waste threshold with zero conversions. A common threshold is 3 to 5 times the account's cost per action, or a flat 300 in account currency. Pick one threshold, state it, apply it to every row.
   - CREATIVE PROBLEM: CTR under 0.5 percent with more than 5,000 impressions. The campaign serves and nobody clicks. The audience is fine, the ad is not.
   - WATCH: spending with weak signals but not yet over the waste threshold. Re-check next cycle.
   - LEARNING: under 14 days old. Untouchable. List it, mark it exempt, do not recommend anything on it.
   - HEALTHY: conversions present, or CPA below account average.
3. Rank PAUSE CANDIDATES by spend, highest first. The top row is your biggest leak.
4. For each pause candidate, write one line of evidence: "spent 412 with 0 conversions over 21 days, account CPA is 86." Numbers, not adjectives.
5. Output the table and the drafted actions. Never execute. The agent recommends, a human clicks.

## Rules

- Never recommend pausing a campaign with conversions above zero. If it converts, it stays, the question is budget, not life.
- Never judge a campaign younger than the learning period. New campaigns have no data. Skipping them is not caution, it is correctness.
- Never judge TOFU or awareness rows on CPA. Mark them exempt and say why in one line.
- Never recommend a pause without the evidence line. A number without context is a guess.
- Every recommendation carries a confidence tag: HIGH when the signal is unambiguous, MEDIUM when the threshold is close, LOW when the data is thin. The human sees the tag before deciding.
- If the table is missing conversions or spend, stop and ask. Guessing the missing column fabricates the whole report.

## Output format

Return the result in this exact shape:

```
Scope: <N> campaigns, <date range>, waste threshold <amount>, learning cutoff <N> days

PAUSE CANDIDATES (ranked by spend)
- <campaign> | <platform> | spent <amount>, 0 conv, <N> days old | CPA math: <show it> | confidence: HIGH

CREATIVE PROBLEMS
- <campaign> | CTR <value> on <N> impressions, account average <value> | confidence: MEDIUM

WATCH
- <campaign> | <one line why>

LEARNING (exempt)
- <campaign> | <N> days old, review after <date>

HEALTHY
- <campaign> | CPA <value>, <N> conversions

DRAFT ACTIONS (for human approval)
1. Pause <campaign> - saves <amount> per month at current pace
2. ...
```

## Good examples

Good 1. A row reads: campaign "Retargeting - Broad", spent 480, 0 conversions, 19 days old, account CPA 62. Verdict: PAUSE CANDIDATE, HIGH confidence. Evidence line: "spent 480 with 0 conversions over 19 days, 7.7 times the account CPA." The math makes the case; no adjectives needed.

Good 2. A row reads: campaign "Dev Audience - Video", 42,000 impressions, 61 clicks, 0 conversions, CTR 0.15 percent. Verdict: CREATIVE PROBLEM, MEDIUM confidence. The audience engaged enough to serve; the ad did not earn the click. Recommendation is refresh the creative, not pause the audience.

Good 3. A row reads: campaign "New Market Test", 6 days old, spent 90, 0 conversions. Verdict: LEARNING, exempt. Output line: "6 days old, review after day 14." Nothing else. This is the correct answer even though the temptation is to flag it.

## Bad examples

Bad 1. "Campaign X is underperforming and should probably be paused." No number, no threshold, no math. Verdict: rejected. Rewrite with the spend, the conversions, and the comparison to account CPA.

Bad 2. Pausing a 9-day-old campaign because it spent 200 with no conversions. That is the learning period doing its job. Verdict: rejected. The skill marks it LEARNING and moves on.

Bad 3. Flagging a TOFU video campaign for "0 leads at 900 spend." Awareness campaigns are not judged on leads. Verdict: rejected. Mark exempt, one line why.

## Test inputs

Try it on these five tables before trusting it:

1. A table where one campaign spent 500 with 0 conversions and 30 days of history. It should be the top pause candidate with HIGH confidence.
2. A table where the top spender has 4 conversions at triple the account CPA. It should be WATCH, not pause: it converts, the question is efficiency.
3. A table with three campaigns under 14 days old. All three should be LEARNING, exempt, no recommendations.
4. A TOFU campaign with 0 conversions and high impressions. It should be marked exempt with the one-line why.
5. A table with a missing conversions column. It should stop and ask, not fabricate.

## Prompt (copy-paste version)

Here is my campaign table. Compute CPA, CVR, and CTR where possible. Classify each row as PAUSE CANDIDATE, CREATIVE PROBLEM, WATCH, LEARNING, or HEALTHY. Rank pause candidates by spend with one evidence line each. Skip anything younger than 14 days and anything awareness-stage. Draft the actions for my approval; never execute anything.

## How I use it

I run it every Friday against the live spend table. It is the difference between "I think a few campaigns are weak" and "these four campaigns wasted 1,860 this month, here is the pause list." The pause list goes to a human. Nothing moves without a click.
