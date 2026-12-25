# Google Search Scraper

## Switch from Apify's Google Search Scraper in 10 seconds

**From $0.12/1K Google Search results, all-in, $0 start, no login. 1.5x cheaper per result than the most used Google Search scraper on Apify.** Change one Actor ID, then check the differences below:

```diff
- run = client.actor("apify/google-search-scraper").call(run_input=run_input)
+ run = client.actor("deepmine/google-search-scraper").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/google-search-scraper -->
| Price per 1,000 results | This Actor | `apify/google-search-scraper` | Cheaper |
| --- | ---: | ---: | ---: |
| Free | **$0.18** | $0.45 | 2.5x |
| Starter | **$0.15** | $0.25 | 1.6x |
| Scale | **$0.13** | $0.195 | 1.5x |
| Business | **$0.12** | $0.18 | 1.5x |
| Start fee | **$0** | $0.00005 per GB of memory | |

USD per 1,000 results, Apify Store list prices checked December 24, 2026. Apify's Actor lists $2.50 per 1,000 result pages on Starter, so its column assumes 10 results a page. The headline is the smallest gap of the four plans, rounded down. Its add-ons are left out. You need an Apify account and token to run it.

**Input mapping:** `maxPagesPerQuery`, `countryCode`, `languageCode` and `mobileResults` keep their names. Send `queries` as a list instead of one block of text, `locationUule` as `uule`, and `quickDateRange` as `tbs`. You get one row per result instead of one object per page. Not offered: paid ads.

**Ready to import:** the [n8n workflow](n8n/workflow.json) and [MCP config](mcp/config.json) in this repo. More n8n, Make and MCP files are in [our templates](https://github.com/Preternix/apify-n8n-templates) and on [preternix.com](https://preternix.com/templates/). See also the [Actor's page](https://preternix.com/scrapers/google-search-scraper/) there.

Collect organic Google results and track search positions by country and language. These examples call the hosted [Apify Actor](https://apify.com/deepmine/google-search-scraper) and return its default dataset as JSON.

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

## Copy-paste quickstart

Each snippet runs [Google Search Scraper](https://apify.com/deepmine/google-search-scraper) by its permanent Actor ID, `uc5ZtP1Rj3ehlCb5K`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("uc5ZtP1Rj3ehlCb5K").call(  # Google Search Scraper
    run_input={
        "queries": ["project management software"],
        "maxPagesPerQuery": 1,
        "maxResults": 10,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.mts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('uc5ZtP1Rj3ehlCb5K').call( // Google Search Scraper
  {
    queries: ['project management software'],
    maxPagesPerQuery: 1,
    maxResults: 10,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/uc5ZtP1Rj3ehlCb5K/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries":["project management software"],"maxPagesPerQuery":1,"maxResults":10}'
```

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/uc5ZtP1Rj3ehlCb5K/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"queries\":[\"project management software\"],\"maxPagesPerQuery\":1,\"maxResults\":10}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "a5b611b1-6931-55de-9799-3a598113c470",
      "name": "Google Search Scraper",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/uc5ZtP1Rj3ehlCb5K/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"queries":["project management software"],"maxPagesPerQuery":1,"maxResults":10}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-google-search-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/google-search-scraper"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 24, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, the first 10 results for one query.
- [`uk-rank-tracking.json`](examples/presets/uk-rank-tracking.json): 2 pages of UK results for two queries.
- [`one-site-search.json`](examples/presets/one-site-search.json): results from a single domain.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/google-search-scraper` works too (`deepmine~google-search-scraper` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell from your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one command from the repository root. Each starts a separate, billable run.

| Client | Command |
| --- | --- |
| [Python 3.10+](examples/python/run.py) | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | `bash examples/curl/run.sh` |

Append `--dry-run` to preview the input without a token or network request. To use your own input, pass its JSON file path as an argument. For runs that take longer than five minutes, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the finished run’s dataset.

<details>
<summary>Call the API directly</summary>

Run from the repository root with `APIFY_TOKEN` set. Each snippet uses the same example input.

**Python**

```python
import json
import os
from pathlib import Path
from urllib.request import Request, urlopen

request = Request("https://api.apify.com/v2/acts/deepmine~google-search-scraper/run-sync-get-dataset-items",
                  data=Path("examples/input.json").read_bytes(),
                  headers={"Content-Type": "application/json"})
request.add_unredirected_header("Authorization", f"Bearer {os.environ['APIFY_TOKEN']}")
with urlopen(request, timeout=310) as response:
    print(json.load(response))
```

**JavaScript (Node.js)**

```javascript
import { readFile } from 'node:fs/promises';

const response = await fetch('https://api.apify.com/v2/acts/deepmine~google-search-scraper/run-sync-get-dataset-items', {
  method: 'POST',
  headers: { Authorization: `Bearer ${process.env.APIFY_TOKEN}`, 'Content-Type': 'application/json' },
  body: await readFile('examples/input.json'),
  redirect: 'error',
});
if (!response.ok) throw new Error(`Apify returned HTTP ${response.status}`);
console.log(await response.json());
```

Save the JavaScript as an `.mjs` file and run it with Node.js.

**curl (Bash)**

```bash
curl --disable --silent --show-error --fail --max-time 310 \
  --header 'Content-Type: application/json' --header @- \
  --data-binary @examples/input.json \
  'https://api.apify.com/v2/acts/deepmine~google-search-scraper/run-sync-get-dataset-items' <<< "Authorization: Bearer ${APIFY_TOKEN:?Set APIFY_TOKEN}"
```

</details>

## Example input

Return up to five results from page one of a US English search. See the [input form](https://apify.com/deepmine/google-search-scraper/input-schema) for more options.

```json
{
  "queries": [
    "project management software"
  ],
  "maxPagesPerQuery": 1,
  "maxResults": 5,
  "countryCode": "us",
  "languageCode": "en"
}
```

## Output fields

Selected fields from the hosted dataset definition. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `searchQuery` | Search phrase |
| `position` | Organic rank |
| `title` | Result title |
| `url` | Destination URL |
| `domain` | Result domain |
| `description` | Search snippet |
| `page` | Google results page number |

## Pricing

USD per 1,000 events, checked December 24, 2026. Your Apify plan sets the price. Check [current pricing](https://apify.com/deepmine/google-search-scraper/pricing) before running at scale.

| Event | Free | Starter | Scale | Business | Platinum | Diamond | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Search result | $0.18 | $0.15 | $0.13 | $0.12 | $0.12 | $0.12 | One Google search result in your dataset (with its real URL; related searches and AI Overview included). Charged once per result per query and locale; failed and empty searches are free. |

## MCP

Merge the `mcpServers` entry from [this config](mcp/config.json) into your Claude Desktop or Cursor configuration. Replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` and requires Node.js 22 or later.

```json
{
  "mcpServers": {
    "google-search-scraper": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/google-search-scraper",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Find five US English Google results for project management software. Return ranks, titles, and URLs.

## n8n

Import [workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to fetch the example dataset.

The companion examples use the [MIT License](LICENSE).
