# The Attribution War Story: Three Bugs That Lied

*A true story from a production marketing-automation system. Every one-off analysis rebuilt the same fragile logic, and every rebuild introduced a new way to be confidently wrong. The fix was to make the attribution path a library nobody is allowed to bypass.*

---

## The trigger

A 60-day performance review credited **998 contact-form fills** to a single ad campaign in one market. When auditors dug in, **964 of them were from personal email domains** (gmail, outlook, yahoo). The number was nonsense, and it had already traveled into a leadership deck.

Postmortem found three independent bugs, each sufficient on its own to lie convincingly:

### Bug 1: the domain-match contamination

The system matched form fills to ad campaigns by email domain within a 30-day window. One tracking click from a personal email provider (a consumer clicked an ad, filled a form with their gmail) opened the campaign's match window. Every personal-domain fill that month then "matched" the campaign, because the rule was *domain in window*, not *verified company domain*.

Fix: classify every domain before matching. Personal, disposable, placeholder, and typo domains are never company domains. The matcher refuses to attribute them, full stop.

### Bug 2: the wrong timestamp

The pipeline counted fills by the database row's insert time. But a one-time re-sync had re-inserted about 6,800 old fills on a single day. Anyone reporting on that day saw a fictional spike. Fill time was sitting right there in the data, in a different column.

Fix: report on the business-outcome timestamp, never the storage timestamp. Make the wrong one impossible to grab by putting only the right one in the attribution library's fetch functions.

### Bug 3: the orphans

Campaigns get renamed. When one did, old fill records kept pointing at the dead name, and the totals for the current name came out low. Nobody noticed because each individual number looked plausible.

Fix: map renamed and split campaigns onto their current identities before aggregating, and flag any fill whose campaign label matches nothing in the current taxonomy.

## The structural fix

Three patches later, the rule became: **the attribution function is a library, not a recipe.**

```python
def attribute(fills, clicks, *, lookback_days=30,
              rename_map=None, verified=None):
    """Returns (guarded_count, verified_count). Both, always."""
    # classify domains: company / personal / disposable / placeholder / internal
    attributable = [f for f in fills if is_attributable(f.domain)]
    # window on the business timestamp, not the storage timestamp
    in_window = [f for f in attributable
                 if within(f.outcome_date, clicks, lookback_days)]
    # rename map applied BEFORE counting
    mapped = [apply(f, rename_map) for f in in_window]
    # floor: person-verified matches (highest precision)
    # ceiling: domain-matched (what the guard says is safe)
    return len(mapped), count_verified(mapped, verified)
```

And a validator that raises flags before numbers ship:

- **Contamination:** if personal-domain fills exceed a threshold share, the number is dirty; don't send it.
- **Outliers:** daily volume more than N standard deviations off the trailing average gets a hard flag.
- **Resync spikes:** insert-time timestamps clustered at re-sync moments get a hard flag.
- **Orphan labels:** campaign names matching nothing in the taxonomy get a hard flag.

Both numbers go in the report, every time: the guarded ceiling and the verified floor. A reader who only sees one number can't know how much it's worth.

## Lessons

1. **One-off analyses recreate the same bugs.** If the logic is in a doc or a notebook, someone will reimplement it wrong. Put it in a library with tests, and route every report through it.
2. **Storage timestamps are not business timestamps.** This bug survives in every analytics stack that syncs in bulk.
3. **Domain matching is a denormalization trap.** One unguarded click poisons the window. Classify before you match.
4. **Show the floor and the ceiling.** Precision is a range, not a number.
5. **The validator is part of the pipeline.** A number that ships without a contamination check will eventually be a wrong number in a deck.
