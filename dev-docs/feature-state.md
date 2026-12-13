# Feature State

| Feature | Contract | Status | Notes |
|---|---|---|---|
| Chain registry lookups (Rust bot) | Chain info, peers, endpoints, explorers over Telegram for all registry chains | verified | `main` tip 9fee852; check gate green (fmt, check, clippy, 18 tests) |
| gRPC-first queries | IBC denom, IBC route, wallet balance, ABCI via gRPC with REST/RPC fallback | verified | Polkachu endpoints preferred when present |
| Osmosis features | Pool info, incentives, price | verified | |
| Registry 0.7 fields | chain_type, description, snapshots, WSS endpoints, denom aliases in labels, full-denom display | verified | Merged from migrate/self-hosted (PR #10 closed unmerged, work consolidated directly to main) |
| Local Telegram API root | Optional `TELEGRAM_API_ROOT` pointing the bot at a self-hosted Bot API server | abandoned | Never merged; deleted with branch `local-telegram-api`. Not useful for this deployment (public API suffices). Revive by re-reading commits `d49a92e`, `20c5c11` (recoverable until reflog/GC) |
| Legacy JS/TS bot | Original Node implementation | abandoned | Branch `legacy` deleted; JS history remains reachable via `main` |
