# Phase 0 Research: Photo Sales Capture

All Technical Context items were resolved. The decisions below are the ones that shape the
implementation; each records the alternatives that were rejected.

## 1. Editing rows on a phone-sized screen

**Decision**: Render each sale row as a stacked card with labeled fields on screens below the
`md` breakpoint, and as a four-column grid (item name, category, quantity, unit price) on larger
screens. Both views edit the same draft rows. Line totals and the page total stay visible in a
sticky summary bar above the Send button.

**Rationale**: The spec requires a table that is editable and requires no horizontal scrolling at
360px. A literal four-column table cannot fit; cards keep all fields visible with 44px+ touch
targets, while the grid preserves the table feel on tablets and desktops.

**Alternatives considered**:
- Horizontally scrollable table — rejected: violates FR-020 and the spec's no-horizontal-scroll
  success criterion.
- Inline table with tiny inputs — rejected: tap targets too small, error-prone on a phone.

## 2. Draft state without a state library

**Decision**: Keep the whole capture → review → success flow in one client page (`src/app/page.tsx`)
and hold draft rows in a custom `useSalesDraft` hook built on `useReducer` plus `useState`. Pass the
draft and actions to feature components as props. Do not use context, a store, or browser storage.

**Rationale**: The user requires React hooks only. A single page means the draft naturally survives
the upload → review transition without serializing it, and no photo or draft is written to
`localStorage`/`sessionStorage`. `useReducer` keeps add/edit/delete/total logic in one testable
place.

**Alternatives considered**:
- Separate `/review` route with React context — rejected: more moving parts and a refresh would
  silently drop the draft with no benefit for a single-user app.
- URL-encoded draft — rejected: leaks sale data into history and adds encoding complexity.
- Redux/Zustand — rejected: explicitly excluded by the stack constraints.

## 3. Browser photo compression

**Decision**: Read the selected file with `createImageBitmap`, draw it to a canvas scaled so the
longest edge is 2000px, export JPEG via `toBlob`, and lower quality (0.8 → 0.6 → 0.4) until the
result is at most 1 MB. If the blob is still over 4 MB (for example a very large or oddly encoded
source), scale the dimensions down by 25% and repeat. Revoke object URLs and release the bitmap
when the upload finishes, fails, or is cancelled. Put the size/quality policy in a pure function so
it is unit-testable; keep canvas calls in a thin adapter that tests mock.

**Rationale**: Matches Principle IV exactly (about 2000px JPEG, under 1 MB, re-shrink if over
4 MB), uses only browser-native APIs, and keeps the photo in memory. Pure policy functions avoid
needing a real canvas in jsdom.

**Alternatives considered**:
- `browser-image-compression` or similar — rejected: unnecessary dependency; the canvas pipeline
  is small and already required by the constitution.
- Server-side compression — rejected: violates the no-photo-storage and back-end-only principles
  and adds upload weight.

## 4. One API client, typed contract, runtime validation

**Decision**: `src/lib/api/client.ts` is the only module that performs back end requests. It uses
`openapi-fetch` typed from the OpenAPI document in `contracts/openapi.yaml`, whose generated types
and the matching Zod schemas live in `src/lib/api/contract.ts`. Every response is parsed with Zod
before it reaches a component; a parse failure becomes a typed `invalid-response` error. The client
exposes three functions: `extractSales(photo)`, `submitSales(submission)`, and
`getDailySummary(date)`.

**Rationale**: Satisfies Principles II, VI, VIII, and the one-client-module requirement. Zod gives
both compile-time types and the required runtime shape check, and the OpenAPI document is the
agreed contract to keep in sync with the back end repository.

**Alternatives considered**:
- Hand-written interfaces plus ad-hoc checks — rejected: duplicates shapes and weakens the shape
  check.
- Generated client SDK — rejected: heavier than needed; `openapi-fetch` is the approved client.
- Next.js Route Handlers as a proxy — rejected: the user explicitly forbids Next API routes and
  the front end must talk to the back end directly.

**Provisional contract**: The back end repository does not yet publish its OpenAPI document in this
workspace. The endpoints and shapes in `contracts/openapi.yaml` are the agreed provisional
contract; they MUST be reconciled with the back end repository before implementation is merged.
CORS on the back end must allow the Vercel deployment origin.

## 5. Error, timeout, and slow-processing handling

**Decision**: The API client returns a discriminated result: `ok` with parsed data, or `error`
with a kind of `network`, `timeout`, `unreadable-photo`, `invalid-response`, or `server`, plus a
safe user message. Uploads use an `AbortController` with no automatic client timeout; a 15-second
timer in the upload hook shows the still-working message and offers "keep waiting" or "try again"
(the latter aborts and re-sends the same compressed photo). Send failures keep the draft untouched
and retry the same submission. User-facing messages are short and actionable, never raw server
text.

**Rationale**: Implements FR-016/FR-017 and Principle VII with one consistent error model, and makes
the 15-second clarification testable with fake timers.

**Alternatives considered**:
- Fixed hard timeout that aborts automatically — rejected: slow but successful extractions would
  be thrown away; the owner chooses.
- Per-component error strings — rejected: inconsistent messaging and duplicated logic.

## 6. Idempotent submission

**Decision**: Generate a `submissionId` with `crypto.randomUUID()` when the review step first
attempts to send, store it in the draft state, and reuse it for every retry until a send succeeds.
On success, clear the draft and the ID. Disable Send while a request is in flight. The back end is
expected to treat the `submissionId` as an idempotency key.

**Rationale**: Implements FR-012 and the clarification answer: a retry after a hung request cannot
double-count sales, and repeated taps cannot create parallel submissions.

**Alternatives considered**:
- Checking the summary before retrying — rejected: extra round trip and still racy.
- Server-assigned ID after the fact — rejected: the retry needs a key before the first response.

## 7. No-sales-found and manual entry

**Decision**: A successful extraction with zero rows moves to a "no sales found" state that offers
"Try another photo" and "Add rows manually". Manual entry opens the same review screen with one
empty row (item name blank, category blank, quantity 1, unit price blank), and the owner can add
more rows. Nothing is saved until Send.

**Rationale**: Matches the clarification and keeps a single editable review path instead of a
second form. A blank page and illegible handwriting both recover without a dead end.

**Alternatives considered**:
- Error-only state — rejected: blocks manual entry after a genuinely blank page.
- Auto-opening an empty table — rejected: the owner may have photographed the wrong page; an
  explicit choice is clearer.

## 8. Daily summary

**Decision**: `/summary` uses a native date input defaulting to today and calls
`getDailySummary(date)`. It shows the total amount and number of confirmed rows, with loading,
empty ("No sales for this date"), and error states with retry. The summary is read-only.

**Rationale**: Covers FR-014/FR-015 with the simplest possible screen; no editing of confirmed
sales is in scope.

**Alternatives considered**:
- Summary embedded on the home page — rejected: the home page already carries the full capture
  flow; a separate route keeps each screen focused and testable.
- Calendar picker component — rejected: extra UI surface for a single date choice.

## 9. Testing strategy

**Decision**: Vitest + React Testing Library in jsdom for row validation, totals, compression
policy, the API client (mocked transport) and component states. Mock the compression adapter and
`openapi-fetch` client in component tests. Playwright runs against a production build at a 390×844
viewport, intercepting the back end with `page.route` and fulfilling canned responses for success,
slow, unreadable, no-sales, and failure cases.

**Rationale**: Meets the user's testing requirement without a real back end. Real canvas behaviour
is exercised in Playwright, while the size policy is unit-tested in isolation. A phone viewport in
E2E enforces the mobile-first principle.

**Alternatives considered**:
- MSW for E2E — rejected: Playwright's `page.route` is built in and sufficient.
- Testing compression end-to-end in jsdom — rejected: canvas is unavailable/limited there.

## 10. Tooling and project setup

**Decision**: Use `create-next-app` with TypeScript, Tailwind, App Router, and `src/`; add shadcn/ui
via its CLI; configure Vitest with jsdom, `@testing-library/jest-dom`, and a `src/test/setup.ts`;
configure Playwright with a `webServer` running `next build && next start` and a phone viewport.
Environment: `NEXT_PUBLIC_API_BASE_URL` documented in `.env.example`; no other public variables.
Scripts: `dev`, `build`, `start`, `lint`, `test`, `test:watch`, `test:e2e`.

**Rationale**: Standard, free, and minimal. Keeps configuration small and matches the required
stack exactly.

**Alternatives considered**:
- Jest — rejected: the user specified Vitest.
- Cypress — rejected: the user specified Playwright.
- Separate test-only config packages — rejected: unnecessary for one app.
