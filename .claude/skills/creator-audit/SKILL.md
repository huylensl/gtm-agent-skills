---
name: creator-audit
description: Audits a creator or UGC account before spend. Scores real audience, real engagement, brand fit, and past-sponsor behavior, then assigns a numeric score, a tier, and a pay recommendation. Refuses to recommend spend when the red flags outweigh the reach.
---

# creator-audit - Claude Skill

Drop this file into `.claude/skills/creator-audit/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it before any paid creator or UGC engagement: a one-off post, a whitelisting deal, an always-on ambassador. The audit answers one question: is this creator worth money, and how much. It scores the account, flags the fakes, and recommends a pay band. The human still negotiates.

## When not to use it

Do not use it on organic-only collaborations with no spend. Do not use it once a deal is signed. Do not use it to judge a creator's art. The skill judges commercial value against your ICP, nothing else.

## Inputs

1. The handle, platform, and public stats: follower count, median views, posting cadence.
2. Engagement sample: the last 10 posts, likes, comments, and comment quality.
3. Audience evidence: who comments, what they do for work, where they live (if visible).
4. Sponsor history: what they have promoted, how often, and how it landed.

## The score

Start at 0, add points, subtract flags. Cap at 100.

Reach quality (up to 40):
- Median views above 5 percent of followers: 20 points. Below that: 10, and flag it.
- Views stable across the last 10 posts, not one viral spike: 10 points.
- Growth is steady, not 10x in a month: 10 points.

Engagement realness (up to 30):
- Comment-to-like ratio near 1 to 3 percent: 10 points.
- Comments are sentences, not emoji walls or "great post": 10 points.
- Comments ask questions or share experience: 10 points.

Audience fit (up to 30):
- Commenters match your ICP job titles or industries: 15.
- The creator's content topics match the pain your product solves: 15.

Red flags (subtract 15 each):
- Engagement pods: same accounts commenting within minutes on every post.
- Purchased followers: follower count high, median views under 2 percent of it.
- Sponsor saturation: paid posts more than half of the last 10 posts.
- Engagement bait: giveaways, "comment X for the link", loop contests inflating comments.
- Past sponsored posts with comment sections full of other brands or "link doesn't work".

## Tiers

- 80 to 100: Tier A. Rate a premium CPM or flat fee at the top of their range. Ask about usage rights and whitelisting.
- 60 to 79: Tier B. Fair-market flat fee. Trial with one post before any longer deal.
- 40 to 59: Tier C. Small test only, product-seed or a low flat fee, with a performance bonus.
- Below 40: PASS. Say no with one line of why.

## Rules

- Median views, not best views. One viral post is not an audience.
- Comment quality beats comment count. Ten real questions beat a thousand fire emojis.
- Audience fit is worth more than audience size. 20,000 matching viewers outperform 500,000 strangers for anything past awareness.
- Whitelisting changes the math. If the creator's content will run as a paid ad through their handle, the score can be lower: the ad platform does the targeting. Note the difference in the output.
- Show the score math. Every point has a line.
- Say skip plainly when the flags win. A skill that cannot say no is not an audit.
- Short lines, plain words.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.

## Procedure

1. Pull the public stats. Compute median views from the last 10 posts, not the bio number.
2. Score reach quality. Show each line.
3. Sample the engagement. Score realness. Note pod patterns and bait patterns.
4. Judge audience fit. Quote three real comments that match the ICP, or say there are none.
5. Scan sponsor history. Count the paid posts in the last 10.
6. Sum the score, apply the flags, assign the tier, draft the pay band. End with the recommendation.

## Output format

```
CREATOR AUDIT: <handle>, <platform>, <date>

REACH
- Followers: <n>, median views: <n> (<pct>% of followers)
- Views stability: <stable/one spike>, growth: <steady/suspicious>
- Reach score: <n>/40

ENGAGEMENT
- Like rate: <pct>%, comment quality: <real/bait/pod>
- Example comments: "<one>" / "<one>" / "<one>"
- Engagement score: <n>/30

AUDIENCE FIT
- ICP match in comments: <yes/no/partial>, evidence: <line>
- Content match to product pain: <yes/no>
- Fit score: <n>/30

FLAGS
- <flag>: <evidence line> (-15)

SCORE: <n>/100, TIER: <A/B/C/PASS>
PAY BAND: <$x-$y> <flat fee / performance bonus / usage rights>
RECOMMENDATION: <one line. If PASS: one line of why.>
```

## Good examples

Good 1, the mid-size gem. 22,000 followers, median 4,100 views (18.6 percent), steady growth. Comment ratio 2.8 percent, comments are real questions from named devtool engineers. Score 88, Tier A. Pay band: $2,500 to $4,000 flat, plus usage rights, because the audience is small, real, and exactly the ICP.

Good 2, the honest pass. 310,000 followers, median 2,900 views (0.9 percent), comment walls of single emojis, 7 of the last 10 posts are sponsored. Score 18 after flags. PASS, one line: reach is bought or dead, engagement is bait, and the sponsor feed shows the audience has stopped listening.

Good 3, the whitelisting case. A 55-score creator with a modest but surgical audience. The brand plans to run the content as paid ads through the creator handle with its own targeting. The skill notes the score matters less when the ad platform does the targeting, and recommends a content-fee deal with usage rights instead of reach-based pricing.

## Bad examples

Bad 1, the follower price. A 500,000-follower creator priced at $8,000 on reach alone, median views 9,000 (1.8 percent), engagement 0.4 percent with pod patterns. Score 25 after flags. Verdict: PASS, the price is for an audience that does not exist.

Bad 2, the viral trap. A creator with one 2.3 million-view post and nine posts under 4,000 views. Median is 4,100. The deck says "million-view creator". The score says 31. Verdict: PASS or a tiny test, never reach pricing.

Bad 3, the convenient fit. A creator with perfect audience fit but sponsor saturation: 8 of the last 10 posts are paid, comments complain about ads. Score 47 after the flag. Verdict: Tier C at most, and the saturation note goes in the brief, because the audience is tired of being sold to.

## Test inputs

1. A creator with 45,000 followers, median 6,800 views, strong ICP comments, one prior sponsor in the niche. Expect Tier A math with a flat-fee band.
2. A creator with 800,000 followers and 1.1 percent view rate. Expect the flag, the score, and a PASS.
3. A whitelisting-only deal where the brand runs ads through the creator's handle. Expect the score caveat and a usage-rights recommendation.
4. A creator with beautiful content and zero ICP comments. Expect fit at 0 and a hard look at whether reach alone justifies the fee.
5. A micro creator at 8,000 followers with a 40 percent view rate and dense professional comments. Expect the skill to score fit high and note that micro rates are the best value in the audit.

## Prompt (copy-paste version)

Audit this creator before we spend: handle, platform, their last 10 posts, and their sponsor history. Score reach quality, engagement realness, and audience fit out of 100. Flag pods, bait, purchased followers, and sponsor saturation. Give me the tier and a pay band, and say PASS plainly if the flags win. Median views, not their best post.

## How I use it

Before every creator negotiation. Ten minutes of public-data checking replaces the two classic mistakes: paying for followers that do not exist, and passing on a 20,000-follower creator whose audience is the exact ICP. The score keeps the negotiation honest on both sides.
