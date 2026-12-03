---
name: creative-char-guard
description: Validates ad copy against platform character limits, banned words, and formatting rules before it ships. Returns a pass or fail per headline and description with exact counts, and proposes fixes under the limit. Catches problems before the platform rejects the ad or the brand bar catches it.
---

# creative-char-guard - Claude Skill

Drop this file into `.claude/skills/creative-char-guard/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it on every piece of ad copy before it ships: headlines, descriptions, primary text. A rejected ad costs a day. A brand-violating ad costs trust. This skill checks both in one pass, with exact counts, not eyeballing.

## When not to use it

Do not use it on blog posts or landing pages. Different medium, different rules. Do not use it to write copy. It validates and fixes what exists; generation is a different skill.

## Inputs

Give it the ad copy as a structured list:

1. Per headline: the text, and the format it is for.
2. Per description: the text, and the format it is for.

Format decides the limits. State the format for every string.

## Limits

| Format | Headlines | Descriptions |
|---|---|---|
| Google Search RSA | 30 chars | 90 chars |
| Google Demand Gen / Performance Max | 40 chars | 90 chars |
| Reddit title | 300 chars | body field |
| LinkedIn headline | 200 chars | intro 600 chars |

Character counts include spaces. Punctuation counts. Emoji count as more than one character in some renderings: when in doubt, leave headroom.

## Banned words

These words are banned in ad copy. They are either empty superlatives or platform-flagged triggers:

- leverage (as a verb), unlock, empower, best-in-class, cutting-edge, game-changing, synergy, holistic, revolutionary, disruptive, world-class, seamless

Banned punctuation: em dashes. Anywhere. Use commas, periods, or colons instead.

Banned content:

- Competitor names or trademarks in ad copy. Landing pages can name them; ads cannot.
- Dollar signs or per-unit pricing in ads for API products. Pricing lives on the landing page.
- Specific latency numbers. Sub-200ms claims date fast and can be unverifiable.

## Procedure

1. Count every string with code, not by eye. `len()` in any scripting language. Report the exact count next to the limit.
2. Scan for banned words, case-insensitive. Report the word and its position.
3. Scan for em dashes, competitor names, dollar signs next to API product copy, and latency claims.
4. Flag duplicates: the same headline twice in one ad set is a wasted slot.
5. For every failure, propose a fix that passes the same check. A fix that is over the limit or uses a banned word is not a fix.
6. Output the verdict table. If anything fails, do not ship. There is no "close enough."

## Rules

- Validate the original AND the replacement. A rewrite that introduces a new violation is two failures, not one.
- Never silently fix. Show original, issue, proposed fix, in that order. The owner approves every change.
- When a fix cannot fit the limit without losing the claim, say so: "this claim needs 34 characters, the limit is 30, pick what to cut."
- Numbers in copy must be real. If a claim needs a number and none was supplied, flag it rather than inventing one.
- Pinning rules for RSAs: pin brand and primary value prop to position one, never pin position two, CTA headlines go unpinned in position three.

## Output format

```
AD COPY VALIDATION - <ad set name>

FAILURES (N)
1. Headline: "<original>" (<count>/30)
   Issue: over limit by <N> chars
   Fix: "<proposed>" (<count>/30) OK

2. Description: "<original>" (<count>/90)
   Issue: banned word "unlock" (position 14)
   Fix: "<proposed>" (<count>/90) OK

PASSES (M)
- "<headline>" (28/30) OK

DUPLICATES
- Headline "<text>" appears 2x in ad set, remove one

VERDICT: DO NOT SHIP until failures are fixed.
After fixes, re-run this check on the new text.
```

All pass:

```
VERDICT: CLEAN. Ship-ready. N headlines, M descriptions, all under limit, no banned words, no duplicates.
```

## Good examples

Good 1. Headline "Build agents on fast inference" is 30 characters, exactly at the RSA limit. Verdict: pass, but flag it: zero headroom means a one-character edit breaks it. Suggest a 28-character variant for safety.

Good 2. Description "Unlock real-time voice AI" fails on "unlock". Fix: "Real-time voice AI, live in minutes" which drops the banned word and keeps the claim. Re-run: clean.

Good 3. Two headlines in one RSA are both "Deploy AI on your terms". Verdict: duplicate. Propose one replacement: "Deploy AI your way" or keep one and rewrite the other. Platform counts wasted slots against ad strength.

## Bad examples

Bad 1. "Lightning-fast, best-in-class voice AI!" fails twice: "best-in-class" is banned, and the exclamation point adds nothing. Fix drops the banned phrase.

Bad 2. A fix proposal that reads "Unlock fast inference" still contains a banned word. That is not a fix. The skill rejects its own proposal and tries again.

Bad 3. Shipping with one failure "because it is minor." There is no minor failure. The platform rejects or the brand bar does.

## Test inputs

1. A 15-headline RSA where one headline is 31 characters. It should fail that one headline with the exact count and a 30-character fix.
2. A Demand Gen headline at 40 characters. Pass at the limit, flag zero headroom.
3. A description containing "cutting-edge infrastructure". Fail on the banned word, propose a concrete replacement.
4. A headline with an em dash. Fail, propose the comma or colon version.
5. A competitor name in a headline. Fail on trademark, note that landing pages may name competitors but ads may not.

## Prompt (copy-paste version)

Validate this ad copy. Check every headline and description against the limits for its format with exact character counts. Flag banned words, em dashes, competitor names, pricing in API ads, and latency claims. Propose a fix for every failure that itself passes the check. Show original, issue, fix. Verdict per ad: CLEAN or DO NOT SHIP.

## How I use it

Every RSA, every Demand Gen ad, every Reddit creative goes through this before it goes anywhere near a platform. The 30-second check has caught banned words, over-limit headlines, and duplicate slots. The platform rejects ads for the first; the brand bar rejects them for the rest.
