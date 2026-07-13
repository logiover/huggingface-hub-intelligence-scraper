# API / curl — Hugging Face Hub Intelligence Scraper

Call the [Hugging Face Hub Intelligence Scraper](https://apify.com/logiover/huggingface-hub-intelligence-scraper) over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with your token from **Apify Console → Settings → Integrations**.

## Run synchronously and get the dataset items

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~huggingface-hub-intelligence-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "entityType": "models",
    "pipelineTag": "text-generation",
    "library": "gguf",
    "sort": "downloads",
    "maxResults": 500
  }'
```

## Get results as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~huggingface-hub-intelligence-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "entityType": "datasets", "language": "en", "sort": "likes", "maxResults": 300 }' \
  -o huggingface.csv
```

## Start a run asynchronously (full-catalog crawl)

```bash
# 1) Start the run
curl -X POST "https://api.apify.com/v2/acts/logiover~huggingface-hub-intelligence-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "entityType": "models", "pipelineTag": "text-to-image", "maxResults": 0 }'
# → returns { "data": { "id": "RUN_ID", "defaultDatasetId": "DATASET_ID", ... } }

# 2) Poll run status
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"

# 3) Fetch dataset items when finished
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?format=json&clean=true" -o huggingface.json
```

## Notes

- Use the tilde form `logiover~huggingface-hub-intelligence-scraper` in API paths.
- `format` can be `json`, `csv`, `xlsx` or `xml`.
- Set `maxResults: 0` to auto-paginate the entire matching catalog.
- Enable `fetchDetails` + `fetchReadme` to include raw model/dataset cards.

▶️ **Run it on Apify:** https://apify.com/logiover/huggingface-hub-intelligence-scraper
