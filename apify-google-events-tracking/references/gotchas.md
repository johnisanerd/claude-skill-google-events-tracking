# Gotchas: google events tracking (johnvc/google-events-api---access-google-events-data)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing: a $0.02 one-time setup fee per run, plus about $0.02 per page of results processed on the free tier (volume discounts bring it to about $0.0194), plus negligible per-start (about $0.00005 per GB) and per-row ($0.00001) fees. Confirm the live price on the Store card or with `apify actors info "johnvc/google-events-api---access-google-events-data" --json --user-agent apify-awesome-skills/apify-google-events-tracking 2>/dev/null` (look at `pricingInfo`).

Estimate before running: one page is about 10 events, so a run costs about $0.02 + (`max_pages` times the per-page price).

- 1 page (about 10 events): about $0.04 per run.
- 5 pages: about $0.12 per run.
- 25 pages: about $0.52 per run.
- Daily 1-page tracking poll: about $1.20 per month.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

`max_pages` is the hard cost cap. Never leave it at 0 (no limit) on a scheduled or tracked query.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Results come back in another language | `gl` and `hl` unset, so Google localized to the serving region | Always set `gl` and `hl` on tracked queries. |
| Empty `events` array | Query too narrow, or no inventory in the date window | Broaden the query; widen or drop the `advanced` window. |
| Input error at start naming `advanced` | Invalid hit-chip token | Use only the allowed tokens; it is `date:month`, not `date:thismonth`. Rejected before any charges. |
| `pagination_limit_reached: true` | Google had more pages than `max_pages` | Expected; raise `max_pages` if you need more. |

## Actor-specific notes

- `q` is the only required input and behaves like the Google Events search bar.
- One dataset row per page; each row nests an `events` array of about 10 events. Flatten before tabular export.
- Allowed `advanced` tokens: `date:today`, `date:tomorrow`, `date:week`, `date:weekend`, `date:next_week`, `date:month`, `date:next_month`, `event_type:Virtual-Event`. Comma-separate to combine.
- `date.start_date` ("Jul 17") and `date.when` ("Tomorrow, 7:00 PM") are display strings; parse client-side before comparing dates across runs.
- The `venue` block (name, rating, reviews, link) is present on most but not all events.
- `hit_chips` and `filters` are often empty arrays; only rely on them when present.
- Dedupe and diff across runs on the event `link` (fall back to `title` plus `date.start_date`).
