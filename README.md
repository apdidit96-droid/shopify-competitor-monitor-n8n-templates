# Shopify Competitor Monitor — Free n8n Workflow Templates

[![Apify Actor](https://img.shields.io/badge/Apify%20Store-Shopify%20Competitor%20Monitor-00C281?style=flat-square)](https://apify.com/jocose_atelier/shopify-competitor-monitor)
[![n8n Compatible](https://img.shields.io/badge/n8n-Official%20Built--in%20Nodes-EA4B71?style=flat-square)](https://n8n.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)

**Ready-to-import n8n workflow templates** to monitor competitor Shopify stores on autopilot and get alerted **only when something changes** — price drops, new launches, removed SKUs, restocks, out-of-stock events, and Top N best-seller rank jumps.

Powered by the stateful, 100% HTTP-first [**Shopify Competitor Change & Best-Seller Monitor**](https://apify.com/jocose_atelier/shopify-competitor-monitor) Apify Actor (`jocose_atelier~shopify-competitor-monitor`).

> **Zero community nodes required** — both workflows use official built-in n8n nodes (`Schedule Trigger`, `Set`, `HTTP Request`, `IF`, `Code`, `Slack`, `Telegram`, `Google Sheets`, `Send Email`).

---

## Included Templates

| # | Workflow Template | Destination | Best For |
| :-: | :--- | :--- | :--- |
| **1** | [`1-shopify-price-drop-new-launch-slack-telegram.json`](./workflows/1-shopify-price-drop-new-launch-slack-telegram.json) | **Slack** & **Telegram** | Instant alerts on `PRICE_DROP`, `PRICE_INCREASE`, `NEW_PRODUCT`, `REMOVED_PRODUCT`, `RESTOCKED`, `OUT_OF_STOCK` |
| **2** | [`2-shopify-bestseller-spike-sheets-email.json`](./workflows/2-shopify-bestseller-spike-sheets-email.json) | **Google Sheets** + **HTML Email Digest** | Tracking `BEST_SELLER_NEW_ENTRY` & `BEST_SELLER_RANK_JUMP` (`>= 3` spots) + daily store KPI history |

---

## Why Stateful Diff Monitoring?

- **Signal over noise:** Snapshots persist in a named Apify Key-Value Store (`stateStoreName`). You only receive actionable `CHANGE_EVENT` records — no re-processing 2,000 unchanged products every day.
- **Anti-spam variant aggregation:** A 20% sale across 12 shoe sizes triggers **1 clean `PRICE_DROP` alert** (`affectedVariantsCount: 12`), not 12 duplicate Slack messages.
- **Real best-seller order:** Parses `/collections/all?sort_by=best-selling` HTML DOM order first (many Shopify stores ignore `sort_by=best-selling` on JSON endpoints and return alphabetical order!), with automatic JSON fallback for client-rendered themes.
- **Ultra-fast HTTP-first:** Zero Playwright/Puppeteer/Chrome (`< 2s` cold start, `~1.5s/store`).
- **Transparent Pay-Per-Event pricing:** `$0.02` per valid store monitored (`$20 / 1,000`) + `$0.0025` per change event emitted (`$2.50 / 1,000`). **Strict $0 charge** for password-protected, 404, or non-Shopify URLs, plus built-in `maxTotalChargeUsd` spending cap.

---

## Quick Start (3 Minutes)

1. Get your **Apify Personal API Token** from [Apify Console → Settings → Integrations](https://console.apify.com/settings/integrations) *(free tier works great to start)*.
2. Download one of the JSON files from [`./workflows/`](./workflows/).
3. In **n8n**, click **Workflows → Add Workflow → `⋮` → Import from File**.
4. Open the **`1. Monitor Settings`** (or **`1. Tracker Settings`**) node to customize:
   - `storeUrls` — your competitor Shopify domains (e.g. `["allbirds.com", "gymshark.com", "colourpop.com"]`)
   - `stateStoreName` — persistent Key-Value Store name (keep the same name across runs!)
   - `priceChangeThresholdPct` — minimum `%` change to filter rounding noise
   - `maxTotalChargeUsd` — hard spending cap per run
   - Destination channel / chat ID / Sheet ID / email address
5. Open **`2. Run Apify Shopify Monitor`** and attach an **HTTP Bearer Auth** credential with your Apify API Token.
6. Connect your **Slack / Telegram / Google Sheets / SMTP** credentials.
7. Run **once manually** to capture your initial **baseline snapshot** (`BASELINE_CREATED`), then toggle the workflow **Active**!

---

## Google Sheet Headers (for Template #2)

Create a Google Sheet with **two tabs** before running Template #2:

- **Tab 1 — `BestSellerSpikes`**
  ```text
  detectedAt | storeDomain | eventType | title | handle | oldRank | newRank | rankDelta | price | currency | productUrl | summary
  ```
- **Tab 2 — `StoreKPIs`**
  ```text
  checkedAt | storeDomain | status | totalProducts | inStockProducts | discountedPct | avgPrice | currency | bestSellerMethod | changesDetected | top1BestSeller
  ```

---

## Example Alert Output (JSON)

```json
{
  "recordType": "CHANGE_EVENT",
  "eventType": "PRICE_DROP",
  "detectedAt": "2026-12-07T03:18:41.374Z",
  "storeDomain": "allbirds.com",
  "currency": "USD",
  "title": "Men's Wool Cruiser Waterproof - Natural Black",
  "oldPrice": 140,
  "newPrice": 112,
  "changeAmount": -28,
  "changePct": -20,
  "affectedVariantsCount": 8,
  "productUrl": "https://allbirds.com/products/mens-wool-cruiser-waterproof-natural-black-natural-white",
  "summary": "Price dropped 20% on \"Men's Wool Cruiser Waterproof - Natural Black\" (USD 140.00 -> USD 112.00)"
}
```

---

## Links & Support

- **Apify Store Actor:** https://apify.com/jocose_atelier/shopify-competitor-monitor
- **Feature requests / bug reports:** Open an issue in this repository or on the Actor's Apify Issues tab.
- **License:** MIT (for the n8n workflow templates in this repository).
