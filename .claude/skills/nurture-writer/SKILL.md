---
name: nurture-writer
description: Writes one nurture email from what a trial user actually did in the product. Names the wall they hit and the next step. Says skip when they did nothing in the product.
---

# nurture-writer - Claude Skill

Drop this file into `.claude/skills/nurture-writer/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it when a trial user did something real in the product and you need one email about it. The score agent flags them first: they hit the wall, invited a teammate, or used the core feature 3x in a day. This skill turns that behavior into one email.

## When not to use it

Do not use it when the trial user did nothing in the product. A signup with no clicks, no feature use, and no wall is not a nurture email, it is a cold email, and this skill will tell you to skip it. Do not use it to write a sequence. One behavior gets one email. If you want a second email, wait for the webhooks to tell you what happened after the first one. Do not use it on a vendor, a test account, or your own team. Their behavior is not a buying signal.

## Inputs

Give it three things:

1. The product behavior: what they clicked, where they stopped, what they hit the wall on, and when it happened. Use the real log, never a summary from memory.
2. The trial user: name, company, what they do, and what plan or trial they are on.
3. The next step you can actually offer: a call, a plan change, a setup help session, or one specific workflow to try. If there is no real next step, say so and skip the email.

## Behavior types

What each behavior means, and what the wall usually is:

- Hit the usage limit. They hit the wall and want more of the product. This is the hottest lead you have. The wall is the limit itself. The next step is the plan that lifts it.
- Invited a teammate. They are pulling someone else in, so the trial is spreading inside the account. The wall is whatever stopped them from going further alone. Name it from the log.
- Used the core feature 3x in a day. They found the thing that works and came back to it. The wall is the step after that feature, the one they have not reached yet.
- Stopped at a setup step. They clicked through setup and stopped at one step, like connecting a tool or adding a key. The wall is that step. The next step is help with that step, nothing else.
- Did nothing in the product. Signed up, maybe clicked once, then nothing. There is no wall and no behavior to write from. Verdict: SKIP.

## Procedure

1. Read the behavior. Write down what they did, where they stopped, and what they hit the wall on. If you cannot name one specific thing they did, say skip.
2. Name the wall in one sentence. The wall is the limit, the missing step, or the thing that stopped them. If you cannot name the wall, say skip.
3. Pick one next step. One step only. It has to be something you can actually do for them, like a call, a plan change, or help with the step they stopped on.
4. Write one email from that behavior. One email, one behavior, one next step. Name the wall and the next step in the body.
5. Check the email against the rules below. If it fails any of them, rewrite it or say skip.

## Rules for the email

- One email, one behavior, one next step. Never two behaviors in one email.
- Name the wall. Say what they hit, in plain words, in the first lines.
- Name the next step. Say what happens if they reply, in one line.
- No generic "just checking in." If the email works with any name swapped in, it is a template. Rewrite it around the behavior or skip it.
- No feature list. No pitch. No link to a pricing page unless the next step is the plan itself.
- Subject names the wall or the next step. Never "quick question", never "checking in", never "just following up".
- Short lines, plain words. Sound like you telling a friend, not like a marketing email.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.

## Output format

Return the result in this exact shape:

```
Subject: "<names the wall or the next step>"

Email:
"<short lines, names the wall, names the next step>"
```

Or, when there is nothing to write from:

```
Behavior: "<what they did, or did not do>"

SKIP: "<one sentence, why: no behavior, no wall, or no next step>"
```

## Good examples

These three pass.

Good 1, hit the usage limit. Behavior: "A trial user at Acme AI hit the usage limit twice this week and invited a teammate." Wall: "They hit the usage limit, so the trial is working and the plan is not." Email: Subject: "You hit the limit twice this week". Body: "Saw your team hit the usage limit twice this week and invited a teammate. That usually means the trial is working and the plan is not. Want me to show you what the next plan unlocks, or is there a workflow you are stuck on first?" It names the wall, names the next step, and asks a real question.

Good 2, stopped at setup. Behavior: "A trial user at Beta Corp connected their CRM, then stopped at the Slack step and never finished setup." Wall: "They stopped at the Slack step, so the loop never closed." Email: Subject: "Stuck on the Slack step?" Body: "Saw you connected your CRM and stopped at the Slack step. That step is the one that closes the loop, approvals land there. Want me to walk you through it, takes ten minutes?" It names the exact step they stopped on and offers one next step.

Good 3, used the core feature 3x. Behavior: "A trial user at Gamma used the core nurture feature 3 times today, then stopped before sending anything." Wall: "They used the feature and stopped before sending, so the send step is the wall." Email: Subject: "You built 3 drafts, none sent yet". Body: "Saw you built 3 nurture drafts today and sent none yet. The send step is usually where people pause, they want a second pair of eyes first. Want me to read one and tell you if it is ready?" It names what they did, names the wall, and offers one next step.

## Bad examples

These two fail, and why.

Bad 1, generic check-in. "Hi, just checking in to see how your trial is going. Let me know if you need anything." Fails the wall rule and the behavior rule. It names nothing they did and no next step. It could be sent to anyone. Verdict: SKIP. Rewrite it around a real behavior or do not send it.

Bad 2, feature list. "Hi, our platform has email, SMS, voice, and WhatsApp, plus webhooks and scheduled sends. Want a demo?" Fails the pitch rule and the one-behavior rule. It lists features instead of naming the wall. Verdict: SKIP. A feature list is not a nurture email.

## Test inputs

Try it on these five real behaviors before trusting it:

1. A trial user hits the usage limit twice in a week and invites a teammate. It should write one email naming the limit as the wall, with the plan as the next step.
2. A trial user connects their CRM, then stops at the Slack step and never finishes setup. It should write one email naming that step as the wall.
3. A trial user signs up, clicks once on day one, and does nothing after that. It should say SKIP, no behavior to write from.
4. A trial user uses the core feature 3 times in a day, then stops before sending. It should write one email naming the send step as the wall.
5. A test account from your own team runs through the trial. It should say SKIP, not a real trial user, even though the behavior log looks busy.

## Prompt (copy-paste version)

Read what this trial user did in the product. Write one nurture email from their actual behavior. Name the wall they hit and the next step. If they did nothing in the product, say skip.

## How I use it

The wall is the hottest signal I have. A trial user who hit the usage limit wants more of the product. I send this email through the Telnyx Email API with template plus variables and a scheduled send, and the webhooks tell me what to do next.
