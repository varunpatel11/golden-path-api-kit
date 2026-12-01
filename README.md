# golden-path-api-kit

**Golden-Path API Ingestion Framework, Declarative REST Connectors & Local E2E Sample Source**

A lockstep Python 3.12 `uv` workspace implementing a contract-driven API ingestion platform:

- **`packages/source-kit`** — Reusable ingestion runtime: declarative spec loader & strict template renderer, static/OAuth2 auth handlers, allowlist-guarded HTTP client with token-bucket rate limiting and quota budgets, offset/cursor/next-URL/async-export pagination engines, conditional S3 landing & optimistic ETag watermark store, JSON Schema/YAML dataset contracts, SQLGlot-validated DuckDB Bronze -> Silver warehouse runner, Temporal workflow/activity/schedule primitives, secret redaction, and CLI (`source-kit`).
- **`packages/api-connectors`** — Declarative REST engine (`DeclarativeRestConnector`) and vendor connector specs (including the deterministic `acme` mock vendor with OpenAPI contract, fixture scrubbing checks, and read-only FastMCP stdio server tools excluding quota-spending streams).
- **`examples/acme-source-sample`** — End-to-end sample source pipeline covering `stores`, `products`, `orders`, and `daily_sales` across Temporal workflows (`IngestWorkflow`), `moto` S3 landing & Secrets Manager, DuckDB Bronze -> Silver SQL transforms, SQLGlot-checked DQ assertions, and fault-injection tests (`drop_column`, `rate_limit`, `export_fail`, quota exhaustion).

## Architecture

```mermaid
flowchart LR
    YAML["Declarative Connector YAML + OpenAPI"] --> REG["api-connectors\nDeclarativeRestConnector"]
    CLI["source-kit CLI\nvalidate | plan"] --> CFG["datasets.yaml + contracts/*.yaml"]
    REG --> HTTP["source-kit HTTP / Auth\nAllowlist + Token Bucket + Quota Budget"]
    HTTP --> EXP["Pagination & Async Export\nConditional S3 Export Markers"]
    EXP --> S3["S3 Landing\nraw/ + bronze/*.jsonl + _runs/"]
    S3 --> WH["DuckDB + SQLGlot\nBronze -> Silver + DQ SQL"]
    TEMP["Temporal Worker\nIngestWorkflow + Schedules"] --> EXP
    TEMP --> WH
    REG --> MCP["FastMCP Stdio Tools\n(Read-Only Streams)"]
```

## Core Engineering Guarantees

- **Strict import boundary**: `source-kit` never imports `api-connectors` (enforced by workspace tests).
- **Zero secret leakage**: `redact` scrubs bearer tokens, API keys, passwords, and configured secret values from exceptions, run manifests, and logs.
- **Host & auth safety**: outbound HTTP enforces host allowlists; presigned export downloads strip authorization headers and verify `download_hosts`.
- **Idempotent async exports & landing**: S3 conditional puts (`IfNoneMatch="*"`) reserve export state markers so retries or expired presigned download URLs never create duplicate vendor exports; `--force` scopes the export marker to the workflow `run_id`.
- **Optimistic watermarks**: watermark advances in S3 use `IfMatch` ETag compare-and-swap.
- **Header-strict CSV parsing**: CSV files are parsed strictly by column header name (never position) and reject blank, duplicate, or `_`-prefixed stamp collisions; missing columns map safely to `None` and surface as DQ flags in Silver.
- **MCP quota protection**: read-only MCP connector tools expose metadata and non-quota streams while blocking quota-spending export endpoints.

## Workspace Layout

```text
golden-path-api-kit/
├── VERSION                         # Lockstep version (0.1.0)
├── pyproject.toml                  # uv workspace, ruff (E,F,I,UP,B,ANN), mypy, pytest-socket
├── Makefile
├── packages/
│   ├── source-kit/                 # Core ingestion library + `source-kit` CLI
│   └── api-connectors/             # Declarative REST engine, Acme vendor mock, FastMCP tools
├── examples/
│   └── acme-source-sample/         # Config, contracts, Bronze/Silver SQL, DQ SQL, Temporal + E2E tests
└── tests/                          # Workspace lockstep version & import-boundary tests
```

## Quickstart

```bash
# Install dependencies (Python 3.12+)
uv sync --all-packages --group dev

# Lint, format check, and strict type checking
uv run ruff format --check .
uv run ruff check .
uv run mypy packages/source-kit/src packages/api-connectors/src

# Validate & plan the sample source
uv run source-kit --repo examples/acme-source-sample validate
uv run source-kit --repo examples/acme-source-sample plan 2026-12-01

# Run all unit, workspace, connector, and Temporal+S3+DuckDB E2E tests
uv run pytest -v
```

## Verification Summary

- `ruff format --check .`: 68 files formatted
- `ruff check .`: all checks passed
- `mypy packages/source-kit/src packages/api-connectors/src`: 0 issues across 56 source files
- `pytest -v`: 15/15 tests passing (`tests/test_workspace_consistency.py`, `packages/source-kit/tests/test_core_rules.py`, `packages/api-connectors/tests/test_acme_and_mcp.py`, and `examples/acme-source-sample/tests/test_local_pipeline.py` including offline Temporal time-skipping + `moto` S3/Secrets Manager + DuckDB Bronze/Silver/DQ + fault modes)

## License

MIT License — see [LICENSE](LICENSE).
