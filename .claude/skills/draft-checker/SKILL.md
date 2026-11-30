# draft-checker - Claude Skill

Drop this file into `.claude/skills/draft-checker/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## What it does

Runs 3 checks on a draft before you post it.

1. Read aloud. Does it sound like you telling a friend in real life? Flag any line that sounds templated.
2. Event order. Are events in causal order? Flag anything that makes a later event sound like it caused an earlier one.
3. Protein. Name the one mechanism only this story proves. Not a generic moral. A specific mechanism, like a deal that rested on a personal relationship, or a webhook loop that changed the next send.

If it cannot name the mechanism, it says so, and you do not post.

## Rules it enforces

- No em dash anywhere. Use commas, periods, or a plain hyphen.
- Never use the "not just X, but Y" pattern. Say the point directly.
- Never use the "No... Just..." pattern.
- Cut throat clearing after the hook. Go straight to substance.

## Prompt (copy-paste version)

Read this aloud. Flag any line that sounds templated. Check event order. Name the one mechanism only this story proves. If you cannot name it, say so.

## How I use it

I run it on every draft, LinkedIn or X, before I post. If it says skip the mechanism, I rewrite the draft until there is a real one, or I drop the post.
