# Python — Hugging Face Hub Intelligence Scraper

Call the [Hugging Face Hub Intelligence Scraper](https://apify.com/logiover/huggingface-hub-intelligence-scraper) from Python with the official [`apify-client`](https://pypi.org/project/apify-client/). This talks to the hosted Actor on Apify — no scraper code runs in your app.

## Install

```bash
pip install apify-client
```

## Run and iterate the dataset

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/huggingface-hub-intelligence-scraper").call(run_input={
    "entityType": "models",
    "pipelineTag": "text-generation",
    "library": "gguf",
    "sort": "downloads",
    "maxResults": 500,
})

for m in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(m["id"], "-", m.get("downloads"), "downloads,", m.get("likes"), "likes")
```

## Daily papers this month

```python
run = client.actor("logiover/huggingface-hub-intelligence-scraper").call(run_input={
    "entityType": "papers",
    "papersStartDate": "2026-06-06",
    "papersEndDate": "2026-07-06",
    "sort": "trendingScore",
    "maxResults": 0,
})

for p in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(p.get("title"), "-", p.get("paperUpvotes"), "upvotes")
```

## Analyze the model landscape with pandas

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/huggingface-hub-intelligence-scraper").call(run_input={
    "entityType": "models",
    "pipelineTag": "text-to-image",
    "maxResults": 2000,
})

df = pd.DataFrame(client.dataset(run["defaultDatasetId"]).iterate_items())
print(df["license"].value_counts().head(15))          # license distribution
print(df.groupby("author")["downloads"].sum().sort_values(ascending=False).head(10))
```

## Export to CSV

```python
with open("huggingface.csv", "wb") as f:
    f.write(client.dataset(run["defaultDatasetId"]).download_items(item_format="csv"))
```

▶️ **Run it on Apify:** https://apify.com/logiover/huggingface-hub-intelligence-scraper
