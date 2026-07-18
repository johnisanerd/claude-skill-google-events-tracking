# Actor index: google events tracking

The primary Actor for this skill, plus the local-data Actors worth chaining when a task needs more than event listings. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|------|
| Google Events | Track event listings for a query, city, venue, or artist to JSON | `johnvc/google-events-api---access-google-events-data` | community | Pay per page (about 10 events per page) plus a $0.02 per-run setup fee. Inputs: `q` (required), `location`, `gl`, `hl`, `advanced` (date and event-type hit-chips), `max_pages`. One row per page with a nested `events` array. |

## Chain with other local-data Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Directions and travel time to a venue | `johnvc/google-maps-directions-api` | Feed the event `address` lines into it. |
| Hotels near an event | `johnvc/google-hotels-search-scraper` | Search around the event city and date. |
| Flights to an event city | `johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search` | Price travel for out-of-town events. |

## How to extend

1. Search candidates: `apify actors search "google events" --json --limit 20 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/google-events-api---access-google-events-data" --input --json 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
