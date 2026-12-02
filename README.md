# CSV import recipes: check a file before Shopify, WooCommerce, HubSpot or Salesforce sees it

Importers fail late and vaguely: "row 4,312 could not be imported", or worse, they import a wrong value quietly.
These recipes check the file first and list every bad cell with its row, column and value.

They use [CSV Import Validator](https://apify.com/primalapi/csv-preflight), an Apify Actor we built. It runs deterministic
checks only (no AI, no guessing). Price: $0.02 per checked file; runs that cannot complete are not charged.

## Recipes

| Folder | Platform | What it checks |
|---|---|---|
| `shopify-products/` | Shopify product CSV (new template) | `Title` present, `Status` active/draft/archived, `Price` decimal >= 0, `Inventory quantity` integer, `Image position` >= 1, SEO field lengths |
| `woocommerce-products/` | WooCommerce product importer | `Name` present, `Type`, `Published`, `In stock?`, `Tax status` values, `Stock` number |
| `hubspot-contacts/` | HubSpot contact import | `Email` present and well-formed, plus a rule that catches duplicate emails. A rule of your own replaces the preset's rule for that column, so it repeats `type` and `required` |
| `salesforce-leads/` | Salesforce Lead (API field names) | `LastName`, `Company` present, field lengths, `Email` format |
| `custom-rules/` | Any CSV | Your own types, required/unique columns, date formats, decimal commas |

Each folder has an `input.json` you can paste into the Actor's Input tab (JSON view), and `expected.md` with the result of a live run.

## Example: a Shopify product file with four mistakes

`shopify-products/input.json`:

```json
{
  "csvText": "Title,Status,Price,Inventory quantity,Image position\nBlue mug,active,12.50,40,1\nRed mug,published,9.9x,ten,0\nGreen mug,draft,-3,5,2\n",
  "preset": "shopify",
  "columns": [],
  "reportUnmappedColumns": false
}
```

Result: verdict FAIL, 5 errors.

| row | column | value | code |
|---|---|---|---|
| 3 | Status | published | `NOT_ALLOWED_VALUE` |
| 3 | Price | 9.9x | `INVALID_DECIMAL` |
| 3 | Inventory quantity | ten | `INVALID_INTEGER` |
| 3 | Image position | 0 | `BELOW_MIN` |
| 4 | Price | -3 | `BELOW_MIN` |

Row numbers count the header as row 1.

## Run it from code

```bash
curl -X POST "https://api.apify.com/v2/acts/primalapi~csv-preflight/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" -d @shopify-products/input.json
```

For a file you host, replace `csvText` with `"csvUrl": "https://..."` (https, public or signed link, up to 20 MB).

## Limits and honesty

- Presets use only rules the platform documents. Where the documentation is silent, nothing is invented.
- Platforms change their importers. If a rule is out of date, open an issue with a 2-3 row example.
- Header names must match the platform's exactly; copy them from your own export.

License: MIT for the recipes in this repository.
