# Quick Start Guide

Get the Celestia Indexer running in minutes.

## 5-Minute Setup (Docker Compose)

### Prerequisites

- Docker & Docker Compose installed
- 16GB RAM available
- 3TB free disk space

### Step 1: Clone Repository

```bash
git clone https://github.com/celenium-io/celestia-indexer.git
cd celestia-indexer
```

### Step 2: Create Environment File

```bash
cp .env.example .env
```

Edit `.env` and add your Celestia node information:

```env
# Celestia Node (required)
CELESTIA_NODE_URL=http://localhost:26657
CELESTIA_NODE_API_URL=http://localhost:1317
CELESTIA_DAL_API_URL=http://localhost:7654
CELESTIA_NODE_AUTH_TOKEN=xxx

# Database (defaults work locally)
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres123
```

**Getting your Node Token:**

If running a Celestia full node:

```bash
celestia full auth read
```

### Step 3: Start Services

```bash
docker-compose up -d
```

This starts:
- PostgreSQL database (localhost:5432)
- Valkey cache (localhost:6379)  
- Indexer (indexing blocks)
- API (localhost:9876)
- Private API (localhost:9877)

### Step 4: Verify Everything Works

```bash
# Check service status
docker-compose ps

# View indexer logs
docker-compose logs -f indexer

# Query head
curl http://localhost:9876/v1/head
```

**Expected response:**
```json
{
    "id": 1,
    "version": 6,
    "name": "celestia_indexer",
    "chain_id": "celestia",
    "last_height": 8901917,
    "hash": "4fc1d2443a4bd47cff73e8d7f89c0b105f9b1cb2a25eab5c443ab51b812c0972",
    "last_time": "2025-12-11T13:18:02.074634Z",
    "total_tx": 44478951,
    "total_accounts": 1677056,
    "total_fee": "371369843728",
    "total_blobs_size": 3330685883684,
    "total_proposals": 8,
    "total_validators": 283,
    "total_supply": "1157137007827786",
    "total_voting_power": "436808778",
    "total_namespaces": 1033,
    "total_ibc_clients": 148,
    "synced": true
}
```

## Common Operations

### View Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f indexer
docker-compose logs -f api
docker-compose logs -f db

# Last 100 lines, follow
docker-compose logs --tail=100 -f
```

### Access Database

```bash
# Connect directly
docker-compose exec db psql -U postgres -d celestia

# Common queries
psql> SELECT COUNT(*) FROM blocks;
psql> SELECT COUNT(*) FROM transactions;
psql> SELECT COUNT(*) FROM blobs;
```

### Stop Services

```bash
# Stop all services (keeps data)
docker-compose down

# Stop and remove volumes (deletes data)
docker-compose down -v
```

### Restart Services

```bash
# Restart all
docker-compose restart

# Restart specific service
docker-compose restart indexer
docker-compose restart api
```

### View Configuration

```bash
# Show current environment
docker-compose config

# Show service ports
docker-compose ps
```

## API Quick Examples

### Get Latest Blocks

```bash
curl http://localhost:9876/v1/blocks
```

### Get Block by Height

```bash
curl http://localhost:9876/v1/blocks/100000
```

### Get Address Info

```bash
curl http://localhost:9876/v1/address/celestia1abc123...
```

### Get Block Transactions

```bash
curl "http://localhost:9876/v1/blocks/100000/txs"
```

### Get Namespaces

```bash
curl http://localhost:9876/v1/namespaces
```

### API Documentation

```
http://localhost:9876/v1/docs
```

## Troubleshooting

### Services Won't Start

**Check logs:**
```bash
docker-compose logs
```

**Common causes:**
- Port already in use (change in `docker-compose.yml`)
- Not enough disk space
- Not enough memory
- Celestia node unavailable

### Database Connection Error

```bash
# Check if database is running
docker-compose ps db

# Restart database
docker-compose restart db

# Check database logs
docker-compose logs db
```

### Indexer Not Progressing

```bash
# Check indexer logs
docker-compose logs -f indexer

# Verify Celestia node is accessible
curl http://localhost:26657/status

# Check database for blocks
docker-compose exec db psql -U postgres -d celestia -c \
  "SELECT COUNT(*) FROM blocks;"
```

### API Returns 500 Error

```bash
# Check API logs
docker-compose logs -f api

# Restart API
docker-compose restart api

# Verify database connectivity
docker-compose exec api psql -h db -U postgres -d celestia -c "SELECT 1;"
```

### High Memory Usage

```bash
# Check which service uses most memory
docker stats

# Reduce memory allocation
# Edit docker-compose.yml:
# services:
#   indexer:
#     deploy:
#       resources:
#         limits:
#           memory: 4G

docker-compose restart
```

## Performance Tuning

### For Faster Indexing

Edit `.env`:

```env
# Increase bulk size (more data per request)
INDEXER_REQUEST_BULK_SIZE=20
```

Restart:
```bash
docker-compose restart indexer
```

### For Better API Performance

```env
# Enable caching
CACHE_ENABLED=true

# Increase connection pool
DB_MAX_CONNECTIONS=100
```

Restart:
```bash
docker-compose restart api
```

## Next Steps

### Development

To develop locally:

```bash
# Prerequisites
# - Go 1.25+
# - PostgreSQL running

# Start only database and cache
docker-compose up -d db cache

# Run indexer locally
cd cmd/indexer && go run . -c ../../configs/dipdup.yml

# In another terminal, run API
cd cmd/api && go run . -c ../../configs/dipdup.yml

# In another terminal, run private API
cd cmd/private_api && go run . -c ../../configs/dipdup.yml
```

### Production Deployment

For production setup, see [DEPLOYMENT.md](DEPLOYMENT.md).

Key differences:
- Use managed PostgreSQL (AWS RDS, etc.)
- Use managed Redis (ElastiCache, etc.)
- Enable monitoring and alerting
- Configure backups and recovery
- Use load balancers for APIs
- Set up proper security groups
- Enable TLS/SSL for all connections

## Common Configuration Changes

### Change API Port

Edit `docker-compose.yml`:

```yaml
api:
  ports:
    - "127.0.0.1:8080:9876"  # Changed from 9876 to 8080
```

Then access at: `http://localhost:8080`

### Use Existing PostgreSQL

Edit `docker-compose.yml` and `.env`:

Remove `db` service from `docker-compose.yml`:
```yaml
# Remove the db service entirely
```

Edit `.env`:
```env
POSTGRES_HOST=your-postgres-host.com
POSTGRES_PORT=5432
POSTGRES_USER=your_user
POSTGRES_PASSWORD=your_password
POSTGRES_DB=your_db
```

### Enable Sentry Error Tracking

Add to `.env`:

```env
SENTRY_DSN=https://xxx@sentry.io/12345
SENTRY_ENVIRONMENT=production
```

### Enable Profiling

Add to `.env`:

```env
PYROSCOPE_ENABLED=true
PYROSCOPE_URL=http://localhost:4040
```

## Getting Help

- **Documentation**: https://api-docs.celenium.io/
- **Celestia Docs**: https://docs.celestia.org/
- **GitHub Issues**: https://github.com/celenium-io/celestia-indexer/issues

## What's Running?

After `docker-compose up -d`:

| Service | URL | Purpose |
|---------|-----|---------|
| API | http://localhost:9876 | REST API for blockchain data |
| Swagger | http://localhost:9876/swagger/ | API documentation |
| Private API | http://localhost:9877 | Admin operations |
| Database | localhost:5432 | PostgreSQL |
| Cache | localhost:6379 | Valkey/Redis |

## Useful Commands

```bash
# Full system restart
docker-compose down && docker-compose up -d

# View real-time metrics
docker stats

# Check service health
docker-compose ps

# Force rebuild images
docker-compose build --no-cache

# Prune unused Docker resources
docker system prune -a

# Export database
docker-compose exec db pg_dump -U postgres celestia > backup.sql

# Restore database
docker-compose exec -T db psql -U postgres celestia < backup.sql
```

**Ready to get started?** Run `docker-compose up -d` and access your API at `http://localhost:9876`!
