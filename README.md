# 🕸️ B2B Web Reconnaissance & Scraping Worker (`b2b-web-recon-worker`)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![DuckDB + Parquet](https://img.shields.io/badge/Storage-DuckDB%20%2B%20Snappy%20Parquet-FFF000.svg)](https://duckdb.org/)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and API/CLI previews of the commercial `b2b-web-recon-worker` package. Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

A fault-tolerant **asynchronous B2B web reconnaissance and structured company/catalog extraction worker** written in Python. It combines an `httpx` connection pool with User-Agent rotation and `robots.txt` compliance, per-domain circuit breakers with exponential backoff, a 3-tier HTML parser (`JSON-LD` + CSS selectors + regex fallbacks), Pydantic v2 entity scrubbing, an embedded **DuckDB + Snappy Parquet** analytical store with a Dead-Letter Queue (DLQ), a **FastAPI REST & Server-Sent Events (SSE)** gateway, and a **Typer + Rich** CLI.

---

## 🎯 Who It Is For

Designed for **B2B market intelligence teams, supplier directory builders, catalog enrichment pipelines, and data engineering teams** that need reliable, polite extraction of structured company profiles and base pricing without fragile one-off scripts:
- Harvest structured B2B vendor profiles (`company_name`, `category`, `website`, `email`, `phone`, integer-cent `price_cents`) from supplier portals and corporate pages.
- Enforce **polite crawling** automatically via per-domain `/robots.txt` validation, domain rate-limit pacing, and randomized delay jitter.
- Isolate broken URLs, `robots.txt` blocks, and transient `429`/`503`/`504` brownouts in a **Dead-Letter Queue (`recon_dlq`)** for later inspection and replay.
- Export clean, validated datasets directly from **DuckDB** to **Snappy-compressed Apache Parquet** files for downstream BI, warehouse ingestion, or analytics workflows.

---

## ✨ Key Features

- **Polite Asynchronous Fetcher Pool (`fetcher.py`, `robots_ratelimit.py`)**:
  - `AsyncFetcherPool` manages a reusable `httpx.AsyncClient` connection pool (`max_keepalive_connections=20`, `max_connections=50`) bounded by `asyncio.Semaphore` concurrency controls.
  - Round-robin User-Agent rotation across 5 desktop browser signatures (`DEFAULT_USER_AGENTS`) paired with realistic navigation headers (`Sec-Fetch-*`, `Accept-Language`, `DNT`).
  - `RobotsAndRateLimiter` lazily loads and caches each domain's `/robots.txt` via `RobotFileParser`, blocks disallowed paths before issuing page requests, paces per-domain request intervals (`rate_limit_per_domain_sec`), and applies randomized delay jitter (`min_delay_sec`–`max_delay_sec`).
- **Per-Domain Circuit Breakers, Retries & Dead-Letter Queue (`resilience.py`)**:
  - `DomainCircuitBreaker` tracks consecutive transient failures per domain across `CLOSED` -> `OPEN` -> `HALF_OPEN` states with configurable failure threshold and cooldown window.
  - `FaultToleranceEngine.execute_with_retry` retries transient HTTP errors (`429`, `503`, `504`, and connection timeouts) using exponential backoff plus jitter, fails fast on non-retryable `4xx` responses (`401`, `403`, `404`), and quarantines unrecoverable URLs or failed validations as `DLQEntry` records.
- **3-Tier HTML Extraction & Pydantic v2 Scrubbing (`extractor.py`, `validation.py`, `models.py`)**:
  - `ExtractionEngine` cascades through three extraction tiers on `BeautifulSoup` (`html.parser`):
    1. **JSON-LD / Schema.org (`application/ld+json`)**: parses `Organization`, `Corporation`, `LocalBusiness`, `Store`, `Company` profiles and `Product` offer prices (including `@graph` arrays).
    2. **CSS / DOM Selectors**: targets semantic company headings (`h1.company-name`, `.org`, `.business-title`, `h1`, `<title>`), categories (`.category`, `.industry`, `.business-sector`, `meta[name="category"]`), `mailto:` / `tel:` links, and price elements (`.price`, `.amount`, `.product-price`).
    3. **Full-Body Regex Fallbacks**: `EMAIL_REGEX` (filtering image asset false positives such as `@2x.png`), `PHONE_REGEX` (7–15 digits), and `PRICE_REGEX` (`$`, `€`, `£`, `USD`, `EUR`, `cents` normalized into integer `price_cents`).
  - `ValidationScrubber` strips generic title suffixes (`- Home`, `| Official Site`), rejects placeholder titles (`404`, `Untitled`, `Home`, `Error`) and dummy email domains (`example.com`, `test.com`, `yourdomain.com`), normalizes phone numbers (preserving leading `+`), and emits immutable `ScrapedB2BRecord` instances.
- **Embedded DuckDB Columnar Store & Snappy Parquet Exporter (`storage.py`)**:
  - Thread-safe `DuckDBReconStore` maintains three analytical tables: `recon_records`, `recon_jobs`, and `recon_dlq`.
  - Exports `recon_records` to Snappy-compressed `.parquet` archives (`COPY recon_records TO ... (FORMAT PARQUET, COMPRESSION SNAPPY)`) with export-directory path confinement and SQL quote escaping.
- **FastAPI REST + Real-Time SSE Gateway & Rich CLI (`api.py`, `cli.py`, `demo_fixture.py`)**:
  - Full OpenAPI 3.1 service exposing crawl submission, job status lookup, domain-filtered record queries, DLQ inspection and replay, Parquet export, and real-time Server-Sent Events (`GET /v1/recon/stream`).
  - Built-in offline demo fixture (`demo_fixture.py`) serves 5 synthetic RFC 2606 `.example` pages via `httpx.MockTransport` (3 valid vendors, 1 `/robots.txt` disallow, 1 HTTP `503` host) so CLI and test runs work completely offline without hitting third-party websites.

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Clients["Interfaces"]
        CLI["Typer + Rich CLI\n(recon crawl / inspect / dlq / export / serve)"]
        API["FastAPI Gateway\n(REST Endpoints + SSE Stream)"]
    end

    subgraph Core["Reconnaissance Engine (src/b2b_web_recon_worker)"]
        ORCH["ReconWorkerOrchestrator\n(Semaphore Pool + SSE Broadcaster)"]
        RES["FaultToleranceEngine &\nDomainCircuitBreaker"]
        FET["AsyncFetcherPool\n(httpx + UA Rotation + Jitter)"]
        ROB["RobotsAndRateLimiter\n(RobotFileParser + Domain Pacer)"]
        DEMO["demo_fixture.py\n(Offline .example MockTransport)"]
        EXT["ExtractionEngine\n(JSON-LD + CSS + Regex)"]
        VAL["ValidationScrubber\n(Pydantic v2 ScrapedB2BRecord)"]
    end

    subgraph Persistence["Columnar Storage & Exports"]
        DB[("DuckDBReconStore\n(recon_records / recon_jobs / recon_dlq)")]
        PQ["Snappy Parquet Archive\n(./exports/*.parquet)"]
    end

    CLI --> ORCH
    API --> ORCH
    ORCH --> RES
    RES --> FET
    FET --> ROB
    DEMO -.-> FET
    ORCH --> EXT
    EXT --> VAL
    VAL --> DB
    RES --> DB
    DB --> PQ
```

---

## 🔄 Crawl, Circuit Breaker & DLQ Data Flow

```mermaid
sequenceDiagram
    participant C as Client (CLI / FastAPI)
    participant O as ReconWorkerOrchestrator
    participant R as FaultToleranceEngine
    participant F as AsyncFetcherPool + RobotsAndRateLimiter
    participant E as ExtractionEngine + ValidationScrubber
    participant D as DuckDBReconStore

    C->>O: crawl_urls(urls, max_concurrency)
    O->>D: save_job(RUNNING)
    loop Concurrent URL Tasks (asyncio.Semaphore)
        O->>R: execute_with_retry(fetch_page, url)
        R->>F: Check DomainCircuitBreaker & /robots.txt + rate limit
        F-->>R: FetchResult (status_code, html, response_time_ms)
        alt HTTP >= 400, Timeout, Robots Block, or Circuit OPEN
            O->>D: save_dlq(DLQEntry)
            O-->>C: SSE Event (CRAWL_FAILED)
        else HTTP 2xx / 3xx
            O->>E: extract(html) -> scrub_and_validate()
            alt Valid ScrapedB2BRecord
                O->>D: save_record(ScrapedB2BRecord)
                O-->>C: SSE Event (RECORD_PARSED)
            else Missing / Placeholder Entity
                O->>D: save_dlq(DLQEntry)
                O-->>C: SSE Event (VALIDATION_FAILED)
            end
        end
    end
    O->>D: save_job(COMPLETED)
    O-->>C: CrawlJob summary + extracted ScrapedB2BRecord list
```

---

## 🔌 FastAPI REST & SSE Endpoints

| Method | Path | Tag | Description |
|--------|------|-----|-------------|
| `GET` | `/health` | `System` | Service health check and live DuckDB counts (`total_records`, `unique_domains`, `total_dlq_failures`, `total_jobs_run`). |
| `POST` | `/v1/recon/crawl` | `Reconnaissance` | Crawl a batch of `urls` with optional `max_concurrency` (`1`–`50`), validate records, route failures to DLQ, and return job summary + extracted records. |
| `GET` | `/v1/recon/jobs/{job_id}` | `Reconnaissance` | Retrieve `CrawlJob` execution status and target/success/DLQ counters. |
| `GET` | `/v1/recon/records` | `Records` | Query stored B2B records ordered by `scraped_at DESC`, with optional `domain` filter and `limit` (`1`–`1000`). |
| `GET` | `/v1/recon/dlq` | `DLQ` | List quarantined Dead-Letter Queue entries (`limit` `1`–`1000`). |
| `POST` | `/v1/recon/dlq/replay` | `DLQ` | Re-crawl up to `limit` (`1`–`500`, default `50`) quarantined DLQ URLs and return recovery statistics. |
| `POST` | `/v1/recon/parquet/export` | `Analytics` | Export `recon_records` to a Snappy-compressed `.parquet` file inside `parquet_export_dir`. |
| `GET` | `/v1/recon/stream` | `Streaming` | Stream real-time crawl telemetry (`STREAM_CONNECTED`, `RECORD_PARSED`, `CRAWL_FAILED`, `VALIDATION_FAILED`, `JOB_COMPLETED`) over SSE (`text/event-stream`). |

---

## 🚀 Quick Start (Licensed Package Deployment)

> The commands below apply after receiving access to the licensed source package or private repository. This public repository contains architecture documentation and visual previews only.

### 1. Set Up Environment & Install Dependencies

From the root directory of the delivered source package:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .   # registers `b2b_web_recon_worker` and the `recon` console script
cp .env.example .env
```

### 2. Run Crawls, Inspect DuckDB & Export Parquet via CLI

```bash
# Run the built-in offline demo crawl (5 synthetic .example targets: 3 valid, 1 robots-blocked, 1 HTTP 503):
python -m b2b_web_recon_worker.cli crawl

# Crawl live target URLs with bounded concurrency:
python -m b2b_web_recon_worker.cli crawl https://books.toscrape.com/ --concurrency 5

# Inspect stored B2B records in DuckDB (optional --domain / -d and --limit / -l flags):
python -m b2b_web_recon_worker.cli inspect --limit 20

# View quarantined Dead-Letter Queue targets or replay them:
python -m b2b_web_recon_worker.cli dlq --limit 20
python -m b2b_web_recon_worker.cli dlq --replay --limit 20

# Export scraped records to Snappy-compressed Apache Parquet:
python -m b2b_web_recon_worker.cli export --output ./exports/b2b_records.parquet
```

*(Once installed with `pip install -e .`, all commands above can also be invoked via the `recon` entry point, e.g. `recon crawl`, `recon inspect`, `recon dlq`, `recon export`, `recon serve`.)*

### 3. Launch the FastAPI REST & SSE Gateway (Local or Docker)

```bash
# Local Uvicorn server via CLI (OpenAPI UI at http://localhost:8000/docs):
python -m b2b_web_recon_worker.cli serve --host 0.0.0.0 --port 8000

# Or build and run the containerized production worker with persistent ./data and ./exports volumes:
docker compose up --build -d
```

---

## ⚙️ Configuration (`.env` & `ReconConfig`)

`ReconConfig` (`src/b2b_web_recon_worker/config.py`) loads `RECON_`-prefixed settings and groups worker parameters into `FetcherConfig`, `ResilienceConfig`, and `StorageConfig` (nested JSON overrides such as `RECON_STORAGE='{"database_path":"./data/recon_worker.duckdb"}'` are supported directly by Pydantic Settings; `.env.example` also documents the deployment template variables below):

| Setting / `.env.example` Key | Code Default (`config.py`) | `.env.example` Template | Description |
|------------------------------|----------------------------|-------------------------|-------------|
| `RECON_APP_NAME` | `b2b-web-recon-worker` | `b2b-web-recon-worker` | Service identifier reported by configuration. |
| `RECON_HOST` / `RECON_PORT` | `0.0.0.0` / `8000` | *(CLI/Docker `0.0.0.0:8000`)* | Default bind host and port for the FastAPI gateway. |
| `RECON_DEBUG` | `False` | — | Toggle debug flag on `ReconConfig`. |
| `fetcher.timeout_sec` (`RECON_FETCHER_TIMEOUT_SEC`) | `10.0` | `15.0` | Per-request HTTP timeout in seconds (`httpx.Timeout`). |
| `fetcher.max_concurrency` (`RECON_FETCHER_MAX_CONCURRENCY`) | `10` | `10` | Default `asyncio.Semaphore` worker concurrency (`1`–`100`). |
| `fetcher.rate_limit_per_domain_sec` (`RECON_FETCHER_RATE_LIMIT_PER_DOMAIN_SEC`) | `0.05` | `1.0` | Minimum interval in seconds between consecutive requests to the same domain. |
| `fetcher.respect_robots_txt` (`RECON_FETCHER_RESPECT_ROBOTS_TXT`) | `True` | `true` | Fetch and enforce per-domain `/robots.txt` `Disallow` directives. |
| `fetcher.min_delay_sec` / `max_delay_sec` (`RECON_FETCHER_MIN_DELAY_SEC` / `MAX_DELAY_SEC`) | `0.01` / `0.05` | `0.2` / `1.0` | Randomized per-request politeness jitter window in seconds. |
| `resilience.max_retries` (`RECON_RESILIENCE_MAX_RETRIES`) | `3` | `3` | Maximum retry attempts for transient HTTP `429`/`503`/`504` or timeout errors. |
| `resilience.backoff_factor` (`RECON_RESILIENCE_BACKOFF_FACTOR`) | `1.5` | `2.0` | Exponential backoff multiplier between retry attempts. |
| `resilience.circuit_breaker_failure_threshold` (`RECON_RESILIENCE_CIRCUIT_BREAKER_FAILURE_THRESHOLD`) | `3` | `3` | Consecutive domain failures required to trip `DomainCircuitBreaker` to `OPEN`. |
| `resilience.circuit_breaker_cooldown_sec` (`RECON_RESILIENCE_CIRCUIT_BREAKER_COOLDOWN_SEC`) | `5.0` | `60.0` | Cooldown period in seconds before allowing a `HALF_OPEN` trial probe. |
| `storage.database_path` (`RECON_STORAGE_DATABASE_PATH`) | `:memory:` *(CLI: `./data/recon.duckdb`)* | `./data/recon_worker.duckdb` | DuckDB database path (`:memory:` or persistent `.duckdb` file). |
| `storage.parquet_export_dir` (`RECON_STORAGE_PARQUET_EXPORT_DIR`) | `./exports` | `./exports` | Confined output directory for Snappy-compressed Parquet exports. |

---

## 🧪 Running Tests & Linter

The automated test suite spans 9 modules covering `AsyncFetcherPool`, `RobotsAndRateLimiter`, 3-tier `ExtractionEngine`, `ValidationScrubber`, `DomainCircuitBreaker` state transitions, `DuckDBReconStore` & Parquet path-confinement security checks, Typer CLI persistence, FastAPI REST/SSE endpoints, and OpenAPI request example execution:

```bash
pytest -v
ruff check src tests
```

---

## 📌 Known Limitations & Operational Notes

- **Server-Rendered HTML Scope**: `AsyncFetcherPool` uses `httpx.AsyncClient` and `BeautifulSoup4` for fast, low-overhead extraction of server-rendered HTML and `application/ld+json` microdata. Client-rendered SPAs or interactive anti-bot challenges (Cloudflare Turnstile / CAPTCHA gates) require injecting a headless browser fetcher.
- **DLQ Audit Trail on Replay**: `replay_dlq` re-crawls quarantined URLs and writes newly recovered entities to `recon_records` while preserving historical `recon_dlq` rows as an immutable failure log.

---

## 🖼️ User Interface & System Preview

*Captured directly from the FastAPI OpenAPI 3.1 interface, live offline-fixture crawl and Snappy Parquet export calls, Typer/Rich CLI, and automated `pytest` suite.*

![FastAPI OpenAPI 3.1 interactive documentation (/docs) showing all REST, DLQ, Parquet export, and SSE streaming endpoints](screenshots/03_api_docs.png)

![FastAPI POST /v1/recon/crawl execution on synthetic .example targets returning 3 validated B2B records and 1 robots.txt DLQ quarantine](screenshots/03_api_call1_post-v1-recon-crawl.png)

![Automated pytest suite output: 39 tests passing](screenshots/01_tests.png)

![Typer and Rich CLI help output listing crawl, inspect, dlq, export, and serve commands](screenshots/04_cli_1.png)

All screenshots (5): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The core engine is closed-source proprietary software available for **commercial licensing**, **custom enterprise integration**, or **turnkey business deployment**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
- **Turnkey Integration:** Custom extraction rules for target supplier portals, scheduled ingestion pipelines, and warehouse/CRM connectors within 48–72 hours.
- **SLA & Response:** Enterprise inquiries are reviewed and answered within 2–4 business hours.
