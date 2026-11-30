---
name: comment-drafter
description: Reads a post, then drafts one comment in your voice, 15 plus words, that adds one specific mechanism or number from your own work. Never generic praise. Says skip when it cannot add something specific.
---

# comment-drafter - Claude Skill

Drop this file into `.claude/skills/comment-drafter/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it when you are commenting on someone else's post in your niche: demand gen, growth, GTM agents, AI startups building in public. I comment on 5 to 10 target accounts a day, and this skill writes the comment.

## When not to use it

Do not use it to reply to commenters on your own posts. That is a different job, and the auto-reply workflow covers it. Do not use it to pitch. A comment is not a sales email. Do not use it on posts outside your niche. If you cannot add something specific from your own work, the skill says skip, and you skip.

## Inputs

Give it three things:

1. The post, full text plus a link. Never draft from a summary alone.
2. The author, who they are and what they do. A comment to a founder building an AI startup reads differently from a comment to a VP of Growth at a public company.
3. Your mechanism inventory, the list below. The skill picks one item from it that relates to the post.

## Your mechanism inventory

These are the specific mechanisms and numbers from your own work. Pick one that relates to the post. Add to this list as you ship more work. Do not invent numbers that are not here.

Post results, all real, all checkable on your X account:

- B300 post, Nov 27: 3,147 impressions, 49 likes, 18 bookmarks. Best post so far.
- Builder let's-connect, Nov 25: 60 replies, 54 likes, 817 impressions.
- Let's-connect for fresh careers, Nov 23: 56 likes, 83 replies, 1,333 impressions.
- 260 auto-replies sent since Nov 24 to commenters on your own let's-connect posts.

Your stack and loops:

- 7-floor agent tower. Database ClickHouse plus Postgres. Brain GLM 5.3 Flash on Telnyx Inference. Capture form plus UTM plus click ID matched to a company domain through Vector and Snitcher. Score against your criteria from CRM plus intent signals. Nurture through the Telnyx Email API. Route through the Slack API plus CRM API. Report from CRM plus a Cron job agent on GLM. Claude Code writes every agent. A human approves spend.
- Score agent. Reads CRM and intent signals from Vector and Snitcher. Pings sales in Slack only after a human approves the score. Never changes spend. Never emails a user on its own. Hot signals: trial user hit the wall, invited a teammate, used the core feature 3x in a day.
- Nurture flow. Score agent flags a trial user who hit the wall. Nurture agent writes the email from what they actually did in the product. Telnyx Email API sends it with template plus variables and scheduled send. Webhooks for delivered, opened, clicked, bounced feed the next step. SMS next if never opened.
- Telnyx Email API facts. Batch up to 1,000 messages in one API call with a 207 multi-status response. Templates with template_id and template_variables. Scheduled sends with a single field. Price $0.30 per 1,000 emails.
- B300 facts. 288 GB per GPU against 180 GB on B200, same 8 TB/s. $8.50 per GPU-hour dedicated on a 12-month minimum. Telnyx Inference runs per token, no hourly meter.

Founder stories you have posted, with their numbers:

- Slack: Glitch shut down end of 2012, 8,000 signups in the first 24 hours of private preview in August 2013, 500,000 daily users by end of 2014, no outbound sales team.
- Airbnb: Obama O's and Cap'n McCain's cereal boxes at $40 a box in summer 2008, $30,000 raised, $20,000 credit card debt, CNN and Good Morning America coverage, Y Combinator invested after.
- Dropbox: 100K users in Sept 2008 to 4M in Jan 2010, 3,900 percent growth in 15 months, referrals were 35 percent of daily signups, paid search cost $233 to $388 per customer for a $99 product, referral bonus was 250MB.
- Spanx: Sara Blakely put in $5,000 of her own savings, kept her day job selling fax machines, wrote her own patent, $4 million in first-year sales, Oprah named it a Favorite Thing in Nov 2000.

## Procedure

1. Read the post. Write down its one claim in one sentence. If you cannot name the claim, skip. You cannot add to a conversation you do not understand.
2. Search the inventory for one mechanism or number that relates to that claim. It must be specific, and it must be yours. A number from someone else's post is not yours.
3. Draft one comment, 15 plus words, in your voice. Open with the specific thing, the number or the mechanism. Tie it to their point in one sentence. End with a question only if it fits naturally. One short paragraph, no list, no link.
4. Check the comment against the rules below. If it fails any of them, rewrite it or say skip.
5. If no mechanism or number from the inventory relates to the post, say skip. A skipped comment beats a lazy one.

## Rules

- 15 plus words. Shorter than that is a like with extra steps. Long-form threaded comments of 10 plus words are the highest-value algorithm signal, so length with substance is the point.
- One specific mechanism or number from your own work, in every comment. No exceptions.
- Never open with generic praise. No "great post", no "this is so true", no "love this", no emoji-only reply. If the first line could be pasted under any post, delete it.
- Never pitch. No link, no "I help companies like yours", no "check out my repo". The comment earns attention by adding something real.
- Never use gendered words. No "guy", "bro", "yessir", "my guy". Use neutral words.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.
- Plain words, short lines. Sound like you telling a friend, not like a brand account.

## Output format

Return the result in this exact shape:

```
Comment:
"<the comment, 15 plus words>"

Mechanism used: "<the number or mechanism from the inventory, and why it relates>"
```

Or, when there is nothing specific to add:

```
SKIP: "<one sentence, what the post is about and why no mechanism from the inventory relates to it>"
```

## Good examples

These three pass.

Good 1. Post: a founder says outbound is dead and inbound is the only way. Comment: "Outbound is not dead, it is just aimed wrong. My score agent only pings sales after a human approves the score, and only when the trial user hit the wall or invited a teammate. That filter turned 30 hiring posts into 9 sales conversations last month. What signal tells you someone is ready to talk?" Mechanism used: score agent approval gate plus the 30 to 9 result. It adds a specific filter and a real number to their claim.

Good 2. Post: a growth lead says trial users never convert. Comment: "Trial users convert when they hit the wall, not before. My nurture flow watches for the usage limit, then the agent writes from what they actually did in the product, and Telnyx Email API sends it with their own variables. The wall is the hottest signal I have. What does your trial wall look like?" Mechanism used: the nurture loop, trial wall as signal. It answers their claim with a specific loop.

Good 3. Post: someone posts about email deliverability. Comment: "Batch sending changed my numbers more than copy did. One call, up to 1,000 messages, 207 multi-status back, and the webhooks for delivered, opened, clicked, bounced feed the next send. $0.30 per 1,000 emails. What is your bounce rate doing to your sender score?" Mechanism used: Telnyx Email API batch sending, 207 response, webhooks, price. It adds a concrete mechanism to a vague topic.

## Bad examples

These two fail, and why.

Bad 1. "Great post, really agree with this. So true." Fails everything. Under 15 words. No mechanism, no number. Could be pasted under any post. This is a like with extra steps. Verdict: SKIP, and do not post it.

Bad 2. "Love this! I help AI startups grow pipeline with GTM agents, check out my work." Fails the pitch rule and the generic praise rule. It adds nothing to their point and it sells in the first line. It also has no mechanism. Verdict: SKIP.

## Test inputs

Try it on these five real post types before trusting it:

1. A founder posts "outbound is dead". It should draft a comment using the score agent filter.
2. A growth lead posts about trial conversion. It should draft a comment using the trial wall and nurture loop.
3. Someone posts about email deliverability. It should draft a comment using batch sending and webhooks.
4. A post about AI replacing marketers. It should say SKIP, because no mechanism in the inventory relates to a generic take, unless the post names a specific workflow.
5. A post about a topic outside your niche, like crypto prices. It should say SKIP.

## Prompt (copy-paste version)

Read this post. Draft one comment in my voice, 15 plus words. Add one specific mechanism or number from my work that relates to it. No generic praise. If you cannot add something specific, say skip.

## How I use it

I comment on 5 to 10 target accounts a day. If the skill says skip, I skip. A skipped comment beats a lazy one.
