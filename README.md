# Hugh's GTM agent skills

AI agents for GTM work: demand gen, paid media, marketing ops. Built and used daily on a production B2B system. Free to copy and use.

## Start here

New to agent building? Read in this order:

1. [The GTM Agent Operating Model](playbooks/gtm-agent-operating-model.md) - the big picture: how the skills, agent templates, and guardrails fit together.
2. Pick one skill below and drop it into Claude Code (`.claude/skills/`) or paste its prompt into any Claude chat.
3. Pick one agent template and wire it up: `agent.json` is the control plane, `instructions.md` is the brain.

## Claude Skills

Step-by-step procedures your agent loads when it needs to do a job. Drop a skill folder into `.claude/skills/` in Claude Code, or paste the prompt at the bottom of the file into any Claude chat.

**Content and copy:**

| Skill | What it does |
|---|---|
| [draft-checker](.claude/skills/draft-checker/SKILL.md) | Runs 3 checks on a draft before you post it: read aloud, event order, protein. |
| [hook-writer](.claude/skills/hook-writer/SKILL.md) | Writes 3 hooks for a draft: one with a real number, one contrarian, one question. |
| [number-first](.claude/skills/number-first/SKILL.md) | Finds the hardest checkable number in your work for a draft. Says so when there is none. |
| [comment-drafter](.claude/skills/comment-drafter/SKILL.md) | Drafts one comment in your voice, 15+ words, with a specific mechanism or number. Says skip when it cannot add anything specific. |

**Campaigns and paid media:**

| Skill | What it does |
|---|---|
| [campaign-forensics](.claude/skills/campaign-forensics/SKILL.md) | Reads a campaign table, ranks the money-burners by wasted spend, drafts a pause list with evidence lines. Never pauses anything itself. |
| [creative-char-guard](.claude/skills/creative-char-guard/SKILL.md) | Validates ad copy against platform character limits, banned words, and formatting rules with exact counts. Proposes fixes that pass the same check. |
| [utm-builder](.claude/skills/utm-builder/SKILL.md) | Builds and audits UTM parameters so every link is attributable. Catches case drift, spaces, one-off sources, and redirect-stripped destinations. |
| [budget-pacer](.claude/skills/budget-pacer/SKILL.md) | Compares spend to plan with plain pacing math, flags over- and underpacing, runs the runway math, drafts reallocations. Moves nothing without approval. |
| [cpa-diagnostic](.claude/skills/cpa-diagnostic/SKILL.md) | Diagnoses a cost-per-acquisition spike with a causal checklist before anyone touches a budget. Names the suspect with evidence, drafts one fix. |
| [search-term-miner](.claude/skills/search-term-miner/SKILL.md) | Mines the search terms report into three lists: winners to add as exact, junk to negative, and the gray zone for a human call. Exact for brand and competitor, phrase for solution terms. |
| [privacy-safe-measurement](.claude/skills/privacy-safe-measurement/SKILL.md) | Builds measurement that survives signal loss: consented first-party events, conversion APIs, EMQ scoring, and floor-ceiling reporting instead of one fake number. |

**Creators and UGC:**

| Skill | What it does |
|---|---|
| [creator-audit](.claude/skills/creator-audit/SKILL.md) | Audits a creator before spend: real audience, real engagement, ICP fit, sponsor history. Scores 0-100, assigns a tier and pay band, says PASS when the flags win. |
| [ugc-brief-writer](.claude/skills/ugc-brief-writer/SKILL.md) | Writes the creator brief that survives delivery: one goal, three claimable hooks, a five-beat skeleton, a freedom list, and the hard lines with disclosure format. |
| [ugc-rights-n-usage](.claude/skills/ugc-rights-n-usage/SKILL.md) | Checks what the brand can do with creator content before signature: usage scope, whitelisting grants, duration, territory, AI training clauses, and the renewal cliff. Not legal advice. |

**Leads and attribution:**

| Skill | What it does |
|---|---|
| [lead-quality-triage](.claude/skills/lead-quality-triage/SKILL.md) | Separates real companies from junk in raw lead lists (freemail, bots, placeholders, competitors). Outputs the cleaned count and flags misleading reports. |
| [signal-to-pipeline](.claude/skills/signal-to-pipeline/SKILL.md) | Turns a buying signal into pipeline: scores the account against your ICP and drafts one outreach line naming the pain behind it. |
| [nurture-writer](.claude/skills/nurture-writer/SKILL.md) | Writes one nurture email from what a trial user actually did in the product. Names the wall they hit and the next step. Says skip when they did nothing. |
| [offline-conversion-matcher](.claude/skills/offline-conversion-matcher/SKILL.md) | Matches a click ID to the company that clicked, scores the account, and pushes the closed-won revenue back to the ad platform it came from. Says skip when it cannot match. |
| [crm-pipeline-reporter](.claude/skills/crm-pipeline-reporter/SKILL.md) | Builds the weekly pipeline report from any CRM or raw export (Salesforce, HubSpot, Marketo, Zoho, Pipedrive, or a spreadsheet). Shows closed, open, at-risk, marketing influence with the attribution rule named, and three decisions. Flags data gaps instead of hiding them. |
| [attribution-decision-helper](.claude/skills/attribution-decision-helper/SKILL.md) | Turns "which channel produced this" into a decision. Runs the attribution ladder from self-reported through incrementality, shows the range, and picks the cheapest measurement that answers the question. Works with or without a CDP. |

## Agent templates

One folder per agent. `agent.json` is the control plane: tools, read and write access per tool, human approval points. `instructions.md` is the brain: how the agent thinks, what good looks like, what it never does alone. The core loop needs no application code.

**Watchers (read-only, safe to run first):**

| Template | What it does |
|---|---|
| [budget-guardian](agent-templates/budget-guardian/) | Watches daily spend against plan, flags over- and underpacing, drafts reallocations. Every change waits for human approval. |
| [champion](agent-templates/champion/) | Watches for a champion changing jobs and drafts a congrats note. |
| [reply-triage](agent-templates/reply-triage/) | Sorts replies on your posts into simple and substantive, drafts replies for the simple ones, holds the rest for you. |

**Deciders (draft, human approves, then act):**

| Template | What it does |
|---|---|
| [score](agent-templates/score/) | Scores a trial user hot when they hit the wall, invite a teammate, or use the core feature 3x in a day. |
| [attribution-auditor](agent-templates/attribution-auditor/) | Answers "which campaigns produced pipeline" with floor and ceiling numbers. Refuses single-number attribution that hides uncertainty. |
| [launch-orchestrator](agent-templates/launch-orchestrator/) | Walks a campaign from brief to PAUSED launch through 4 phases with human gates between each. Validates naming, tags, budgets, and copy programmatically. |
| [win-loss](agent-templates/win-loss/) | Interviews champions on closed-lost deals and feeds the objection library. |

## Playbooks

Longer-form patterns behind the skills and templates:

| Playbook | What it covers |
|---|---|
| [The GTM Agent Operating Model](playbooks/gtm-agent-operating-model.md) | The four-layer stack (skills, templates, KB, guardrails), the three access tiers, approval gates, write gateways, and what never to automate. |

## The rules that make agents safe

Every skill and template here follows the same principles:

- **The agent proposes, a human approves.** No skill pauses a campaign, sends an email, or changes spend by itself.
- **Every number shows its math.** No verdict without the arithmetic that drove it.
- **"Skip" is a valid answer.** A skill that says "no checkable number" or "cannot match" is doing its job, not failing.
- **Guardrails beat cleverness.** Learning periods, confidence gates, and audit trails are built in, not bolted on.

Built by Hugh Le ([@hugh_le_gtm](https://x.com/hugh_le_gtm)), building GTM agents at Telnyx.
