# Apify CLI — Hugging Face Hub Intelligence Scraper

Run the [Hugging Face Hub Intelligence Scraper](https://apify.com/logiover/huggingface-hub-intelligence-scraper) from your terminal with the Apify CLI. These commands **call the hosted Actor** on Apify — no scraper code runs locally.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your Apify API token when prompted
```

## Run with an input file

Create `input.json`:

```json
{
  "entityType": "models",
  "pipelineTag": "text-generation",
  "library": "gguf",
  "sort": "downloads",
  "maxResults": 500
}
```

Then:

```bash
apify call logiover/huggingface-hub-intelligence-scraper --input-file=input.json
```

## More example inputs

**Track one org's latest releases with model cards**

```json
{
  "entityType": "models",
  "author": "mistralai",
  "sort": "lastModified",
  "fetchDetails": true,
  "fetchReadme": true,
  "maxResults": 200
}
```

**Daily research papers this month**

```json
{
  "entityType": "papers",
  "papersStartDate": "2026-06-06",
  "papersEndDate": "2026-07-06",
  "sort": "trendingScore",
  "maxResults": 0
}
```

**Popular datasets by language**

```json
{
  "entityType": "datasets",
  "language": "en",
  "sort": "likes",
  "minLikes": 10,
  "maxResults": 300
}
```

## Fetch the results

```bash
curl "https://api.apify.com/v2/datasets/YOUR_DATASET_ID/items?format=csv" -o huggingface.csv
```

▶️ **Run it on Apify:** https://apify.com/logiover/huggingface-hub-intelligence-scraper
