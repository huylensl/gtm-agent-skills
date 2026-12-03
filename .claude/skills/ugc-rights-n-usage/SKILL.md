---
name: ugc-rights-n-usage
description: Checks what a brand can legally do with creator content before the money moves. Covers usage rights, whitelisting, paid amplification, per-platform licensing, AI training clauses, and the renewal cliff. Flags every gap for a human contract review.
---

# ugc-rights-n-usage - Claude Skill

Drop this file into `.claude/skills/ugc-rights-n-usage/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat. Use it before signature, not after the ad is live.

## When to use it

Use it before any creator contract: a one-off post, a whitelisting deal, paid amplification of creator content. The skill checks what the brand may do with the content: organic, paid, per-platform, duration, and edits. It flags the gaps for human contract review. It is not a lawyer, and it says so.

## When not to use it

Do not use it as legal advice. It is a checklist and a negotiation-prep tool. The human and legal review the contract. Do not use it after signing. The leverage is gone. Do not use it for employee-generated content, that is employment law, not creator licensing.

## Inputs

1. The proposed deal: what is being bought, at what price, for how long.
2. The content plan: where the content will run (organic, paid, both), and on which platforms.
3. The contract draft or the platform's standard terms (TikTok Creator Marketplace, YouTube BrandConnect, influencer marketplace standard agreements).
4. Who signs for the brand: employee, agency, or the brand entity itself.

## The checklist

Run before signature. Each item is a gate: ask, get it in writing, or do not assume.

1. Usage scope. What exactly may the brand do: post organically, run as paid ads, edit, cut down, or repurpose into other formats? "Organic post" does not include paid use. Paid use requires a separate grant. Get it in writing, per platform.
2. Whitelisting grant. If ads will run through the creator's handle (Meta/Instagram, TikTok Spark Ads, LinkedIn), the contract needs the explicit grant to run ads from their account, the duration, and the spend cap if any. The brand pays for the media, the creator grants the access. Without the written grant, running ads from their handle is not permitted.
3. Duration. How long the rights last: 30 days, 6 months, in perpetuity, or tied to a specific campaign. Perpetuity costs more. Know the renewal date at signing. Calendar it. A lapsed license with a live ad is a legal exposure, and it is common.
4. Territory. Where the ads may run: US only, North America, worldwide. A worldwide grant on a US-only brief is wasted money; the reverse is legal exposure.
5. Exclusivity. Is the creator blocked from promoting competitors, for how long, and in what category. Exclusivity costs a premium. Decide whether it is needed for the goal.
6. Edits and cutdowns. May the brand cut, re-edit, or reformat? If the brand needs a 15-second cut for paid, say so in the contract. Some creators price edit rights separately.
7. AI training clause. New and common: brands and platforms may claim rights to train AI on creator content. Check whether the contract grants AI training rights, and whether the creator can decline. This is a business term, not a legal footnote. Decide deliberately.
8. Credit and brand safety. Required disclosure format, required tagging, and any approval right the creator holds on edits. Creators may require approval on cutdowns; that is normal and worth respecting for long-term relationships.
9. Renewal cliff. Calendar the end date. A live ad with a lapsed license is the most common exposure. Set a renewal or takedown reminder 14 days before expiry.
10. Payment terms. Net-30 is standard. Per-deliverable or on completion, stated. Never pay before delivery unless the creator is proven.

## Rules

- Paid use is a separate grant from organic use. Assume nothing. Get each platform named.
- Every gate ends in writing. Verbal grants do not protect a paid campaign.
- Perpetuity is a price decision, not a default. Ask for the quote with and without perpetuity, and decide with the media plan in hand.
- Whitelisting needs the handle, the duration, the spend cap, and the exit terms. Cap the spend unless the deal is structured otherwise.
- The skill flags gaps. It does not draft contracts. A human and legal make the final call, and the skill says so every time.
- Short lines, plain words.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Not legal advice. Human contract review is required.

## Procedure

1. Read the proposed deal and content plan. List every place the content will run.
2. Run the 10 gates. For each, mark: granted, missing, or needs negotiation.
3. Flag the gaps. Each gap is a line in the brief to the human: what is missing, why it matters, the question to ask.
4. For whitelisting, draft the exact grant language to request: platforms, duration, spend cap, exit terms.
5. Calendar the renewal date. State the 14-day reminder.
6. Hand to the human for contract review. The skill stops here.

## Output format

```
USAGE RIGHTS CHECK: <creator>, <deal>, <date>

DEAL: <what is bought, price, duration>
CONTENT PLAN: <where it runs>

GATES
1. Usage scope: <granted / missing / needs negotiation> - <one line>
2. Whitelisting grant: <...>
3. Duration: <...>
4. Territory: <...>
5. Exclusivity: <...>
6. Edits and cutdowns: <...>
7. AI training clause: <...>
8. Credit and brand safety: <...>
9. Renewal cliff: <end date, reminder set>
10. Payment terms: <...>

GAPS TO NEGOTIATE
1. <gap, why it matters, question to ask>

RENEWAL DATE: <date, reminder 14 days prior>

NEXT: human contract review. This check is not legal advice.
```

## Good examples

Good 1, the paid-use catch. A deal granted "organic use" and the media plan included running the video as a paid ad. The check flagged it. The contract got the paid-use grant added per platform before signature. The campaign launched clean, and the renewal date went on the calendar.

Good 2, the renewal cliff. A 90-day license with no calendar entry. The check set the reminder 14 days before expiry. The media team renewed 10 days out, the ad kept running, no lapse.

Good 3, the AI clause. The standard contract granted AI training rights silently. The check flagged it. The creator's rate for AI training rights was priced separately, and the brand chose a no-AI-training clause for a 15 percent saving. Both sides knew what they were agreeing to.

## Bad examples

Bad 1, the silent ad. The brand ran a creator's video as a paid ad with an organic-only license. The creator found out, invoiced retroactively at 3x, and the deal soured. Fails the gates. Verdict: paid use is a separate grant. Get it in writing before launch.

Bad 2, the lapsed ad. A live ad on a lapsed license. Fails the renewal cliff gate. Verdict: the 14-day reminder exists for this. A live ad with a lapsed license is the most common and most avoidable exposure.

Bad 3, the perpetual assumption. The team assumed content ownership transfers on payment. It does not. Payment buys the grant, not the copyright. Fails the assumption rule. Verdict: state the scope and duration in the contract. Perpetuity costs more and is a decision, not a default.

## Test inputs

1. A 90-day organic-only deal, media plan includes paid. Expect the paid-use flag and per-platform grants requested.
2. A whitelisting deal with no duration on the ad access. Expect the flag and the grant language drafted.
3. A worldwide license for a US-only media plan. Expect the flag and the rights downgrade offer.
4. A contract with a silent AI training clause. Expect the flag and the business decision surfaced.
5. A renewal date 20 days out with no calendar entry. Expect the reminder set and the renewal decision surfaced.

## Prompt (copy-paste version)

Check this creator contract before we sign. Here is the deal, the content plan, and the draft terms. Run the 10 gates: usage scope, whitelisting grant, duration, territory, exclusivity, edits, AI training clause, credit, renewal cliff, payment terms. Flag the gaps with the question to ask each. Draft the whitelisting grant language if needed. Set the renewal reminder. This is not legal advice: human review before signature.

## How I use it

Before every signature. The gates take ten minutes and have caught the three expensive mistakes: paid use without the grant, live ads on lapsed licenses, and silent AI training clauses. The flag-then-human flow keeps the deal clean and the relationship intact.
