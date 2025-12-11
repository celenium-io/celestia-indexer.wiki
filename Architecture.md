# Celestia Indexer - Architecture

## Overview

Celestia Indexer is a comprehensive indexing solution for the Celestia blockchain built in Go. It operates as an intermediary layer between Celestia Full nodes and a PostgreSQL database, indexing and storing all blockchain data for efficient querying and analysis.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    External Services                         │
│  (Celestia Full Node, Celestia Storage Node, RPC Endpoints) │
└────────────┬────────────────────────────────────────────────┘
             │
             │ Data Input
             ▼
┌─────────────────────────────────────────────────────────────┐
│                   Celestia Indexer                           │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ Indexer Module (cmd/indexer)                            ││
│  │ - Block processing                                      ││
│  │ - Transaction parsing                                  ││
│  │ - Data normalization                                   ││
│  └──────────────────┬──────────────────────────────────────┘│
│                     │                                        │
│  ┌──────────────────▼──────────────────────────────────────┐│
│  │ Storage Layer (internal/storage)                        ││
│  │ - Data models & repositories                           ││
│  │ - Database queries & transactions                      ││
│  │ - Connection pooling                                   ││
│  └──────────────────┬──────────────────────────────────────┘│
└────────────────────┼──────────────────────────────────────────┘
                     │
                     ▼
         ┌──────────────────────────┐
         │   PostgreSQL Database    │
         │  (with TimescaleDB)      │
         │  - Blocks, Txs, Blobs    │
         │  - Account data          │
         │  - Statistics            │
         │  - Materialized Views    │
         └──────────────────────────┘
             ▲                 ▲
             │                 │
    ┌────────┘          ┌──────┴───────┐
    │                   │              │
┌───▼───────────┐  ┌───▼─────────┐  ┌──▼───────────────┐
│  API Service  │  │ Private API │  │  Celestials      │
│  (cmd/api)    │  │(Private)    │  │  (cmd/celestials)│
└───────────────┘  └─────────────┘  └──────────────────┘
```

## Core Components

### 1. Indexer Module (`cmd/indexer`)
The main indexing engine that continuously syncs with the Celestia blockchain.

**Responsibilities:**
- Fetches new blocks from Celestia nodes
- Parses block data, transactions, and blobs
- Processes account balances and state changes
- Manages rollback handling for chain reorganizations
- Coordinates with the storage layer

**Key Files:**
- `main.go` - Application entry point
- `init.go` - Initialization logic
- `config.go` - Configuration management

### 2. API Service (`cmd/api`)
Public REST API for accessing indexed blockchain data.

**Responsibilities:**
- Provides RESTful endpoints for querying blockchain data
- Implements request validation and rate limiting
- Handles authentication via API keys
- Returns structured JSON responses
- Integrates Swagger/OpenAPI documentation

**Key Features:**
- Block information and statistics
- Transaction data and history
- Blob metadata and storage
- Account balances and transactions
- Namespace statistics
- Leaderboards and rankings

**Key Files:**
- `main.go` - Application entry point
- `handler/` - HTTP request handlers
- `config.go` - Configuration management
- `routes_test.go` - API route tests

### 3. Private API (`cmd/private_api`)
Internal API service with restricted access for administrative operations.

**Responsibilities:**
- Manages API keys and authentication
- Admin functions and control operations
- Internal operations not exposed publicly

**Key Files:**
- `main.go` - Application entry point
- `admin_middleware.go` - Authentication middleware
- `handler/` - Request handlers

### 4. Celestials Module (`cmd/celestials`)
Supplementary service for additional blockchain data processing.

**Responsibilities:**
- Processes celestial-specific data
- Additional analytics and computations
- Auxiliary data aggregation

### 5. Storage Layer (`internal/storage`)
Database abstraction and data persistence layer.

**Core Entities:**
- **Address** - Celestia addresses and account information
- **Balance** - Account balances and balance changes
- **Block** - Block headers, body, and metadata
- **Blob** - Blob data and references
- **Transaction** - Transaction details and status
- **Namespace** - Namespace metadata and statistics
- **Validator** - Validator information and delegation
- **Event** - Blockchain events and state changes
- **Rollup/Provider** - Rollup-specific data
- **IBC** - Inter-blockchain communication data
- **Hyperlane** - Cross-chain bridge data
- **Statistics** - Aggregated statistics and metrics

**Database Interfaces:**
Each entity has corresponding PostgreSQL repositories for CRUD operations.

**Key Features:**
- Transaction support
- Connection pooling
- Query optimization
- Partitioned tables for performance

### 6. Support Modules

#### `internal/blob`
Blob storage and retrieval abstraction.
- Local storage support
- AWS S3 support
- R2 (Cloudflare) support
- Mock implementation for testing

#### `internal/currency`
Currency and denomination handling.
- Denomination conversions
- Token metadata
- Gas price calculations

#### `internal/math`
Mathematical utilities for blockchain operations.
- Share calculations
- Time-based calculations
- Min/max operations

#### `internal/stats`
Statistics and metrics computation.
- Aggregation utilities
- Tag-based statistics
- Time-series calculations

#### `pkg/node`
Celestia node client library.
- RPC client
- Data synchronization
- Node communication protocol

#### `pkg/types`
Core type definitions.
- Domain models
- Type conversions
- Data structures

#### `pkg/indexer`
Indexer orchestration and coordination.
- Module management
- Lifecycle handling
- Error recovery

## Database Schema

The PostgreSQL database stores all indexed data with the following major tables:

- **blocks** - Block headers and metadata
- **transactions** - Transaction records
- **messages** - Individual blockchain messages
- **blobs** - Blob data and metadata
- **accounts** - Address and account information
- **balances** - Account balance records
- **validators** - Validator information
- **namespaces** - Namespace metadata
- **events** - Blockchain events
- **statistics** - Pre-aggregated statistics

### Special Features

**Materialized Views** (`database/views/`)
- Block statistics by time periods (minute, hour, day, week, month, year)
- Namespace statistics aggregations
- Rollup statistics
- Staking metrics
- IBC transfer statistics
- Validator metrics
- Leaderboards (historical and daily)

**Scheduled Functions** (`database/functions/`)
- Automatic materialized view refresh jobs
- Data maintenance tasks

**Partitioning**
- Tables are partitioned by time for better query performance
- TimescaleDB extensions enable efficient time-series queries

## Data Flow

### Block Processing Pipeline

```
1. Fetch Block from RPC
   ↓
2. Parse Block Header
   ↓
3. Process Transactions
   ├─ Extract Messages
   ├─ Calculate Balances
   └─ Update Account State
   ↓
4. Process Blobs
   ├─ Store Blob Metadata
   └─ Store Blob Content (if enabled)
   ↓
5. Update Statistics
   ├─ Block-level stats
   ├─ Namespace stats
   └─ Account stats
   ↓
6. Persist to Database
   └─ Transactional write
```

### Request Processing Flow (API)

```
1. HTTP Request arrives
   ↓
2. Rate Limiting Check
   ↓
3. API Key Validation
   ↓
4. Request Validation
   ↓
5. Query Execution
   ↓
6. Response Formatting
   ↓
7. Send JSON Response
```

## Configuration Management

Configuration is handled through:
1. **Environment Variables** - Primary configuration method
2. **YAML Config File** (`configs/dipdup.yml`) - Default settings
3. **Command-line Flags** - Runtime overrides

### Key Configuration Areas
- Database connection parameters
- Node RPC/API endpoints
- Indexing parameters (block period, bulk sizes)
- Logging levels
- Profiling settings
- API server ports and settings

## Error Handling and Recovery

- **Rollback Support** - Handles chain reorganizations
- **Graceful Shutdown** - Proper cleanup on termination
- **Sentry Integration** - Error tracking and monitoring
- **Retry Logic** - Automatic retry on transient failures
- **Context Timeouts** - Prevents hanging requests

## Performance Considerations

1. **Bulk Operations** - Configurable request bulk sizes
2. **Connection Pooling** - Efficient database connections
3. **Caching** - Cache layer for frequently accessed data (Valkey/Redis)
4. **Database Indexes** - Strategic indexing for query optimization
5. **Batch Inserts** - Group multiple records for efficiency
6. **TimescaleDB** - Time-series optimizations

## Deployment Architecture

The system uses Docker Compose for containerized deployment:

- **indexer** - Main indexing service
- **api** - REST API service
- **private-api** - Internal API service
- **celestials** - Auxiliary service
- **db** - PostgreSQL with TimescaleDB
- **cache** - Valkey/Redis cache layer

Each service is independently scalable and can be configured via environment variables.

## Integration Points

### External Systems
- **Celestia Full Node** - Block and state data source
- **Celestia Storage Node** - Blob data source
- **AWS S3** - Optional blob storage
- **Cloudflare R2** - Alternative blob storage
- **Sentry** - Error monitoring
- **Pyroscope** - Performance profiling

### Internal Integrations
- **DipDup SDK** - Indexing framework
- **Echo Framework** - HTTP server
- **Bun ORM** - Database abstraction
- **PostgreSQL/TimescaleDB** - Data persistence
- **Valkey** - Cache layer

## Testing

The codebase includes:
- Unit tests for core logic
- Integration tests for database operations
- API endpoint tests
- Fixtures for test data
- Mock implementations for external services
