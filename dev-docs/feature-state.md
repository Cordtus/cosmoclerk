# Feature State

| Feature | Contract | Status | Notes |
|---|---|---|---|
| Chain registry lookups (Rust bot) | Chain info, peers, endpoints, explorers over Telegram for all registry chains | verified | Check gate green (fmt, check, clippy, 19 tests) |
| gRPC-first queries | IBC denom, IBC route, wallet balance, ABCI via gRPC with REST/RPC fallback | verified | Polkachu endpoints preferred when present |
| Osmosis features | Pool info, incentives, price | verified | |
| Registry 0.7 fields | chain_type, description, snapshots, WSS endpoints, denom aliases in labels, full-denom display | verified | Full-denom display fixed after reviewer found unescaped MarkdownV2 parens; now on both callback and typed paths |
| Snapshot health check | Chain info lists only snapshot providers whose URL responds 2xx | verified | Probes run concurrently, 3s per-request timeout, shared client |
| Local Telegram API root | Optional `TELEGRAM_API_ROOT` pointing the bot at a self-hosted Bot API server | abandoned | Never merged; deleted with branch `local-telegram-api`. Not useful for this deployment (public API suffices). Revive by re-reading commits `d49a92e`, `20c5c11` (recoverable until reflog/GC) |
| Legacy JS/TS bot | Original Node implementation | abandoned | Branch `legacy` deleted; JS history remains reachable via `main` |
