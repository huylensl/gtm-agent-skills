# The GTM Agent Operating Model

*How to run AI agents that do real GTM work, safely. Patterns from a production demand-generation system, sanitized. This is the architecture doc the agent templates and skills in this repo assume.*

---

## The stack

A production GTM agent system has four layers. Skip one and you feel it.

1. **Skills** (procedures): step-by-step methods an agent loads when it needs to do a job. A skill is a checklist with judgment in it: when to use it, when not to, inputs, procedure, rules, output format, examples, test inputs. If a skill can be eyeballed, it is not done.
2. **Agent templates** (control planes): one JSON file per agent declaring its tools, access level per tool, and human approval points. Plus one markdown file that is the brain: what good looks like, what it never does alone.
3. **Knowledge base** (grounding): the documents agents load at run time: messaging rules, audience definitions, naming conventions, benchmark tables. Agents decide from the KB, not from vibes in a prompt.
4. **Guardrails** (the fence): confidence thresholds, approval gates, audit trails, kill switches. The machine proposes; a human disposes.

## The three access tiers

Give an agent exactly the access its job needs, no more.

| Tier | Can do | Give it |
|---|---|---|
| Read-only | Load knowledge, pull reports, watch metrics | Read tokens only |
| Recommending | All of the above, plus draft changes into a queue | Write access to a recommendations store, never to the platform |
| Acting | Apply pre-approved change types | Write access with an allowlist, dry-run default, audit log, and human approval above thresholds |

Most teams start at tier 3 and work backward. Start at tier 1. Graduate an agent only when its recommendations have been good enough, reviewed often enough, to trust the specific change types you hand it.

## The approval gate

Every agent that mutates anything has gates. The patterns that matter:

- **Confidence gating**: the agent auto-executes only above a confidence threshold (80 percent in our production system). Between 60 and 80, it flags for review. Below 60, it monitors only. The threshold is per change type, and it is enforced in code, not in the prompt.
- **Rate limits**: a cap on actions per object per day (three per campaign per day in production). Agents that can act ten times an hour will act ten times an hour, badly.
- **Learning periods**: brand-new objects are untouchable for their first window (14 days in production). No data, no judgment, no exceptions.
- **Kill switch**: if a blended cost-per-acquisition metric moves more than 50 percent day over day, all agent actions halt until a human looks. A broken tracking pixel or a pricing change should not be amplified by automation.

## The write gateway

If agents can call write endpoints, put a gateway between them and the platform. The gateway enforces what prompts cannot:

- **Allowlist, not blacklist**: every mutation operation is registered by name. Anything else returns a hard error.
- **Dry-run default**: every write validates and reports what it would do, without doing it. Real writes require explicitly opting out of validation.
- **Pre-flight readback**: before every write, resolve current state and store before/after values for rollback.
- **Per-key quotas**: one buggy agent cannot throttle everyone. Each consumer gets a key, a rate limit, and a daily cap.
- **Audit everything**: every write appends a line: who, what, when, before, after. "Who changed this on Tuesday" is a query, not an argument.

## Knowledge base patterns

The KB is the difference between an agent that sounds smart and one that is useful.

- **Load at run time, not bake-in.** Agents pull context when they run, from a stable API or a versioned directory. Prompts that bake in facts go stale silently. A run-time load fails loudly when the source is down, which is better than confident wrongness.
- **One section per concern.** Messaging rules, audience definitions, channel benchmarks, naming conventions: separate files, stable names. Agents load the sections their task needs.
- **The KB is policy.** When the brand bans a word, the KB is where the ban lives, and validation reads it from there. When a rule changes, the KB changes, and every agent inherits the change on its next run.

## Run-time rules that prevent 2 a.m. pages

- Every agent run starts with context loading, then the kill-switch check, then work. An agent that skips the check is not an agent, it is a gamble.
- Every recommendation lands in a store with status, rationale, and the numbers that drove it. Approvals cite the numbers; rejections cite the reason. Six months later the history is the training data for the next threshold change.
- Cron-driven agents send nothing on the no-op path. Silence means healthy. Noise means an agent that will be ignored in a real emergency.
- A write that cannot prove idempotency does not accept retries. Duplicate writes are worse than failed writes.

## Personalization at scale

The same agent system powers ABM without heroic effort:

- **Tier the accounts.** Tier 1 gets bespoke everything. Tier 2 gets templated-but-personalized. Tier 3 gets programmatic coverage. The tiers decide where human hours go.
- **Intent beats fit for timing.** A great-fit account with no signals waits. A decent-fit account with live buying signals moves now.
- **Engagement scores need both.** Fit without engagement is a list. Engagement without fit is noise. Score both, weight both, review the weights quarterly.

## What NOT to automate

- Strategy: what to build, which market to enter, what the brand says. Human judgment, informed by data.
- Anything with no rollback. If the agent cannot undo it, a human does it.
- Anything touching people's careers: hiring decisions, performance reviews, compensation. Automation assists; decisions stay human.
- First contact with a new strategy. Let a human run it once, watch what breaks, then automate the second iteration.

## Adoption path

1. Start with one read-only agent on your worst-report problem. Let it produce the weekly numbers.
2. Add a recommender for the most repetitive decision you have. Review its drafts for two weeks. Track how often you agree.
3. Graduate change types, not agents. "Pause a campaign" becomes auto-execute when its recommendation accuracy has earned it. One change type at a time.
4. Write the kill switch before you need it, and test it by triggering it on purpose.
5. Only then write the agent's brain: what good looks like, what it never does alone. The brain is the last thing you write, because it should encode what you learned.
