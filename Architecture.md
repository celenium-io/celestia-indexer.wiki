# Architecture

The Celestia Indexer is a Go-based blockchain indexing system that acts as a bridge between Celestia nodes and PostgreSQL (TimescaleDB), enabling efficient querying and analysis of on-chain data.

## Services

| Service | Directory | Default Port | Description |
|---------|-----------|-------------|-------------|
| **Indexer** | `cmd/indexer` | — | Core indexing daemon; fetches and processes blocks |
| **Public API** | `cmd/api` | `9876` | REST + WebSocket API for querying indexed data |
| **Private API** | `cmd/private_api` | `9877` | Admin API for internal operations |
| **Celestials** | `cmd/celestials` | — | Off-chain Celestials profile data indexer |

## Indexer Pipeline

```
Celestia Node (CometBFT RPC / REST / WS)
        │
        ▼
   [Receiver]          pkg/indexer/receiver/
   Fetches raw blocks, handles adaptive sync,
   genesis bootstrapping, and WebSocket subscription
        │
        ▼
   [Parser]            pkg/indexer/parser/
   Decodes transactions, messages, events, blobs.
   Accumulates all parsed entities into a DecodeContext.
        │
        ▼
   [Storage]           pkg/indexer/storage/
   Reads entities from DecodeContext and persists
   everything in a single DB transaction.
        │
        ▼
   PostgreSQL (TimescaleDB)
```

Module wiring uses named inputs/outputs via `module.AttachTo(source, outputName, inputName)`. Every module also has a `StopOutput` that feeds into the stopper for graceful shutdown.

## Directory Structure

```
cmd/
  indexer/              # Core indexer daemon
  api/                  # Public REST API
    bus/                # WebSocket event dispatcher
    cache/              # Response caching helpers
    gas/                # Gas price tracker
    handler/            # Echo route handlers (one file per entity)
    handler/responses/  # DTO structs for API responses
    hyperlane/          # Hyperlane chain store
    ibc_relayer/        # IBC relayer data
    markdown/           # Markdown rendering utilities
  private_api/          # Admin API
    handler/            # Admin route handlers
  celestials/           # Off-chain Celestials data indexer

pkg/
  indexer/
    receiver/           # Fetches blocks from CometBFT RPC/API/WS
    parser/             # Decodes raw blocks, txs, messages, events
    storage/            # Saves parsed data to DB (split by domain)
    rollback/           # Handles chain reorganizations
    genesis/            # Handles genesis block separately
    decode/             # Message/event decoders; DecodeContext
    decode/context/     # DecodeContext — accumulates parsed entities
    config/             # Indexer config structures
  node/
    rpc/                # CometBFT RPC client
    api/                # Celestia node REST API client
    dal/                # DAL API client (blob retrieval)
    hyperlane/          # Hyperlane node client
  types/                # Package-level domain types

internal/
  storage/              # Domain model structs + storage interfaces (IXxx)
    postgres/           # Bun ORM implementations of all interfaces
      migrations/       # Database migrations (named by date)
    types/              # Enums (MsgType, EventType, ModuleType, etc.)
    mock/               # Auto-generated mocks
  blob/                 # Blob handling utilities
  currency/             # Currency utilities
  math/                 # Math utilities
  pool/                 # sync.Pool wrappers for reusing slices
  profiler/             # Pyroscope profiler integration
  stats/                # Statistics calculations
  test_suite/           # Shared DB test suite helpers

database/
  functions/            # PostgreSQL functions (materialized view refresh)
  views/                # Materialized views for analytics
```

## Storage Layer

All storage implementations are in `internal/storage/postgres/`. Each entity has its own file (`address.go`, `block.go`, `tx.go`, etc.) backed by a corresponding interface in `internal/storage/`.

### Query Pattern

Subquery for filters, outer query for JOINs:

```go
func (a *Address) ByHash(ctx context.Context, hash []byte) (address storage.Address, err error) {
    addressQuery := a.DB().NewSelect().
        Model((*storage.Address)(nil)).
        Where("hash = ?", hash)

    err = a.DB().NewSelect().
        TableExpr("(?) as address", addressQuery).
        ColumnExpr("address.*").
        ColumnExpr("celestial.id as celestials__id, celestial.image_url as celestials__image_url").
        Join("left join celestial on celestial.address_id = address.id and celestial.status = 'PRIMARY'").
        Scan(ctx, &address)
    return
}
```

Joined relation columns use the `__` separator: `"celestial.id AS celestials__id"` maps to `Address.Celestials.Id`.

### Deterministic IDs

Transaction and message IDs are computed at parse time as `height<<24 | position` (5 bytes height + 3 bytes position). This removes autoincrement sequences for those tables and allows bulk COPY inserts. Genesis block (height=0) uses `position+1` to avoid zero IDs.

### TimescaleDB Hypertables

The following tables are time-series hypertables (partitioned by `time`, 1-month chunks):

`block`, `block_stats`, `tx`, `message`, `event`, `namespace_message`, `blob_log`, `jail`, `staking_log`, `vote`, `ibc_transfer`, `hl_transfer`, `signal_version`, `forwarding`, `zk_ism_update`, `zk_ism_message`

### Materialized Views

Analytics views in `database/views/` cover:

| Category | Timeframes |
|----------|-----------|
| Block stats | minute, hour, day, week, month, year |
| Namespace stats | hour, day, week, month, year |
| Rollup stats | hour, day, month |
| Staking | hour, day, month |
| Account transactions | hour, day, month |
| IBC transfers | hour, day, month |
| Hyperlane transfers | hour, day, month |
| Leaderboard (all-time / 24h) | — |
| Square size, DA change | — |
| Validator metrics | — |

### Storage Module Split

The `pkg/indexer/storage/` module is split into domain-specific files to keep concerns separate:

`blob.go`, `forwarding.go`, `grants.go`, `hyperlane.go`, `ibc.go`, `igp.go`, `proposals.go`, `signal.go`, `upgrades.go`, `vesting.go`, `zkism.go`

Each file implements a `saveXxx(ctx, tx, dCtx.Xxxx)` function called from `processBlockInTransaction` in `storage.go`.

## API

### Route Groups (`/v1`)

| Group | Endpoints (examples) |
|-------|----------------------|
| `/head` | Chain head / sync status |
| `/search` | Full-text search |
| `/constants`, `/enums` | Chain constants and enum lists |
| `/block` | Block list, by height; events, messages, stats, blobs, ODS |
| `/tx` | Transaction list, by hash; events, messages, blobs |
| `/address` | Address list, by hash; txs, messages, blobs, delegations, grants, votes, stats |
| `/namespace` | Namespace list, by ID/version; messages, blobs, rollups |
| `/blob` | Blob retrieval, metadata, proofs |
| `/validators` | Validator list; blocks, uptime, delegators, jails, votes, metrics |
| `/stats` | Summary, series, TPS, rollup stats, namespace usage, staking, IBC, Hyperlane |
| `/gas` | Gas price estimates (PFB, priority) |
| `/rollup` | Rollup leaderboard; blobs, namespaces, providers, stats |
| `/proposal` | Governance proposals and votes |
| `/ibc` | IBC clients, connections, channels, transfers, relayers |
| `/hyperlane` | Hyperlane mailboxes, tokens, transfers, IGPs, domains, ZK-ISM |
| `/signal` | Signal upgrades |
| `/vesting` | Vesting periods |
| `/forwarding` | Forwarding accounts |
| `/ws` | WebSocket subscription |

### WebSocket

Real-time block/tx/event notifications. Skipped during initial sync (when `time.Since(block.Time) > 1 hour`).

### Authentication

API key via `apikey` request header. Keys are managed through the Private API.

## Key Libraries

| Purpose | Library |
|---------|---------|
| HTTP | `github.com/labstack/echo/v4` |
| ORM | `github.com/uptrace/bun` + `github.com/jackc/pgx/v5` |
| Blockchain | `github.com/celestiaorg/celestia-app/v7`, `github.com/cometbft/cometbft` |
| Cosmos | `github.com/cosmos/cosmos-sdk`, `github.com/cosmos/ibc-go/v8` |
| Cache | `github.com/valkey-io/valkey-go` |
| Logging | `github.com/rs/zerolog` |
| Validation | `github.com/go-playground/validator/v10` |
| Errors | `github.com/pkg/errors` |
| Mocks | `go.uber.org/mock/mockgen` |
| Swagger | `github.com/swaggo/swag` |
| Indexer SDK | `github.com/dipdup-net/indexer-sdk` |
| JSON | `github.com/bytedance/sonic` |
| Profiling | `github.com/grafana/pyroscope-go` |
| Error tracking | `github.com/getsentry/sentry-go` |

## Indexed Entities

| Category | Entities |
|----------|---------|
| Blockchain | Block, BlockStats, Tx, Message, Event |
| DA / Blobs | Namespace, NamespaceMessage, BlobLog |
| Validators | Validator, ValidatorStats, Delegation, Redelegation, Undelegation, Jail, StakingLog |
| Accounts | Address, Balance, Grant |
| Vesting | VestingAccount, VestingPeriod |
| Governance | Proposal, Vote, Signal, SignalVersion, Upgrade |
| IBC | IbcClient, IbcConnection, IbcChannel, IbcTransfer |
| Hyperlane | HlMailbox, HlToken, HlTransfer, HlIgp, HlIgpConfig, HlGasPayment |
| ZK-ISM | ZkISM, ZkISMUpdate, ZkISMMessage |
| Rollups | Rollup, RollupProvider, RollupStats |
| Other | Constant, State, Forwarding, Celestial, DenomMetadata, BlockSignature, ApiKey, Search |

## Performance

- **Bulk COPY** — transactions, messages, blob logs, and address-message mappings use PostgreSQL COPY protocol instead of INSERT
- **Connection pooling** — configurable via `POSTGRES_MAX_OPEN_CONNECTIONS` / `POSTGRES_MAX_IDLE_CONNECTIONS`
- **Valkey caching** — API responses cached with configurable TTL
- **Adaptive sync** — receiver adjusts fetch concurrency based on chain distance
- **`sync.Pool` reuse** — hot-path slice allocations use `internal/pool`
- **Message type bitmask** — 115-bit vector for efficient multi-type filtering
