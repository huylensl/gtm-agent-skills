---
name: utm-builder
description: Builds and audits UTM parameters so every link is attributable. Enforces a naming schema, catches the classic failures (case drift, spaces, one-off sources), and warns when a destination strips UTMs so tracking does not silently die.
---

# utm-builder - Claude Skill

Drop this file into `.claude/skills/utm-builder/SKILL.md` in Claude Code, or paste the prompt at the bottom into any Claude chat.

## When to use it

Use it whenever a link goes out: ads, email CTAs, social posts, partner placements. Attribution lives and dies on tagging. An untagged click is a click your analytics will never credit to the campaign that earned it. This skill builds the tag right the first time and audits the ones already in the wild.

## When not to use it

Do not use it to design attribution models or argue about first-touch versus last-touch. It builds and audits parameters. Do not use it as a shortener: bitlinks and redirect services are a separate decision.

## Inputs

1. The destination URL.
2. The placement: which campaign, which channel, which asset, which position.
3. Your schema (below), or the defaults in this skill if you have none.

## The schema

Five parameters, lowercase, no spaces, underscores for multi-word values:

- utm_source: where the click comes from. The platform: google, linkedin, reddit, meta, newsletter name.
- utm_medium: the marketing channel: cpc for paid, email, social, referral, display.
- utm_campaign: the campaign slug. Follows your documented convention, for example yyyymm-funnel-product-format-region. Once a campaign exists, its slug never changes mid-flight.
- utm_content: the asset and position: hero-a, cta-1, image-right, headline-b. This is your A/B readout.
- utm_term: paid search keyword, where applicable. Leave off everywhere else.

## Rules

- Lowercase everything. GA4 treats Uppercase and lowercase as different values. One capital letter splits your report in two.
- No spaces. Ever. Use underscores or hyphens, consistently, one convention.
- The source and medium picklist is closed. No "email2", "newsletter_final", or "google-cpc". If a new source is needed, add it to the picklist once, deliberately, then use it forever.
- The campaign slug comes from the campaign, not the ad. Same slug on every asset in that campaign; the content parameter carries the asset-level difference.
- Every ad link gets the full five (or four) parameters. No exceptions for "short links in SMS": put the UTMs behind the shortener.
- External destinations strip UTMs. A CTA pointing at YouTube, a LinkedIn feed post, or any off-domain page may lose its parameters on redirect. For those, the destination's native tracking (or the email platform's own click tracking) is the readout. Do not promise attribution a redirect will destroy.
- Platform-managed tracking (auto-tagging, platform click IDs like gclid) coexists with UTMs. Do not remove UTMs because auto-tagging exists: the platform ID ties to the platform's data, UTMs tie to yours. You want both.

## Procedure

1. Take the placement and map it to the schema: source, medium, campaign slug, content.
2. Build the URL. Print it whole. A hand-assembled URL with a space in it is a broken report.
3. Verify: all lowercase, no spaces, values match the picklist, campaign slug matches the live campaign, content distinguishes the asset.
4. If the destination is off-domain, add the warning: UTMs may be stripped, name the native tracking that will carry the readout instead.
5. For audits: take the existing tagged URLs and run the same checks. Output a violation table with the exact parameter that breaks convention.

## Output format

```
TAGGED URL
https://example.com/pricing?utm_source=google&utm_medium=cpc&utm_campaign=202606-bofu-voice-api-search-us&utm_content=rsa-headline-b

CHECKS
- lowercase: OK
- no spaces: OK
- source/medium in picklist: OK
- campaign slug matches live campaign: OK
- content distinguishes asset: OK
- destination on-domain: OK, UTMs will persist

VERDICT: SHIP
```

Audit failure:

```
VIOLATIONS
1. ...utm_source=Newsletter (capital N) -> lowercase to newsletter
2. ...utm_campaign=summer push (space) -> replace with summer_push
3. ...utm_medium=paid (not in picklist) -> cpc
VERDICT: FIX BEFORE SHIP, 3 violations.
```

Redirect warning:

```
NOTE: destination is youtube.com. UTMs are commonly stripped on redirect.
Readout: native YouTube analytics + email platform click tracking.
Do not expect this click in your campaign report.
```

## Good examples

Good 1. Paid search ad for a June BOFU campaign: utm_source=google, utm_medium=cpc, utm_campaign=202606-bofu-voice-api-search-us, utm_content=rsa-headline-b, utm_term=voice+api+pricing. Every parameter answers "where, what kind, which campaign, which asset, which keyword".

Good 2. Same campaign, second headline: only utm_content changes (rsa-headline-c). Now the A/B readout is clean: the campaign is constant, the content varies.

Good 3. Newsletter CTA to a blog post on your own domain: utm_source=newsletter, utm_medium=email, utm_campaign=202606-nurture-tutorial, utm_content=cta-1. On-domain, UTMs persist, the readout lands in analytics.

## Bad examples

Bad 1. utm_source=Google&utm_medium=CPC. Two capitals, two phantom channels in the report. Verdict: fix before ship.

Bad 2. utm_campaign=june final push. Space breaks the parameter and the report. Underscore it.

Bad 3. A shortlink to YouTube with UTMs behind it, and a report expecting those clicks under the campaign. The redirect eats them. The skill warns, the report should use native numbers instead.

## Test inputs

1. Build a tagged URL for a Reddit ad, June, TOFU, product X, image variant A. Expect lowercase picklist values and a content that names the variant.
2. Audit: ...utm_source=LinkedIn&utm_medium=Paid. Two violations.
3. Audit: ...utm_campaign=202606_BOFU (underscore where the schema says hyphens). One violation if your schema fixes the separator; state the schema and apply it consistently.
4. Build a CTA for a webinar replay hosted on YouTube. Expect the redirect warning and the native-tracking note.
5. Build two links for an A/B subject line test. Expect identical campaign slugs, different utm_content.

## Prompt (copy-paste version)

Build the UTM-tagged URL for this placement: destination, campaign, channel, asset. Use the schema: source, medium, campaign slug, content, term. Verify lowercase, no spaces, picklist match. Warn me if the destination will strip UTMs and name the native tracking that applies instead. For audits: same checks, violation table with exact fixes.

## How I use it

Every link out of marketing goes through this: ads, email CTAs, social. The picklist is closed, the schema is documented, and the redirect warnings have saved more than one report from promising attribution that the destination was always going to destroy. Sixty seconds here replaces a week of "why is this traffic unattributed".
