---
name: offline-conversion-matcher
description: Takes a click ID from an ad and matches it to the company that clicked, then pushes the closed-won revenue back to the ad platform it came from. Scores the account against your ICP and says skip when it cannot match the click.
---

# offline-conversion-matcher - Claude Skill

Drop this file into `.claude/skills/offline-conversion-matcher/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it when a buyer clicked your ad, signed up, and later signed a closed-won deal, and the ad platform still has no idea that click turned into revenue. This skill matches the click to the company, scores the account, and pushes the closed-won revenue back to Google, LinkedIn, and Meta, so the platforms optimize for revenue, not clicks.

## When not to use it

Do not use it when there is no click ID. A signup with no click ID has nothing to match, and this skill will tell you to skip it. Do not use it on a deal that has not closed yet. Pipeline is not revenue, and pushing it teaches the platform to find more pipeline, not more customers. Do not use it for view-based attribution. This skill is click-based only: one click, one company, one revenue number. Do not use it on a test account, a vendor, or your own team. Their clicks are not buying signals.

## Inputs

Give it four things:

1. The click: click ID and UTM from the form fill. Use the real form fill, never a summary from memory.
2. The match: company domain from the match. The match has to come from the click record, not from a guess.
3. The deal: closed-won deal from CRM, with the revenue number. If the deal is still open, wait. There is nothing to push yet.
4. Your ICP and the scoring rubric below. The skill scores against these, nothing else.

## Your ICP

Score the account against these five traits. These are the people you want to meet:

1. Founders building AI startups.
2. Demand gen and growth leaders at AI startups.
3. People building GTM agents.
4. Anyone shipping AI agents in public.
5. VP and CMO level growth leaders, and GTM engineers.

## Scoring rubric

Score the account 0 to 5, one point per ICP trait it matches. Then check the deal.

- 1 point for each ICP trait the account matches. A founder building an AI startup who is also shipping agents in public scores 2.
- 0 points if the account matches none of them. A crypto exchange, a local restaurant, or a vendor selling to you scores 0.
- Then check the deal. Closed-won means the buyer signed and the revenue number is in CRM. Anything else means wait, not push.

Verdict rules:

- Score 3 or higher, matched, and closed-won: PUSH. Send the revenue number back to the platform the click came from.
- Score 2, matched, and closed-won: PUSH, but only if the revenue is real and the deal is closed-won. A score of 2 with an open deal is a wait.
- Score 1 or lower, even if closed-won: SKIP the push. Log the revenue in CRM and move on. The deal is real money, but the account is not your ICP, so teaching the platform to find more of them points the spend in the wrong direction.
- No match: SKIP, no matter the score. A click you cannot match to a company is a click you cannot teach the platform with.
- Deal still open: WAIT. Do not push pipeline. Push it when it closes.

## Signals it reads

What each signal means, and what to do with it:

- Click ID and UTM from the form fill. This is the start of the loop. No click ID means no match, and no match means skip.
- Company domain from the match. This is the company that clicked. One click maps to one domain. If the match gives you two companies, it is not a match.
- Closed-won deal from CRM. This is the end of the loop. The deal has to be closed-won, with a revenue number, before anything goes back to the platform.
- ICP score. This is the filter on what the platform learns. A high score means the platform should find more accounts like this one. A low score means the platform should not.

## Procedure

1. Read the click. Write down the click ID, the UTM, and the platform it came from. If there is no click ID, say skip.
2. Match the click to a company domain. Use the match from the click record. If you cannot match it, say skip. Never guess the match.
3. Score the account against the ICP rubric. Show the score and the traits it matched, one line each.
4. Check the deal in CRM. Closed-won with a revenue number means push. Open, lost, or no deal means wait or skip.
5. Push the closed-won revenue back to the platform the click came from, with the conversion. One click, one company, one revenue number. Push the revenue number with the conversion, or the platform cannot optimize on it.
6. Check the push against the rules below. If it fails any of them, do not push.

## Rules for the push

- If you cannot match the click to a company, say skip. Never guess the match.
- One click, one company, one revenue number.
- Push the revenue number back with the conversion. The platform needs the value to optimize.
- Push closed-won revenue only. Never push pipeline, never push an open deal, never push a lost deal.
- Push to the platform the click came from. A Google click goes back to Google, a LinkedIn click goes back to LinkedIn, a Meta click goes back to Meta.
- Never push a test account, a vendor, or your own team. Their clicks teach the platform the wrong profile.
- Short lines, plain words.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.
- Cut throat clearing after the hook. Go straight to substance.

## Output format

Return the result in this exact shape:

```
Click: "<click ID, UTM, platform it came from>"

Match: "<company domain>"

ICP score: <0 to 5>
- <trait matched>
- <trait matched>

Deal: "<closed-won, revenue number from CRM>"

PUSH: "<platform, revenue number>"
```

Or, when there is nothing to push:

```
Click: "<click ID, UTM, platform it came from>"

Match: "<company domain, or no match>"

ICP score: <0 to 5>

SKIP: "<one sentence, why: no match, low score, deal still open, or test account>"
```

Or, when the deal is still open:

```
Click: "<click ID, UTM, platform it came from>"

Match: "<company domain>"

ICP score: <0 to 5>

WAIT: "<one sentence, deal is still open, push it when it closes>"
```

## Good examples

These three pass.

Good 1, matched and closed-won. Click: "gclid abc123, utm_campaign b300, Google." Match: "Acme AI." ICP score: 3. Founder building an AI startup, demand gen leader role, shipping AI agents in public. Deal: "Closed-won, $18,000." PUSH: "Google, $18,000." It matched one click to one company, scored the account, and pushed closed-won revenue back to the platform the click came from.

Good 2, the two-week lag. Click: "li_fat_id xyz789, utm_campaign nurture, LinkedIn." Match: "Beta Corp." ICP score: 4. Demand gen leader at an AI startup, building GTM agents, VP level, shipping agents in public. Deal: "Closed-won two weeks after signup, $24,000." PUSH: "LinkedIn, $24,000." The buyer clicked, signed up, talked to sales two weeks later, and signed. Without this loop the platform never sees the signup turn into revenue. With it, LinkedIn learns what a real customer looks like.

Good 3, matched and scored, pushed to Meta. Click: "fbclid qrs456, utm_campaign playbook, Meta." Match: "Gamma." ICP score: 3. Founder building an AI startup, people building GTM agents, GTM engineer. Deal: "Closed-won, $9,500." PUSH: "Meta, $9,500." It pushed the revenue number with the conversion, so Meta can optimize for revenue instead of cheap clicks.

## Bad examples

These two fail, and why.

Bad 1, guessed match. Click: "gclid abc999, utm_campaign b300, Google." The form fill had a personal email, so the skill guessed the company from the email domain. It pushed the revenue to Google anyway. Fails the match rule. If you cannot match the click to a company, say skip. Never guess the match. A guessed match teaches the platform the wrong company. Verdict: SKIP. Do not push a guess.

Bad 2, pushed pipeline. Click: "li_fat_id xyz111, utm_campaign nurture, LinkedIn." Match: "Delta." ICP score: 3. Deal: "Open, $30,000 in pipeline, still in sales calls." The skill pushed the $30,000 to LinkedIn as if it had closed. Fails the closed-won rule. Pipeline is not revenue. Pushing it teaches the platform to find more open deals, not more customers. Verdict: WAIT. Push it when it closes.

## Test inputs

Try it on these five real clicks before trusting it:

1. A buyer clicks a Google ad, signs up, and signs a closed-won deal two weeks later. The account scores 3 or higher. It should push the revenue number back to Google.
2. A buyer clicks a LinkedIn ad and signs up, but the deal is still open. It should say WAIT, not push, even though the account scores high.
3. A click comes in with no click ID, only a signup with no form fill. It should say SKIP, no match.
4. A closed-won deal comes from an account that scores 0 against your ICP. It should say SKIP the push and log the revenue in CRM, so the platform does not learn the wrong profile.
5. A click comes from your own team's test account and closes as a test deal. It should say SKIP, not a real customer, even though the deal shows as closed-won.

## Prompt (copy-paste version)

Take this click ID and match it to a company domain. Score the account against my ICP. If it closes, push the closed-won revenue back to the ad platform it came from. If you cannot match it, say skip.

## How I use it

A buyer clicks my ad, signs up, talks to sales two weeks later, and signs. Without this loop, the ad platform never sees that signup turn into revenue, so it keeps optimizing for cheap clicks. With it, Google, LinkedIn, and Meta learn what a real customer looks like, and the spend follows the pipeline.
