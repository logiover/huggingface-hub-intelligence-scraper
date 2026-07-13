# Hugging Face Hub Intelligence Scraper — Models, Datasets, Spaces & Daily Papers (No Token)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/huggingface-hub-intelligence-scraper)
![No token](https://img.shields.io/badge/No%20token-required-2ea44f)
![No login](https://img.shields.io/badge/No%20login-required-2ea44f)
![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)
![Category](https://img.shields.io/badge/Category-AI%20Intelligence-8B5CF6)
![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)

> **📄 Documentation & usage guide.** This repository documents how to run the **Hugging Face Hub Intelligence Scraper** on the Apify platform. There is **no scraper source code here** — the Actor itself runs on Apify.

### ▶️ [Run the Hugging Face Hub Intelligence Scraper on Apify »](https://apify.com/logiover/huggingface-hub-intelligence-scraper)

---

Scrape and export **AI models, datasets, spaces, daily research papers and collections** from the **Hugging Face Hub** — the world's largest open-AI repository — as clean, structured, export-ready data. This **Hugging Face scraper** enumerates any of the five entity types, filters by **task, library, language, license, author and tags**, sorts by **downloads, likes, trending, recently updated or recently created**, and returns flat rows with **downloads, likes, trending score, license, tags, timestamps, file count** and optional **full model / dataset cards (READMEs)**.

Everything runs anonymously — **no token, no login, no proxy setup required**, just an Apify account. Set `maxResults` to `0` and the Actor auto-paginates the entire matching catalog; add filters to keep runs fast and focused. Export thousands of records per run to JSON, CSV or Excel.

## 📦 What you get (output fields)

One row per model / dataset / space / paper / collection:

| Field | Description |
|---|---|
| `entityType` | model, dataset, space, paper or collection |
| `id` / `name` | Full Hub identifier (e.g. `meta-llama/Llama-3-8B`) and short name |
| `author` | Owning user or organization |
| `title` / `description` | Human title and short description / paper summary |
| `downloads` | Reported download count (last 30 days for models/datasets) |
| `likes` | Community like / upvote count |
| `trendingScore` | Hugging Face trending-algorithm score |
| `pipelineTag` | Primary task / pipeline tag (models) |
| `libraryName` | Framework / library (transformers, diffusers, GGUF, MLX, ONNX…) |
| `tags` | Full tag list from the Hub |
| `languages` | Language tags extracted from tags / card data |
| `license` | License identifier (e.g. `apache-2.0`) |
| `gated` / `private` | Access flags |
| `lastModified` / `createdAt` | ISO 8601 timestamps |
| `fileCount` | Number of files in the repo |
| `url` | Canonical Hub URL |
| `paperUpvotes` | Upvotes for daily-paper entities |

> With **Fetch Full Details** and **Fetch README** enabled, each record is enriched with the raw model/dataset card (README.md), sibling file list, model-card data, license, gated status and citation.

## 💡 Use cases

- **AI / ML model tracking** — monitor new and trending models for a task or library (e.g. all `text-generation` GGUF models) over time.
- **Competitive AI intelligence** — watch a specific org's releases (`mistralai`, `meta-llama`, `stabilityai`) by downloads and likes.
- **Dataset discovery** — enumerate training/evaluation datasets by language, task or license for sourcing.
- **RAG / fine-tuning corpora** — pull model and dataset cards (READMEs) at scale to index the Hub.
- **Research & VC scouting** — track the daily-papers feed and rising models to spot emerging AI trends early.
- **License auditing** — filter by `license` to build a compliant shortlist of models for commercial use.
- **Model-search tooling** — power a discovery or leaderboard feature with a bulk, always-fresh metadata feed.

## 🚀 Quick start

Four ways to run the Hugging Face Hub Intelligence Scraper. All of them call the hosted Actor on Apify — you never run any scraper code locally.

### 1. Apify Console (no code)

1. Open the [**Hugging Face Hub Intelligence Scraper**](https://apify.com/logiover/huggingface-hub-intelligence-scraper) on Apify.
2. Click **Try for free**. Choose an **Entity Type** (models, datasets, spaces, daily papers, collections).
3. Add filters (search, author, task, library, language) and a `sort`, then click **Start**.
4. Open the **Output** tab and export to JSON, CSV, Excel or XML.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/huggingface-hub-intelligence-scraper --input-file=input.json
```

### 3. API / curl (run synchronously and get the dataset)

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

### 4. Apify client (JavaScript & Python)

**JavaScript** ([`apify-client`](https://www.npmjs.com/package/apify-client)):

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/huggingface-hub-intelligence-scraper').call({
  entityType: 'models',
  author: 'mistralai',
  sort: 'lastModified',
  fetchDetails: true,
  fetchReadme: true,
  maxResults: 200,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**Python** ([`apify-client`](https://pypi.org/project/apify-client/)):

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/huggingface-hub-intelligence-scraper").call(run_input={
    "entityType": "papers",
    "papersStartDate": "2026-06-06",
    "papersEndDate": "2026-07-06",
    "sort": "trendingScore",
    "maxResults": 0,
})

for paper in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(paper.get("title"), "-", paper.get("paperUpvotes"))
```

## ⚙️ Input

Pick an `entityType` and add whichever filters you need — everything else is optional. `entityType`, `pipelineTag`, `library`, `language`, `sort` and `sortDirection` are **dropdown selects** in the Console.

| Field | Type | Description |
|---|---|---|
| `entityType` | string (select) | `models`, `datasets`, `spaces`, `papers` or `collections`. Default `models`. |
| `search` | string | Free-text search over name + description (e.g. `llama`, `whisper`, `mistral`). |
| `author` | string | Restrict to a single author/org (e.g. `mistralai`, `meta-llama`, `stabilityai`). |
| `pipelineTag` | string (select) | Filter models by task, e.g. `text-generation`, `automatic-speech-recognition`, `text-to-image`. |
| `library` | string (select) | Filter by library, e.g. `transformers`, `diffusers`, `gguf`, `mlx`, `onnx`, `safetensors`. |
| `language` | string (select) | Filter models/datasets by language tag (`en`, `fr`, `de`, `zh`, `tr`… or `multilingual`). |
| `tags` | array | Restrict to items whose tag list contains all of these, e.g. `["license:apache-2.0","llama"]`. |
| `sort` | string (select) | `downloads`, `likes`, `lastModified`, `createdAt` or `trendingScore`. Default `downloads`. |
| `sortDirection` | string (select) | `-1` descending (default) or `1` ascending. |
| `maxResults` | integer | Hard cap on records. `0` = unlimited (auto-paginates the full catalog). Default `500`. |
| `fetchDetails` | boolean | Fetch richer per-item fields (file list, model/dataset card data, gated status, license). |
| `fetchReadme` | boolean | Also pull the raw README / model card (requires `fetchDetails`). |
| `minDownloads` / `minLikes` | integer | Drop entities below this download/like threshold. |
| `modifiedFrom` | string | Drop items last-modified before this date (`YYYY-MM-DD`). |
| `papersStartDate` / `papersEndDate` | string | Daily-papers date window (`papers` only; defaults to the last 30 days). |
| `proxyConfiguration` | object | Optional proxy for the requests (defaults to automatic; also works without proxy). |

## 📤 Output sample

```json
{
  "entityType": "model",
  "id": "meta-llama/Meta-Llama-3-8B-Instruct",
  "name": "Meta-Llama-3-8B-Instruct",
  "author": "meta-llama",
  "title": "Meta Llama 3 8B Instruct",
  "description": "Meta Llama 3 family of instruction-tuned models.",
  "downloads": 1893421,
  "likes": 3921,
  "trendingScore": 128,
  "pipelineTag": "text-generation",
  "libraryName": "transformers",
  "tags": ["text-generation", "safetensors", "llama", "license:llama3"],
  "languages": ["en"],
  "license": "llama3",
  "gated": true,
  "private": false,
  "fileCount": 17,
  "createdAt": "2024-04-17T09:35:12.000Z",
  "lastModified": "2026-06-28T14:02:41.000Z",
  "url": "https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct"
}
```

## 🔗 Integrations & automation

- **Schedule** the Actor on Apify for an always-fresh view of the open-AI landscape — new models this week, a rival org's releases, or the daily-papers feed.
- **Webhooks** on `ACTOR.RUN.SUCCEEDED` can trigger downstream indexing (e.g. embed new model cards into a vector DB).
- **Export to Google Sheets, Amazon S3** or your data warehouse from the dataset.
- **No-code pipelines** — connect to **Zapier, Make, n8n or Pipedream** via the Apify integration.
- **Apify API** — pull results with `run-sync-get-dataset-items` or the JS/Python clients.

## 📁 Export formats

Every run writes an Apify dataset you can download as **CSV, JSON, JSON Lines (JSONL), Excel (XLSX) or XML** — from the Console or via the Apify API.

## ❓ FAQ

### How do I scrape Hugging Face models and datasets?
Open the [Hugging Face Hub Intelligence Scraper](https://apify.com/logiover/huggingface-hub-intelligence-scraper) on Apify, choose an `entityType` (models, datasets, spaces, papers, collections), add filters (task, library, author), and click **Start**. Results export to CSV, JSON or Excel.

### Do I need a Hugging Face token or login?
No. The Actor reads publicly available Hub metadata anonymously — no token, account or proxy required, only an Apify account.

### Can I scrape Hugging Face without a token?
Yes. It runs anonymously as a model scraper, dataset-list scraper or daily-papers scraper — no token, login or proxy needed.

### Is this a Hugging Face API alternative?
Yes. If you just want bulk, export-ready metadata without writing API calls or handling pagination yourself, this Actor works as a no-login **Hugging Face API alternative**.

### How much data can I get per run?
The full models catalog is very large (1M+ items) and datasets number in the hundreds of thousands. Set `maxResults: 0` to auto-paginate the entire matching catalog, or narrow with filters to keep runs fast and focused.

### Can I scrape all models for a specific task or library?
Yes. Set the `pipelineTag` (e.g. `text-generation`) and/or `library` (e.g. `gguf`, `diffusers`), set `maxResults: 0`, and the Actor paginates the whole matching catalog.

### Can I pull model cards / READMEs at scale?
Yes. Enable `fetchDetails` and `fetchReadme` to add the raw model/dataset card and richer fields (file list, license, gated status) to each record — ideal for RAG and indexing.

### How do I track one organization's model releases?
Enter the org in the `author` field (e.g. `mistralai` or `meta-llama`) and sort by `lastModified` to monitor that team's latest models and datasets by date.

### How do I export Hugging Face data to CSV or JSON?
Run the Actor with your filters, then download the dataset as CSV, JSON, JSONL, Excel or XML from the run page or via the Apify API.

### How do I get Hugging Face daily papers?
Set `entityType` to `papers` and (optionally) a `papersStartDate` / `papersEndDate` window; sort by `trendingScore` to surface the most-upvoted research first.

### Is it legal to scrape Hugging Face?
The Actor reads publicly available Hub metadata. You are responsible for using it in compliance with Hugging Face's terms and each repository's model/dataset license.

## 🧩 Related actors by logiover

Building an AI-intelligence pipeline? Pair this with:

- ▶️ [GitHub Repository Scraper](https://apify.com/logiover/github-repository-scraper) — repo metadata, stars and activity.
- ▶️ [arXiv Paper Scraper](https://apify.com/logiover/arxiv-paper-scraper) — research papers and abstracts at scale.
- ▶️ Browse all [**logiover scrapers on Apify Store**](https://apify.com/logiover).

---

📄 **Documentation only** — this repo contains no scraper source code. The Actor runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/huggingface-hub-intelligence-scraper

Licensed under the [MIT License](LICENSE) · © 2026 logiover
