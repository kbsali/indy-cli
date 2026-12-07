# TODO

## Indy API drift (2026-12)

- [ ] Confirm `vat` (`POST /transactions/:id/vat`) and `split`
      (`POST /transactions/manual/:id`) still work after the API change: they
      write to the books, so test on the next real edit Kevin approves (agent).
- [ ] `vatType` filter: the SPA expands `fr` to 2 values; check which, if
      `--vat-type fr` misses rows (agent).
- [x] 2026-12-07 `list`/`get` moved to `POST /api/transactions` with
      `uiFilterDesc` (fix/transactions-list-endpoint)
