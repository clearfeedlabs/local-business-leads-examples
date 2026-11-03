# Local Business Leads Finder: Emails & Phones, No Google: examples

Local business leads from open data (Overture Maps, OpenStreetMap): validated phones, graded emails, socials, hours, city-license and open/closed checks. No Google scraping.

This repo shows how to call the [Local Business Leads](https://apify.com/clearfeedlabs/local-business-leads) Apify Actor from JavaScript or Python, and what the output looks like.

## What's new
- `leadScoreReasons` explains every score; `openingHoursParsed` gives a per-day schedule.

## Use cases
- Agencies prospecting for local clients by trade and city
- Contractors and service vendors building territory lists
- Market sizing for a category in a metro area
- Checking whether a business is licensed and still open

## Quick start
1. Create a free Apify account and copy your API token from Settings > Integrations.
2. Set it as an environment variable: `export APIFY_TOKEN=...` (never commit it).
3. Edit `input.json`, then run one of:
   - JavaScript: `npm i apify-client && node run.mjs`
   - Python: `pip install apify-client && python run.py`

## Output fields (first of many)
`title`, `categoryName`, `categories`, `address`, `street`, `city`, `postalCode`, `state`, `countryCode`, `location`, `distanceMeters`, `phone`, `phones`, `phoneValidation`, `website`, `websiteStatus`, `emails`, `emailDetails`

See `sample-output.json` for one trimmed record.

## Ready-made example tasks
- [Auto repair shop leads dallas](https://apify.com/clearfeedlabs/local-business-leads/examples/auto-repair-shop-leads-dallas)
- [Beauty salon leads miami](https://apify.com/clearfeedlabs/local-business-leads/examples/beauty-salon-leads-miami)
- [Dentist leads austin](https://apify.com/clearfeedlabs/local-business-leads/examples/dentist-leads-austin)
- [Plumber hvac leads phoenix](https://apify.com/clearfeedlabs/local-business-leads/examples/plumber-hvac-leads-phoenix)
- [Restaurant leads chicago](https://apify.com/clearfeedlabs/local-business-leads/examples/restaurant-leads-chicago)
- [Seattle contractor leads license check](https://apify.com/clearfeedlabs/local-business-leads/examples/seattle-contractor-leads-license-check)

## Pricing
Pay per result: **$2.00 per 1,000 leads**, with no subscription. The [Store page](https://apify.com/clearfeedlabs/local-business-leads) always shows current prices and every optional add-on event.

## Related Clearfeed Labs Actors
- [Company Contact Scraper: Domain to Email, Phone & Socials](https://apify.com/clearfeedlabs/company-contact-enrichment): emails, phones and socials for a list of domains
- [Storm & Hail Damage Leads: NOAA Hail Reports by ZIP Code](https://apify.com/clearfeedlabs/storm-roofing-feed): ZIP codes hit by hail, wind and tornado warnings
- [311 Complaints by District: Pain-Point & Spike Tracker](https://apify.com/clearfeedlabs/district-pain-point-tracker): 311 complaint spikes by council district
- [All Clearfeed Labs Actors](https://apify.com/clearfeedlabs)

## FAQ
**Is this data official?** Yes. It comes from the public source named above, and each record links back to it.
**Do I need a login or proxy?** No. It uses documented public endpoints only.
**Can I schedule it?** Yes. Use Apify Schedules, the API or integrations (Zapier, Make, webhooks, MCP-compatible AI agents).

## Links
- Actor on the Apify Store: https://apify.com/clearfeedlabs/local-business-leads
- Details & pricing: https://clearfeedlabs.com/actors/local-business-leads/
- Clearfeed Labs: https://clearfeedlabs.com
- Bugs or questions: open an issue on the Actor's Issues tab on Apify.

Data comes from public sources and is provided as-is. Check the original source before relying on it. Not legal, financial or investment advice.

License: MIT
