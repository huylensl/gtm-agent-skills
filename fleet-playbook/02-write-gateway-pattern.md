# The Write Gateway Pattern: How to Let Agents Mutate Production APIs

*The single most dangerous thing an AI agent can do is call a write endpoint. This is the pattern for making it survivable: a gateway that enforces an allowlist, defaults to dry-run, and logs everything with rollback data.*

---

## The threat model

An agent with a write token is one hallucination away from:
- pausing the wrong campaign,
- tripling a daily budget,
- deleting keywords that were performing,
- or calling an endpoint you didn't even know it could reach.

The fix is not "better prompts." The fix is a **gateway between the agent and the platform API** that enforces what prompts cannot: a hard allowlist, budget floors, approval gates, and a full audit trail.

## The architecture

```
AGENT ──POST /mutate──▶ WRITE GATEWAY ──▶ PLATFORM API
                          │
                          ├─ allowlist check     (op not on list → 403)
                          ├─ dry-run default     (validate_only: true unless explicitly false)
                          ├─ guardrails           ($10/day floor, ±30% bid cap, $500 approval)
                          ├─ approval gate        (trusted approvers only above threshold)
                          ├─ pre-flight readback  (resolve current state BEFORE writing)
                          └─ audit log            (before/after + rollback payload, JSONL + DB)
```

## The rules that make it work

**1. Allowlist, not blacklist.** Every mutation op must be explicitly registered: `campaign_status`, `campaign_budget`, `add_negative_keyword`, `keyword_bid`... Anything else returns 403. New ops are added deliberately, never implicitly.

**2. Dry-run by default.** The write route validates the request and returns what *would* happen, without doing it. Flipping to a real write requires the caller to explicitly pass `validate_only: false`. This single flag has caught more mistakes than any other control.

**3. Floors and ceilings are server-enforced.** The client can ask for anything; the gateway refuses:
- daily budget below a floor (prevents agents from gutting delivery),
- bid changes beyond a percentage cap per call,
- any change above the approval threshold without a trusted approver's ID in the request.

**4. Pre-flight readback.** Before every write, the gateway queries current state. The change record stores before/after values plus a rollback payload. If the write half-applies, you know exactly what to reverse.

**5. Per-key quotas.** One buggy agent cannot throttle everyone: each consumer gets a key, a rate limit, and a daily op cap. If an agent loops, it burns only its own quota, and the alert is visible.

**6. Audit everything.** Every write appends a JSONL line and a database row: who, what, when, before, after, rollback. When someone asks "who changed this budget on Tuesday," the answer is a query, not an argument.

## What the allowlist looks like

```json
{
  "ops": {
    "campaign_status":  { "params": ["campaign_id", "status"] },
    "campaign_budget":  { "params": ["campaign_id", "amount_micros"],
                          "min_daily": 10000000,
                          "max_change_without_approval_usd": 500 },
    "keyword_bid":      { "params": ["ad_group_id", "criterion_id", "cpc_bid_micros"],
                          "max_pct_change": 30 },
    "add_negative_keyword": { "params": ["campaign_id", "text", "match_type"] }
  },
  "approvers": ["owner", "ops-lead"],
  "default": "reject"
}
```

Unknown fields are rejected, not ignored. An agent cannot smuggle an unregistered parameter past a gateway that validates its input schema.

## The discovery trick that saved weeks

When you inherit an unknown gateway, you can enumerate its write surface **without mutating anything**: send a dry-run request with a deliberately invalid op. The 4xx error response returns the full list of allowed ops plus field-schema hints ("campaign_id must be numeric"). This works because well-built gateways validate before they reject, and validation errors are documentation.

```
POST /mutate
{ "operations": [{ "type": "probe_nonexistent_000", "status": "PAUSED" }] }

→ 400 { "error": "unknown op", "allowedOps": ["campaign_status", ...] }
```

## Failure postures worth copying

- **A write route that cannot prove idempotency should not accept retries.** Deduplicate on an idempotency key supplied by the caller.
- **Never report success on a 5xx.** If the gateway times out, the agent must say "unknown outcome," not "done."
- **Flag-and-stage beats auto-apply.** When confidence is below the auto-execute threshold, the gateway should still accept the recommendation, store it as pending, and let a human click approve.
- **Get-out-of-jail test:** if the agent went rogue right now, what's the worst single write it could make? Answer that question, then add a guardrail for exactly that.

---

*Adapted from a production ads-automation gateway. The real system also enforces per-person API keys, trusted-approver allowlists, and a kill switch that halts all changes when cost-per-acquisition spikes.*
