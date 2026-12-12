# Local Business Leads Scraper: Verified, Scored, No Google Maps: examples

Verified, scored local business leads: city-license open/closed checks, MX-graded emails, validated phones and a 0-100 lead score. Built from open data (Overture Maps, OpenStreetMap), with socials and hours. No Google scraping. The current product covers the **United States** only.

This repo shows how to call the [Local Business Leads](https://apify.com/clearfeedlabs/local-business-leads) Apify Actor from JavaScript or Python, and what the output looks like.

## First run

Start with one US city and a tight category, and cap the rows. Leave add-on enrichments off until you have seen the base lead rows. A tested shape:

```json
{
  "categories": ["dentist"],
  "locations": ["Austin, TX"],
  "maxLeadsPerSearch": 20
}
```

1. Open the [Actor on Apify](https://apify.com/clearfeedlabs/local-business-leads) (or use this repo's `input.json` after lowering the cap).
2. Set a small row cap. Run it on your Apify account. Set a maximum cost per run if you want a hard cap.
3. Download the dataset and compare fields to the [Austin dentist sample](https://clearfeedlabs.com/samples/local-business-leads/) (captured 23 November 2026). Role emails are shown; personal and free-mail addresses are omitted.
4. If you want a finished file instead of running it yourself, use “Get this data delivered” on the site. That is an interest request; checkout is not open.

A step-by-step walkthrough is in the [first-run guide](https://clearfeedlabs.com/guides/local-business-leads/). Product page and pricing: [clearfeedlabs.com/actors/local-business-leads](https://clearfeedlabs.com/actors/local-business-leads/).

**Billing** (Free-plan list prices, 23 November 2026): base lead **$0.002** each ($2.00 per 1,000; as low as $1.40 with Apify Gold discounts), plus a small start fee. Optional add-ons are charged only when they produce a billed event. Worked example: 20 base leads ≈ **$0.04** plus start. The [Store page](https://apify.com/clearfeedlabs/local-business-leads) always shows current prices.

An empty dataset can be a **successful** run: the place or category had no matching open-map records, or the cap and filters excluded them. That is a coverage or query issue, not automatically a product failure. Completeness, accuracy, freshness and coverage are not the same thing, and we do not guarantee email deliverability.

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

See `sample-output.json` for one trimmed record, or the [published sample CSV](https://clearfeedlabs.com/samples/local-business-leads/) for a field dictionary and capture notes.

## Ready-made example tasks
- [Auto repair shop leads dallas](https://apify.com/clearfeedlabs/local-business-leads/examples/auto-repair-shop-leads-dallas)
- [Beauty salon leads miami](https://apify.com/clearfeedlabs/local-business-leads/examples/beauty-salon-leads-miami)
- [Dentist leads austin](https://apify.com/clearfeedlabs/local-business-leads/examples/dentist-leads-austin)
- [Plumber hvac leads phoenix](https://apify.com/clearfeedlabs/local-business-leads/examples/plumber-hvac-leads-phoenix)
- [Restaurant leads chicago](https://apify.com/clearfeedlabs/local-business-leads/examples/restaurant-leads-chicago)
- [Seattle contractor leads license check](https://apify.com/clearfeedlabs/local-business-leads/examples/seattle-contractor-leads-license-check)

## Related Clearfeed Labs Actors
- [Company Contact Enrichment](https://apify.com/clearfeedlabs/company-contact-enrichment): emails, phones and socials for a list of domains ([site](https://clearfeedlabs.com/actors/company-contact-enrichment/), [sample](https://clearfeedlabs.com/samples/company-contact-enrichment/))
- [Storm & Hail Damage Leads: NOAA Hail Reports by ZIP Code](https://apify.com/clearfeedlabs/storm-roofing-feed): ZIP codes hit by hail, wind and tornado warnings
- [311 Complaints by District: Pain-Point & Spike Tracker](https://apify.com/clearfeedlabs/district-pain-point-tracker): 311 complaint spikes by council district
- [All Clearfeed Labs Actors](https://apify.com/clearfeedlabs)

## FAQ
**Is this data official?** It comes from open map data (Overture Maps; optionally OpenStreetMap) and published contact pages, and records link back to those sources.
**Do I need a login or proxy?** No. It uses documented public endpoints and open data only. It does not scrape Google Maps.
**Can I schedule it?** Yes. Use Apify Schedules, the API or integrations (Zapier, Make, webhooks, MCP-compatible AI agents).

## Links
- Actor on the Apify Store: https://apify.com/clearfeedlabs/local-business-leads
- Details & pricing: https://clearfeedlabs.com/actors/local-business-leads/
- First-run guide: https://clearfeedlabs.com/guides/local-business-leads/
- Sample CSV: https://clearfeedlabs.com/samples/local-business-leads/
- Clearfeed Labs: https://clearfeedlabs.com
- Bugs or questions: open an issue on the Actor's Issues tab on Apify, or use https://clearfeedlabs.com/contact/

Data comes from public sources and is provided as-is. Check the original source before relying on it. Not legal, financial or investment advice.

License: MIT
