# Official Company Registries (Apify)

Product page: https://xsi-hq.github.io/paid-apify-catalog/official-company-registries/

GitHub Action that runs the public Apify Actor [xsi/official-company-registries](https://apify.com/xsi/official-company-registries) and writes the dataset rows to results.json. When the Actor returns a markdown field, those texts are also written to companies.md.

The Actor is paid per event on Apify and is billed to the Apify account whose token you provide. No Base USDC wallet is needed.

## Usage

~~~yaml
name: Run Official Company Registries
on:
  workflow_dispatch:

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: result
        uses: xsi-hq/official-company-registries-action@v1
        with:
          apify-token: ${{ secrets.APIFY_TOKEN }}
          queries: |
            130025265
          max-charge-usd: '0.50'
      - uses: actions/upload-artifact@v4
        with:
          name: company-registries
          path: company-registries
~~~

Store your Apify API token as a repository secret named APIFY_TOKEN (Settings, Secrets and variables, Actions). You can create a free Apify account and copy the token from Apify Console, Settings, API & Integrations.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| apify-token | yes |  | Apify API token of the account that runs and pays for the Actor (pay per event on Apify). |
| queries | yes |  | Identifiers or name searches, one per line. Examples: 130025265, siren:130025265, or name:US:Apple Inc. |
| output-dir | no | company-registries | Directory where results.json and companies.md are written. |
| enrich-lei | no | true | If true, attach a LEI when exactly one GLEIF match exists. Schema default is true. |
| max-companies | no | 100 | Upper limit of company records processed, from 1 to 5000. |
| max-results-per-search | no | 5 | Companies returned for one name search, from 1 to 25. |
| max-charge-usd | no | 1 | Maximum amount in USD the Actor run may charge to the Apify account, at least 0.01. Sent as maxTotalChargeUsd. |
| timeout-seconds | no | 600 | Maximum time to wait for the Actor run, from 30 to 3600 seconds. |

## Outputs

| Output | Description |
|---|---|
| row-count | Number of dataset rows written to results.json. |
| error-count | Number of dataset rows that carry an error. |
| results-json | Path of results.json. |
| output-dir | Directory containing the result files. |
| markdown-file | Path of the Markdown file built from returned markdown fields. |

## Price

Pricing is set by the Actor on Apify and can change: see the [pricing page](https://apify.com/xsi/official-company-registries/pricing). On the FREE plan, read from the public Apify API on 2026-12-25, one returned company record costs $0.0035. max-charge-usd caps what one run can charge.

## Links

- Actor on the Apify Store: https://apify.com/xsi/official-company-registries
- Apify MCP tool for AI agents: https://mcp.apify.com?tools=xsi/official-company-registries
- XSI-Ai: https://xsi-ai.com

## n8n workflow

Importable n8n workflow: [n8n/official-company-registries-n8n.json](n8n/official-company-registries-n8n.json). It calls the public paid Apify Actor [xsi/official-company-registries](https://apify.com/xsi/official-company-registries) at `https://api.apify.com/v2/acts/xsi~official-company-registries/run-sync-get-dataset-items` with a `maxTotalChargeUsd` cap. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required. This file is not an n8n library listing.

## Make blueprint

Importable Make blueprint: [make/official-company-registries-make.json](make/official-company-registries-make.json). In the Make Scenario Builder, open the three dots menu, choose Import blueprint, and select this file. It uses the Make HTTP module to call the public paid Apify Actor [xsi/official-company-registries](https://apify.com/xsi/official-company-registries) at `https://api.apify.com/v2/acts/xsi~official-company-registries/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## Activepieces flow

Importable Activepieces flow: [activepieces/official-company-registries-activepieces.json](activepieces/official-company-registries-activepieces.json). In Activepieces, open Automations, choose Import Flow, and select this file. It uses the Activepieces HTTP piece to POST to the public paid Apify Actor [xsi/official-company-registries](https://apify.com/xsi/official-company-registries) at `https://api.apify.com/v2/acts/xsi~official-company-registries/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## License

MIT
