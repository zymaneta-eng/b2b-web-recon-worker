# Screenshots

### Automated Test Suite Summary (`pytest -q`)

![Automated pytest suite output: 39 tests passing](01_tests.png)

### FastAPI Crawl Execution (`POST /v1/recon/crawl` on Offline `.example` Fixture)

![FastAPI POST /v1/recon/crawl execution on synthetic .example targets returning 3 validated B2B records and 1 robots.txt DLQ quarantine](03_api_call1_post-v1-recon-crawl.png)

### FastAPI Snappy Parquet Export (`POST /v1/recon/parquet/export`)

![FastAPI POST /v1/recon/parquet/export response confirming Snappy Parquet export of 3 B2B records](03_api_call2_post-v1-recon-parquet-export.png)

### FastAPI OpenAPI 3.1 Interactive Documentation (`/docs`)

![FastAPI OpenAPI 3.1 interactive documentation (/docs) showing all REST, DLQ, Parquet export, and SSE streaming endpoints](03_api_docs.png)

### Typer & Rich CLI Help (`--help`)

![Typer and Rich CLI help output listing crawl, inspect, dlq, export, and serve commands](04_cli_1.png)
