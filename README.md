# Huy's GTM agent skills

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

## Agent templates

One folder per agent. `agent.json` is the control plane: tools, read and write access per tool, human approval points. `instructions.md` is the brain: how the agent thinks, what good looks like, what it never does alone. The core loop needs no application code.

| Template | What it does |
|---|---|
| [win-loss](agent-templates/win-loss/) | Interviews champions on closed-lost deals and feeds the objection library. |
| [score](agent-templates/score/) | Scores a trial user hot when they hit the wall, invite a teammate, or use the core feature 3x in a day. |
| [champion](agent-templates/champion/) | Watches for a champion changing jobs and drafts a congrats note. |
| [reply-triage](agent-templates/reply-triage/) | Sorts replies on your posts into simple and substantive, drafts replies for the simple ones, holds the rest for you. |

Built by Hugh Le ([@hugh_le_gtm](https://x.com/hugh_le_gtm)), building GTM agents at Telnyx.
