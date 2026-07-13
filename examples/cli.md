# Apify CLI — Reddit Lead Finder

Run the [Reddit Lead Finder](https://apify.com/logiover/reddit-lead-finder) Actor from your terminal with the Apify CLI. These are **client-side** usage examples — you call the hosted Actor, you don't run any scraping code locally.

## Install & log in (once)

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/settings/integrations
```

## Run with defaults (1000+ buying-intent leads)

```bash
apify call logiover/reddit-lead-finder
```

## Target your own niche

```bash
apify call logiover/reddit-lead-finder --input='{
  "keywords": ["looking for", "alternative to", "recommend", "best CRM for"],
  "subreddits": ["SaaS", "Entrepreneur", "smallbusiness", "marketing"],
  "intentFilter": "Buying signals only",
  "contentType": "Both",
  "maxResults": 2000
}'
```

## Only fresh leads (last 7 days)

```bash
apify call logiover/reddit-lead-finder --input='{
  "keywords": ["fed up with", "switching from", "any recommendations"],
  "subreddits": ["sales", "marketing", "startups"],
  "afterDate": "2026-07-06",
  "intentFilter": "Buying signals only",
  "maxResults": 1000
}'
```

## Read the input from a file

```bash
# input.json holds your keywords/subreddits
apify call logiover/reddit-lead-finder --input="$(cat input.json)"
```

## Download the dataset after a run

```bash
# CSV
apify datasets get-items <DATASET_ID> --format=csv > leads.csv

# JSON
apify datasets get-items <DATASET_ID> --format=json > leads.json
```

The `<DATASET_ID>` is printed at the end of the run (the run's default dataset).

## Tips

- Every input is optional — start empty, then narrow.
- Set `intentFilter` to `Buying signals only` for the hottest leads.
- Raise `maxResults` (up to 100000) to pull thousands at once.
- Schedule recurring runs from the Console → **Schedules** to keep a fresh pipeline.

▶️ **Actor:** https://apify.com/logiover/reddit-lead-finder
