---
name: signal-to-pipeline
description: Takes a buying signal and turns it into pipeline. Scores the account against your ICP with an explicit rubric, names the pain behind the signal, and drafts one outreach line. Says skip when the signal is not a buying signal.
---

# signal-to-pipeline - Claude Skill

Drop this file into `.claude/skills/signal-to-pipeline/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it whenever a buying signal shows up: a hiring post, a trial user hitting the wall, a competitor going down, a champion changing jobs, a funding announcement, a pricing page change. This skill turns the signal into one outreach line, or tells you to skip it.

## When not to use it

Do not use it for cold outreach with no signal. A company you have never seen, with no trigger, is a cold email, and this skill will tell you to skip it. Do not use it on a signal older than two weeks, unless it is still open, like a job post that is still live. A stale signal is noise. Do not use it on a vendor selling to you. A vendor's pitch is not a buying signal.

## Inputs

Give it three things:

1. The signal, full text plus a link plus the date you saw it. Never score from a summary alone.
2. The account: company name, what they do, rough size, and who posted the signal.
3. Your ICP and the scoring rubric below. The skill scores against these, nothing else.

## Your ICP

Score the account against these five traits. These are the people you want to meet:

1. Founders building AI startups.
2. Demand gen and growth leaders at AI startups.
3. People building GTM agents.
4. Anyone shipping AI agents in public.
5. VP and CMO level growth leaders, and GTM engineers.

## Scoring rubric

Score the account 0 to 5, one point per ICP trait it matches. Then check the pain.

- 1 point for each ICP trait the account matches. A founder building an AI startup who is also shipping agents in public scores 2.
- 0 points if the account matches none of them. A crypto exchange, a local restaurant, or a vendor selling to you scores 0.
- Then name the pain behind the signal in one sentence. The pain is the cost of the problem the signal points to, not the signal itself. A hiring post is not the pain. The pain is that they are paying a salary to solve a problem your agents already solve.

Verdict rules:

- Score 3 or higher, and a clear pain: PURSUE. Draft the outreach line.
- Score 2, and a clear pain: PURSUE, but only if the pain is strong. A score of 2 with a weak pain is a skip.
- Score 1 or lower: SKIP, no matter the signal. The account is not your ICP.
- No clear pain: SKIP, no matter the score. A good account with no pain is a cold email.

## Signal types

What each signal means, and what pain usually sits behind it:

- Hiring post for a demand gen or growth role. They are spending a salary to solve the problem. The pain is the cost of the hire plus the months it takes them to ramp. This is the strongest signal in the list.
- Trial user hit the wall. A trial user hit the usage limit, invited a teammate, or used the core feature 3x in a day. The pain is that they want more of the product and cannot get it. This is the hottest lead you have.
- Competitor goes down. A competitor has an outage or a bad launch. The pain is that their users are looking for an alternative right now. Act fast, this signal fades in days.
- Champion changes jobs. A champion you know moved to a new company. The pain is that they need to rebuild their stack and prove themselves fast. They already trust you, so the outreach is a congrats note, not a pitch.
- Funding announcement. They have money and a mandate to grow. The pain is that they need pipeline fast and hiring is slow. Weaker alone, because every vendor sees the same announcement. Only pursue it with a score of 3 or higher.
- Pricing page change or visit. They are evaluating. The pain is that they are comparing options and need a reason to pick one. Weak alone, use it to time a follow-up, not to start a conversation.

## Procedure

1. Read the signal. Write down what changed, when it changed, and who posted it. If you cannot name what changed, it is not a signal.
2. Score the account against the ICP rubric. Show the score and the traits it matched, one line each.
3. Name the pain behind the signal in one sentence. The pain is a cost, a delay, or a risk. If you cannot name the pain, say skip.
4. Draft one outreach line that names the pain. One line, no pitch, no feature list, no link. Name the signal, name the pain, and ask for nothing except a conversation.
5. Check the outreach line against the rules below. If it fails any of them, rewrite it or say skip.

## Rules for the outreach line

- One line. Two at most, and only if the second line is short.
- Names the pain behind the signal. Not the signal, the pain.
- Names the signal itself, so they know why you are writing. "Saw you're hiring a demand gen lead" is a signal. "I help companies like yours" is not.
- No pitch. No "I help AI startups grow pipeline", no feature list, no link, no "check out my repo".
- No generic praise. No "loved your post", no "great work", no "congrats on the fundraise" unless it is a champion you actually know.
- No "quick question". It is never quick, and everyone knows it.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.
- Plain words, short lines. Sound like you telling a friend, not like a sales email.

## Output format

Return the result in this exact shape:

```
Signal: "<what changed, when, who posted it>"

ICP score: <0 to 5>
- <trait matched>
- <trait matched>

Pain: "<the cost, delay, or risk behind the signal, in one sentence>"

Outreach line:
"<one line>"
```

Or, when it is not a buying signal:

```
Signal: "<what changed, when, who posted it>"

ICP score: <0 to 5>

SKIP: "<one sentence, why: low score, no clear pain, stale signal, or not your ICP>"
```

## Good examples

These three pass.

Good 1, hiring post. Signal: "Acme AI posted a demand gen lead role on Nov 28. Founder-led, 12 people, building agents for support teams." ICP score: 3. Founder building an AI startup, demand gen leader role, shipping AI agents in public. Pain: "They are paying a salary plus months of ramp to solve a problem an agent tower already solves." Outreach line: "Saw you're hiring a demand gen lead. Most teams hire for the role before they check if an agent can do the first half of it. What does the first 30 days of that role look like?" It names the signal, names the pain, asks for a conversation, and pitches nothing.

Good 2, trial wall. Signal: "A trial user at Beta Corp hit the usage limit twice this week and invited a teammate." ICP score: 3. Demand gen leader at an AI startup, building GTM agents, VP level. Pain: "They want more of the product and cannot get it, so the buying conversation is already open." Outreach line: "Saw your team hit the usage limit twice this week. That usually means the trial is working and the plan is not. What would you need to keep going?" It names the signal and the pain, and it asks a real question.

Good 3, champion changed jobs. Signal: "Your champion at Gamma left for a new role as Head of Growth at Delta AI on Dec 1." ICP score: 4. Demand gen leader, VP level, building GTM agents, shipping agents in public. Pain: "They need to rebuild their stack and prove themselves fast at the new company." Outreach line: "Congrats on the new role at Delta. You know how my tower works, happy to show you what it looks like on your new stack if it helps." It is a congrats note to someone who already trusts you, not a pitch.

## Bad examples

These two fail, and why.

Bad 1, generic outreach. "Hi, I help AI startups grow pipeline with GTM agents. Want to see how?" Fails the pitch rule and the pain rule. It names no signal and no pain. It could be sent to anyone. Verdict: SKIP. Rewrite it around a real signal or do not send it.

Bad 2, vendor signal. Signal: "A sales tool vendor posted about their new AI feature." ICP score: 0. They are selling to you, not buying from you. No pain you can solve. Verdict: SKIP. A vendor's pitch is not a buying signal.

## Test inputs

Try it on these five real signals before trusting it:

1. A company posts a demand gen lead role. Score should be 3 or higher if they match your ICP, and it should draft a line naming the hire cost.
2. A trial user hits the wall twice in a week and invites a teammate. Score should be 3 or higher, and the line should name the wall.
3. A competitor goes down for a day. It should draft a line, but only if the account scores 3 or higher. A low score means skip even though the signal is hot.
4. A funding announcement from a company that matches none of your ICP traits. It should say SKIP, low score, even though they have money.
5. A vendor posts about their new AI feature. It should say SKIP, score 0, not a buying signal.

## Prompt (copy-paste version)

Read this signal. Score the account against my ICP. Draft one outreach line that names the pain behind it. If this is not a buying signal, say skip.

## How I use it

If it says skip, I skip. A skipped signal beats a cold email. Last month it turned 30 hiring posts into 9 sales conversations.
