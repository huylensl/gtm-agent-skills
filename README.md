# Hugh's GTM agent skills

Claude Skills and agent templates I use daily to build pipeline and demand gen with AI agents. Free to copy and use.

## Claude Skills

Drop a skill folder into `.claude/skills/` in Claude Code, or paste the prompt at the bottom of the file into any Claude chat.

| Skill | What it does |
|---|---|
| [draft-checker](.claude/skills/draft-checker/SKILL.md) | Runs 3 checks on a draft before you post it: read aloud, event order, protein. |
| [comment-drafter](.claude/skills/comment-drafter/SKILL.md) | Drafts one comment in your voice, 15+ words, with a specific mechanism or number. Says skip when it cannot add anything specific. |
| [hook-writer](.claude/skills/hook-writer/SKILL.md) | Writes 3 hooks for a draft: one with a real number, one contrarian, one question. |
| [number-first](.claude/skills/number-first/SKILL.md) | Finds the hardest checkable number in your work for a draft. Says so when there is none. |
| [signal-to-pipeline](.claude/skills/signal-to-pipeline/SKILL.md) | Turns a buying signal into pipeline: scores the account against your ICP and drafts one outreach line naming the pain behind it. |
| [nurture-writer](.claude/skills/nurture-writer/SKILL.md) | Writes one nurture email from what a trial user actually did in the product. Names the wall they hit and the next step. Says skip when they did nothing. |
| [offline-conversion-matcher](.claude/skills/offline-conversion-matcher/SKILL.md) | Matches a click ID to the company that clicked, scores the account, and pushes the closed-won revenue back to the ad platform it came from. Says skip when it cannot match. |

| [campaign-forensics](.claude/skills/campaign-forensics/SKILL.md) | Reads a campaign table, ranks the money-burners by wasted spend, drafts a pause list with evidence lines. Never pauses anything itself. |
| [creative-char-guard](.claude/skills/creative-char-guard/SKILL.md) | Validates ad copy against platform character limits, banned words, and formatting rules with exact counts. Proposes fixes that pass the same check. |
| [lead-quality-triage](.claude/skills/lead-quality-triage/SKILL.md) | Separates real companies from junk in raw lead lists (freemail, bots, placeholders, competitors). Outputs the cleaned count and flags misleading reports. |
| [utm-builder](.claude/skills/utm-builder/SKILL.md) | Builds and audits UTM parameters so every link is attributable. Catches case drift, spaces, one-off sources, and redirect-stripped destinations. |

| [budget-guardian](agent-templates/budget-guardian/) | Watches daily spend against plan, flags over- and underpacing, drafts reallocations. Every change waits for human approval. |
| [attribution-auditor](agent-templates/attribution-auditor/) | Answers "which campaigns produced pipeline" with floor and ceiling numbers. Refuses single-number attribution that hides uncertainty. |
| [launch-orchestrator](agent-templates/launch-orchestrator/) | Walks a campaign from brief to PAUSED launch through 4 phases with human gates between each. Validates naming, tags, budgets, and copy programmatically. |

## Agent templates

One folder per agent. `agent.json` is the control plane: tools, read and write access per tool, human approval points. `instructions.md` is the brain: how the agent thinks, what good looks like, what it never does alone. The core loop needs no application code.

| Template | What it does |
|---|---|
| [win-loss](agent-templates/win-loss/) | Interviews champions on closed-lost deals and feeds the objection library. |
| [score](agent-templates/score/) | Scores a trial user hot when they hit the wall, invite a teammate, or use the core feature 3x in a day. |
| [champion](agent-templates/champion/) | Watches for a champion changing jobs and drafts a congrats note. |
| [reply-triage](agent-templates/reply-triage/) | Sorts replies on your posts into simple and substantive, drafts replies for the simple ones, holds the rest for you. |

## Playbooks

Longer-form patterns behind the skills and templates:

| Playbook | What it covers |
|---|---|
| [The GTM Agent Operating Model](playbooks/gtm-agent-operating-model.md) | The four-layer stack (skills, templates, KB, guardrails), the three access tiers, approval gates, write gateways, and what never to automate. |

Built by Hugh Le ([@hugh_le_gtm](https://x.com/hugh_le_gtm)), building GTM agents at Telnyx.

