# Data Model: Photo Sales Capture

The front end keeps everything in memory. Confirmed sales live in the back end; these models
describe what the UI holds, validates, and sends. The API shapes are defined in
[contracts/openapi.yaml](./contracts/openapi.yaml) and mirrored by Zod schemas in
`src/lib/api/contract.ts`.

## SaleRowDraft

One editable line in the review table. This is the only model the owner can change.

| Field | Type | Rules |
|-------|------|-------|
| `rowId` | string | Client-generated stable key (not sent to the back end) |
| `itemName` | string | Required; trimmed value must be non-empty; max 120 characters |
| `category` | string | Optional; may be blank; max 60 characters |
| `quantity` | integer | Required; whole number ≥ 1; defaults to 1 |
| `unitPrice` | number | Required; ≥ 0; at most 2 decimal places |
| `uncertain` | boolean | True when extraction flagged the row; cleared when the owner edits any field |
| `lineTotal` | number | Computed as `quantity × unitPrice`, rounded to 2 decimals; never edited directly |

**Derived values**

- `pageTotal`: sum of `lineTotal` over all draft rows, rounded to 2 decimals.
- `hasErrors`: true when any row fails validation (see below).
- `highlightedCount`: number of rows with `uncertain = true`.

**Validation (row-validation.ts)**

1. `itemName.trim().length > 0`, else "Enter an item name".
2. `Number.isInteger(quantity) && quantity >= 1`, else "Quantity must be a whole number of 1 or
   more".
3. `Number.isFinite(unitPrice) && unitPrice >= 0`, else "Enter a valid unit price".
4. `unitPrice` has at most 2 decimal places, else "Use at most 2 decimals".

Category is not required. Errors are shown per field; Send is disabled while `hasErrors` is true
or the table has no rows.

## ExtractionResult

Returned by the back end after a photo is processed. Never persisted in the browser.

| Field | Type | Rules |
|-------|------|-------|
| `extractionId` | string | Non-empty; identifies the processing attempt |
| `rows` | `ExtractedRow[]` | May be empty (no-sales-found flow) |

**ExtractedRow**

| Field | Type | Rules |
|-------|------|-------|
| `itemName` | string | Non-empty after trim |
| `category` | string | May be empty |
| `quantity` | integer | ≥ 1; the back end supplies 1 when the page has none |
| `unitPrice` | number | ≥ 0 |
| `uncertain` | boolean | True when the system was unsure about the row |

**Mapping**: Each `ExtractedRow` becomes a `SaleRowDraft` with a new `rowId`, `lineTotal`
computed locally, and `uncertain` copied from the response. `rows: []` enters the no-sales-found
state.

## Submission

The confirmed set of rows for one sales date, sent once and retried with the same identifier.

| Field | Type | Rules |
|-------|------|-------|
| `submissionId` | string (UUID) | Generated once with `crypto.randomUUID()`; stable across retries |
| `date` | string (`YYYY-MM-DD`) | Defaults to today; any valid date is allowed |
| `rows` | `SubmissionRow[]` | At least one row; every row passes draft validation |

**SubmissionRow** is `{ itemName, category, quantity, unitPrice }` — no `rowId`, `uncertain`, or
`lineTotal`. Only confirmed, user-visible values are sent.

## SubmissionResult

Returned after a successful send. Confirms what the back end recorded.

| Field | Type | Rules |
|-------|------|-------|
| `submissionId` | string | Echoes the submitted ID |
| `date` | string (`YYYY-MM-DD`) | Echoes the sales date |
| `total` | number | Sum of the submitted line totals, ≥ 0 |
| `rowCount` | integer | Number of saved rows, ≥ 1 |

## DailySummary

Returned for a chosen date; read-only.

| Field | Type | Rules |
|-------|------|-------|
| `date` | string (`YYYY-MM-DD`) | Echoes the requested date |
| `total` | number | Sum of all confirmed line totals for the date, ≥ 0 |
| `rowCount` | integer | Number of confirmed rows for the date, ≥ 0 |

## Photo (in-memory only)

| Field | Type | Notes |
|-------|------|-------|
| `blob` | Blob (JPEG) | Compressed in the browser; never written to storage |
| `objectUrl` | string | Created for the preview; revoked when processing ends or the flow resets |
| `width`, `height` | number | Post-compression dimensions, longest edge ≈ 2000px |
| `bytes` | number | Must be ≤ 1 MB target, and always ≤ 4 MB before sending |

## State Transitions

### Upload and extraction (`/`)

```text
idle
  → compressing        (photo chosen; canvas work starts)
  → uploading          (JPEG POSTed to the back end)
  → processing         (waiting for extraction; "still working" shown at 15 s)
  → review             (valid extraction with ≥ 1 row)
  → no-sales-found     (valid extraction with 0 rows)
  → error              (unreadable-photo, network, timeout, invalid-response, server)
```

- `processing → error` on failure or invalid response; the owner can retry the same photo.
- `processing → review | no-sales-found` on a valid response; the photo blob and object URL are
  released.
- `no-sales-found → review` when the owner chooses "Add rows manually".
- `no-sales-found → idle` when the owner chooses "Try another photo".
- `error → uploading` on retry; `error → idle` when the owner picks another photo.

### Review and send

```text
review (editing, validation live)
  → sending            (submissionId created on first attempt; Send disabled)
  → sent               (success message; draft cleared)
  → send-error         (draft intact; submissionId kept for retry)
  → sending            (retry with the same submissionId)
```

- Any edit after a failed send keeps the same `submissionId`.
- Leaving the page with unsent edits triggers a confirmation prompt.
- `sent → review` starts a fresh draft for another photo; the owner may also open the summary.

### Summary (`/summary`)

```text
idle → loading → loaded (rowCount > 0)
                → empty  (rowCount = 0)
                → error  (retry available)
```

Changing the date returns to `loading`.

## Invariants

- A photo is never stored in `localStorage`, `sessionStorage`, IndexedDB, cookies, or the back end
  through this feature.
- A submission is sent at most once per `submissionId`; retries reuse the ID.
- Totals are always derived from current draft rows, never typed directly.
- Only rows that pass validation can be sent, and only after the owner presses Send.
- `uncertain` is a hint, never a blocker; it clears when the row is edited.
