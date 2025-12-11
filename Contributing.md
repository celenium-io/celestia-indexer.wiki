# Contributing & Project Structure

## Project Structure

### Directory Organization

```
celestia-indexer/
├── adr/                          # Architecture Decision Records
│   ├── adr-template.md          # Template for new ADRs
│   └── adr-*.md                 # Decision records
│
├── build/                        # Build configurations
│   ├── api/Dockerfile           # API service Docker image
│   ├── indexer/Dockerfile       # Indexer service Docker image
│   ├── private_api/Dockerfile   # Private API Docker image
│   └── celestials/Dockerfile    # Celestials service Docker image
│
├── cmd/                          # Application entry points
│   ├── api/
│   │   ├── main.go              # API server entry point
│   │   ├── init.go              # Initialization logic
│   │   ├── config.go            # Configuration parsing
│   │   ├── routes_test.go       # Route tests
│   │   ├── sentry_middleware.go # Error tracking
│   │   ├── timeout.go           # Timeout handling
│   │   ├── handler/             # HTTP request handlers
│   │   ├── bus/                 # Event bus
│   │   ├── cache/               # Caching layer
│   │   ├── docs/                # Swagger docs
│   │   ├── gas/                 # Gas estimation
│   │   ├── hyperlane/           # Hyperlane integration
│   │   ├── ibc_relayer/         # IBC relay logic
│   │   ├── markdown/            # Markdown rendering
│   │   └── assets/              # Static assets
│   │
│   ├── indexer/
│   │   ├── main.go              # Indexer entry point
│   │   └── init.go              # Initialization
│   │
│   ├── private_api/
│   │   ├── main.go              # Private API entry point
│   │   ├── init.go              # Initialization
│   │   ├── config.go            # Configuration
│   │   ├── admin_middleware.go  # Auth middleware
│   │   └── handler/             # Admin handlers
│   │
│   └── celestials/
│       ├── main.go              # Celestials entry point
│       └── init.go              # Initialization
│
├── configs/                      # Configuration files
│   └── dipdup.yml               # Main configuration (DipDup format)
│
├── database/                     # Database scripts
│   ├── views/                   # Materialized views
│   │   ├── 00_block_stats_*.sql
│   │   ├── 01_namespace_stats_*.sql
│   │   ├── 02_rollup_stats_*.sql
│   │   ├── 03_staking_*.sql
│   │   ├── 04_leaderboard*.sql
│   │   └── ...
│   │
│   └── functions/               # Database functions
│       ├── 00_add_view_refresh_job.sql
│       ├── 01_refresh_materialized_view.sql
│       └── 02_add_job_refresh_materialized_view.sql
│
├── internal/                    # Internal packages (not exported)
│   ├── blob/
│   │   ├── storage.go          # Blob storage interface
│   │   ├── storage_test.go     # Storage tests
│   │   ├── celenium.go         # Celenium storage impl
│   │   ├── r2.go               # Cloudflare R2 impl
│   │   ├── s3.go               # AWS S3 implementation
│   │   └── mock.go             # Mock for testing
│   │
│   ├── currency/
│   │   ├── currency.go         # Currency utilities
│   │   └── currency_test.go    # Currency tests
│   │
│   ├── math/
│   │   ├── shares.go           # Share calculations
│   │   ├── shares_test.go      # Share tests
│   │   ├── time.go             # Time utilities
│   │   └── min.go              # Min operation
│   │
│   ├── profiler/
│   │   └── profiler.go         # Profiling integration
│   │
│   ├── stats/
│   │   ├── tags.go             # Tag statistics
│   │   ├── tags_test.go        # Tag tests
│   │   └── types.go            # Statistics types
│   │
│   ├── storage/                # Database abstraction layer
│   │   ├── address.go          # Address queries
│   │   ├── balance.go          # Balance queries
│   │   ├── blob_log.go         # Blob log queries
│   │   ├── block.go            # Block queries
│   │   ├── transaction.go      # Transaction queries
│   │   ├── message.go          # Message queries
│   │   ├── namespace.go        # Namespace queries
│   │   ├── validator.go        # Validator queries
│   │   ├── event.go            # Event queries
│   │   ├── state.go            # State queries
│   │   ├── ibc_*.go            # IBC queries
│   │   ├── hl_*.go             # Hyperlane queries
│   │   ├── postgres/           # PostgreSQL implementation
│   │   │   └── *.go            # Repository implementations
│   │   ├── types/              # Type definitions
│   │   │   └── *.go            # Entity types
│   │   ├── errors.go           # Storage errors
│   │   ├── constant.go         # Constants
│   │   ├── generic.go          # Generic queries
│   │   ├── views.go            # View queries
│   │   ├── mock/               # Mock implementations
│   │   ├── constant_test.go    # Constant tests
│   │   └── namespace_test.go   # Namespace tests
│   │
│   └── test_suite/             # Test utilities
│       └── suite.go            # Test base classes
│
├── pkg/                        # Public packages (can be imported)
│   ├── indexer/
│   │   ├── indexer.go          # Indexer orchestration
│   │   ├── module.go           # Module interface
│   │   └── ...
│   │
│   ├── node/
│   │   ├── client.go           # Node RPC client
│   │   ├── blocks.go           # Block fetching
│   │   ├── transactions.go     # Transaction fetching
│   │   └── ...
│   │
│   └── types/
│       ├── block.go            # Block types
│       ├── transaction.go      # Transaction types
│       └── ...
│
├── test/                       # Test fixtures and data
│   ├── data/                  # Test data files
│   ├── json/                  # JSON test fixtures
│   └── newman/                # Postman tests
│
├── .env.example               # Environment template
├── .gitignore                 # Git ignore rules
├── docker-compose.yml         # Container orchestration
├── go.mod                     # Go module definition
├── go.sum                     # Go dependencies lock
├── Makefile                   # Build automation
├── HEADER                     # License header
├── LICENSE                    # MIT License
├── README.md                  # Project overview
└── init.dev.sh               # Development initialization
```

## Code Organization Principles

### Internal vs Public

- **`internal/`** - Packages not meant for external use (cannot be imported)
- **`pkg/`** - Public packages that can be imported by other projects
- **`cmd/`** - Executable applications (not importable)

### Layered Architecture

1. **Commands** (`cmd/`) - Application entry points
2. **Business Logic** (`pkg/`) - Core algorithms and logic
3. **Data Access** (`internal/storage/`) - Database queries
4. **Utilities** (`internal/`) - Math, currency, profiling, etc.

## Code Style Guide

### Go Conventions

Follow standard Go practices:

```bash
# Format code
go fmt ./...

# Run linter
golangci-lint run

# Run tests
go test ./...
```

### Naming Conventions

**Packages:**
```go
// Short, lowercase, no underscores
package storage
package blob
package types
```

**Functions/Methods:**
```go
// Exported (public): Capitalized
func NewRepository(db *sql.DB) *Repository {}

// Unexported (private): lowercase
func (r *Repository) getBlocks() []Block {}
```

**Constants:**
```go
const (
    // Exported
    DefaultBlockPeriod = 15

    // Unexported
    maxConnections = 100
)
```

**Variables:**
```go
// Struct field names are capitalized
type Block struct {
    Height    int64
    Hash      string
    Timestamp time.Time
}
```

### Error Handling

```go
import "github.com/pkg/errors"

// Wrap errors with context
if err != nil {
    return errors.Wrap(err, "failed to fetch block")
}

// Create errors with context
return errors.New("invalid address format")
```

### Testing

Test files follow naming convention: `*_test.go`

```go
func TestBlockRepository_GetByHeight(t *testing.T) {
    // Arrange
    suite := testSuite.NewStorageSuite(t)
    defer suite.Close()

    // Act
    block, err := suite.Repository.GetBlock(context.Background(), 100)

    // Assert
    require.NoError(t, err)
    require.NotNil(t, block)
    require.Equal(t, int64(100), block.Height)
}
```

### Comments

```go
// Package storage provides database abstraction layer.
package storage

// Repository provides methods to access blockchain data.
type Repository interface {
    // GetBlock returns a block by height.
    GetBlock(ctx context.Context, height int64) (*Block, error)
}
```

## Contributing Workflow

### 1. Fork & Clone

```bash
# Fork repository on GitHub
# Clone your fork
git clone https://github.com/YOUR_USERNAME/celestia-indexer.git
cd celestia-indexer
```

### 2. Create Feature Branch

```bash
git checkout -b feature/your-feature-name
```

Branch naming:
- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation
- `refactor/` - Code improvements
- `test/` - Test additions

### 3. Make Changes

```bash
# Make your changes
vim internal/storage/address.go

# Run tests
make test

# Check code quality
make lint

# Format code
go fmt ./...
```

### 4. Commit Changes

Write meaningful commit messages:

```bash
git add .
git commit -m "feat: add address filtering to API

- Implement filtering by balance range
- Add new database index for performance
- Add comprehensive test coverage
- Update API documentation
"
```

Commit message format:
```
type(scope): subject

body

footer
```

Types:
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation
- `style` - Code style
- `refactor` - Refactoring
- `perf` - Performance
- `test` - Tests

### 5. Push & Create Pull Request

```bash
git push origin feature/your-feature-name
```

Then create a PR on GitHub with:
- Clear title
- Description of changes
- Link to related issues
- Screenshots/examples if applicable

### 6. Review & Merge

- Address review comments
- Keep PR updated with main branch
- Ensure CI checks pass
- Get approval from maintainers

## Development Workflow

### Setting Up Development Environment

```bash
# Initialize dev environment
make init

# Start database and cache only
docker-compose up -d db cache

# Run indexer locally
make indexer

# In another terminal, run API
make api
```

### Useful Make Commands

```bash
make init          # Initialize development
make indexer       # Run indexer
make api           # Run API
make private_api   # Run private API
make celestials    # Run celestials service
make build         # Build all binaries
make lint          # Run linter
make test          # Run tests
make gc m="msg"    # Lint, test, and commit
make generate      # Generate code
```

### Database Development

```bash
# Connect to database
docker-compose exec db psql -U postgres -d celestia

# View tables
\dt

# View materialized views
\dm

# Quit
\q
```

### Writing Tests

```go
// tests use testify/assert and testify/require
func TestNewAddress(t *testing.T) {
    // Create test database
    db := setupTestDB(t)
    defer db.Close()

    // Create repository
    repo := NewRepository(db)

    // Test
    addr, err := repo.GetAddress(ctx, "celestia1abc...")
    require.NoError(t, err)
    assert.NotNil(t, addr)
}
```

## Code Review Checklist

When reviewing PRs, check:

- [ ] Code follows Go conventions
- [ ] Tests are included and pass
- [ ] Documentation is updated
- [ ] Linting passes (`golangci-lint`)
- [ ] No hardcoded values or secrets
- [ ] Error handling is proper
- [ ] Performance implications considered
- [ ] Database schema changes documented
- [ ] API changes documented
- [ ] Breaking changes noted

## Documentation Standards

### API Documentation

Use Swagger comments for endpoints:

```go
// @Summary Get block by height
// @Tags Block
// @Produce json
// @Param height path integer true "Block Height"
// @Success 200 {object} Block
// @Failure 404 {object} ErrorResponse
// @Router /v1/blocks/{height} [get]
func (h *Handler) GetBlock(c echo.Context) error {
    // implementation
}
```

### Code Documentation

Document public functions:

```go
// GetBlock retrieves a block by its height from the database.
// Returns ErrNotFound if the block doesn't exist.
func (r *Repository) GetBlock(ctx context.Context, height int64) (*Block, error) {
    // implementation
}
```

### Markdown Documentation

- Use clear headings and hierarchy
- Include code examples
- Add table of contents for long documents
- Link to related documentation
- Keep examples working and up-to-date

## Performance Profiling

```bash
# CPU profiling
go test -cpuprofile=cpu.prof ./...
go tool pprof cpu.prof

# Memory profiling
go test -memprofile=mem.prof ./...
go tool pprof mem.prof

# Benchmarks
go test -bench=. -benchmem ./...
```

## Security Considerations

When contributing:

1. **Don't commit secrets** - Use `.env.example` template
2. **Validate inputs** - Never trust user input
3. **SQL injection** - Use parameterized queries
4. **Authentication** - Check API key validation
5. **Rate limiting** - Respect rate limits
6. **Error messages** - Don't leak internal details
7. **Logging** - Don't log sensitive data
8. **Dependencies** - Keep dependencies up-to-date

## Resources

- **Go Documentation**: https://go.dev/doc/
- **Celestia Docs**: https://docs.celestia.org/
- **Echo Framework**: https://echo.labstack.com/
- **PostgreSQL Docs**: https://www.postgresql.org/docs/

## Getting Help

- **GitHub Issues**: Ask questions in issues
- **Discussions**: Use GitHub Discussions for ideas

---

Thank you for contributing to Celestia Indexer!
