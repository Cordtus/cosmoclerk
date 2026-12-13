# Issues

| ID | Area | Finding | Next step | Source |
|---|---|---|---|---|
| CAC-1 | CI | Public repo runs fork PR code on the self-hosted runner. `permissions: contents: read` and `timeout-minutes: 30` are now set in `ci.yml`. | Repo owner: enable GitHub setting "Require approval for all outside collaborators" for Actions. | Review, 2026-12-13 |
| CAC-2 | utils | `escape_markdown` does not escape backslashes. A backslash before a non-ASCII character in registry text can still produce a Telegram 400. | Add `\\` to the escape set and re-run the formatting tests. | Review, 2026-12-13 |

## Closed dispositions

- **local-telegram-api branch (2026-12-13)**: Deleted local/remote. Unmerged commits `d49a92e` and `20c5c11` (optional `TELEGRAM_API_ROOT` support, self-hosted Bot API server). Disposition: feature is niche ops for this project, branch was 5 months stale with rebase conflicts. Recovery: commits remain in local reflog until GC.
- **Unescaped MarkdownV2 parens in wallet balance labels (2026-12-13)**: Reviewer found `*OSMO* (`ibc/...`)` sends unescaped reserved `(` `)` outside the code entity; Telegram rejects every labeled balance with HTTP 400. Fixed with `\\(` `\\)`, tests updated, branch for no-pretty-label added. Missed by review because the merge was pushed before the reviewer pass; lesson: run the reviewer before pushing to main, not after.
