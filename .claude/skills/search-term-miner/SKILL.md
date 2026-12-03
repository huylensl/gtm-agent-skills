---
name: search-term-miner
description: Mines the search terms report into three lists, winners to add as exact, junk to add as negative, and the gray zone that needs a human call. Works on Google, Bing, Reddit keyword targeting, and any query-shaped report.
---

# search-term-miner - Claude Skill

Drop this file into `.claude/skills/search-term-miner/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it on any query report: Google search terms, Bing, Reddit keyword placements, review-site queries. The report is the only place the platform tells you the actual words that spent money. The skill clusters them and drafts the match-type moves. You approve the lists.

## When not to use it

Do not use it to write ad copy or restructure campaigns. It reads one report and drafts three lists. Do not use it on a query report thinner than about 30 clicks: the clusters are noise before that. Say so and wait.

## Inputs

1. The query report: term, campaign, ad group, impressions, clicks, cost, conversions (or pipeline, if wired).
2. The account's keyword list, so winners are judged against intent.
3. Your match-type policy, or the defaults below.

## The policy

Defaults, and why:

- Competitor and branded terms: EXACT match. The brand query has one job: catch the person already looking for you, at the lowest waste. Exact holds that line. Never broad. Broad on a brand term pays for strangers who searched a competitor.
- Solution and category terms: PHRASE match. The phrase family catches the real variants, plurals and adjacent wording, without buying the long tail of nonsense. Never broad. Broad on a solution term spends on whoever searched anything nearby.
- Broad match: nowhere by default. Broad is a research tool that spends like a habit. If an account must use it, quarantine it in one campaign with a budget cap, and this skill audits it monthly.

## The three lists

1. WINNERS: queries with conversions or clear intent, worth their own exact-match keyword. Add as exact, watch the search term keep converting, then bid it on its merits.
2. NEGATIVES: queries that spent money with no path to intent. Support tickets, job seekers, students, competitors' hiring pages, free seekers, wrong product meaning. Add as negatives at the campaign or shared list level.
3. GRAY ZONE: relevant-ish, unproven, or ambiguous. No auto-add, no auto-negative. Hand to the human with the spend so far and one line on the two ways it could break.

Cluster the report before listing: same intent, same cluster. A term that shows up four ways belongs in one row, with its combined cost.

## Rules

- Show the money per cluster: spend, clicks, conversions, cost per conversion. No list without the numbers that earned it.
- A negative with zero spend is an opinion. Negatives come from queries that spent.
- Winners must have converted, or be the exact intent the account is built to catch. A winner is not a high-click-rate term. It is a term that produces the acquisition.
- The gray zone is a real output, not a failure. Say what spend would settle it, and move on.
- Re-run on a schedule: weekly while spend is fresh, monthly once the account is stable. Query reports rot fast.
- Short lines, plain words.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.

## Procedure

1. Read the report. Total queries, total spend, total conversions. Say whether the report is thick enough to mine.
2. Cluster queries by intent. Name each cluster in two words.
3. Score clusters: converters first, spenders next.
4. Draft the three lists with the money attached. Winners get match type and suggested keyword. Negatives get a level, campaign or shared list. Gray zone gets the settle-price.
5. Flag the queries that converted but have low impression share. Those keywords are underfunded winners.
6. End with the approval ask.

## Output format

```
QUERY REPORT: <window>, <n> queries, $<spend>, <n> conversions.

WINNERS (add as exact)
1. "<term>" - $<spend>, <n> conversions, cost per conversion $<x> -> exact, keyword "<term>"

NEGATIVES (block)
1. "<term family>" - $<spend>, 0 conversions, reason: <one line> -> campaign level

GRAY ZONE (human call)
1. "<term>" - $<spend> so far. Reads as <intent A> or <intent B>. Settles with $<x> more or a <question for sales>.

UNDERFUNDED WINNERS: <terms with conversions and low impression share>

APPROVAL: human reviews the lists. Nothing is added or blocked until then.
```

## Good examples

Good 1, the competitor family. "Alternative to [competitor]" shows 14 variants, $840 spent, 6 conversions, cost per acquisition $140 against a $400 target. All 14 go on the winners list as exact, and the note says the family is underfunded with impression share at 23 percent. Raise bids, raise budget, or lose the share. The team picks.

Good 2, the honest gray zone. "How to calculate bandwidth cost" family: $310 spent, zero conversions, informational intent. This is a gray zone, not a negative by default: the intent could feed a nurture asset. The skill says so and names the settle-price, $150 more or a landing page that answers the question.

Good 3, the clean negative. "Free api key generator": $180 spent, zero conversions. Negative at campaign level. No gray zone debate. Free seekers do not become deals.

## Bad examples

Bad 1, the click-rate winner. A term with a 9 percent click-through rate, zero conversions, $600 spent, added as a winner because it looks engaging. Fails the winner rule. Winners produce acquisitions. Verdict: gray zone at best, with the $600 in the row.

Bad 2, the pre-emptive negative. A term blocked because someone "would never buy that", with $0 spent. Fails the money rule. Verdict: leave it in the report and wait for the spend. Opinions do not go in the negative list. Spent queries do.

Bad 3, the broad sprawl. A solution keyword moved to broad match to "capture more demand". Fails the match-type policy. Verdict: phrase match, and if breadth is needed, a quarantine campaign with a cap.

## Test inputs

1. A 200-row Google search terms report for the month, one product line. Expect clusters, three lists, and money per row.
2. A report with 12 clicks total. Expect the skill to say too thin, and to say what volume would make it mineable.
3. A competitor-term query that converted once at a cost per acquisition twice the target. Expect a gray zone with the number, not an auto-add.
4. A brand query spending next to competitor queries. Expect an exact-match recommendation for the brand term, and a check that brand spend is not bleeding into competitor groups.
5. A Reddit keyword report with no conversion column. Expect the skill to fall back to spend and intent, and to say what data would sharpen the lists.

## Prompt (copy-paste version)

Mine this query report. Here are the terms with impressions, clicks, cost, and conversions. Cluster by intent, then draft three lists: winners to add as exact, negatives for the spent junk, and a gray zone with the settle-price. Match policy: exact for brand and competitor, phrase for solution terms, no broad. Show the money on every row and tell me which winners are underfunded.

## How I use it

Monthly, per account, before the budget conversation. The search terms report is the cheapest market research the account owns: the words customers actually spent money on. This skill turns that report into moves in twenty minutes, and the gray zone keeps the judgment calls with the human.
