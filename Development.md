# Development Guide

## Prerequisites

| Tool | Minimum Version |
|------|----------------|
| Go | 1.27.x |
| Docker + Docker Compose | latest stable |
| Make | any |
| golangci-lint | latest |
| govulncheck, go-licenses | optional (`make vulncheck`, `make check-licenses`) |

For DB integration tests, Docker must be running (tests spin up a real TimescaleDB container via testcontainers).

## Initial Setup

```bash
git clone https://github.com/celenium-io/celestia-indexer.git
cd celestia-indexer
make init      # chmod scripts + first-time dev setup
```

## Configuration

Configuration is provided via `configs/dipdup.yml` using `${ENV_VAR:-default}` substitution. Set environment variables in your shell or in a `.env` file loaded before running services. Start from `.env.example`.

### Full Environment Variable Reference

#### Datasources

| Variable | Default | Description |
|----------|---------|-------------|
| `CELESTIA_NODE_URL` | — | CometBFT RPC endpoint |
| `CELESTIA_NODE_RPS` | `50` | RPC requests per second limit |
| `CELESTIA_NODE_TIMEOUT` | `60` | RPC request timeout, seconds |
| `CELESTIA_NODE_API_URL` | — | Celestia node REST API endpoint |
| `CELESTIA_NODE_API_RPS` | `50` | REST API requests per second limit |
| `CELESTIA_NODE_API_TIMEOUT` | `60` | REST API timeout, seconds |
| `CELESTIA_NODE_WS_URL` | — | CometBFT WebSocket endpoint |
| `CELESTIA_DAL_API_URL` | — | DAL API endpoint (blob retrieval) |
| `CELESTIA_DAL_API_RPS` | `50` | DAL API requests per second limit |
| `CELESTIA_DAL_API_TIMEOUT` | `10` | DAL API timeout, seconds |
| `CELESTIALS_API_URL` | `https://api.stage.celestials.id` | Celestials profile API endpoint |
| `CELESTIALS_API_RPS` | `50` | Celestials API requests per second limit |
| `CELESTIALS_API_TIMEOUT` | `10` | Celestials API timeout, seconds |
| `CELENIUM_BLOBS_API_URL` | — | Celenium blobs API endpoint |
| `CELENIUM_BLOBS_API_RPS` | `50` | Celenium blobs API requests per second limit |
| `CELENIUM_BLOBS_API_TIMEOUT` | `10` | Celenium blobs API timeout, seconds |
| `CELESTIA_NODE_AUTH_TOKEN` | — | Auth token for the DAL node (public API blob requests) |

#### Database

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_HOST` | `db` | PostgreSQL host |
| `POSTGRES_PORT` | `5432` | PostgreSQL port |
| `POSTGRES_USER` | — | PostgreSQL user |
| `POSTGRES_PASSWORD` | — | PostgreSQL password |
| `POSTGRES_DB` | `celestia` | Database name |
| `POSTGRES_MAX_OPEN_CONNECTIONS` | `100` | Max open connections |
| `POSTGRES_MAX_IDLE_CONNECTIONS` | `100` | Max idle connections |
| `POSTGRES_MAX_LIFETIME_CONNECTIONS` | `0` | Max connection lifetime (0 = unlimited) |

#### Indexer

| Variable | Default | Description |
|----------|---------|-------------|
| `LOG_LEVEL` | `info` | Log level (`debug`, `info`, `warn`, `error`) |
| `LOGGER` | `console` | Log format (`console` or `json`) |
| `INDEXER_NAME` | `celestia_indexer` | Indexer instance name |
| `INDEXER_BLOCK_PERIOD` | `15` | Block polling period, seconds |
| `INDEXER_SCRIPTS_DIR` | `./database` | Directory with SQL scripts and views |
| `INDEXER_REQUEST_BULK_SIZE` | `10` | Number of blocks fetched per bulk request |
| `INDEXER_FETCH_CONCURRENCY` | `1` | Parallel block fetch goroutines |
| `INDEXER_DISABLE_GZIP` | `false` | Disable gzip compression for node requests |

The start height is set by `indexer.start_level` in the YAML config (it is not mapped to an env var in `configs/dipdup.yml`). Indexing never starts below the genesis `initial_height`. The chain ID comes from the node, not from config.

#### Public API

| Variable | Default | Description |
|----------|---------|-------------|
| `API_HOST` | `0.0.0.0` | API bind address |
| `API_PORT` | `9876` | API bind port |
| `API_RATE_LIMIT` | `0` | Requests per second limit (0 = unlimited) |
| `API_PROMETHEUS_ENABLED` | `true` | Enable Prometheus `/metrics` endpoint |
| `API_REQUEST_TIMEOUT` | `30` | Request timeout in seconds |
| `API_WEBSOCKET_ENABLED` | `true` | Enable WebSocket endpoint |
| `API_WEBSOCKET_CLIENTS_PER_IP` | `10` | Max WebSocket connections per IP |
| `BLOB_RECEIVER` | `dal_api` | Blob retrieval backend (`dal_api` or `celenium_blobs`) |
| `CACHE_URL` | — | Valkey/Redis connection URL |
| `CACHE_DEFAULT_TTL` | `5` | Default cache TTL in seconds |
| `HYPERLANE_NODE_URL` | — | Hyperlane node URL for chain store |
| `API_TRUSTED_PROXIES` | — | Comma-separated IPs/CIDRs whose `X-Forwarded-For` is trusted |
| `SENTRY_DSN` | — | Sentry DSN for error tracking |

#### Private API

| Variable | Default | Description |
|----------|---------|-------------|
| `PRIVATE_API_HOST` | `0.0.0.0` | Private API bind address |
| `PRIVATE_API_PORT` | `9877` | Private API bind port |
| `PRIVATE_API_RATE_LIMIT` | `0` | Rate limit (0 = unlimited) |
| `PRIVATE_API_REQUEST_TIMEOUT` | `30` | Request timeout in seconds |

#### Celestials

| Variable | Default | Description |
|----------|---------|-------------|
| `CELESTIALS_CHAIN_ID` | `celestia-1` | Chain ID for Celestials indexer |

#### Other

| Variable | Default | Description |
|----------|---------|-------------|
| `CELENIUM_ENV` | `production` | Environment name |
| `PROFILER_SERVER` | — | Pyroscope profiler server URL |

## Running Services

### All services via Docker Compose (recommended)

```bash
make compose
# equivalent to: docker-compose up -d --build
```

This starts: TimescaleDB (`timescale/timescaledb-ha:pg15.8-ts2.17.0-all`), Valkey 8.0.2, indexer, public API, private API. The Celestials indexer is not in the compose file; run it with `make celestials` or build `build/celestials/Dockerfile`.

### Individual services

```bash
make indexer      # go run ./cmd/indexer -c ./configs/dipdup.yml
make api          # go run ./cmd/api -c ./configs/dipdup.yml
make private_api  # go run ./cmd/private_api -c ./configs/dipdup.yml
make celestials   # go run ./cmd/celestials -c ./configs/dipdup.yml
```

### Build binaries

```bash
make build     # builds all binaries to ./bin/
make clean     # removes ./bin/
```

## Testing

```bash
make test                                         # run all tests (parallel, 120s timeout)
go test ./internal/storage/postgres/... -v        # run DB integration tests
go test ./cmd/api/handler/... -timeout 30s        # run API handler tests
go test ./... -run TestBlockByHeight -v           # run a specific test
make test-api                                     # Newman API integration tests
make cover                                        # generate HTML coverage report
make vulncheck                                    # govulncheck ./...
make check-licenses                               # check dependency licenses
```

> **Note:** DB integration tests require Docker running — they spin up a real TimescaleDB container via `testcontainers`.

Test conventions:

- Use `t.Context()` (`s.T().Context()` in suites, `b.Context()` in benchmarks) instead of `context.Background()`. Exception: `t.Cleanup` callbacks run after the test context is canceled, so use `context.Background()` there.
- Defer `tx.Rollback` / `tx.Close` inside the test, not in cleanup: a transaction begun on a canceled context is rolled back by `database/sql`.
- Mocks do not apply SQL semantics or `limitScope`, so a new indexer read method needs a DB test. Use `NewTxRepos(tx)` to read uncommitted data in `TransactionTestSuite`.
- Avoid `0x`-prefixed strings in YAML fixtures: testfixtures treats them as hex `bytea`.

## Code Generation

```bash
make generate    # regenerate mocks (go.uber.org/mock) and enum types
make api-docs    # regenerate Swagger docs (swag init)
make ga          # generate + api-docs combined
```

Run `make generate` after:
- Adding or changing a storage interface
- Adding or changing enum types in `internal/storage/types/`

Never edit `*_enum.go` files manually — they are fully code-generated.

`internal/storage/mock/tx_repos.go` is the one hand-written mock: `mock.NewTxRepos(ctrl)` returns typed repository mocks. Keep it in sync with `storage.TxRepos`.

## Linting

```bash
make lint    # golangci-lint run
```

Active linters to pay attention to: `zerologlint`, `musttag`, `gosec`, `containedctx`.

Do not run `golangci-lint --fix`: it applies `usetesting` rewrites across the repo, including cleanup contexts.

## Database Migrations

Migrations live in `internal/storage/postgres/migrations/`, named by date (e.g., `20260320000001_description.go`).

Each file registers one migration via `init()`:

```go
func init() {
    Migrations.MustRegister(upXxx, downXxx)
}
```

Both `up` and `down` functions are required. Never leave `down` as a stub.

New indexes do not need a migration: `createIndices` in `internal/storage/postgres/index.go` runs on every start with `IF NOT EXISTS`.

**PostgreSQL-specific rollback notes:**
- Removing an added enum value: `DELETE FROM pg_enum WHERE enumlabel = '...' AND enumtypid = (SELECT oid FROM pg_type WHERE typname = '...')` — only safe if no rows use that value
- Dropping a column: `ALTER TABLE ... DROP COLUMN IF EXISTS ...`
- Dropping an index: `DROP INDEX IF EXISTS ...`

## Debugging

### Enable debug logging

Set `LOG_LEVEL=debug` in your environment.

### Delve debugger

```bash
dlv debug ./cmd/api -- -c ./configs/dipdup.yml
```

### Pyroscope profiling

Set `PROFILER_SERVER` to your Pyroscope server URL. The profiler is initialized automatically when the variable is set.

### Direct DB access

```bash
docker-compose exec db psql -U $POSTGRES_USER -d $POSTGRES_DB
```

## License Headers

All new Go source files must include SPDX license headers:

```go
// SPDX-FileCopyrightText: 2025 Bb Strategy Pte. Ltd. <celenium@baking-bad.org>
// SPDX-License-Identifier: MIT
```

Apply headers to all files automatically:

```bash
make license-header
```
