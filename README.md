# storia-real-estate-pipeline-gcp

An end-to-end Medallion architecture data pipeline that scrapes real estate listings from [Storia.ro](https://www.storia.ro) and loads them into Google BigQuery for analysis.

## Architecture

The pipeline follows a **Bronze → Silver → Gold** Medallion pattern:

| Layer | Description |
|---|---|
| Bronze | Raw JSON (list and detail pages) in GCS (`raw_real_estate`) |
| Silver | Standardized tables in BigQuery (`standardized`), one row per listing per scrape date |
| Gold | Curated tables in BigQuery (`curated`), built with dbt: one current-state row per listing |

## Pipeline Stages

`main.py` runs four stages in order, once per property type where applicable:

| Stage | Component | What it does |
|---|---|---|
| 1 | `Scrapper` (`src/ingestion/scraper.py`) + `PresenceLoader` (`src/standardization/loader.py`) | Fetches every paginated listing page and writes it to GCS, then upserts `last_seen` for each listing it found into `listing_presence` |
| 2 | `DetailScraper` (`src/ingestion/scraper.py`) | Fetches each listing's detail page to GCS; listings whose `pushedUpAt` hasn't changed since the last fetch are skipped |
| 3 | `Transformer` (`src/standardization/transformer.py`) | Flattens detail pages into rows and loads them into the `standardized` BigQuery tables, one scrape date at a time, tracked by a watermark |
| 4 | dbt (`dbt/`) | Builds the `curated` tables from `standardized` |

**Scraping.** Both scrapers read the site's Next.js build ID from the `__NEXT_DATA__` script on the HTML page, then fetch JSON from the `/_next/data/{buildId}/…` endpoint. Each list page holds up to 72 listings.

**GCS layout** (`raw_bucket`):

```
{type}/{YYYY-MM-DD}/{YYYY-MM-DD}_{page}.json   # stage 1: list pages
{type}/{YYYY-MM-DD}/manifest.json              # stage 1: pages fetched / failed
{type}/{YYYY-MM-DD}/listing_summary.json       # stage 1: listing id → pushedUpAt
{type}/detail/{YYYY-MM-DD}/{listing_id}.json   # stage 2: detail pages
```

**BigQuery tables:**

| Table | Grain | Written by |
|---|---|---|
| `standardized.listings` | One row per listing per scrape date | Stage 3 |
| `standardized.contacts` | One row per listing per scrape date | Stage 3 |
| `standardized.listing_presence` | One row per listing ever seen, with `last_seen` | Stage 1 |
| `standardized.watermark` | One row per property type: last scrape date loaded | Stage 3 |
| `curated.listings_curated` | One row per listing (latest snapshot), with `last_seen`, `is_active`, `county`, `city` | Stage 4 |
| `curated.contacts_curated` | One row per listing (latest contact) | Stage 4 |

`is_active` is true when a listing appeared in the most recent stage-1 run. `county` and `city` are derived from the `locations` array (Storia's reverse-geocoding hierarchy): `city` is the second level, whatever its type (`county_capital`, `municipality`, `town`, `sector` or `commune`).

## Tech Stack

- **Python 3.12+** managed with [`uv`](https://github.com/astral-sh/uv)
- **httpx** — async HTTP client with HTTP/2 support
- **BeautifulSoup + lxml** — HTML parsing for build ID extraction
- **asyncio** — concurrent page fetching
- **Google Cloud Storage** — Bronze layer landing zone
- **BigQuery** — analytical store for the Silver and Gold layers
- **dbt Core + dbt-bigquery** — transformation layer, run as the pipeline's last stage
- **Cloud Run Jobs + Cloud Scheduler** — runs the pipeline daily

## Configuration

All pipeline parameters live in `config/pipeline.toml`:

```toml
[scraping]
property_types = ["casa", "apartament"]   # property types to scrape
base_url = "https://www.storia.ro"
# n_pages = 10                            # optional page cap per type (omit for all)

[gcs]
project = "real-estate-465112"
raw_bucket = "raw_real_estate"            # Bronze bucket

[bigquery]
project = "real-estate-465112"
dataset = "standardized"                  # Silver dataset
watermark_table = "watermark"
listings_table = "listings"
contacts_table = "contacts"
listing_presence_table = "listing_presence"
```

Valid `property_types` values: `casa`, `apartament`, `teren`, `garsoniera`, `vila`.

The dbt connection (GCP project, `curated` dataset, location) is configured separately in `dbt/profiles.yml`.

## Setup

```bash
# Install dependencies (including dev tools)
uv sync

# Configure environment: create a .env file in the repo root
echo "GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json" > .env

# Create the BigQuery tables (once; existing tables are left untouched)
uv run setup.py
```

`.env` variables:

| Variable | Description |
|---|---|
| `GOOGLE_APPLICATION_CREDENTIALS` | Path to GCP service account JSON key (not needed on Cloud Run) |
| `LOG_DIR` | Directory for local log files. Omit to disable file logging. |

`setup.py` only creates missing tables. A schema change in `src/standardization/schema.py` has to be applied to an existing table by hand (for example with `ALTER TABLE … ADD COLUMN`).

## Running

```bash
# Full pipeline (stages 1–4)
uv run main.py

# Selected stages only, e.g. reload BigQuery and rebuild dbt models
uv run main.py --stage 3 4
```

Logs are written as JSON to stdout (compatible with Cloud Logging). When `LOG_DIR` is set, plain-text logs are also written to `{LOG_DIR}/scraper.log` with daily rotation and 7-day retention.

To rebuild a single dbt model:

```bash
cd dbt && uv run dbt run --select listings_curated --profiles-dir .
```

## Testing

```bash
uv run pytest
```

## Project Structure

```
├── config/
│   └── pipeline.toml           # pipeline configuration
├── src/
│   ├── config.py               # TOML config loader
│   ├── ingestion/
│   │   └── scraper.py          # Scrapper (list pages) and DetailScraper (detail pages) → GCS
│   └── standardization/
│       ├── schema.py           # BigQuery table schemas
│       ├── transformer.py      # detail pages → standardized.listings / contacts
│       └── loader.py           # PresenceLoader → standardized.listing_presence
├── dbt/
│   ├── dbt_project.yml
│   ├── profiles.yml            # BigQuery connection
│   └── models/curated/         # sources + curated models
├── tests/                      # pytest suite
├── main.py                     # entrypoint (stages 1–4)
├── setup.py                    # creates the BigQuery tables
├── backfill_last_seen.py       # one-time backfill for listing_presence
├── Dockerfile
└── pyproject.toml
```

## Deployment

The pipeline runs as the Cloud Run Job `storia-pipeline` (region `europe-west1`), triggered daily at 02:00 UTC by Cloud Scheduler. The container reads config from `pipeline.toml` and authenticates to GCP via the attached service account (no credential file needed). An error in the BigQuery load (stage 3) or the dbt run (stage 4) fails the job execution; a scraper that can't read the build ID logs a critical error and skips that property type.

To deploy a new version, build the image, push it to Artifact Registry and point the job at it:

```bash
IMAGE=europe-west1-docker.pkg.dev/real-estate-465112/storia-pipeline/pipeline
TAG=$(git rev-parse --short HEAD)

docker build -t ${IMAGE}:${TAG} -t ${IMAGE}:latest .
docker push ${IMAGE}:${TAG}
docker push ${IMAGE}:latest

gcloud run jobs update storia-pipeline --region europe-west1 --image ${IMAGE}:${TAG}
```

- In zsh, write `${IMAGE}:latest`, not `$IMAGE:latest`: zsh reads `:l` as a modifier and drops the tag.
- `docker push` needs the gcloud credential helper on `PATH` (run `gcloud auth configure-docker europe-west1-docker.pkg.dev` once).
- To run the job immediately instead of waiting for the schedule: `gcloud run jobs execute storia-pipeline --region europe-west1`.

## Usage

The Gold layer is used as input for the final deliverable, the [RO Real Estate Report](https://app.powerbi.com/view?r=eyJrIjoiOGRiODY0MDUtYzA0Zi00NGMxLTg2NzQtNDM0ZmM1NzkzMmJmIiwidCI6Ijk3M2UzMWI0LWJlZGMtNGZmZC1iMTZiLWU5OGY0YzBmNmRiZCJ9).
