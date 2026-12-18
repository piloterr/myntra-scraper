<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Myntra Scraper API by Piloterr – scrape Myntra data as JSON" width="100%"></a>
</p>

# Myntra Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Myntra Scraper API** lets you extract public data from Myntra as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Myntra Product API** — Read one Myntra product, including selling price, MRP, and the printed discount label.
- **Myntra Search API** — List Myntra products for a keyword or a search URL, with price and the printed discount label.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Myntra Product API](#myntra-product-api) | `/v2/myntra/product` | 200 | Read one Myntra product, including selling price, MRP, and the printed discount label. |
| [Myntra Search API](#myntra-search-api) | `/v2/myntra/search` | 200 | List Myntra products for a keyword or a search URL, with price and the printed discount label. |

## Table of contents

- [How it works](#how-it-works)
- [Myntra Product API](#myntra-product-api)
- [Myntra Search API](#myntra-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Myntra Product API

Read one Myntra product, including selling price, MRP, and the printed discount label.

`GET | POST https://api.piloterr.com/v2/myntra/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Myntra product URL ending in /buy. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/myntra/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.myntra.com/casual-shoes/hrx+by+hrithik+roshan/hrx-by-hrithik-roshan-unisex-back-to-school-shoes/29553912/buy",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MyntraProduct = {
  id?: string;
  mrp?: number;
  url?: string;
  name?: string;
  brand?: string;
  image?: string;
  price?: number;
  colour?: string;
  gender?: string;
  rating?: number;
  category?: string;
  mrp_display?: string;
  seller_name?: string;
  out_of_stock?: boolean;
  rating_count?: number;
  price_display?: string;
  discount_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.myntra.com/casual-shoes/hrx+by+hrithik+roshan/hrx-by-hrithik-roshan-unisex-back-to-school-shoes/29553912/buy",
});

const response = await fetch(`https://api.piloterr.com/v2/myntra/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MyntraProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/myntra/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.myntra.com/casual-shoes/hrx+by+hrithik+roshan/hrx-by-hrithik-roshan-unisex-back-to-school-shoes/29553912/buy"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "29553912",
  "mrp": 3699,
  "url": "https://www.myntra.com/casual-shoes/hrx+by+hrithik+roshan/hrx-by-hrithik-roshan-unisex-back-to-school-shoes/29553912/buy",
  "name": "HRX by Hrithik Roshan Unisex Back To School Shoes",
  "brand": "HRX by Hrithik Roshan",
  "image": "https://assets.myntassets.com/assets/images/2026/JULY/17/MiJtMRfx_77fd9b2f02e044ba8b838db95dab7574.jpg",
  "price": 897,
  "colour": "Black",
  "gender": "Unisex",
  "rating": 4.3,
  "category": "Casual Shoes",
  "mrp_display": "₹3,699",
  "seller_name": "example",
  "out_of_stock": false,
  "rating_count": 3926,
  "price_display": "₹897",
  "discount_display": "(76% OFF)"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string |  |
| `mrp` | integer |  |
| `url` | string |  |
| `name` | string |  |
| `brand` | string |  |
| `image` | string |  |
| `price` | integer |  |
| `colour` | string |  |
| `gender` | string |  |
| `rating` | number |  |
| `category` | string |  |
| `mrp_display` | string |  |
| `seller_name` | string |  |
| `out_of_stock` | boolean |  |
| `rating_count` | integer |  |
| `price_display` | string |  |
| `discount_display` | string |  |

## Myntra Search API

List Myntra products for a keyword or a search URL, with price and the printed discount label.

`GET | POST https://api.piloterr.com/v2/myntra/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or a Myntra search URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/myntra/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "shoes",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MyntraSearch = {
  results?: {
    id?: string;
    mrp?: number;
    url?: string;
    name?: string;
    brand?: string;
    image?: string;
    price?: number;
    colour?: string;
    gender?: string;
    rating?: number;
    category?: string;
    mrp_display?: string;
    rating_count?: number;
    price_display?: string;
    discount_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "shoes",
});

const response = await fetch(`https://api.piloterr.com/v2/myntra/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MyntraSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/myntra/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "shoes"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "29553912",
      "mrp": 3699,
      "url": "https://www.myntra.com/casual-shoes/hrx+by+hrithik+roshan/hrx-by-hrithik-roshan-unisex-back-to-school-shoes/29553912/buy",
      "name": "HRX by Hrithik Roshan Unisex Back To School Shoes",
      "brand": "HRX by Hrithik Roshan",
      "image": "https://assets.myntassets.com/assets/images/2026/JULY/17/MiJtMRfx_77fd9b2f02e044ba8b838db95dab7574.jpg",
      "price": 897,
      "colour": "Black",
      "gender": "Unisex",
      "rating": 4.3,
      "category": "Casual Shoes",
      "mrp_display": "₹3,699",
      "rating_count": 3926,
      "price_display": "₹897",
      "discount_display": "(76% OFF)"
    }
  ],
  "pagination": {
    "next": "https://www.myntra.com/shoes?p=2",
    "page": 1,
    "per_page": 32,
    "total_pages": 8824,
    "total_results": 282340
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | string |  |
| `results[].mrp` | integer |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].brand` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].colour` | string |  |
| `results[].gender` | string |  |
| `results[].rating` | number |  |
| `results[].category` | string |  |
| `results[].mrp_display` | string |  |
| `results[].rating_count` | integer |  |
| `results[].price_display` | string |  |
| `results[].discount_display` | string |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Myntra plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Myntra?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/myntra/product` **200**, `/v2/myntra/search` **200**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Myntra API return?

Each endpoint returns structured JSON: **Myntra Product** — `id`, `mrp`, `url`, `name`, `brand`, `image`; **Myntra Search** — `results[]`, `results[].id`, `results[].mrp`, `results[].url`, `results[].name`, `results[].brand`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Myntra is a trademark of its respective owner. This repository is not affiliated with or endorsed by Myntra. Examples are released under the MIT license.</sub>
