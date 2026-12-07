# Indy web API — transactions, receipts, VAT

Reverse-engineered from the `app.indy.fr` SPA bundles (release `5feaba9f`, captured 2026-09-08)
plus live request capture on `https://app.indy.fr/transactions`. Unofficial and unversioned:
Indy can change any of it without notice.

## Transport and auth

| Item | Value |
|---|---|
| Base URL | `https://app.indy.fr/api` (axios `baseURL: "/api"`) |
| Auth (current) | **HttpOnly session cookie `__Http-sid`** — the `enableClientInternalAuthSession` feature flag is on in production, so the SPA sends no bearer token |
| Auth (legacy path) | `Authorization: Bearer <Firebase ID token>`, used only while that flag is off |
| Org scoping | `x-organisation-id`, `x-active-organisation-id` — read from `sessionStorage`, set only when an accountant impersonates an organisation (`?imiter=`) |
| Client tags | `x-client-app-type`, `x-client-session-id`, `x-client-tab-id`, `x-client-release` |
| Optional | `x-sudo-token` (support impersonation), `x-request-id` (receipt upload idempotency) |
| Array params | `qs` with `arrayFormat: "brackets"` → `categories[]=606100&categories[]=613200` |

Verified against production on 2026-09-08, same endpoint, same valid Firebase token:

| Request | Result |
|---|---|
| Bearer only, `credentials: "omit"` | `401 {"code":"auth.unauthorized"}` |
| Session cookie `__Http-sid` only | `200` |
| Cookie + bearer | `200` |

So a script must carry the session cookie of a logged-in browser session, or log in itself
via `POST /api/auth/login` `{ email, password, turnstileToken, mfaVerifyPayload, h: false }`,
which sets the cookie (Turnstile captcha and MFA apply). Related routes: `/api/auth/sign-out`,
`/api/auth/exchange-sso`, `/api/auth/oauth/login/{google,apple}/redirect`,
`/api/auth/verify-auto-login-code`.

```mermaid
sequenceDiagram
    participant C as Client
    participant API as app.indy.fr/api
    C->>API: POST /auth/login { email, password, turnstileToken }
    API-->>C: Set-Cookie: __Http-sid=… (HttpOnly)
    C->>API: POST /transactions { uiFilterDesc, uiPaginationDesc }<br/>Cookie: __Http-sid=…
    API-->>C: { transactions, totalMatchingTransactionsCount, subdivisionResourceLinks }
    Note over C,API: Firebase ID token alone -> 401 auth.unauthorized
```

## 1. Listing and filtering transactions

`POST /api/transactions` (since 2026-12; `GET /api/transactions/transactions-list`
now answers `404 app.route.not_found`). Found in the SPA bundle (`index-*.js`,
functions building `uiFilterDesc` and calling `postRequest("/api/transactions")`).

Body:

```json
{
  "uiFilterDesc": { "period": { "startDate": "2026-11-01", "endDate": "2026-11-30" } },
  "uiPaginationDesc": { "type": "pageIndex", "pageIndex": 1 },
  "withTotal": true
}
```

`uiFilterDesc` keys (all optional; the CLI's `toFilterDesc` maps its flags to them):

| Key | Type | Notes |
|---|---|---|
| `period` | `{ startDate, endDate }` `YYYY-MM-DD` | inclusive range |
| `fullText` | string | full-text on description |
| `accountingAccountNumber` | string[] | accounting account numbers (e.g. `626100`) |
| `bankAccountIds` | string[] | from the filters endpoint |
| `transactionTypes` | string[] | from the filters endpoint |
| `amountInCentsRange` | `{ above?, under?, displayIncomeExpense? }` | cents; `income` \| `expense` |
| `hasReceipts` | `yes` \| `no` | `no` = "Sans justificatif" |
| `transactionIsDeleted` | `yes` \| `both` | omitted = not deleted |
| `transactionIsVerified` | `yes` \| `no` | "transaction vérifiée" toggle |
| `vatType` | string[] | VAT nature filter (the SPA expands `fr` to 2 values) |
| `vatRate` | int[] | **basis points**: `2000` = 20 % |

`uiPaginationDesc` is `{ type: "pageIndex", pageIndex }` (1-based, **30 per
page**), or `{ type: "cursor", after }` behind the SPA's
`transactionsCursorPagination` feature flag.

Response:

```json
{
  "transactions": [ { "transactionId": "...", "date": "2026-11-27", "description": "...",
                      "totalAmountInCents": -26826, "isVerified": false, "isDeleted": false,
                      "transactionType": "bank", "bankAccountId": "...", "receiptIds": [],
                      "subdivisions": [
                        { "subdivisionId": "...", "subdivisionType": "contrepartie",
                          "amountInCents": 26826, "accountingAccountNumber": "512001",
                          "vat": { "type": "fr", "rate": 0, "amountInCents": 0 } },
                        { "subdivisionId": "...", "subdivisionType": "categorie",
                          "amountInCents": -26826, "accountingAccountNumber": "625100",
                          "vat": { "type": "toBeDefined", "rate": 0, "amountInCents": 0 } } ] } ],
  "subdivisionResourceLinks": {},
  "totalMatchingTransactionsCount": 260
}
```

- `totalMatchingTransactionsCount` is the count **after** filtering, sent only
  with `withTotal: true`. With `withTotal: false` the response carries
  `hasMoreTransactions` and `nextCursor` instead.
- `subdivisionType`: `contrepartie` is the bank side (not editable),
  `categorie` the booked lines. `vat.type` `toBeDefined` = "TVA à définir".
- `GET /api/accounting/transactions/:id` returns the same transaction model,
  unwrapped.
- The CLI maps this model back to its own `Transaction` shape
  (`fromApiTransaction`): `_id`, `amountInCents`, `subdivisions[].id`,
  `tva_rate` (null when to be defined), `modifiable`.

Companion endpoints:

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/transactions/transactions-list-filters` | filter vocabulary: `allowedDates`, `bankAccounts`, `transactionTypes`, `categories`, `rangePresets`, `hasVatFilters` |
| POST | `/api/accounting/transactions/summary` | totals for the same filter set (different body shape, see below) |
| GET | `/api/transactions/transactions-pending-list` | pending (not yet booked) transactions |
| GET | `/api/transactions/to-categorize-count` | badge counter |
| GET | `/api/transactions/transactions-bound-dates?from[]=bankConnector` | min/max available dates |
| GET | `/api/transactions/:transactionId/history` | audit trail |
| GET | `/api/transactions/:transactionId/similar?accountingAccountNumber=` | similar transactions (bulk recategorisation) |
| POST | `/api/transactions/get-matching-receipts` | body `{ transactionIds: [...] }` |
| POST | `/api/transactions/get-matching-invoices` | body `{ transactionIds: [...] }` |
| DELETE | `/api/transactions/:transactionId` | soft delete |
| POST | `/api/transactions/:transactionId/resurrect` | undelete |

The summary endpoint uses a **different (snake-ish) filter body**, not the list query params:

```json
{
  "period": { "startDate": "2026-01-01", "endDate": "2026-03-31" },
  "accountingAccountNumber": ["626100"],
  "hasReceipts": "no",
  "vatType": [], "vatRate": [2000],
  "amountInCentsRange": { "above": 1000, "under": 500000, "displayIncomeExpense": "expense" },
  "fullText": "free",
  "bankAccountIds": [], "transactionTypes": [],
  "transactionIsDeleted": "both", "transactionIsVerified": "yes"
}
```

## 2. Receipts (justificatifs)

| Method | Path | Body / query | Purpose |
|---|---|---|---|
| GET | `/api/receipts/transaction` | `?transactionId=` (or `pendingTransactionId` + `pendingTransactionOrigin`) | receipts attached to a transaction |
| POST | `/api/receipts` | `multipart/form-data` field `file`; query `transactionId` (or the pending pair) | **upload + attach in one call** |
| PUT | `/api/receipts/:receiptId/transaction` | `{ transactionId, applyReceiptData }` | attach an existing receipt |
| POST | `/api/receipts/:receiptId/detach` | `{ transactionId }` (or the pending pair); an empty body is a 400 | detach, keep the receipt |
| DELETE | `/api/receipts/:receiptId` | — | delete the receipt |
| PUT | `/api/receipts/:receiptId/apply-receipt-data-to-transaction` | — | push OCR amount/date/VAT onto the transaction |
| GET | `/api/receipts/unpaired` | — | receipts with no transaction |
| GET | `/api/receipts/:receiptId/matching-transactions` | — | suggestions for one receipt |
| PUT | `/api/receipts/:receiptId/receipt-data` | `{ receiptData, isVatDisabled }` | correct the OCR result |
| GET | `/api/receipts/:receiptId` | — | single receipt |
| POST | `/api/transactions/manual/create-from-receipt` | `{ receiptId, isExpense, description, accountingAccountNumber, isInCash }` | create a transaction from an orphan receipt |

Upload details, as the SPA does it:

```
POST /api/receipts?transactionId=<id>
Content-Type: multipart/form-data; boundary=...
x-request-id: <client uuid>

--boundary
Content-Disposition: form-data; name="file"; filename="facture.pdf"
Content-Type: application/pdf
...
```

Response: `{ receipt: {...}, transaction: {...} }`. The receipt object carries `pdf`/`image`
URLs, `pairingStatus`, `receiptData` (OCR: `date`, `amountInCents`, `description`,
`vat[] {rate, baseHt, vatAmountInCents}`, `polygons`) and
`canApplyVatReceiptDataToTransaction`.

Error codes worth handling: **415** unsupported type (only PNG/JPG/PDF), **413** file too large.

```mermaid
flowchart LR
    A[Pick file] --> B["POST /api/receipts?transactionId=…<br/>multipart field: file"]
    B --> C{OCR VAT found<br/>and applicable?}
    C -- yes --> D["PUT /api/receipts/:id/apply-receipt-data-to-transaction"]
    C -- no --> E[Done]
    D --> E
    E --> F{Wrong transaction?}
    F -- yes --> G["POST /api/receipts/:id/detach"]
    G --> H["PUT /api/receipts/:id/transaction<br/>{ transactionId, applyReceiptData }"]
```

## 3. Editing VAT

Two paths, depending on the granularity.

### 3a. Quick VAT change on one subdivision

`PUT /api/accounting/transactions/:transactionId/subdivisions/:subdivisionId/vat`
(since 2026-12; `POST /api/transactions/:transactionId/vat` now answers
`404 app.route.not_found`)

```json
{ "newVat": { "type": "fr", "rate": 2000 } }
```

`rate` is in **basis points** (2000 = 20 %, 1000 = 10 %, 550 = 5,5 %, 0 = exonéré).
`type` is one of `fr`, `eu`, `not-eu`, `oss`, `autoliquidation-fr`,
`toBeDefined` ("TVA à définir", sent with rate 0). Intra-EU B2B sales are
booked `eu` + 2000 (Indy computes the reverse-charged VAT on the full amount).
The response is `{ transactions: { <id>: <transaction model> } }`.

### 3b. Full edit — description, date, amount, annotation, and the whole VAT split

`POST /api/transactions/manual/:transactionId` (the "Appliquer" button of the detail panel;
used for bank transactions too, not only manual ones)

```json
{
  "info": {
    "description": "Abonnement internet",
    "amountInCents": -2999,
    "date": "2025-10-06",
    "annotation": "",
    "isVerified": false
  },
  "subdivisions": [
    { "amountInCents": -2500, "accountingAccountNumber": "626100", "tvaRate": 2000,
      "tvaToBeDefined": false, "resourceLinks": [],
      "editDisplay": { "amountType": "TTC" } },
    { "amountInCents": -499,  "accountingAccountNumber": "626100", "tvaRate": 1000,
      "tvaToBeDefined": false, "resourceLinks": [],
      "editDisplay": { "amountType": "TTC" } }
  ]
}
```

Rules enforced client-side (the server rejects violations too):

- every subdivision needs a non-zero `amountInCents` **and** an `accountingAccountNumber`;
- subdivision amounts must sum to the transaction amount to the cent;
- amounts are signed (expenses negative) and expressed in cents;
- `editDisplay.amountType` is `TTC` | `HT` | `TVA` — it only says which field the user typed;
  `amountInCents` is always TTC;
- `tvaRate` is 0 when the organisation is not VAT-liable
  (`GET /api/vat/configuration?date=YYYY-MM-DD` → `{ isLiable, tvaSelected, tvaFrequency, zoneRegime }`).

This is the endpoint to use for a multi-rate receipt (one ticket with 10 % and 20 % lines):
send several subdivisions in one call.

Related, per-subdivision:

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/transactions/:transactionId/subdivisions/:subdivisionId/accounting-account` | change category only |
| POST | `/api/transactions/subdivisions/accounting-account` | bulk recategorise `{ accountingAccountNumber, transactionsSubdivisionsToUpdate }` |
| GET | `/api/transactions/:transactionId/subdivisions/distribution` | current split, for copying |
| POST | `/api/transactions/subdivisions/distribution` | apply a split to similar transactions `{ transactionSourceId, similarTransactionIds }` |
| POST | `/api/transactions/:transactionId/annotation` | annotation / tags |
| POST | `/api/transactions/:transactionId/verification` | `{ isVerified }` |
| POST | `/api/transactions/:transactionId/date` | `{ newDate }` |
| GET | `/api/transactions/category-groups-with-decorations` | category tree for the picker |

## 4. End-to-end: "attach missing receipts and fix VAT"

```mermaid
sequenceDiagram
    participant S as Script
    participant API as app.indy.fr/api
    S->>API: POST /transactions { uiFilterDesc: { hasReceipts: "no" }, pageIndex: N }
    API-->>S: transactions[] + totalMatchingTransactionsCount
    loop for each transaction to document
        S->>API: POST /receipts?transactionId=<id> (multipart file)
        API-->>S: { receipt, transaction }
        opt receipt VAT differs from booked VAT
            S->>API: POST /transactions/manual/<id><br/>{ info, subdivisions[] }
            API-->>S: updated transaction
        end
    end
    S->>API: POST /accounting/transactions/summary
    API-->>S: totals for control
```

## Gotchas

- **Rate scale**: `tvaRate` and the `vatRate[]` filter are in basis points, not percent.
- **Amounts**: cents everywhere in payloads (`amountInCents`) and in the
  `amountInCentsRange` list filter. Signs matter — expenses are negative.
- **Page size is fixed at 30**; there is no `limit` parameter.
- `hasReceipts: "no"` returns transactions with no receipt, but Indy also *suggests* receipts from
  other transactions in the panel; a suggested receipt is not an attached one.
- The full-edit route is `/transactions/manual/:id` even for bank-sourced transactions.
- Deleted transactions are hidden by default; pass `transactionIsDeleted: "both"` to see them.
