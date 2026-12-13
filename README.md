# CosmoClerk

#### A Telegram bot-wrapper for [Cosmos Chain-Registry](https://github.com/cosmos/chain-registry)

***

Working version -- [here](https://t.me/Cosmos_Directory_bot)

Rust implementation of the CosmoClerk Telegram bot using the [chain-registry-rust](https://github.com/Cordtus/chain-registry-rust) crate. Chain data is fetched on demand with a built-in 30-minute TTL cache instead of cloning the whole registry, keeping the binary self-contained with a low memory footprint.

## Features

Core bot features:

-  Chain selection with pagination
-  Chain info display (ID, name, type, RPC, REST, GRPC, description, snapshot providers)
-  Peer nodes listing
-  Endpoints display (RPC, REST, GRPC, WSS, EVM RPC where available)
-  Block explorers
-  gRPC-first IBC denomination lookup with REST fallback
-  gRPC-first IBC route lookup by channel with REST fallback
-  gRPC-first wallet balance lookup with IBC denom resolution
-  Polkachu node installation guide links for supported chains
-  Osmosis-specific features:
  - Pool info
  - LP incentive gauges and concentrated liquidity incentive records
  - Price info

## Usage

- type `/start` or `/restart` to clear the current session and open the chains menu again
- type any chain name as labelled on [Cosmos-Chain-Registry](https://github.com/cosmos/chain-registry)
- choose from one of the menu options

## Setup

1. Create a `.env` file based on `.env.example`:
```bash
cp .env.example .env
# Edit .env and add your Telegram bot token
```

2. Build the project:
```bash
cargo build --release
```

3. Run the bot:
```bash
cargo run --release
```

## Development

```bash
# Run with debug logging
RUST_LOG=debug cargo run

# Run the full local pre-build gate
./scripts/check.sh

# Build with pre-build checks
./scripts/build.sh
```

## Architecture

- `src/main.rs` - Entry point
- `src/bot.rs` - Bot state machine and dialogue handling
- `src/handlers.rs` - Message and callback handlers
- `src/cache.rs` - Registry data caching layer
- `src/utils.rs` - gRPC, REST, IBC, Osmosis, and formatting helpers
- `src/commands.rs` - Bot command definitions

Direct Cosmos SDK queries prefer chain-registry gRPC endpoints, with Polkachu
endpoints tried first when present. REST/RPC is retained as fallback for chains
or modules where gRPC is unavailable.

## Dependencies

- `teloxide` - Telegram bot framework
- `cosmos-chain-registry` - Cosmos chain registry API
- `tokio` - Async runtime
- `reqwest` - HTTP client
- `dashmap` - Concurrent hashmap for caching

## Deployment

The compiled binary is self-contained and can be deployed anywhere. For the
standard systemd/LXC deployment used by this repo, keep the bot token in
`/etc/cosmoclerk/.env` on the target and run:

```bash
DEPLOY_TARGET=tgbot ./scripts/deploy.sh
```

`scripts/deploy.sh` builds the release binary, pushes it to
`/usr/local/bin/cosmoclerk`, installs `cosmoclerk.service`, restarts the service,
checks that it is active, and prints recent logs. It does not copy `.env` or any
secret material.

For a generic host, run `./scripts/build.sh` and copy
`target/release/cosmoclerk` plus `cosmoclerk.service` using your host's release
process.

## Docker

```dockerfile
FROM rust:1-bookworm AS builder
WORKDIR /app
COPY . .
RUN cargo build --release

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/target/release/cosmoclerk /usr/local/bin/
CMD ["cosmoclerk"]
```
