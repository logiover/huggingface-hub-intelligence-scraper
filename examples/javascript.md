# JavaScript / Node.js — Hugging Face Hub Intelligence Scraper

Call the [Hugging Face Hub Intelligence Scraper](https://apify.com/logiover/huggingface-hub-intelligence-scraper) from JavaScript with the official [`apify-client`](https://www.npmjs.com/package/apify-client). This talks to the hosted Actor on Apify — no scraper code runs in your app.

## Install

```bash
npm install apify-client
```

## Run and read the dataset

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/huggingface-hub-intelligence-scraper').call({
  entityType: 'models',
  pipelineTag: 'text-generation',
  library: 'gguf',
  sort: 'downloads',
  maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

for (const m of items) {
  console.log(`${m.id} — ${m.downloads} downloads, ${m.likes} likes [${m.license ?? 'no license'}]`);
}
```

## Track a specific org's newest releases

```javascript
const run = await client.actor('logiover/huggingface-hub-intelligence-scraper').call({
  entityType: 'models',
  author: 'mistralai',
  sort: 'lastModified',
  fetchDetails: true,
  fetchReadme: true,
  maxResults: 200,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items.map((m) => `${m.id} @ ${m.lastModified}`));
```

## License-compliant shortlist

```javascript
const run = await client.actor('logiover/huggingface-hub-intelligence-scraper').call({
  entityType: 'models',
  pipelineTag: 'text-generation',
  maxResults: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
const permissive = items.filter((m) => ['apache-2.0', 'mit'].includes(m.license) && !m.gated);
console.log(`${permissive.length} permissively-licensed, ungated models`);
```

## Export to CSV

```javascript
import { writeFileSync } from 'node:fs';
const csv = await client.dataset(run.defaultDatasetId).downloadItems('csv');
writeFileSync('huggingface.csv', csv);
```

▶️ **Run it on Apify:** https://apify.com/logiover/huggingface-hub-intelligence-scraper
