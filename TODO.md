# TODO

## Indy API drift (2026-12)

- [ ] `split` (`POST /transactions/manual/:id`) is untested since the API
      change and likely moved: the SPA now builds a `uiTransactionDesc` body
      (`transactions.api.model-*.js`, `PATCH /api/accounting/transactions/:transactionId`).
      Port it on the next real split Kevin approves (agent).
- [ ] `vatType` filter: the SPA expands `fr` to 2 values; check which, if
      `--vat-type fr` misses rows (agent).
- [x] 2026-12-07 `vat` moved to
      `PUT /api/accounting/transactions/:id/subdivisions/:sid/vat` with
      `newVat: { type, rate }`, `--type` added (fix/vat-endpoint)
- [x] 2026-12-07 `list`/`get` moved to `POST /api/transactions` with
      `uiFilterDesc` (fix/transactions-list-endpoint)
