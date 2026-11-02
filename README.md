# Local Business Leads: examples

Local business leads from open map data, with optional emails, socials and license checks.

This repo shows how to call the [Local Business Leads](https://apify.com/clearfeedlabs/local-business-leads) Apify Actor from JavaScript or Python and what the output looks like.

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

## Files
- `input.json`: a working example input
- `run.mjs` / `run.py`: run the Actor and print the first results
- `sample-output.json`: one trimmed example record (long fields shortened)

## Pricing
Pay per result on Apify. See the current price list on the [Store page](https://apify.com/clearfeedlabs/local-business-leads).

## Links
- Actor on the Apify Store: https://apify.com/clearfeedlabs/local-business-leads
- Guide: https://clearfeedlabs.com/guides/local-business-leads/
- Clearfeed Labs: https://clearfeedlabs.com
- Bugs or questions: open an issue on the Actor's Issues tab on Apify.

Data comes from public sources and is provided as-is. Check the original source before relying on it. Not legal, financial or investment advice.

License: MIT
