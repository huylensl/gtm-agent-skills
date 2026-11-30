---
name: hook-writer
description: Takes a draft and writes 3 hooks in your voice: one with a specific number from your work, one contrarian, one question. Short lines, plain words. Says so when the draft has no real number.
---

# hook-writer - Claude Skill

Drop this file into `.claude/skills/hook-writer/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it after a draft exists, before you post. A post lives or dies on line one, and this skill writes line one three ways so you can pick the strongest.

## When not to use it

Do not use it to write the whole post. It writes hooks only, one line each. Do not use it on a draft with no claim. A hook cannot save a post that says nothing. If the draft has no real number and no real claim, fix the draft first, then come back for hooks.

## Inputs

Give it two things:

1. The full draft text.
2. Your numbers inventory, the list below. The number hook must come from this list or from a real number inside the draft itself. Do not invent numbers.

## Your numbers inventory

Real numbers from your own work, all checkable. Add to this list as you ship more work.

- B300 post, Nov 27: 3,147 impressions, 49 likes, 18 bookmarks. Best post so far.
- Builder let's-connect, Nov 25: 60 replies, 54 likes, 817 impressions.
- Let's-connect for fresh careers, Nov 23: 56 likes, 83 replies, 1,333 impressions.
- 260 auto-replies sent since Nov 24 to commenters on your own let's-connect posts.
- Your best text-only post before B300: 549 impressions. B300 did almost 6x that.
- 30 hiring posts turned into 9 sales conversations, illustrative result from the signal-to-pipeline skill.

Numbers from founder stories you have posted, all fact-checked:

- Slack: 8,000 signups in the first 24 hours, 500,000 daily users by end of 2014, no outbound sales team.
- Airbnb: $40 a box, $30,000 raised, $20,000 credit card debt.
- Dropbox: 100K users to 4M in 15 months, 3,900 percent growth, referrals 35 percent of daily signups.
- Spanx: $5,000 of Sara Blakely's own savings, $4 million in first-year sales.

Telnyx facts, always real, never illustrative:

- B300: 288 GB per GPU against 180 GB on B200. $8.50 per GPU-hour dedicated on a 12-month minimum. Telnyx Inference runs per token, no hourly meter.
- Email API: $0.30 per 1,000 emails. Batch up to 1,000 messages in one call.

## The three hook types

### Hook 1. Number hook

Find the hardest number in the draft's topic. The number must be specific, not "thousands" or "a lot". It must be real and checkable, or illustrative only if you said so and only for a story, never for a Telnyx spec or price. It must relate to the draft's claim. A number that proves nothing is decoration.

Shape: number first, then what it proves, in one line. Example: "My B300 post hit 3,147 impressions. My best text-only post did 549."

If the draft has no real number, say so. Do not make one up. A post with no number needs a stronger claim, not a fake number.

### Hook 2. Contrarian hook

Deny something the audience takes for granted. This is the interesting test: an idea is interesting when it denies something the audience believes. Before writing it, state the audience assumption in one clear sentence, then deny it.

Rules for a good contrarian hook:

- Attack a loosely held belief, not a tightly held one. Readers call you a crackpot when you attack what they hold tight.
- Pick one audience, experts or laypeople, not both. An insight that interests one feels obvious to the other.
- Be specific. "AI will replace marketers" is a slogan, not a claim. "Your best intent signal is not on your website" is a claim, because it names the thing and denies it.
- The hook must match the rest of the post. Do not write a wild hook and walk it back in line two.

Real contrarian hooks from your work:

- "I spend on growth, not on boxes." Assumption denied: growth people should care about GPU specs. The post then shows why the inference bill matters more than the hardware.
- "Your best intent signal is not on your website." Assumption denied: intent lives in your own analytics. The post then shows the signal living in hiring posts and trial walls.
- "Trial users convert when they hit the wall, not before." Assumption denied: trial users convert when the product is good. The post then shows the wall is the buying signal.

### Hook 3. Question hook

Ask a question the reader cannot answer without reading on. It must name a real tension or a real cost. It must not be filler.

Good question hooks name a number, a cost, or a choice. "What is your cost per answer right now?" works because every AI team pays per answer and almost nobody knows the number. "What is your inference bill doing to your margins right now?" works for the same reason.

Bad question hooks are rhetorical filler. "Are you struggling with growth?" has no tension in it. "Want more pipeline?" is a sales line, not a question. "Are you ready to go agentic?" asks nothing. If the reader can answer the question with "yes" and keep scrolling, it is not a hook.

## Procedure

1. Read the draft. Write down its one claim in one sentence.
2. Write the number hook. Search the inventory for the hardest number that relates to the claim. Number first, what it proves second, one line.
3. Write the contrarian hook. State the audience assumption in one sentence, then deny it in one line.
4. Write the question hook. Name the tension or the cost in one line, as a question.
5. Pick the strongest of the three and say why in one line. The pick is a recommendation, not a rule. You choose the final hook.
6. Check all three against the rules below. Rewrite any that fail.

## Rules

- One line per hook. Two lines at most, and only if the second line is short.
- Short lines, plain words. No jargon that needs a glossary.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.
- Cut throat clearing after the hook. The hook is line one. Line two is substance, not setup.
- No clickbait. No "you won't believe", no "this will shock you", no "nobody is talking about this". The hook earns the click with a real number or a real claim.

## Output format

Return the result in this exact shape:

```
Number hook:
"<one line>"

Contrarian hook:
"<one line>"

Question hook:
"<one line>"

Strongest: <number / contrarian / question>
Why: "<one sentence>"
```

Or, when the draft has no real number:

```
Number hook: NO REAL NUMBER. "<one sentence, what number would prove this claim, and where you would get it>"

Contrarian hook:
"<one line>"

Question hook:
"<one line>"

Strongest: <contrarian / question>
Why: "<one sentence>"
```

## Good examples

These three hooks are from real posts, and each one passes.

Good 1, number hook for the B300 post. "My B300 post hit 3,147 impressions. My best text-only post did 549." Specific numbers, both checkable, and the gap is the claim. It makes the reader ask why.

Good 2, contrarian hook for the trial wall post. "Trial users convert when they hit the wall, not before." It denies the assumption that trial users convert when the product is good, and the post proves the wall is the signal.

Good 3, question hook for the GPU and inference post. "What is your cost per answer right now?" It names a cost every AI team pays and almost nobody tracks. The reader cannot answer it without reading on.

## Bad examples

These two fail, and why.

Bad 1, number hook with a fake number. "My post hit 1M impressions last week." You do not have a 1M impression post. Your best is 3,147. A fake number in the hook kills trust in everything after it. Verdict: NO REAL NUMBER, rewrite the hook around a real one.

Bad 2, clickbait hook. "You won't believe what AI can do now. Nobody is talking about this." No number, no claim, no tension. It could open any post on the internet. Verdict: rewrite. A hook must name something specific.

## Test inputs

Try it on these five real drafts before trusting it:

1. The B300 post draft. It should produce a number hook with 3,147 and a question hook about cost per answer.
2. The Slack pivot draft. It should produce a number hook with 8,000 signups in 24 hours.
3. The trial wall nurture draft. It should produce a contrarian hook about the wall being the buying signal.
4. A draft with no numbers at all, like a generic take on AI agents. It should say NO REAL NUMBER and still produce the other two hooks.
5. The "I'm begging you" draft for AI startup marketing leaders. It should produce a contrarian hook that matches the post, not a wild hook the post walks back.

## Prompt (copy-paste version)

Read this draft. Write 3 hooks in my voice. One with a specific number from my work. One contrarian. One question. Short lines, plain words. No generic lines. If the draft has no real number, say so.

## How I use it

A post lives or dies on line one. If the skill says the draft has no real number, I do not post. A post with no number and no claim is just noise.
