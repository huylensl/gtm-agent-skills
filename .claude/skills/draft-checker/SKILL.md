---
name: draft-checker
description: Runs three checks on a draft before you post it: read aloud, event order, protein. Flags templated lines, causal order mistakes, and drafts with no real mechanism. Says so when a draft has no protein, and you do not post it.
---

# draft-checker - Claude Skill

Drop this file into `.claude/skills/draft-checker/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Run it on every draft, LinkedIn or X, before you post. It is the last gate, not the first draft. Write the draft first, then run the checks.

## When not to use it

Do not run it on replies, comments, or DMs. Those are too short for three checks, and they are written in the moment. Do not run it on a draft you have not finished yet. It checks what is on the page, not what you meant to write.

## Inputs

Give it three things:

1. The full draft text, exactly as you would post it.
2. The platform, LinkedIn or X. LinkedIn posts can be longer and carry a carousel. X posts are shorter lines, faster pace.
3. One line of context: what the post is about and who it is for. Example: "Demand gen leaders at AI startups, about my B300 post results."

## The three checks

### Check 1. Read aloud

Read the draft out loud, word for word, in your own voice. If a line sounds like something you would never say to a friend in real life, flag it.

Templated lines to flag on sight:

- "In today's fast-paced world"
- "As AI continues to evolve"
- "Here's the thing"
- "Let's dive in"
- "At the end of the day"
- "Unlock", "supercharge", "revolutionize", "game-changer", "delve"
- Any sentence that starts with "It's not just X, it's Y" or "Not X, but Y"
- Any sentence that starts with "No. Just."
- Any em dash used to dress up a plain sentence
- A generic moral at the end, like "people buy from people"

The test for every flagged line: would you say this to a friend over coffee? If not, rewrite it in the words you would actually use. Short sentences. Plain words. Contractions are fine.

### Check 2. Event order

List the events in the draft in the order they appear. Then check each pair:

1. Did A actually happen before B? If the draft puts B first, or puts them in one sentence so the order is unclear, flag it.
2. Did A cause B, or did A only happen before B? If the draft makes it sound like B caused A, flag it.
3. Does any verb hide the direction of a change? "Jumped", "soared", "exploded", "crashed" do not say which way. Replace them with plain direction: "went up", "went down".

Worked example, from a real draft that failed this check. A post about Jensen Huang being reinstated as Nvidia CEO first said the stock moved and the petition signatures in one sentence. That made it sound like people signed the petition after the stock moved. The real order was: a petition circulated, the board voted, then the stock went up. The fix put the petition first, then the vote, then the stock going up, and said "went up" instead of "jumped". Same facts, different order, no confusion.

### Check 3. Protein

Name the one mechanism only this story proves. A mechanism is a specific cause, a specific number, or a specific loop. A generic moral is not a mechanism.

How to find it. Ask: "What happened here that could not have happened any other way?" If the answer is a sentence anyone could write about any company, there is no protein. If the answer names a person, a number, a deal, or a loop that only this story has, that is the protein.

Real protein from real posts:

- Jensen Huang: on Nov 14, Musk said a lot of Nvidia's most important supply chain deals rest on Jensen's personal relationships, not on written contracts. Rubin, Nvidia's new chip platform, did $20 billion in its first quarter. So the board brought back the part of the company you cannot hire for, write down, or replace in 11 days. That is protein, because only this story can prove it.
- B300: a real photo plus checkable numbers plus a trending topic, 3,147 impressions against a best text-only post of 549. The mechanism is the photo plus the numbers, not the claim.
- Nurture: a trial user hits the usage limit, the score agent flags it, the nurture agent writes from what the user actually did in the product, Telnyx Email API sends it, webhooks for delivered, opened, clicked, bounced feed the next step. The mechanism is the loop, not the email.

If you cannot name the mechanism, say so. Do not post. Rewrite the draft until there is a real one, or drop the post. A draft with no protein is plain soup.

## Output format

Return the result in this exact shape:

```
Check 1, read aloud: PASS / FLAG
- Flagged line: "<the exact line>"
  Rewrite: "<the line in plain words>"

Check 2, event order: PASS / FLAG
- Events in order: 1. <event>, 2. <event>, 3. <event>
- Problem: "<what is out of order or unclear>"
  Fix: "<the corrected order, in plain words>"

Check 3, protein: PASS / FAIL
- Mechanism: "<the one mechanism only this story proves>"
  or: "No mechanism. This draft has no protein."

Verdict: POST / REWRITE / DROP
```

Verdict rules: POST only if all three checks pass. REWRITE if check 1 or 2 flags anything, or if check 3 names a weak mechanism. DROP if check 3 fails and no rewrite can find a real mechanism.

## Rules it enforces

- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.
- Cut throat clearing after the hook. Go straight to substance.
- One niche only: demand gen growth AI. No broad topics, no obvious messaging everyone already knows.

## Good examples

These three pass all three checks.

Good 1, B300 post. "I spend on growth, not on boxes. My B300 post hit 3,147 impressions, 49 likes, 18 bookmarks. My best text-only post did 549. Same account, same week. The difference was a real photo, real numbers, and a topic people were already searching for. What is your inference bill doing to your margins right now?" Read aloud passes, short lines, sounds like a person. Order passes, post first, numbers second, lesson third. Protein passes, the photo plus checkable numbers is the mechanism.

Good 2, Slack pivot story. "Glitch shut down at the end of 2012. The team had a chat tool they built for themselves. They opened it as Slack in August 2013. 8,000 people signed up in the first 24 hours. 500,000 daily users by the end of 2014. No outbound sales team. The lesson is distribution first: they shipped the tool people were already asking for, instead of selling the game nobody wanted." Order passes, shutdown, then pivot, then numbers. Protein passes, the distribution mechanism is specific to this story.

Good 3, agent tower post. "My paid media runs on 7 agents. One database, ClickHouse plus Postgres. One brain, GLM 5.3 Flash on Telnyx Inference. The score agent reads CRM plus intent signals from Vector and Snitcher. It pings sales in Slack only after a human approves the score. It never changes spend on its own." Read aloud passes, plain words, technical where it counts. Protein passes, the approval gate plus the stack is the mechanism.

## Bad examples

These two fail, and why.

Bad 1, generic AI post. "In today's fast-paced world, AI is revolutionizing marketing. It's not just about automation, it's about unlocking growth. At the end of the day, people buy from people." Check 1 fails three times: "In today's fast-paced world", "It's not just X, it's Y", "people buy from people". Check 3 fails: there is no mechanism, only a moral. Verdict: DROP. Nothing here is specific to any real work.

Bad 2, Jensen draft version 1. "Jensen Huang is back as Nvidia CEO and the stock jumped. 11 days after a petition got thousands of signatures, the board brought him back." Check 2 fails: the stock move and the petition sit in one breath, so it reads like the petition followed the stock. "Jumped" hides the direction. Check 3 fails: "the board brought him back" is a fact, not a mechanism, and the ending was the generic moral "people buy from people". Verdict: REWRITE. The fixed version leads with the petition, then the vote, then the stock going up, and the protein is Musk's point about supply chain deals resting on personal relationships plus Rubin's $20 billion first quarter.

## Test inputs

Try it on these five real drafts before trusting it:

1. The Jensen Huang reinstatement draft, version 1. It should fail checks 2 and 3.
2. The B300 v1 draft, the technical one. It should fail check 1, too technical, sounds like a spec sheet.
3. The 7-floor agent tower post. It should pass all three.
4. A let's-connect draft from Nov 28. It should pass check 1 and fail check 3 if it has no number or mechanism.
5. The "I'm begging you" draft for AI startup marketing leaders. It should fail check 1 on the lines after the hook, which were throat clearing.

## Prompt (copy-paste version)

Read this aloud. Flag any line that sounds templated. Check event order. Name the one mechanism only this story proves. If you cannot name it, say so.

## How I use it

I run it on every draft, LinkedIn or X, before I post. If it says skip the mechanism, I rewrite the draft until there is a real one, or I drop the post.
