---
name: ugc-brief-writer
description: Writes a creator brief that survives delivery. Converts the marketing goal into a script skeleton, hard lines, and a freedom list, so the video ships with the right claims and the creator's own voice.
---

# ugc-brief-writer - Claude Skill

Drop this file into `.claude/skills/ugc-brief-writer/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it whenever a UGC or creator video gets commissioned: a one-off post, an ambassador series, whitelisted content for paid amplification. The brief is where most creator content dies. This skill writes the brief that survives contact with an edit suite.

## When not to use it

Do not use it for polished brand-film direction. UGC works because it looks like a person, not a production. Do not use it to write the creator's script word for word. The brief sets the skeleton and the constraints. The creator fills the voice.

## Inputs

1. The goal: awareness, consideration, or conversion, and the one action the video should cause.
2. The product and its claim: what it does, the strongest provable version of that claim.
3. The creator's own history: tone, hooks they use, what their audience expects.
4. The deliverables: count, length, format, deadline, usage rights.

## The brief anatomy

Six parts. Miss one and the revision cycle doubles.

1. The one goal. One action the video should cause. Visit, follow, try, click. A video with two goals has none.
2. The hook options. Three candidate hooks the creator can claim as their own. One with a real number, one contrarian, one question. The creator picks, the brief provides the material.
3. The skeleton. HOOK, PROBLEM, MECHANISM, PROOF, CTA. Not a script. A five-beat structure with one line each, so the creator improvises inside a shape.
5. The freedom list. What the creator may do their way: phrasing, examples, jokes, self-deprecation, their own B-roll. The freedom list is what keeps it UGC and not an ad.
6. The hard lines. What cannot change: product claim, disclosure, banned claims, platform rules, competitor mentions, legal restrictions. Plus the banned patterns: no em dash, no "not just X but Y", no throat clearing after the hook.

## Rules

- One goal per video. If the brief says build awareness and drive trials, cut it to the one the budget actually needs this month.
- The strongest provable claim only. If the claim needs a footnote to survive, it does not go in the brief.
- Hooks must be claimable by the creator. A creator who has never used the product cannot say "I was amazed". Give them hooks their own experience can support.
- Freedom list and hard lines both get written. Vague briefs produce vague content, and the vague parts come back as revisions.
- Disclosure is a hard line, not a suggestion. FTC and platform rules apply to creator content. State the exact disclosure format in the brief.
- Briefs specify what to avoid and what to do. A brief that only bans produces a creator who plays defense.
- Deliverables are one line each: count, length, orientation, deadline, revision count (2 is standard, more is scope creep).
- Short lines, plain words.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.

## Procedure

1. Confirm the one goal with the requester. If they say two, ask which one the budget needs.
2. Pull the product claim and check it against the provable claim. Weaken until provable.
3. Study the creator's last 5 posts for tone and hook style. Brief the creator they are, not the one the team wishes they were.
4. Draft the six-part brief. Show it in full.
5. Run the hard-line check: disclosure present, banned claims absent, banned patterns absent.
6. Hand over with the revision count stated. State that revising past 2 is a scope change.

## Output format

```
CREATOR BRIEF: <creator>, <deliverable>, <deadline>

1. GOAL: <one action>
2. HOOK OPTIONS (pick one, make it yours)
   - Number hook: "<one line with a real number>"
   - Contrarian: "<one line>"
   - Question: "<one line>"
3. SKELETON
   HOOK: <one line of what happens>
   PROBLEM: <one line>
   MECHANISM: <one line: how the product does it>
   PROOF: <one line: what we can show>
   CTA: <one line, the one action>
4. FREEDOM LIST (creator's call)
   - <item>
   - <item>
5. HARD LINES (non-negotiable)
   - Claim: "<the provable claim>"
   - Disclosure: <exact format>
   - Banned: <claims/patterns>
   - Banned patterns: no em dash, no "not just X but Y", no "No... Just..."
6. DELIVERABLES: <n> videos, <length> seconds each, <orientation>, due <date>, 2 revisions included
```

## Good examples

Good 1, the skeleton that shipped. A creator got a five-beat skeleton with one line per beat and a freedom list of six items. The first cut came back 85 percent usable. One revision, shipped. The brief's freedom list is why: the creator sounded like themselves inside the structure.

Good 2, the claim weakening. The team wanted "doubles your pipeline". The provable claim was "added $40k pipeline in one month for a team of 3". The brief used the specific version. The video converted 3x the category norm because specific claims survive skepticism, big ones do not.

Good 3, the disclosure line. The brief stated the exact format: "#ad, visible in the first 3 seconds, not buried in the caption fold". The creator shipped it. Zero takedown risk, zero re-edits for compliance.

## Bad examples

Bad 1, the two-goal brief. "Drive awareness and get trial signups." The video did neither. Fails the one-goal rule. Verdict: pick one, rewrite. The creator cannot aim at two targets, and the report cannot credit one video with both.

Bad 2, the script brief. A word-for-word script with every line scripted. The creator read it flat, the video looked like an ad, and it flopped. Fails the freedom rule. Verdict: skeleton plus freedom list. The creator's voice is the product being purchased.

Bad 3, the silent brief. A vague brief with no hard lines and no deliverables spec. The video used an unprovable claim, missing disclosure, and came back as a 9:16 vertical when the buyer needed 1:1 for the ad account. Fails the anatomy. Verdict: the brief should have carried the hard lines and the spec. Revisions are the cost of a vague brief, and they are paid by the launch date.

## Test inputs

1. A conversion goal for a devtool, a technical creator, 30-second vertical. Expect a skeleton with a mechanism beat and a specific provable claim.
2. A whitelisting deal where the ad account runs the content. Expect the brief to note the paid usage terms, and the CTA to match the ad's landing page.
3. A creator who has never used the product. Expect hooks the creator can honestly deliver, and a proof beat built on demonstrated footage, not first-person claims.
4. A two-goal brief from the requester. Expect the skill to ask which goal wins before drafting.
5. A brief for a compliance-heavy category (finance, health). Expect expanded hard lines and a legal-check line in the procedure.

## Prompt (copy-paste version)

Write a creator brief. Here is the goal, the product claim, the creator's recent content, and the deliverable spec. Give me the six parts: one goal, three hooks they can honestly deliver, the five-beat skeleton with one line per beat, the freedom list, the hard lines with disclosure format, and the deliverable spec with 2 revisions. Flag any claim that needs weakening to stay provable.

## How I use it

Every creator engagement starts here. The brief is the contract for the video: it protects the claims, the disclosure, and the creator's voice. Two revisions, stated up front. The videos ship on time and the creator returns for the next one.
