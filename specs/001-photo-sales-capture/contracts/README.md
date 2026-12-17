# API Contract

`openapi.yaml` defines the back end HTTP API this feature depends on. It is the single source of
truth for request and response shapes (Constitution Principle VIII) and is mirrored by the Zod
schemas and generated types in `src/lib/api/contract.ts`.

## Status: provisional

The back end repository is separate and does not yet publish an OpenAPI document in this
workspace. The document here records the shapes the front end is being built against. Before
implementation is merged:

1. Compare every path, field, type, and status code with the back end repository.
2. Replace this file with the back end's published OpenAPI document (or regenerate it from the
   back end) so there is exactly one source of truth.
3. Regenerate the front end types from that document and re-run the contract tests.
4. Confirm the back end honours the `submissionId` idempotency rule and accepts `multipart/form-data`
   photos at the size limits in the constitution.

Any change to a request or response shape MUST land in both repositories together.

## Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/sales/extractions` | Upload one compressed JPEG; receive extracted rows (possibly none) |
| `POST` | `/sales/submissions` | Record confirmed rows for a date; idempotent on `submissionId` |
| `GET` | `/sales/daily-summary?date=YYYY-MM-DD` | Total and row count for a date |

## Cross-cutting requirements

- **CORS**: the back end MUST allow the front end origins (`http://localhost:3000` in development
  and the Vercel deployment origin) for these paths.
- **No auth**: the app is single-user with no login; the API is reached without credentials.
- **No photo retention**: `/sales/extractions` MUST NOT persist the uploaded photo.
- **Idempotency**: repeated `POST /sales/submissions` with the same `submissionId` MUST return the
  same result and MUST NOT add rows twice.
- **Errors**: error bodies use `ErrorResponse`; the front end maps codes to its own short
  messages and never displays raw server text.
- **Dates**: `date` is a calendar date in the shop's local timezone, formatted `YYYY-MM-DD`.

## Front end mapping

- `extractSales(photo)` → `POST /sales/extractions`, Zod-parsed `ExtractionResult`.
- `submitSales(submission)` → `POST /sales/submissions`, Zod-parsed `SubmissionResult`.
- `getDailySummary(date)` → `GET /sales/daily-summary`, Zod-parsed `DailySummary`.
- Any response that fails Zod parsing becomes an `invalid-response` error and is never rendered.
