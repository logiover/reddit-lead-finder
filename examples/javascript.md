# JavaScript / Node.js — Reddit Lead Finder

Call the [Reddit Lead Finder](https://apify.com/logiover/reddit-lead-finder) Actor from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client). These are **client-side** examples — the Actor runs on Apify, your code just triggers it and reads the leads.

## Install

```bash
npm install apify-client
```

## Run and read leads

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/reddit-lead-finder').call({
    keywords: ['looking for', 'alternative to', 'recommend'],
    subreddits: ['SaaS', 'Entrepreneur', 'smallbusiness'],
    intentFilter: 'Buying signals only',
    contentType: 'Both',
    maxResults: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

console.log(`Got ${items.length} leads`);
for (const lead of items) {
    console.log(`[${lead.intentLabel}] u/${lead.author} in r/${lead.subreddit} — "${lead.matchedKeyword}"`);
    console.log(`  ${lead.permalink}`);
}
```

## Filter to fresh, high-intent leads

```javascript
const run = await client.actor('logiover/reddit-lead-finder').call({
    keywords: ['fed up with', 'switching from', 'any recommendations for'],
    subreddits: ['marketing', 'sales', 'startups'],
    intentFilter: 'Buying signals only',
    afterDate: '2026-07-06',
    minScore: 2,
    maxResults: 2000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

// Push straight into your CRM
for (const lead of items) {
    await fetch('https://your-crm.example.com/api/leads', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            source: 'reddit',
            handle: lead.author,
            profileUrl: lead.authorProfileUrl,
            intent: lead.intentLabel,
            note: lead.text,
            link: lead.permalink,
        }),
    });
}
```

## Export to CSV

```javascript
import { writeFileSync } from 'node:fs';

const csv = await client.dataset(run.defaultDatasetId).downloadItems('csv');
writeFileSync('leads.csv', csv);
```

## CommonJS (require) variant

```javascript
const { ApifyClient } = require('apify-client');
const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
// ...same as above
```

## Notes

- Actor ID: `logiover/reddit-lead-finder`.
- Every input is optional; `.call({})` runs with defaults (1000+ leads).
- `listItems()` supports pagination via `{ offset, limit }` for very large datasets.
- Client docs: https://docs.apify.com/api/client/js/

▶️ **Actor:** https://apify.com/logiover/reddit-lead-finder
