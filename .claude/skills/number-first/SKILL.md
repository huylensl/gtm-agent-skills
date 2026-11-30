---
name: number-first
description: Takes a draft and finds the hardest number from your work that relates to it. One number people can check or argue with. Says so when there is no checkable number, and you do not post.
---

# number-first - Claude Skill

Drop this file into `.claude/skills/number-first/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it on any draft that makes a claim. A claim without a number is an opinion, and opinions get scrolled past. Numbers get passed around. This skill finds the number that carries the claim.

## When not to use it

Do not use it on a pure opinion post or a personal post. A wildcard post about how you actually talk does not need a number. A hot take does not need a number either, it needs a claim. Do not use it to dress up a weak draft. If there is no checkable number, the skill says so, and you do not post.

## Inputs

Give it two things:

1. The full draft text.
2. Your numbers inventory, the list below. The skill picks from this list or from a real number inside the draft itself. Do not invent numbers.

## Your numbers inventory

Real numbers from your own work, all checkable. Keep this list current. When a post does well, add its numbers here the same day.

Your own post metrics:

- B300 post, Nov 27: 3,147 impressions, 49 likes, 18 bookmarks. Best post so far.
- Builder let's-connect, Nov 25: 60 replies, 54 likes, 817 impressions.
- Let's-connect for fresh careers, Nov 23: 56 likes, 83 replies, 1,333 impressions.
- Day 7 post, Nov 28: 8 replies, 518 impressions.
- Let's-connect, Nov 28: 9 replies, 272 impressions.
- Tower post, Nov 27: 9 replies, 197 impressions. Reply rate 4.6 percent, against 2.9 percent for the let's-connect the same day.
- 260 auto-replies sent since Nov 24 to commenters on your own let's-connect posts.
- Your best text-only post before B300: 549 impressions. B300 did almost 6x that.
- Follower counts: 262 on Nov 27, 316 on Nov 28, 348 on Nov 29, 345 on Nov 30. Goal is 1,000.
- 30 hiring posts turned into 9 sales conversations, illustrative result from the signal-to-pipeline skill.

Founder stories you have posted, all fact-checked:

- Slack: Glitch shut down end of 2012. 8,000 signups in the first 24 hours of private preview in August 2013. 500,000 daily users by end of 2014. No outbound sales team for years.
- Airbnb: Obama O's and Cap'n McCain's cereal boxes at $40 a box in summer 2008. $30,000 raised. $20,000 credit card debt. CNN and Good Morning America coverage. Y Combinator invested after.
- Dropbox: 100K users in Sept 2008 to 4M in Jan 2010. 3,900 percent growth in 15 months. Referrals were 35 percent of daily signups. Paid search cost $233 to $388 per customer for a $99 product. Referral bonus was 250MB.
- Spanx: Sara Blakely put in $5,000 of her own savings. Two years developing it. Wrote her own patent. $4 million in first-year sales. Oprah named it a Favorite Thing in Nov 2000. Youngest self-made woman billionaire in 2012, per Forbes.

Telnyx facts, always real, never illustrative:

- B300: 288 GB per GPU against 180 GB on B200, same 8 TB/s. About 1.5x FP4 and 2x attention. $8.50 per GPU-hour dedicated on a 12-month minimum. 8 x B300 per node, 2.3 TB per node. Telnyx Inference runs per token, no hourly meter.
- Email API: $0.30 per 1,000 emails. Batch up to 1,000 messages in one API call. Templates with variables. Scheduled sends. Webhooks for delivered, opened, clicked, bounced.

## Procedure

1. Read the draft. Write down its one claim in one sentence. If the draft has no claim, stop. A number cannot save a post that says nothing.
2. Search the inventory for numbers that prove, size, or challenge that claim. List every candidate, with where it came from.
3. Pick the hardest number. Hardest means: most specific, most checkable, most surprising. Prefer your own numbers over cited ones. A number from your own account beats a number from a founder story. A number from a founder story beats a round industry stat.
4. Rewrite line one around that number. Number first, then what it proves, in one or two short lines. The rest of the draft stays the same, unless the number changes the claim.
5. If no checkable number exists, say so and do not post. Do not invent one. A missing number is information: the draft has no proof yet.

## Numbers rules

- Your own post metrics are real. Use them freely.
- Telnyx specs and prices are public and checkable. Keep them real, always. Never round $8.50 to $8, never round $0.30 to "pennies".
- Founder story numbers must be fact-checked before they go in a post. If you cannot verify a number, do not use it.
- Illustrative numbers are allowed in stories when you say so, for punch, and only when they are clearly not presented as measured. The 30 hiring posts into 9 sales conversations is illustrative. Never present an illustrative number as a measured result.
- Never invent a number and present it as real. You do not have a 1M impression post. Your best is 3,147. A fake number in line one kills trust in everything after it.
- Round numbers are weaker than exact ones. "3,147 impressions" beats "thousands of impressions". "8,000 signups in 24 hours" beats "a lot of signups". Exact numbers can be checked or argued with. Round ones cannot.

## Output format

Return the result in this exact shape:

```
Claim: "<the draft's one claim, in one sentence>"

Candidates:
- <number> (<where it came from>)
- <number> (<where it came from>)

Hardest number: <number>
Why: "<one sentence, why this one is the hardest: most specific, most checkable, most surprising>"

Rewritten opening:
"<line one, with the number first>"
```

Or, when there is no checkable number:

```
Claim: "<the draft's one claim, in one sentence>"

NO CHECKABLE NUMBER. "<one sentence, what number would prove this claim, and where you would get it>"

Verdict: DO NOT POST until you have the number.
```

## Good examples

These three pass.

Good 1, B300 post. Claim: a real photo plus real numbers beats a text-only post. Hardest number: 3,147 impressions, 49 likes, 18 bookmarks, against 549 for the best text-only post. Rewritten opening: "My B300 post hit 3,147 impressions. My best text-only post did 549." The number is yours, exact, checkable, and the gap is the proof.

Good 2, Slack pivot story. Claim: distribution beats sales. Hardest number: 8,000 signups in the first 24 hours, 500,000 daily users by end of 2014, no outbound sales team. Rewritten opening: "8,000 people signed up in the first 24 hours. 500,000 daily users by the end of 2014. No outbound sales team." Three exact numbers, all fact-checked, and the last one is the punch.

Good 3, signal-to-pipeline post. Claim: hiring posts are a buying signal. Hardest number: 30 hiring posts into 9 sales conversations. Rewritten opening: "30 hiring posts turned into 9 sales conversations." Short, exact, and the conversion is the claim. Note this one is illustrative, so it is never presented as a measured result.

## Bad examples

These two fail, and why.

Bad 1, vague number. "My post got thousands of impressions last week." "Thousands" is not a number. It cannot be checked or argued with. It could mean 2,000 or 900,000. Verdict: NO CHECKABLE NUMBER. Rewrite with the exact number, 3,147, or do not post.

Bad 2, invented number. "My post hit 1M impressions." You do not have a 1M impression post. Your best is 3,147. A fake number in line one makes every real number after it suspect. Verdict: DO NOT POST. Use the real number.

## Test inputs

Try it on these five real drafts before trusting it:

1. The B300 post draft. It should pick 3,147 impressions against 549.
2. The Slack pivot draft. It should pick 8,000 signups in 24 hours.
3. The Day 9 lesson draft about the B300 post. It should pick the 3,147 against 549 gap, almost 6x.
4. A draft that says "AI agents will change demand gen" with no numbers. It should say NO CHECKABLE NUMBER and name what would prove it.
5. A draft about the tower post's reply rate. It should pick 9 replies on 197 impressions, 4.6 percent, against 2.9 percent for the let's-connect.

## Prompt (copy-paste version)

Read this draft. Find the hardest number from my work that relates to it. One number people can check or argue with. Short lines, plain words. If there is no checkable number, say so.

## How I use it

If it says the draft has no checkable number, I do not post. General claims get scrolled past. Numbers get passed around. It is the reason my B300 post pulled 3,147 impressions, my best post yet.
