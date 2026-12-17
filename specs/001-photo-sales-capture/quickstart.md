# Quickstart: Photo Sales Capture

Runnable validation for the feature. Shapes and rules are defined in
[contracts/openapi.yaml](./contracts/openapi.yaml) and [data-model.md](./data-model.md); this
guide does not repeat them.

## Prerequisites

- Node.js 20 LTS and npm
- A back end base URL that implements the [API contract](./contracts/README.md) (optional for the
  automated E2E suite, which mocks the API)
- A phone-sized browser viewport for manual checks (or DevTools device emulation)

## Setup

```bash
npm install
cp .env.example .env.local
# .env.local
# NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
npm run dev
```

Open `http://localhost:3000`. Only `NEXT_PUBLIC_API_BASE_URL` is public configuration; no other
environment variable may be exposed to the browser.

## Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start the app at `http://localhost:3000` |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Lint the project |
| `npm test` | Vitest unit and component tests (single run) |
| `npm run test:watch` | Vitest in watch mode |
| `npm run test:e2e` | Playwright end-to-end tests at the phone viewport with the API mocked |

## Manual Validation Scenarios

### 1. Happy path — photo to confirmed sales (P1)

1. Open `/` on a phone viewport.
2. Choose a photo of a handwritten sales page.
3. Observe compression and a processing indicator, then a completion notice.
4. Confirm the editable rows show item name, category, quantity (default 1), and unit price, and
   that the page total equals the sum of the line totals.
5. Edit one field, add a row, delete another row; totals update.
6. Press Send with today's date.
7. Confirm a clear success message and that the draft is cleared.

**Expected**: no horizontal scrolling or zooming at 390px wide; the photo is no longer in memory
after processing.

### 2. Uncertain rows (P1)

1. Use a photo whose extraction includes rows flagged as uncertain.
2. Confirm those rows are visibly highlighted with a short "needs checking" explanation.
3. Edit one flagged row.
4. Confirm its highlight clears once the row is valid.

**Expected**: unflagged rows stay normal; highlighting is a prompt, not a block.

### 3. Validation blocks bad data (P1)

1. Clear an item name, set quantity to 0, and set a unit price to an invalid value.
2. Try to Send.

**Expected**: Send is unavailable or the app explains which fields need fixing; nothing is sent.

### 4. No sales found (P1)

1. Use a photo that processes successfully with zero rows.
2. Confirm a clear "no sales found" message with "Try another photo" and "Add rows manually".
3. Choose "Add rows manually", add a row, and send it.

**Expected**: manual rows go through the same review and submission path.

### 5. Slow processing (P1)

1. Mock or use a back end that delays the extraction response for more than 15 seconds.
2. Confirm that at 15 seconds a still-working message appears with "keep waiting" and "try again".
3. Choose "keep waiting" and let the response arrive.

**Expected**: the result still appears; no duplicate extraction.

### 6. Unreadable photo (P1)

1. Upload a photo that the back end rejects as unreadable.
2. Confirm a clear message and a retry path.

**Expected**: nothing is saved; retrying with another photo works.

### 7. Failed send and retry (P1)

1. Reach the review step, edit a row, and simulate a failed send.
2. Confirm the error message and that every edit is still present.
3. Retry and confirm success.

**Expected**: the retry reuses the same submission ID, so the back end records the sales once even
if the first attempt arrived.

### 8. Several photos for the same date (P2)

1. Send confirmed sales for today from one photo.
2. Start another photo, keep today's date, and send it.
3. Open `/summary` for today.

**Expected**: both sets of rows count toward today's total; nothing is overwritten or merged.

### 9. Daily summary (P2)

1. Open `/summary`; it defaults to today and shows the total sold and row count.
2. Pick a date with no sales.
3. Pick a date with sales, then change the date.

**Expected**: loading, empty, and loaded states are clear; the total matches the sum of confirmed
line totals for the chosen date.

### 10. Leave with unsent edits (P3)

1. Edit rows in the review step without sending.
2. Navigate away.

**Expected**: a confirmation prompt warns that unsent changes will be lost.

## Automated Coverage

| Area | Where |
|------|-------|
| Compression size/quality policy, row validation, totals, date defaulting | `src/features/**/*.test.ts` (Vitest) |
| API client success, error kinds, invalid-response handling | `src/lib/api/contract.test.ts` (Vitest, mocked transport) |
| Upload, review, summary screen states | Component tests with React Testing Library |
| Full flow, slow/unreadable/no-sales/failed-send, multiple photos, summary | `e2e/*.spec.ts` (Playwright, 390×844, API mocked with `page.route`) |

## Definition of Done for This Feature

- All manual scenarios pass at a phone viewport.
- `npm test`, `npm run build`, and `npm run test:e2e` pass.
- No secrets, no Next.js API routes, no photo persistence, and no plain `fetch` outside the API
  client.
- The contract in `contracts/openapi.yaml` has been reconciled with the back end repository.
