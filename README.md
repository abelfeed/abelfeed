# Abelfeed - Lightweight Data APIs & MCP Servers

High-speed, zero-browser data APIs and **Model Context Protocol (MCP)** connectors for **crypto derivatives**, **US government procurement**, **affiliate marketplaces**, and **tech jobs**.

Every API runs on a native HTTP/TLS Python engine (128-256 MB RAM, no Playwright/Chromium overhead), delivering 40-75% lower cost than headless-browser scrapers with strict zero-PII compliance.

---

## Live APIs & MCP Catalog

| Domain | Apify Actor | Live Status | PyPI SDK / CLI | Official MCP Registry ID | Pricing (FREE -> GOLD / 1k) |
| --- | --- | --- | --- | --- | --- |
| Crypto Derivatives (Coinglass) | [coinglass-derivatives-fast-api](https://apify.com/abelfeed/coinglass-derivatives-fast-api) | [![Status](https://apify.com/actor-badge?actor=abelfeed/coinglass-derivatives-fast-api)](https://apify.com/abelfeed/coinglass-derivatives-fast-api) | `pip install abelfeed-coinglass` | `io.github.abelfeed/coinglass-derivatives` | `$3.50 -> $2.00` |
| US Gov RFPs (BidNet Direct) | [bidnetdirect-solicitations-fast-api](https://apify.com/abelfeed/bidnetdirect-solicitations-fast-api) | [![Status](https://apify.com/actor-badge?actor=abelfeed/bidnetdirect-solicitations-fast-api)](https://apify.com/abelfeed/bidnetdirect-solicitations-fast-api) | `pip install abelfeed-bidnetdirect` | `io.github.abelfeed/bidnetdirect-solicitations` | `$4.50 -> $2.60` |
| Affiliate Offers (ClickBank) | [clickbank-marketplace-fast-api](https://apify.com/abelfeed/clickbank-marketplace-fast-api) | [![Status](https://apify.com/actor-badge?actor=abelfeed/clickbank-marketplace-fast-api)](https://apify.com/abelfeed/clickbank-marketplace-fast-api) | `pip install abelfeed-clickbank` | `io.github.abelfeed/clickbank-marketplace` | `$1.90 -> $1.20` |
| US & Remote Tech Jobs (Jobright) | [jobright-jobs-fast-api](https://apify.com/abelfeed/jobright-jobs-fast-api) | [![Status](https://apify.com/actor-badge?actor=abelfeed/jobright-jobs-fast-api)](https://apify.com/abelfeed/jobright-jobs-fast-api) | `pip install abelfeed-jobright` | `io.github.abelfeed/jobright-jobs` | `$1.80 -> $1.10` |

---

## Connect All 4 Tools via MCP (Claude Desktop / Cursor / VS Code)

```json
{
  "mcpServers": {
    "abelfeed-coinglass": {
      "url": "https://mcp.apify.com/?tools=abelfeed/coinglass-derivatives-fast-api",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "abelfeed-bidnetdirect": {
      "url": "https://mcp.apify.com/?tools=abelfeed/bidnetdirect-solicitations-fast-api",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "abelfeed-clickbank": {
      "url": "https://mcp.apify.com/?tools=abelfeed/clickbank-marketplace-fast-api",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    },
    "abelfeed-jobright": {
      "url": "https://mcp.apify.com/?tools=abelfeed/jobright-jobs-fast-api",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

---

## Engineering Standards

- **Zero headless browser**: Native HTTP/TLS extraction under 128-256 MB RAM.
- **Pay-Per-Event all-inclusive**: Compute and proxy costs included; automatic volume discounts across FREE, BRONZE, SILVER, and GOLD tiers.
- **Automated monitoring**: Continuous health checks across live upstream endpoints and Apify Cloud runs.
- **Privacy by design**: Strictly public business, market, and government procurement data only (zero personal PII).

Explore all Actors on [apify.com/abelfeed](https://apify.com/abelfeed) and Python packages on [pypi.org/user/abelfeed](https://pypi.org/user/abelfeed/).
