# API / curl — Reddit Lead Finder

Call the [Reddit Lead Finder](https://apify.com/logiover/reddit-lead-finder) Actor over the Apify REST API. These are **client-side** examples against the public Apify API — no scraping code runs on your side.

Get your API token from **[Apify Console → Settings → Integrations](https://console.apify.com/settings/integrations)** and replace `<YOUR_TOKEN>` below.

## Run and get leads in one call (run-sync)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~reddit-lead-finder/run-sync-get-dataset-items?token=<YOUR_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "keywords": ["looking for", "alternative to", "best tool for"],
    "subreddits": ["SaaS", "marketing", "Entrepreneur"],
    "intentFilter": "Buying signals only",
    "maxResults": 500
  }'
```

The response body is a JSON array of lead items. Pipe it into `jq`:

```bash
curl -s -X POST "https://api.apify.com/v2/acts/logiover~reddit-lead-finder/run-sync-get-dataset-items?token=<YOUR_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{ "subreddits": ["SaaS"], "intentFilter": "Buying signals only", "maxResults": 100 }' \
| jq '.[] | {author, subreddit, intentLabel, matchedKeyword, permalink}'
```

## Get results as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~reddit-lead-finder/run-sync-get-dataset-items?token=<YOUR_TOKEN>&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "subreddits": ["Entrepreneur", "smallbusiness"], "maxResults": 1000 }' \
  -o leads.csv
```

## Start an async run, then fetch items later

Start the run:

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~reddit-lead-finder/runs?token=<YOUR_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{ "subreddits": ["sales", "marketing"], "maxResults": 5000 }'
```

Note the `data.defaultDatasetId` from the response, then fetch items when the run finishes:

```bash
curl "https://api.apify.com/v2/datasets/<DATASET_ID>/items?token=<YOUR_TOKEN>&format=json"
```

## Notes

- Endpoint Actor ID uses a tilde: `logiover~reddit-lead-finder`.
- `run-sync-get-dataset-items` is best for smaller pulls; use the async run + dataset fetch for large jobs.
- Supported `format` values include `json`, `csv`, `xlsx`, `html`, `rss`, `jsonl`.
- Full API reference: https://docs.apify.com/api/v2

▶️ **Actor:** https://apify.com/logiover/reddit-lead-finder
