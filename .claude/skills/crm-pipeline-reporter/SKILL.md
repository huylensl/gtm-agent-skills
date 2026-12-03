---
name: crm-pipeline-reporter
description: Builds the weekly pipeline report from any CRM or from raw exports. Works with Salesforce, HubSpot, Marketo, Zoho, Pipedrive, or a spreadsheet. Shows what closed, what is at risk, what marketing influenced, and what to decide. Flags where the data is unreliable instead of pretending.
---

# crm-pipeline-reporter - Claude Skill

Drop this file into `.claude/skills/crm-pipeline-reporter/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it for the weekly or monthly pipeline read: what moved, what is at risk, what marketing did, what needs a decision. Works with any CRM. Works with no CRM at all, on raw exports, because the discipline is the discipline: source, stage, velocity, influence, and the honest gaps.

## When not to use it

Do not use it to forecast with false precision. A pipeline report describes what is on the board. It does not promise the future. Do not use it to grade individual reps. Rep performance is a sales-manager conversation, not a marketing report.

## Inputs

1. The data: a CRM export, a report from the CRM's own dashboard, or a spreadsheet. Columns that matter: account, source, stage, amount, close date, owner, created date, and anything that ties a deal to marketing (campaign, UTM,触点 log).
2. The period: this week, this month, this quarter.
3. Definitions: what counts as a lead, an MQL, an SQL, a pipeline dollar. If the team has no definitions, the skill writes the report with the definitions it uses, stated.

## The five sections

One report, five sections, always in this order.

1. What closed. Deals won in the period, revenue, average deal size, sales cycle length. Marketing-attributed versus total, shown as a range when attribution is imperfect.
2. What is open. Open pipeline by stage, weighted value, aging. The report names the stage where deals pile up.
3. What is at risk. Stalled deals: no activity in 14 days, close date passed, amount slipped twice. Each risk deal gets one line: last touch, next action, owner.
4. What marketing did. Spend, leads, MQLs, meetings held, pipeline created, pipeline influenced. Influenced pipeline is shown as influenced, with its source: first touch, any touch, or a stated attribution rule.
5. What to decide. Three decisions max, each with the number that justifies it: a reallocation, an escalation, a kill list.

## Works with any system

The skill adapts to what exists:

- Salesforce: pull the standard pipeline fields, campaign influence data if enabled.
- HubSpot: lifecycle stages, original source, contact-to-deal association.
- Marketo: no deals of its own. Marketo is a marketing automation system. The pipeline numbers come from the CRM, and Marketo contributes the lead-source and nurture history.
- Zoho, Pipedrive, spreadsheets: same five sections, whatever fields exist.
- No source or messy data: the report still runs, with a data-quality note at the top listing what was missing, what was assumed, and what is unreliable. Absence of data is a finding, not a silence.

## Rules

- Every number has its source. Field names, export date, or a stated assumption. No unsourced numbers.
- Absence is not zero. "No campaign data" is not "no marketing influence". It is "unmeasured", and it says so.
- Influenced pipeline is a range, not a point. State the attribution rule: first touch, any touch, or custom. The number changes with the rule. Hide it and the report lies.
- Marketing spend appears with its output. Spend without outcomes is a decision prompt, not a report line.
- Missing data is flagged in section 5 when it blocks a decision. One line: what is missing, what it would change.
- No fake precision. Dollars rounded, percentages to whole numbers, no decimal theater.
- Short lines, plain words.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.

## Procedure

1. Read the source. Identify which CRM or export shape it is, and which columns exist.
2. Write the data-quality note first. Missing columns, stale fields, date ranges that do not line up.
3. Build the five sections from what exists. Apply the stated definitions consistently.
4. Compute: closed revenue, open pipeline by stage, stalled deals, marketing influence, spend-to-outcome.
5. Draft the three decisions. Each one carries its number.
6. Output the report. Flag every gap in place, in the section it affects.

## Output format

```
PIPELINE REPORT: <period>, source: <CRM/export>, prepared <date>

DATA QUALITY: <missing fields / assumptions / 1-3 lines>

1. CLOSED: $<revenue>, <n> deals, avg $<x>, cycle <n> days. Marketing-attributed: <n>% (rule: <rule>).
2. OPEN: $<amount> across <n> deals. Stage pileup: <stage> (<n> deals, avg age <n> days).
3. AT RISK: <n> deals, $<amount>.
   - <account>: no activity <n> days, next action <x>, owner <name>.
4. MARKETING: spend $<x>, leads <n>, MQLs <n>, meetings <n>, pipeline created $<x>, influenced $<x> (rule: <rule>).
5. DECISIONS NEEDED:
   1. <decision> - the number: <x>. Recommend: <move>.
   2. ...
   3. ...

UNMEASURED: <what attribution cannot see, one line>
```

## Good examples

Good 1, the HubSpot read. Weekly export, lifecycle stages present, no campaign influence field. The report runs sections 1-4 from source fields, marks influence as unmeasured, and decision 1 is "add original-source-plus-campaign field capture, one sprint, because $1.2M of open pipeline cannot be attributed today".

Good 2, the Salesforce read with influence. Campaign influence enabled. Closed report shows 42 percent marketing-attributed, influenced pipeline $890k against $120k spend. The decision: scale the two campaigns producing 70 percent of influenced pipeline, flag the third for a kill review.

Good 3, the spreadsheet with no CRM. A team on Google Sheets. The report builds all five sections from the sheet, marks the data-quality note with "no source column: influence unmeasured", and the first decision is "define the source column, 10 minutes, it unlocks every future report".

## Bad examples

Bad 1, the unmarked export. The report reads a HubSpot export as if influence data existed, states 68 percent marketing-sourced, and does not say which rule produced the number. Fails the rule statement. Verdict: name the rule or drop the claim.

Bad 2, the silent zero. "Campaign data missing, so marketing contributed $0 this month." Fails the absence rule. Missing data is unmeasured, not zero. Verdict: state it as unmeasured with the cost of measuring it.

Bad 3, the decimal forecast. "Pipeline will close at $487,231.90 by Q3 with 87.4 percent confidence." Fails the precision rule and the forecast rule. Verdict: pipeline reports describe the board, not the future. Ranges and round numbers.

## Test inputs

1. A Salesforce report with stages, amounts, campaign influence. Expect all five sections with the influence rule named.
2. A HubSpot export with lifecycle but no influence field. Expect sections 1-4 plus the unmeasured flag and the field-capture decision.
3. A Marketo-only ask. Expect the skill to ask for the CRM side, because Marketo does not hold deals.
4. A messy spreadsheet with three different close-date formats. Expect the data-quality note to lead and the report to still run.
5. An executive asks for a single forecast number. Expect a range with assumptions, not a point.

## Prompt (copy-paste version)

Build my pipeline report from this data (CRM export, dashboard screenshot, or spreadsheet; Salesforce, HubSpot, Marketo, Zoho, Pipedrive, or raw). Period: this month. Give me the five sections: closed, open, at risk, marketing influence with the attribution rule named, and three decisions with numbers. Flag every data gap in place, mark unmeasured as unmeasured, and round every number. No fake precision.

## How I use it

Monday mornings, before the spend conversation. The five-section shape keeps the meeting on decisions instead of archaeology: what closed, what is stuck, what marketing bought, and what the team should decide this week. The data-quality note has ended more arguments than any dashboard, because it says out loud what the numbers cannot see.
