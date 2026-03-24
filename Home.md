# Celestia Indexer

A Go-based blockchain indexer and REST API for the [Celestia](https://celestia.org) Data Availability network. Indexes blocks, transactions, messages, events, blobs, namespaces, validators, governance, IBC, Hyperlane, and rollups into PostgreSQL (TimescaleDB) and exposes them via a public Echo HTTP/WebSocket API and a private admin API.

## Documentation

### Getting Started

- [Quick Start](Quick-start) — get running in 5 minutes with Docker Compose

### Core Documentation

- [Architecture](Architecture) — system design, components, data flow, and indexer pipeline
- [Development](Development) — local setup, configuration, testing, and debugging

### Contributing

- [Contributing](Contributing) — project structure, code style, workflow, and adding new entities

## Public APIs

| Network | Base URL |
|---------|----------|
| Mainnet | `https://api-mainnet.celenium.io/v1` |
| Mocha (testnet) | `https://api-mocha.celenium.io/v1` |
| Arabica (devnet) | `https://api-arabica.celenium.io/v1` |

Interactive API documentation: [api-docs.celenium.io](https://api-docs.celenium.io)

## Quick Links

- [GitHub Repository](https://github.com/celenium-io/celestia-indexer)
- [Issue Tracker](https://github.com/celenium-io/celestia-indexer/issues)
- [Discord](https://discord.gg/3k83Przqk8)
