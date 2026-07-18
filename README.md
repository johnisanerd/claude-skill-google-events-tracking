# claude-skill-google-events-tracking

A [Claude and agent skill](https://agentskills.io/specification) for google events tracking: watch a city, venue, or artist on Google Events and diff structured listings across runs, powered by the [Google Events Scraper](https://apify.com/johnvc/google-events-api---access-google-events-data?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it a search query, an optional location, and a date window, and it returns structured event rows: title, dates, address, venue rating, ticket links, and image. Re-run the same input on a schedule and diff by event link to catch new or dropped listings, or export the rows to JSON or CSV.

## Install

```bash
npx skills add johnisanerd/claude-skill-google-events-tracking
```

The skill lives in the `apify-google-events-tracking/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Events Scraper](https://apify.com/johnvc/google-events-api---access-google-events-data?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-google-events-ai](https://github.com/johnisanerd/claude-skill-google-events-ai)
