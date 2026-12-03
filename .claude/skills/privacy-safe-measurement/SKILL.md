---
name: privacy-safe-measurement
description: Sets up ad measurement that survives signal loss. Converts consented first-party events, models what consent blocks, and reports the honest range instead of a fake number. Covers the signal-loss math, EMQ quality scoring, and the consent-mode decision tree.
---

# privacy-safe-measurement - Claude Skill

Drop this file into `.claude/skills/privacy-safe-measurement/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it when measurement breaks or drifts: iOS updates, cookie deprecation, consent banners, browsers blocking trackers, platforms under-reporting conversions. Use it when an account asks "how do we measure if the pixels are dead". The answer is a stack: consented first-party events, modeled gaps, and honest ranges.

## When not to use it

Do not use it to argue a campaign is fine when it is not. Modeled data cannot rescue bad targeting. Do not use it as an excuse to skip measurement. The skill exists to make measurement survive, not disappear.

## Inputs

1. Platform list: which ad platforms run, and which conversion APIs each supports.
2. Consent state: what the site collects, what the consent manager fires, and what the regions require.
3. First-party data: what is owned. CRM, trials, purchases, signups, with consent records.
4. Current numbers: platform-reported conversions versus actual acquisitions in the CRM.

## The stack

Four layers, build in this order. Each one reduces the blindness.

1. First-party events with consent. The site fires its own events server-side, consented, and the data lands in a store you own. This is the foundation. No platform owns it, no platform can break it.
2. Server-side conversion APIs. Consented events go to each platform's conversion API: Google Enhanced Conversions, LinkedIn Conversions API, Meta CAPI, Reddit Conversions API. The platform receives consented events directly, no browser cookie required. Hash personal data before sending. Match quality decides value.
3. Modeled measurement. Platforms model what consent blocks. Expect the model to lag and to drift. Never treat a modeled number as a fact. Treat it as the platform's estimate.
4. Ranges, not points. Any report that claims one number across consent loss is lying. Report the floor (consented events only) and the ceiling (consented plus a stated model assumption). Decision-making works fine on ranges.

## EMQ: match quality scoring

Each platform grades event match quality, the share of sent events it can match to a user. Rough bands:

- 8.0 to 10.0: strong. Events are rich and matched.
- 5.0 to 8.0: acceptable. Improvable.
- Below 5.0: weak. The events arrive but match little, so optimization and reporting both suffer.

Fixes, in order of impact: send hashed email when consent allows, use server-side instead of browser pixel only, deduplicate events, keep event names consistent across platforms, and upgrade consent collection rather than sending more data.

## Consent-mode decision tree

For each region and each platform event:

- Consented user: send full event, hashed identifiers where allowed. This is the clean path.
- No consent, region requires it: send nothing identifiable. Where the platform supports it, send consent mode pings so the model has something to model. Where it does not, that conversion is invisible. The report states it.
- No consent, region allows it: follow the account's own policy and the platform's terms. The default in this skill is conservative: no personal identifiers leave the site without consent.

## Rules

- One number is a lie when consent blocks part of the data. Report floor and ceiling, always.
- Match quality is a number, not a feeling. Pull EMQ per platform monthly. Log it. Improve the worst.
- The CRM is the floor of truth. Platform-reported conversions above CRM actuals are usually over-counting; conversions below CRM actuals mean tracking missed real revenue. Both matter. Neither is the CRM.
- A conversion API is not a pixel replacement. Run both where supported: the pixel for real-time optimization, the API for durable measurement. Deduplicate so events do not double-count.
- Modeled numbers get labeled modeled. Everywhere. Every time.
- Short lines, plain words.
- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.

## Procedure

1. Inventory the stack: which layers exist, which are missing, per platform.
2. Score EMQ per platform. Flag anything below 8.
3. Compare platform-reported conversions against CRM actuals for the last 30 days. Compute the gap, as a percentage and in dollars.
4. Draft the build order: one layer at a time, the fastest gap-closer first. Usually this is the server-side conversion API for the platform with the largest spend.
5. Rewrite the report template: floor, ceiling, modeled labels. Show a sample.
6. Repeat monthly. EMQ and the CRM gap are the two numbers that tell you if measurement is healthy.

## Output format

```
MEASUREMENT AUDIT: <date>

STACK
- First-party events: <yes/no/partial>
- Google Enhanced Conversions: <yes/no, EMQ x.x>
- LinkedIn CAPI: <yes/no, EMQ x.x>
- Meta CAPI: <yes/no, EMQ x.x>
- Reddit CAPI: <yes/no, EMQ x.x>

GAP
- Platform-reported: <n> conversions, $<x>
- CRM actual: <n> acquisitions
- Gap: <pct>% (direction: over/under)

BUILD ORDER
1. <action, platform, expected gap closed>
2. ...

REPORT TEMPLATE: floor <n>, ceiling <n>, modeled parts labeled.
```

## Good examples

Good 1, the iOS cliff. Platform conversions fell 40 percent overnight, CRM acquisitions flat. The stack check finds no consent mode and browser-only pixels. Build order: server-side events plus Enhanced Conversions, hashed email where consent allows. EMQ moves from 3.1 to 8.4 in six weeks. The reported gap narrows from 45 percent to 12 percent.

Good 2, the honest report. A board deck wants "the real number". The skill delivers a range: 320 consented, 380 to 460 with the stated model assumption. The board debates the assumption, not the arithmetic. The decision does not change, the honesty does not either.

Good 3, the dedup catch. CAPI added, conversions doubled overnight. The pixel and API both fire, no dedup. Fix: dedup with event IDs, one event one ID. The next month, platform-reported converges back to CRM actuals.

## Bad examples

Bad 1, the modeled rescue. Targeting is weak, CPA climbing, and the account points at "attribution is just underreporting" to avoid the real problem. Fails the anti-excuse rule. Modeled data explains part of a gap, not a rising cost per acquisition with flat CRM revenue. Verdict: fix targeting, keep reporting ranges.

Bad 2, the phantom number. One conversion figure published, no floor, no ceiling, modeled data mixed in unlabeled. Fails the labeling rule. Verdict: republish with the range and the labels.

Bad 3, the fire-hose. All events sent to all platforms with no consent check and raw emails. Fails the consent rule and the hashing rule. Verdict: consent gating first, hashing second, then volume.

## Test inputs

1. Platform conversions down 35 percent after an iOS update, CRM flat. Expect the stack inventory, the gap math, and a server-side build order.
2. EMQ at 4.2 on Meta, 8.8 on Google. Expect a fix list for the weak side, in impact order.
3. A stakeholder asks for "one number" for the board. Expect the skill to give floor and ceiling with labels, and to refuse the single point.
4. A site with no consent manager at all. Expect the consent decision tree first, before any event flow.
5. Pixel and CAPI both firing with no dedup. Expect the doubling catch and the event-ID fix.

## Prompt (copy-paste version)

Audit my measurement against signal loss. Here are my platforms, consent state, first-party data, and the last 30 days of platform conversions versus CRM acquisitions. Score the stack, compute the gap, score EMQ where available, and give me the build order to close the biggest gap first. Then rewrite my reporting as floor and ceiling with modeled parts labeled. No single-number reports.

## How I use it

Every iOS update and cookie change turns measurement into a panic. This skill turns it into a checklist. The stack gets built once, the EMQ scores get maintained monthly, and the reports stop pretending consent never happened. The floor-ceiling habit is the difference between a measurement program and a measurement theater.
