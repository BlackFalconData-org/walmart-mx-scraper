# Walmart Mexico Grocery & Price Scraper

Extract structured data from [walmart.com.mx](https://walmart.com.mx) — products from Walmart Mexico (walmart.com.mx) by keyword, department or URL. Get each product's price and discount, unit price per kg or litre, and GTIN barcode with stock and seller. Track price changes between runs to catch every offer.

**[Walmart Mexico Grocery & Price Scraper on Apify →](https://apify.com/blackfalcondata/walmart-mx-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword. Filter by ↕️ review order, ↕️ sort by, description format, and more.

**Multiple input modes** — keyword search or browse categories or product reviews. Switch modes without re-scraping.

**Detail enrichment** — Fetch full descriptions, structured metadata for each product.

**Incremental mode** — Only get new or changed products since your last run. Content hash per product — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run duplicate detection across runs. Build audit trails of how products evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per ${NOUN} to control output size and cost.

**Result cap** — Stop after N products (up to 100.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every product returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured products from walmart.com.mx on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor products, track trends, and analyze market dynamics with structured, deduplicated data from walmart.com.mx.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired ${NOUNS}. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per product is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "leche",
  "maxResults": 100,
  "mode": "search",
  "sort": "best_match",
  "onlyOffers": false,
  "inStockOnly": false,
  "includeDetails": true,
  "descriptionMaxLength": 0,
  "compact": false,
  "descriptionFormat": "all",
  "excludeEmptyFields": false,
  "incrementalMode": false,
  "skipReposts": false,
  "emitUnchanged": false,
  "emitExpired": false,
  "notifyOnlyChanges": false,
  "notificationLimit": 5
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Product keywords, e.g. "leche". Use a JSON array for several, e.g. ["leche","café"]. Reviews mode also takes product ids, e.g. "00750105590142". |
| `maxResults` | integer | `100` | Maximum products in total (0 = everything). |
| `startUrls` | array | `[]` | Optional: paste category or search page URLs from the shop. Each URL becomes its own task; results are de-duplicated by product. |
| `mode` | enum | `"search"` | Keyword search = products matching your keywords. Browse categories = every product in the categories below. Product reviews = one row per customer review of the products your keywords, product URLs or product ids find. |
| `maxReviewsPerProduct` | integer | `100` | Reviews mode: reviews to collect from each product (0 = every review the shop lists). Max Results caps the reviews in total. |
| `reviewSort` | enum | `"newest"` | Reviews mode: which reviews come first. With a review limit set, the order decides which reviews you get. |
| `categories` | array | `[]` | Browse mode: category ids from the shop's category URLs, e.g. "120006" (Lácteos) or "120006_2430107" (Quesos). Leave empty to browse the food departments. |
| `sort` | enum | `"best_match"` | Order of the results. With Max Results set, the order decides which products you get. |
| `onlyOffers` | boolean | `false` | Drop products at their regular price. |
| `priceMin` | number | — | Lowest shelf price to keep, in Mexican pesos (MXN). |
| `priceMax` | number | — | Highest shelf price to keep, in Mexican pesos (MXN). |
| `inStockOnly` | boolean | `false` | Drop products the shop marks out of stock. |
| `includeDetails` | boolean | `true` | Fetch full product details. |
| `descriptionMaxLength` | integer | `0` | Truncate description to N chars. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `descriptionFormat` | enum | `"all"` | Pick a single description representation. `all` keeps every variant; `text` / `html` / `markdown` drop the others. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against previous run state. stateKey is optional — defaults to a value derived from search inputs (mode, categories, keywords and filters) so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip products whose content matches an expired product from a prior run (cross-run duplicate detection). |
| `emitUnchanged` | boolean | `false` | When incremental mode is on, also emit listings whose content has not changed since the last run. |
| `emitExpired` | boolean | `false` | When incremental mode is on, also emit listings that were seen before but are no longer found. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED products. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of products included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every product returns the same 75-field schema. Missing values are `null` — never omitted.

- `productId`
- `id`
- `usItemId`
- `gtin`
- `gtinRaw`
- `upc`
- `url`
- `portalUrl`
- `title`
- `brand`
- `image`
- `imageUrl`
- `images`
- `department`
- `categories`
- `category`
- `categoryPath`
- `categoryId`
- `productType`
- `description`
- `shortDescription`
- `descriptionHtml`
- `specifications`
- `ingredients`
- `price`
- `wasPrice`
- `regularPrice`
- `currency`
- `savingsAmount`
- `discountPercent`
- `isOnOffer`
- `isPriceReduced`
- `offerLabel`
- `installments`
- `badges`
- `unitPriceRaw`
- `salesUnit`
- `packSize`
- `packUnit`
- `packCount`
- `unitSize`
- `isWeighed`
- `unitPrice`
- `unitPriceUnit`
- `unitPricePerKg`
- `unitPricePerLiter`
- `unitPriceComputed`
- `unitPriceMismatch`
- `unitPriceBasis`
- `unitSystem`
- `availability`
- `inStock`
- `storeId`
- `postalCode`
- `city`
- `state`
- `fulfillment`
- `orderLimit`
- `seller`
- `sellerId`
- `sellerType`
- `rating`
- `reviewCount`
- `isSponsored`
- `rank`
- `page`
- `sourceQuery`
- `sourceUrl`
- `searchQuery`
- `contentHash`
- `detailFetched`
- `scrapedAt`
- `source`
- `offerChange`
- `changeType`

---

## Sample output

One object per product. Here is a real example from a production run:

```json
{
  "productId": "456219165349d41f00221ac39c538a9cc7632a5e2559c614469b788d56449c0a",
  "id": "00750649501422",
  "usItemId": "00750649501422",
  "gtin": "7506495014223",
  "gtinRaw": null,
  "upc": "00750649501422",
  "url": "https://www.walmart.com.mx/ip/leche-great-value-entera-1-l/00750649501422",
  "portalUrl": "https://www.walmart.com.mx/ip/leche-great-value-entera-1-l/00750649501422",
  "title": "Leche Great Value entera 1 l",
  "brand": "Great Value",
  "image": "https://i5-mx.walmartimages.com/asr/541cfa95-4ecf-459a-9c09-696290caa2fc.cb14d6c0f59b9018ff9f9bf38cc90099.jpeg",
  "imageUrl": "https://i5-mx.walmartimages.com/asr/541cfa95-4ecf-459a-9c09-696290caa2fc.cb14d6c0f59b9018ff9f9bf38cc90099.jpeg"
}
```

*Truncated — full records contain 75 fields. See Output fields for the complete schema.*

**[Try Walmart Mexico Grocery & Price Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/walmart-mx-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.001 |
| Product | $0.0027 |
| Review | $0.0018 |

See the [actor on Apify](https://apify.com/blackfalcondata/walmart-mx-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape walmart.com.mx?**
Use this actor on Apify to extract structured data from walmart.com.mx. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get walmart.com.mx data as JSON, CSV, or Excel?**
The actor writes each product to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape walmart.com.mx?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check walmart.com.mx's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for ${NOUNS} extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each product gets a content hash. On subsequent runs, only new or changed products are emitted — saving time, compute, and storage. Expired products can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Walmart Mexico Grocery & Price Scraper](https://apify.com/blackfalcondata/walmart-mx-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 12*
