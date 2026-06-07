[Cadremploi Scraper](https://apify.com/blackfalcondata/cadremploi-scraper?fpr=data)

## What does Cadremploi Scraper do?

Cadremploi Scraper extracts structured job data from [cadremploi.fr](https://cadremploi.fr) — including salary data, contact details (email, apply URL), company metadata, and full descriptions. It supports keyword search, location filters, and controllable result limits, so you can run the same query consistently over time. The actor also offers detail enrichment (full descriptions, company profiles, and contact information) where the source provides them.

**New to Apify?** [Sign up free](https://console.apify.com/sign-up?fpr=1h3gvi) and use the included $5 monthly platform credit to test this actor.

## Key features

- **Incremental mode** — recurring runs emit and charge only for listings that are new or whose tracked content changed. First run builds the baseline state; subsequent runs emit only new or changed records.
- **Detail enrichment** — full descriptions, company profiles, and contact information where the source provides them.
- **Compact mode** — AI-agent and MCP-friendly payloads with core fields only.
- **Notifications** — push results to Telegram, Discord, or Slack after each run. Pair with incremental mode and `notifyOnlyChanges` to alert only on new or updated items.

## What data can you extract from cadremploi.fr?

Each result includes Core listing fields (`jobId`, `jobKey`, `title`, `location`, `salaryText`, `salaryMin`, `salaryMax`, and `salaryCurrency`, and more), detail fields when enrichment is enabled (`description`, `descriptionHtml`, `descriptionLength`, and `detailFetched`), contact and apply information (`applyUrl`, `contactEmail`, `contactName`, and `extractedEmails`), and company metadata (`company` and `companyUrl`). In standard mode, all fields are always present — unavailable data points are returned as `null`, never omitted. In compact mode, only core fields are returned.

Enable detail enrichment in the input to get richer fields such as full descriptions, company profiles, and contact information where the source provides them.

## Input

The main inputs are a search keyword, an optional location filter, and a result limit. Additional filters and options are available in the input schema.

Key parameters:

- **`query`** — Job search keywords. Use JSON array for multi-query.
- **`country`** — Which cadremploi.fr market to search. (default: `"FR"`)
- **`location`** — City, state, or region. Use JSON array for multi-location.
- **`startUrls`** — Direct search or job detail URLs.
- **`maxResults`** — Maximum total job listings to return (0 = unlimited). Runs use 1024 MB memory regardless of result count. (default: `25`)
- **`maxPages`** — Maximum SERP pages to scrape per search source. (default: `5`)
- **`includeDetails`** — Fetch each job's detail page for full description, salary data, and company info. (default: `true`)
- **`includeCompanyProfile`** — Fetch company overview pages for industry, headcount, and more. (default: `false`)
- **`descriptionMaxLength`** — Truncate description to this many characters. 0 = no truncation. (default: `0`)
- **`compact`** — Output only core fields (for AI-agent/MCP workflows). (default: `false`)
- **`incrementalMode`** — Compare against previous run state. Requires stateKey. (default: `false`)
- **`stateKey`** — Optional stable identifier for the tracked search universe. Leave empty to auto-derive a stable identifier from your search inputs — different keyword/location/filter combinations get isolated state automatically.
- ...and 14 more parameters

## Input examples

**Basic search** — Keyword-driven search with a result cap.

→ Full payload per result — all standard fields populated where the source provides them.

```
{
  "query": "software engineer",
  "maxResults": 50
}
```

**Incremental tracking** — Only emit jobs that changed since the previous run with this `stateKey`.

→ First run builds the baseline state. Subsequent runs emit only records that are new or whose tracked content changed. Set `emitUnchanged: true` to include unchanged records as well.

```
{
  "query": "software engineer",
  "maxResults": 200,
  "incrementalMode": true,
  "stateKey": "software-engineer-tracker"
}
```

**Compact output for AI agents** — Return only core fields for AI-agent and MCP workflows.

→ Small payload with the most important fields — ideal for piping into LLMs without token overhead.

```
{
  "query": "software engineer",
  "maxResults": 50,
  "compact": true
}
```

## Output

Each run produces a dataset of structured job records. Results can be downloaded as JSON, CSV, or Excel from the Dataset tab in Apify Console.

## Example job record

```
{
  "jobId": "eb0d3d54160b5eeef9e9056637b37125a1d42a368eac6445568aad51ca4351a3",
  "jobKey": "156523481627979752",
  "title": "Commercial H/F",
  "company": "SUBLICA",
  "companyUrl": null,
  "location": "Paris, Ile-de-France, 75000",
  "description": "<p>Dun contexte de croissance et de développement de sa Business Unit Vente Indirecte, FIPARC recrute un Commercial BtoB H/F.</p>\n<p> </p>\n<p>Poste et missions</p>\n<p><br />Rattaché au Directeur de la...",
  "descriptionHtml": "<p><p>Dun contexte de croissance et de développement de sa Business Unit Vente Indirecte, FIPARC recrute un Commercial BtoB H/F.</p><br><p> </p><br><p>Poste et missions</p><br><p><br />Rattaché au Dir...",
  "descriptionLength": 2268,
  "salaryText": "80000 - 100000 EUR",
  "salaryMin": 80000,
  "salaryMax": 100000,
  "salaryCurrency": "EUR",
  "salaryType": "YEAR",
  "employmentType": "FULL_TIME",
  "postedDate": "2026-03-22T23:00:00.000Z",
  "validThrough": "2026-04-19T22:00:00.000Z",
  "canonicalUrl": "https://cadremploi.fr/emploi/detail_offre?offreId=156523481627979752",
  "applyUrl": "https://cadremploi.fr/emploi/detail_offre?offreId=156523481627979752",
  "contactEmail": "apply+6a466df4-08c1-416e-b258-818a26e1eb8c@apply-cv.xtramile.io",
  "contactName": null,
  "sourceUrl": "https://www.cadremploi.fr/emploi/detail_offre?offreId=156523481627979752",
  "sourceCountry": "FR",
  "sourceDomain": "www.cadremploi.fr",
  "searchQuery": "commercial"
}
```

## Incremental fields

When `incremental: true`, each record also carries:

- `changeType` — one of `NEW`, `UPDATED`, `UNCHANGED`, `REAPPEARED`, `EXPIRED`. Default output covers `NEW` / `UPDATED` / `REAPPEARED`; set `emitUnchanged: true` or `emitExpired: true` to opt into the others.
- `firstSeenAt`, `lastSeenAt` — ISO-8601 timestamps tracking the listing across runs.
- `isRepost`, `repostOfId`, `repostDetectedAt` — populated when a new listing matches the tracked content of a previously expired one. Set `skipReposts: true` to drop detected reposts from the output.

## How to scrape cadremploi.fr

1. Go to [Cadremploi Scraper](https://apify.com/blackfalcondata/cadremploi-scraper?fpr=1h3gvi) in Apify Console.
2. Enter a search keyword and optional location filter.
3. Set `maxResults` to control how many results you need.
4. Enable `includeDetails` if you need full descriptions, contact info, or company data.
5. Click **Start** and wait for the run to finish.
6. Export the dataset as JSON, CSV, or Excel.

## Use cases

- Extract job data from cadremploi.fr for market research and competitive analysis.
- Track salary trends across regions and categories over time.
- Monitor new and changed listings on scheduled runs without processing the full dataset every time.
- Build outreach lists using contact details and apply URLs from listings.
- Research company hiring patterns, employer profiles, and industry distribution.
- Feed structured data into AI agents, MCP tools, and automated pipelines using compact mode.
- Export clean, structured data to dashboards, spreadsheets, or data warehouses.

## How much does it cost to scrape cadremploi.fr?

Cadremploi Scraper uses [pay-per-event](https://apify.com/pricing?fpr=1h3gvi) pricing. You pay a small fee when the run starts and then for each result that is actually produced.

- **Run start:** $0.00005 per run
- **Per result:** $0.0015 per job record

Example costs:

- 10 results: **$0.02**
- 100 results: **$0.15**
- 500 results: **$0.75**

### Example: recurring monitoring savings

These examples compare full re-scrapes with incremental runs at different churn rates. Churn is the share of listings that are new or whose tracked content changed since the previous run. Actual churn depends on your query breadth, source activity, and polling frequency — the scenarios below are examples, not predictions.

Example setup: 100 results per run, daily polling (30 runs/month). Event-pricing examples scale linearly with result count.

| Churn rate | Full re-scrape run cost | Incremental run cost | Savings vs full re-scrape | Monthly cost after baseline |
| --- | --- | --- | --- | --- |
| 5% — stable niche query | $0.15 | $0.00755 | $0.14 (95%) | $0.23 |
| 15% — moderate broad query | $0.15 | $0.02 | $0.13 (85%) | $0.68 |
| 30% — high-volume aggregator | $0.15 | $0.05 | $0.10 (70%) | $1.35 |

Full re-scrape monthly cost at daily polling: $4.50. First month with incremental costs $0.37 / $0.80 / $1.46 for the 5% / 15% / 30% scenarios because the first run builds baseline state at full cost before incremental savings apply.

 

## FAQ

### How many results can I get from cadremploi.fr?

The number of results depends on the search query and available listings on cadremploi.fr. Use the `maxResults` parameter to control how many results are returned per run.

### Does Cadremploi Scraper support recurring monitoring?

Yes. Enable incremental mode to only receive new or changed listings on subsequent runs. This is ideal for scheduled monitoring where you want to track changes over time without re-processing the full dataset.

### Can I integrate Cadremploi Scraper with other apps?

Yes. Cadremploi Scraper works with Apify's [integrations](https://apify.com/integrations?fpr=1h3gvi) to connect with tools like Zapier, Make, Google Sheets, Slack, and more. You can also use webhooks to trigger actions when a run completes.

### Can I use Cadremploi Scraper with the Apify API?

Yes. You can start runs, manage inputs, and retrieve results programmatically through the Apify API. Client libraries are available for JavaScript, Python, and other languages.

### Can I use Cadremploi Scraper through an MCP Server?

Yes. Apify provides an [MCP Server](https://apify.com/apify/actors-mcp-server?fpr=1h3gvi) that lets AI assistants and agents call this actor directly. Use compact mode and `descriptionMaxLength` to keep payloads manageable for LLM context windows.

### Is it legal to scrape cadremploi.fr?

This actor extracts publicly available data from cadremploi.fr. Web scraping of public information is generally considered legal, but you should always review the target site's terms of service and ensure your use case complies with applicable laws and regulations, including GDPR where relevant.

### Your feedback

If you have questions, need a feature, or found a bug, please [open an issue](https://apify.com/blackfalcondata/cadremploi-scraper/issues?fpr=1h3gvi) on the actor's page in Apify Console. Your feedback helps us improve.

## You might also like

- [Actiris Brussels Job Scraper](https://apify.com/blackfalcondata/actiris-scraper?fpr=1h3gvi) — Scrape all active job listings from actiris.brussels — official Brussels public employment service..
- [Adzuna Job Scraper — Global Jobs with Salary & Coordinates](https://apify.com/blackfalcondata/adzuna-scraper?fpr=1h3gvi) — Scrape adzuna.com job listings across 19 country markets with structured salary data.
- [APEC.fr Scraper - French Executive Jobs](https://apify.com/blackfalcondata/apec-scraper?fpr=1h3gvi) — Scrape apec.fr - French executive job listings with salary ranges, company, location, skills,.
- [Arbeitsagentur Jobs Feed — German Federal Employment Agency](https://apify.com/blackfalcondata/arbeitsagentur-jobs-feed?fpr=1h3gvi) — Extract job listings from arbeitsagentur.de — Germany's official public employment portal with 1M+.
- [Arbeitsagentur Scraper - German Jobs](https://apify.com/blackfalcondata/arbeitsagentur-scraper?fpr=1h3gvi) — Scrape arbeitsagentur.de - Germany’s official employment portal with 1M+ listings. Contact data,.
- [Arbetsformedlingen Job Scraper](https://apify.com/blackfalcondata/arbetsformedlingen-scraper?fpr=1h3gvi) — Scrape arbetsformedlingen.se (Platsbanken) — Sweden's official employment portal. Returns 84.
- [AutoScout24 Scraper](https://apify.com/blackfalcondata/autoscout24-scraper?fpr=1h3gvi) — Scrape autoscout24.com - Europe's largest used car marketplace with 770K+ listings. Structured.
- [Bayt.com Scraper - Jobs from the Middle East](https://apify.com/blackfalcondata/bayt-scraper?fpr=1h3gvi) — Scrape bayt.com - the leading Middle East job board. Salary data, experience requirements.

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open this actor and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).