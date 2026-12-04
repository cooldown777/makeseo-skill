# Plans, quota, and the backlink exchange

## One plan, two upsells
makeseo sells **one plan, "Grow"** with two independent add-on dimensions. Grow is billed
monthly (**39 €/mo**), quarterly (**84 € every 3 months** = 28 €/mo) or yearly (**228 €/yr** =
19 €/mo) — the launch prices, shown against list prices of 78 / 168 / 456 €. Upsell amounts below
are the monthly figures; quarterly and yearly billing discount them.

| | Included | Articles | Websites |
|---|---|---|---|
| **Grow** | 5 seats, daily rank tracking (100 keywords), 30 prompts | **30/mo** | **1** |
| **Article upsell** | — | 60 for **+85 €**, 90 for **+160 €** | — |
| **Website upsell** | — | — | each extra **+49 €/mo** |

- The **monthly article quota** gates generation, not publishing. 30 ⇒ ~1 post/day, 60 ⇒ 2, 90 ⇒ 3.
- **Generation and publishing require a live subscription** (`trialing` / `active` / `past_due`
  in grace). If the subscription lapses, generation and further publishing pause — already-live
  articles stay live. `POST /articles` and `POST /articles/:id/publish` return `402` when inactive.
- **There is no trial.** Grow is bought directly; until checkout completes a new account is
  locked (`incomplete`, quota 0). Existing `trialing` subscriptions are still honoured, but no new
  ones are created. Risk reversal is the 30-day money-back guarantee (plus the results guarantee
  below).

## What "no paid subscription" means for the API
An account without a live paid Stripe subscription:
- cannot generate or publish (`402 subscription_inactive`), and
- does **not** participate in the backlink exchange (neither as source nor target).
- Published articles carry **no makeseo signature** — that trial-era restriction is gone.

## The backlink exchange
makeseo connects real businesses in a peer network. When a generated article references another
member, makeseo credits the project; more links given → more received from real, high-DR sources.

- `GET /backlinks` — the org ledger: credits, earned vs scheduled links, source DR, history.
- `GET /backlink-targets?project_id=X` — member domains to reference. makeseo folds eligible
  links into generated articles automatically (it doesn't need you to place them by hand).
- Never link to a competitor's domain.


## The results guarantee (since 2026-09-28) — do not break it
Every paying customer has a **results-or-refund guarantee** (makeseo Terms, clause 13,
`https://makeseo.co/agb#results-guarantee`): if Search Console impressions do not grow enough
within `results_guarantee.min_days` days, makeseo refunds everything. It runs **in addition to**
the 30-day money-back guarantee (clause 12.2). All numbers: `rules/seo-thresholds.json →
results_guarantee`.

How it is measured: baseline = impressions in the `baseline_days` before the start (the first
day both a CMS target and Search Console are connected), compared with the `compare_days`
ending on day `min_days`. A refund is due below `min_growth_percent` growth or below
`min_compare_impressions` impressions.

**The customer keeps it only while — checked daily by makeseo:**
- a publishing target (CMS) and Google Search Console stay connected (a hosted blog counts only
  on the customer's own domain, never on the `*.blog.makeseo.co` preview);
- auto-publishing stays on and at least `min_articles_per_window` articles go live within every
  `publish_window_days` days;
- published articles stay online and indexable (no deletion, no `noindex`);
- the subscription stays active and paid (cancelling or pausing before day `min_days` ends it).

Up to `tolerance_days` days with a broken condition are tolerated in total.

**Agent rules that follow from this:**
- Never set `noindex`, delete or unpublish a makeseo article on a customer site, and never
  disconnect the CMS or Search Console, without telling the user it can void their guarantee.
- If you pause publishing or reduce publishing weekdays below `min_articles_per_window`, say so.
- There is no API endpoint for the guarantee: status and the "Claim your refund" button live on
  the dashboard overview card. Do not promise rankings — the guarantee is a refund promise, not
  a ranking promise.
