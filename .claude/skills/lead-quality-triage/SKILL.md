---
name: lead-quality-triage
description: Takes raw form fills or leads and separates real companies from junk before anyone reads a top-companies table. Counts the junk rate, flags reports that would mislead, and outputs the cleaned list. Never fabricates a company name to fill a gap.
---

# lead-quality-triage - Claude Skill

Drop this file into `.claude/skills/lead-quality-triage/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it on any lead list before it reaches a report, a slide, or a sales rep. Raw lead counts lie. A form can be filled by a student, a bot, a competitor doing research, or a person with a personal email typing their gmail handle in the company field. This skill finds them before the numbers go in a deck.

## When not to use it

Do not use it to score intent or rank buying readiness. That is a different skill. Do not use it to delete anything: junk leads are quarantined, not destroyed, because today's junk is sometimes tomorrow's real buyer with a work email.

## Inputs

1. The lead rows. Useful columns: company, email, form field answers, source, timestamp. Minimum: company and email.
2. The report the cleaned list will feed. A top-companies table needs different cleaning than a weekly volume count.

## Junk taxonomy

Classify every lead into one of:

- FREEMAIL: email at gmail, outlook, yahoo, icloud, hotmail, proton, or any personal provider, with the company field empty or set to the email's own domain. A person, not a company.
- DISPOSABLE: throwaway email domains (mailinator, 10minutemail, guerrillamail and kin). Ephemeral by design.
- PLACEHOLDER: company is "test", "test company", "N/A", "asdf", a keyboard mash, or the company name repeats the email handle.
- COMPETITOR: the company is a known competitor checking your pricing or ads. Not fake, but not pipeline either. Keep them in a separate bucket.
- BOT: same form filled many times in a minute, email patterns like a1b2c3@example, or nonsense free-text.
- REAL: passes all filters. A company with a work email that plausibly exists.

When in doubt, classify lower (REAL becomes SUSPECT, not the reverse) and say which rule fired.

## Procedure

1. Normalize: lowercase emails, strip whitespace, extract the email domain.
2. Classify each row with the taxonomy. Keep a per-rule count.
3. Compute the junk rate: junk divided by total. Two numbers matter: junk rate for the window, and REAL count after cleaning.
4. Flag the report: if junk exceeds half the rows, the raw number is not a number, it is noise with a headline. Say so in the output. A top-companies table built on 45 percent junk is misinformation.
5. Output the cleaned list, the junk table, and one line on what would improve data quality (form validation, work-email gating, clearer field labels).

## Rules

- Never invent a company name. If the company field is empty and the email is corporate, use the email domain as the company and mark it INFERRED.
- Never count a freemail lead as a company lead, even when the free text sounds like a business. It is a person until the domain says otherwise.
- Never drop a lead silently. Quarantine with the reason attached. "Removed 41 junk rows" is a number someone can audit.
- The cleaned count is the number that goes in reports. The raw count is trivia.
- One unguarded domain match can poison a whole attribution window: one personal-domain click tied to a campaign makes every personal-domain fill that month look "matched". Cross-check any campaign-to-lead join against this skill before publishing the number.

## Output format

```
LEAD QUALITY - <window>

RAW: <N> leads
REAL: <N> (<pct>%)
JUNK: <N> (<pct>%)

JUNK BREAKDOWN
- freemail: <N>
- disposable: <N>
- placeholder: <N>
- competitor: <N>
- bot: <N>

FLAG: <one line on whether the raw number is reportable>

CLEANED TOP COMPANIES (by any priority you supply)
1. <company> | <domain> | <source> | <date>
2. ...

DATA QUALITY NOTE
<one line: what would cut the junk rate>
```

## Good examples

Good 1. Window with 53 fills, 35 from gmail with company set to "gmail.com". Junk rate 66 percent. FLAG line: "raw count not reportable; cleaned count is 18." The report uses 18, and the junk table shows exactly which rules fired.

Good 2. A corporate email, company field empty. Classified REAL with company INFERRED from the domain. The output says so. Nobody downstream wonders where the name came from.

Good 3. Three fills in one minute from the same domain with incrementing emails. Classified BOT, quarantined with the pattern noted. One line: "same-domain rapid fills, likely automation."

## Bad examples

Bad 1. "Top company this month: gmail.com with 12 leads." That is not a company. That is the junk taxonomy's first rule. Verdict: rejected. Reclassify and re-run.

Bad 2. Deleting junk rows with no count. "Cleaned it up" is unauditable. The skill always reports how many, and by which rule.

Bad 3. A report that shows the raw count with a tiny footnote. If junk is over half, the raw number does not go in the headline. The cleaned number does.

## Test inputs

1. 100 rows, 40 percent freemail, several placeholder companies. Expect junk flagged at 45 to 55 percent, cleaned list under 60.
2. One row: jane@gmail.com, company "Gmail". Expect FREEMAIL, quarantined, not on any list.
3. A competitor domain checking pricing pages weekly. Expect COMPETITOR bucket, separate from REAL, noted in output.
4. One corporate email with an empty company field. Expect REAL, INFERRED from domain.
5. A burst of 30 fills in two minutes. Expect BOT, quarantined with the pattern.

## Prompt (copy-paste version)

Here are my lead rows. Classify every row as REAL, FREEMAIL, DISPOSABLE, PLACEHOLDER, COMPETITOR, or BOT, and say which rule fired. Give me the junk rate, the cleaned count, and a flag on whether the raw number is reportable. Output the cleaned top companies and a one-line data quality note. Never invent company names. Quarantine junk with reasons, never delete silently.

## How I use it

Every lead report goes through this first. It has caught freemail storms, competitor research floods, and bot bursts. The habit it builds: nobody sees a top-companies table that was not cleaned first, and the raw count never travels without the junk rate next to it.
