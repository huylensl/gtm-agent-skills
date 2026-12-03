---
name: attribution-decision-helper
description: Turns "which channel produced this" into a defensible decision. Runs the attribution ladder from last-click through incrementality, shows the range each model gives, and recommends the cheapest measurement that can answer the question. For any team on any stack, with or without a CDP.
---

# attribution-decision-helper - Claude Skill

Drop this file into `.claude/skills/attribution-decision-helper/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it when a budget decision needs attribution support: which channel gets more spend, which campaign gets cut, which audience produces revenue. The skill does not sell a model. It picks the cheapest measurement that answers the actual question, and shows the range the answer lives in.

## When not to use it

Do not use it to promise certainty. No model removes the uncertainty, they each allocate it differently. Do not use it mid-quarter to relitigate a spend plan the team already agreed: attribution readouts belong at the budget conversation, not in every channel fight.

## Inputs

1. The question: what decision is the attribution supposed to support? Name the decision.
2. The channels: what runs (search, social, display, creators, events, outbound).
3. The data that exists: click IDs, UTMs, CRM records, survey data, marketing touch logs.
4. The budget at stake: how much money moves on this answer.

## The ladder

Measurement types, cheapest to most expensive. Climb only as high as the decision needs.

1. Self-reported attribution ("how did you hear about us"): a one-field form or a sales rep question. Cheap, imperfect, surprisingly durable. Captures the dark social that clicks miss. Every serious setup has this running.
2. Last-click and platform-reported conversions: what the ad platform says it did. Useful, biased toward itself. Never sum across platforms: the numbers overlap.
3. First-touch and multi-touch (any-touch) from CRM data: who first arrived, and who was touched on the way. Requires clean UTMs and a CRM that stores them. This is the workhorse for B2B budget questions.
4. Lead-source mix with holdouts: when a channel pauses for a period, the leads it was producing stop appearing. A paused experiment reads reality, not a model's opinion.
5. Incrementality tests (geo holdout, audience split): the gold standard, costs the most. Reserve for the biggest budget questions.
6. Marketing mix modeling: for large accounts with years of data. Out of scope for most teams, and honest about that.

## The decision rules

- Pick the cheapest rung that can move the decision. A $10k reallocation does not need an incrementality test. A $500k question might.
- Never compare platforms by summing their self-reported numbers. Each platform claims overlapping credit. Compare against CRM truth.
- The CRM is the referee. Platform numbers explain; CRM numbers decide.
- Ranges over points: report the spread across models, not one number. "Last-click says 30, first-touch says 45, so the truth is in between and the decision survives either."
- If the decision survives the whole range, make the decision. If it does not, the measurement upgrade is the decision.
- Dark social exists: podcasts, word of mouth, Slack groups, newsletters, communities. Self-reported capture is the only measurement that sees it. A report with no self-reported field is a report with a blind spot.
- Short lines, plain words.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.

## Procedure

1. State the decision. One sentence: what moves based on the answer.
2. List the channels and the data that exists today.
3. Pick the ladder rung: the cheapest that answers the question with the data on hand.
4. Compute the readout under that rung, plus one rung up, to show the range.
5. Recommend: make the decision on the range, or upgrade measurement first. Say which and why.
6. If upgrading, name the cheapest upgrade that closes the gap. One field, one tool, one test.

## Output format

```
ATTRIBUTION DECISION: <question>, budget at stake $<x>

DATA ON HAND: <click IDs / UTMs / CRM / none / surveys>
RUNG SELECTED: <rung, why>
READOUT (rung N): <numbers per channel>
RANGE CHECK (rung N+1): <how the picture moves>
DARK SOCIAL CHECK: <self-reported field present? yes/no>

DECISION: <the recommendation, stated plainly>
MEASUREMENT UPGRADE: <one line, or "not needed">
```

## Good examples

Good 1, the rung-3 budget call. Question: shift $50k between LinkedIn and Google. Data: UTMs and CRM. Rung 3: first-touch favors Google, any-touch favors LinkedIn. Range: 55/45 either way. Decision: split the shift 60/40 toward Google, re-read next quarter. No tool purchase needed. The decision survives the range.

Good 2, the holdout experiment. Question: is display doing anything? Rungs 1-3 say display appears in 20 percent of any-touch journeys, but display clicks are tiny. Rung 4: pause display in two regions for six weeks. Pipeline dips 4 percent in paused regions only. Answer: display assists, resume at reduced spend. Cost of the experiment: one quarter of patience.

Good 3, the honest single field. A B2B team adds "how did you hear about us" to the signup form. Month two: 38 percent of pipeline accounts say "community" or name a podcast, sources that click data never showed. The budget conversation changes that month, because the dark social finally has a number.

## Bad examples

Bad 1, the summed dashboard. The team adds up platform-reported conversions across Google, LinkedIn, Meta: total exceeds CRM revenue by 3x. Fails the overlap rule. Verdict: never sum self-reported platform numbers. Compare each against CRM truth, then use ranges.

Bad 2, the MTA trap. A team spends $200k on an attribution tool for a $5k reallocation question. Fails the cheapest-rung rule. Verdict: the answer was on rung 3, free, with data they already own. The tool cannot answer better than the question needs.

Bad 3, the single-truth fight. Two leads argue last-click versus first-touch for a week. Fails the range rule. Verdict: show both numbers, name the decision that survives either, and move. Attribution debates end when the decision is stated, not when one model wins.

## Test inputs

1. A $20k reallocation between two paid channels with clean UTMs. Expect rung 3, a range, and a decision.
2. A team that cannot say whether display assists. Expect rung 4 or 5, designed as a pause experiment with regions or audiences.
3. A signup flow with no self-reported field. Expect the dark-social check to flag it and the upgrade to be one form field.
4. A stakeholder wants one attribution number for the board. Expect the range with labels and the refusal to name a single truth.
5. An enterprise account with years of data asking about MMM. Expect the skill to say what MMM needs (data volume, years, spend scale) and whether the account is there.

## Prompt (copy-paste version)

Help me make this attribution decision. Here is the question, the channels, the data we have (click IDs, UTMs, CRM, surveys), and the budget at stake. Pick the cheapest rung of the attribution ladder that answers it, show the readout plus one rung up for range, check the dark-social capture, and recommend: decide on the range, or upgrade measurement first. Never sum platform self-reported numbers against each other.

## How I use it

Every budget fight that starts with "which channel actually works" ends with this skill. The ladder keeps the measurement proportional to the decision, the range keeps the report honest, and the self-reported field keeps the dark social from being invisible. The cheapest answer that moves the decision is the right answer.
