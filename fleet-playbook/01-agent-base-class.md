# The Agent Base Class Pattern

*How to run a fleet of AI agents that touch production systems without touching off a disaster. Pattern extracted from a production multi-agent system that manages paid-media spend across four ad platforms.*

---

## The problem this solves

You want LLM agents doing real work in production: pausing campaigns, updating bids, blocking junk keywords. The failure mode is obvious: an agent hallucinates, over-triggers, or acts on stale data, and you're out real money.

The pattern that makes this safe is a **base class every agent must inherit**, with guardrails baked in at the class level, not left to each agent's prompt.

## The base class contract

Every agent in the fleet extends one `BaseAgent` that provides:

| Layer | What it does | Why it matters |
|-------|-------------|----------------|
| Knowledge loader | Pulls operating context from a knowledge API before every run | Agents decide from current rules, not stale prompts |
| Kill switch | Compares cost-per-acquisition day-over-day across the account; blocks all agent actions if it spiked more than 50% | A broken tracking pixel or pricing change shouldn't be amplified by automation |
| Guardrail checks | Rate limits (max N actions per campaign per day), learning periods (new objects are off-limits for their first N days), minimum-spend floors | Prevents thrash on low-data objects |
| Confidence gating | Auto-execute only at 80%+ confidence; 60-79% flags a human; below 60% monitor only | The LLM proposes, the framework disposes |
| Audit trail | Every run, recommendation, and change lands in the database with before/after values | Every action is reversible and attributable |
| Dry-run mode | `dry_run=True` is a first-class constructor arg, and it forces `can_auto_act()` to return False | No silent side effects while developing |

```python
class KillSwitchTriggered(Exception):
    """Raised when CPA spike exceeds threshold."""

class BaseAgent:
    AGENT_SLUG = ""      # unique ID for the registry
    AGENT_NAME = ""      # human-readable name
    KNOWLEDGE_FILES = [] # operating context this agent loads each run

    # Guardrail defaults
    MAX_ACTIONS_PER_CAMPAIGN_PER_DAY = 3
    LEARNING_PERIOD_DAYS = 7
    MIN_SPEND_FOR_ACTION = 200  # don't optimize on thin data

    def run(self):
        self.load_knowledge()
        self.check_kill_switch()   # may raise KillSwitchTriggered
        self.register_run()        # audit row created BEFORE any action
        try:
            self.analyze()          # subclass: gather data, build recs
            self.execute()          # subclass: apply approved actions
            self.report()
            self.complete_run("done")
        except Exception as e:
            self.complete_run("error", str(e))
            raise
```

## The confidence gate, in code

```python
def can_auto_act(self, campaign_id, platform, action_type,
                 confidence=80.0, campaign_age_days=999, ...):
    if self.dry_run:
        return False, "dry run mode"

    # 1. Hard rules engine (banned ops, thresholds)
    result = self.hard_rules.check_all(...)
    if not result["can_auto_execute"]:
        return False, "hard rule: " + ", ".join(r.message for r in result["blocking"])

    # 2. Rate limit: max actions per object per day
    if todays_action_count(campaign_id) >= self.MAX_ACTIONS_PER_CAMPAIGN_PER_DAY:
        return False, "daily action limit reached"

    # 3. Learning period: brand-new objects are untouchable
    age = get_object_age_days(campaign_id, platform)
    if age < self.LEARNING_PERIOD_DAYS:
        return False, f"learning period: object is {age}d old"

    # 4. Minimum data: don't optimize on spend below the floor
    if spend_last_30_days(campaign_id) < self.MIN_SPEND_FOR_ACTION:
        return False, "insufficient spend for a decision"

    return True, "ok"
```

## Kill switch: check before you act

Before every run, the base class compares yesterday's blended cost-per-acquisition to the day before. If it moved more than 50%, the run aborts before `analyze()` can propose anything. The reasoning: a sudden CPA move means something upstream broke (tracking, pricing, latency, market), and an agent acting on it will do the wrong thing fast.

```python
def check_kill_switch(self):
    yesterday, day_before = metrics_for(-1), metrics_for(-2)
    if yesterday.conversions and day_before.conversions:
        cpa_now = yesterday.spend / yesterday.conversions
        cpa_prev = day_before.spend / day_before.conversions
        if cpa_prev > 0 and (cpa_now - cpa_prev) / cpa_prev > 0.50:
            raise KillSwitchTriggered(
                f"CPA spiked {(cpa_now - cpa_prev) / cpa_prev:.0%} day-over-day. "
                f"All auto-actions aborted for {self.AGENT_NAME}.")
```

Note the failure posture: **if the check itself errors, log it but don't block the run** for benign reasons; but never let the exception swallow the kill switch itself.

## The fleet around it

On top of the base class, the production system runs specialist agents per channel, each with the same shape:

1. **Fetch** deterministic data pull (no LLM tokens)
2. **Analyze** the LLM reads live metrics plus the knowledge base
3. **Decide** with confidence scoring
4. **Execute** a deterministic API call, never freeform
5. **Log** run, recommendation, and change records

What the LLM gets to do: intent classification ("this search term is relevant on one product, junk on another"), judgment calls, pattern recognition.
What it never gets to do: exceed a rate limit, act on a new object, act without audit, act without confidence.

## Design principles worth stealing

1. **Platform specialists, not generalists.** Each agent deeply understands one system's API and mechanics.
2. **Start with one agent per platform, split when justified.** Splitting early is premature; splitting late is firefighting.
3. **Global agents for cross-platform decisions only.** Allocation and attribution need the big picture.
4. **The knowledge base is the glue.** Shared context, applied differently per specialist.
5. **LLM for decisions, scripts for execution.** The model proposes; deterministic code disposes.
6. **Confidence scoring gates everything.** No autonomous action without it.

---

*Adapted from a production agent fleet. Full pattern includes: recommendation state machine (pending → approved → applying → implemented), per-platform write allowlists, and approval routing.*
