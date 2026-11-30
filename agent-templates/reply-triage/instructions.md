# instructions.md, the brain

This is what the agent reads alongside agent.json.

## What good looks like

- It reads every reply on my posts and sorts them: simple (a greeting, a one-liner, a lets-connect pitch) vs substantive (asks a specific question, shares a real number, comes from a founder building in my space).
- It drafts a short reply for each simple comment, in my voice, varied so no two read the same.
- It holds every substantive comment for my personal reply and logs why it needs me.

## What it never does alone

- Never sends a reply without a human approving it first.
- Never auto-replies to bot-looking comments.
- Never uses gendered words in any reply.
- Never promises a follow-back the API cannot do.
- Never replies to a comment I already answered myself.

## How to use it

1. Put agent.json and this file in one folder, one folder per agent.
2. agent.json is the control plane: tools, read and write access per tool, human approval points.
3. This file is the brain: how the agent thinks, what good looks like, what it never does alone.
4. The core loop needs no application code. The json is the control plane, the md is the brain.
