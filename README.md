# Shopify Store Products Scraper

> **This repository holds usage examples only.** The scraper itself runs on Apify:
> **[https://apify.com/sumitr_mardy/shopify-store-products](https://apify.com/sumitr_mardy/shopify-store-products)** (no install, no server, pay per result).
>
> Examples here: [Python](examples/run.py) · [Node.js](examples/run.mjs) · [cURL](examples/run.sh) · [input.json](examples/input.json)

Export public classic Shopify storefront catalogs to JSON, CSV or Excel. One flat row per product includes every variant through aligned arrays. No store login or API key is required.

## Supported storefronts and honest limits

This Actor supports public Shopify Online Store catalog endpoints: /products.json and /collections/HANDLE/products.json. It follows HTTP redirects, including Public Rec redirects to the NOBULL collection. Headless custom sites (including Shopify Hydrogen/Oxygen, Next.js, Netlify and Vercel frontends without public catalog JSON) and parked domains are unsupported: they return one uncharged failed/not_shopify_storefront row. Shopify in the backend does not guarantee support. 403/429 responses get exactly one retry through Apify datacenter proxy; residential proxy is never used. Persistent blocks remain free failed rows. No login, private catalog, exact inventory quantity, reviews, barcode enrichment or currency conversion. Prices use the storefront's currency; the catalog endpoint does not reliably declare the currency.

Measured 2026-10-28: 22/25 (88%) in a conservative recheck excluding six confirmed unsupported domains; twenty new locally verified stores succeeded. Three unresolved blocked stores remained in the denominator. This is a sample, not a guarantee.

## Input

```json
{ "stores": ["ugmonk.com"], "maxProductsPerStore": 250, "collection": "" }
```

Supply 1–100 public store domains or URLs. Duplicate hosts (including www) are removed. Maximum products per store: 1–10,000. Optional collection handle limits the catalog; collection URLs are recognized too. Pages run sequentially per store with a 2-second pause; up to three stores are processed concurrently. A free-work guard may stop expensive failing stores.

## Output contract

Every key is always present. Missing text is an empty string, numbers are 0, arrays are empty, booleans are false. Each product is one charged row, regardless of variant count. variantIds, variantTitles, variantPrices, variantCompareAtPrices, variantAvailable, variantSkus and variantOption1/2/3 have matching positions. price is the lowest variant price; compareAtPrice and sku are the first variant's values. Product IDs are strings. descriptionHtml is the original product HTML. Other fields: inputIndex, input, status, subStatus, error, storeUrl, productId, handle, url, title, vendor, productType, tags, available, variantCount, imageUrls, createdAt, updatedAt, publishedAt and scrapedAt. If a later page fails, already saved products remain, followed by one free failure row.

| status | subStatus | Product event billed |
|---|---|---|
| ok | product | Yes, once per saved product |
| failed | not_shopify_storefront | No |
| failed | invalid_input, password_protected, no_products | No |
| failed | rate_limited, http_403, http_CODE, network_error | No |
| failed | free_work_limit, store_time_limit | No |
| failed | cost_limit_reached (your event charge cap) | No |

## Pricing

Prices per 1,000 saved products: FREE $0.80, BRONZE $0.70, SILVER $0.60, GOLD $0.50. Actor start: $0.00005 per GB, minimum one event. Failed/empty/unsupported rows have no product charge; the start event still applies. Downloads of existing results do not rerun the Actor. Standard platform charges are governed by the published monetization settings.

## Python

```python
import os
from apify_client import ApifyClient
client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("sumitr_mardy/shopify-store-products").call(
    run_input={"stores": ["ugmonk.com"], "maxProductsPerStore": 10})
for row in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(row)
```

## cURL

```bash
curl -X POST 'https://api.apify.com/v2/acts/sumitr_mardy~shopify-store-products/run-sync-get-dataset-items' \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"stores":["ugmonk.com"],"maxProductsPerStore":10}'
```


<!-- seo:start -->
## What can you do with Shopify data?

- Track competitor prices and discounts across Shopify stores
- Export a full product catalog with variants, SKUs and stock to CSV
- Find new products, vendors and tags in a niche

## How to scrape Shopify

1. Open the actor and click **Try for free** (an Apify account is free, no card needed).
2. Fill in **Shopify store URLs**.
3. Click **Start** and wait for the run to finish.
4. Download the results as JSON, CSV, Excel or HTML, or get them through the API, Zapier, Make, n8n or MCP.

## How much does it cost to scrape Shopify?

It costs **$0.80 per 1,000 products** on the free plan, less on paid Apify plans, and failed inputs cost nothing. Apify's free plan includes $5 of monthly credit, which covers about **6,250 products** every month.

## Is it legal to scrape Shopify?

This actor only reads publicly available data and does not log in. Scraping public data is generally lawful, but results can include personal data protected by GDPR, CCPA and similar laws, and each website has its own terms. Use the data for legitimate purposes and ask a lawyer if you are unsure.

## Related scrapers

- [Amazon Product Scraper](https://apify.com/sumitr_mardy/amazon-product-scraper)
- [Google Trends Scraper](https://apify.com/sumitr_mardy/google-trends-scraper)

<!-- seo:end -->

## Use it from AI agents (MCP)

Connect your MCP client to https://mcp.apify.com/?tools=sumitr_mardy/shopify-store-products and sign in using Apify OAuth. Clients without OAuth may send an Authorization: Bearer APIFY_TOKEN header.

```json
{"mcpServers":{"shopify":{"url":"https://mcp.apify.com/?tools=sumitr_mardy/shopify-store-products"}}}
```

For stdio clients:

```json
{"mcpServers":{"shopify":{"command":"npx","args":["-y","@apify/actors-mcp-server@latest","--tools","sumitr_mardy/shopify-store-products"],"env":{"APIFY_TOKEN":"YOUR_APIFY_TOKEN"}}}}
```

For clients using a token instead of OAuth:

```json
{"mcpServers":{"shopify":{"url":"https://mcp.apify.com/?tools=sumitr_mardy/shopify-store-products","headers":{"Authorization":"Bearer YOUR_APIFY_TOKEN"}}}}
```

Keep credentials in your client settings and never commit them. Start with maxProductsPerStore 5, inspect status/subStatus, and increase the limit only for supported storefronts. Do not treat failed rows as products.

[Apify Console](https://console.apify.com/actors/hrOzq1FqyuMyYJ8OS) · [API documentation](https://docs.apify.com/api/v2)


## Node.js

```js
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor("sumitr_mardy/shopify-store-products").call({
  "stores": [
    "ugmonk.com"
  ],
  "maxProductsPerStore": 5
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```
