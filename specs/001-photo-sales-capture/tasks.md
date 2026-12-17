---
description: "Task list for Photo Sales Capture implementation"
---

# Tasks: Photo Sales Capture

**Input**: Design documents from `/specs/001-photo-sales-capture/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

**Tests**: Included — the stack requires Vitest + React Testing Library (unit/component) and
Playwright (end-to-end at a phone viewport with the back end API mocked). Tests are not strictly
TDD; write the corresponding test alongside its implementation.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1–US5)
- Include exact file paths in descriptions

## Path Conventions

Single Next.js project at the repository root: `src/app/` (routes and shell),
`src/components/ui/` (shadcn/ui), `src/features/{upload,review,summary}/` (feature code and
co-located tests), `src/lib/` (API client, contract, formatting), `e2e/` (Playwright),
`specs/001-photo-sales-capture/` (design docs and the provisional OpenAPI contract).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and tooling for the required stack

- [ ] T001 Initialize the Next.js project at the repository root with TypeScript, Tailwind CSS, ESLint, the App Router, and `src/`, with no `src/app/api/` routes
- [ ] T002 Install runtime dependencies `openapi-fetch` and `zod` and dev dependencies `openapi-typescript`, `vitest`, `@vitejs/plugin-react`, `jsdom`, `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`, and `@playwright/test` in `package.json`; run `shadcn` init (`components.json`) and install the Playwright Chromium browser
- [ ] T003 Add the shadcn/ui components `button`, `input`, `label`, `card`, `badge`, `alert`, `skeleton`, and `alert-dialog` into `src/components/ui/`
- [ ] T004 Configure Vitest in `vitest.config.ts` with jsdom, React plugin, `src/test/setup.ts` (jest-dom), and add the `test` and `test:watch` scripts to `package.json` (depends on T002)
- [ ] T005 [P] Configure Playwright in `playwright.config.ts`: test directory `e2e/`, Chromium project with a 390×844 phone viewport, and a `webServer` running the production build
- [ ] T006 [P] Create `.env.example` with `NEXT_PUBLIC_API_BASE_URL=http://localhost:8000` (the only public variable) and confirm `.env.local` is git-ignored

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Contract, API client, draft model, formatting, and app shell shared by every story

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T007 [P] Define the Zod schemas and inferred types in `src/lib/api/contract.ts` matching `contracts/openapi.yaml` for: `ErrorResponse`; `ExtractedRow` (`data-model.md` `ExtractedRow.itemName`, `ExtractedRow.category`, `ExtractedRow.quantity`, `ExtractedRow.unitPrice`, `ExtractedRow.uncertain`); `ExtractionResult` (`data-model.md` `ExtractionResult.extractionId`, `ExtractionResult.rows`); `SubmissionRow` (`data-model.md` `SubmissionRow.itemName`, `SubmissionRow.category`, `SubmissionRow.quantity`, `SubmissionRow.unitPrice`); `Submission` (`data-model.md` `Submission.submissionId`, `Submission.date`, `Submission.rows`); `SubmissionResult` (`data-model.md` `SubmissionResult.submissionId`, `SubmissionResult.date`, `SubmissionResult.total`, `SubmissionResult.rowCount`); and `DailySummary` (`data-model.md` `DailySummary.date`, `DailySummary.total`, `DailySummary.rowCount`)
- [ ] T008 [P] Add contract schema tests in `src/lib/api/contract.test.ts`: valid payloads pass for every schema and each constrained field rejects bad shapes/values
- [ ] T009 Generate TypeScript path types `src/lib/api/openapi.d.ts` from `specs/001-photo-sales-capture/contracts/openapi.yaml` using `openapi-typescript` and add a `generate:api` script to `package.json`
- [ ] T010 Implement `src/lib/api/client.ts` — the only module that calls the back end: create the `openapi-fetch` client with `baseURL` from `NEXT_PUBLIC_API_BASE_URL`; export `extractSales(photo)`, `submitSales(submission)`, and `getDailySummary(date)`; parse every response with the Zod schemas; return discriminated `{ ok: true, data }` or `{ ok: false, error: { kind: 'network' | 'timeout' | 'unreadable-photo' | 'invalid-response' | 'server', message } }` results; ensure `Submission.submissionId` is sent unchanged and no plain `fetch` is used
- [ ] T011 [P] Add API client tests in `src/lib/api/client.test.ts` with a mocked transport: success for all three calls, 422 unreadable-photo, 5xx server, network failure, malformed 200 response → `invalid-response`, and request body contains the caller's submission ID
- [ ] T012 [P] Add formatting helpers in `src/lib/format.ts` (`formatMoney`, `todayIsoDate`, `formatDateLabel`) and tests in `src/lib/format.test.ts`
- [ ] T013 [P] Add draft model helpers in `src/features/review/lib/sales-draft.ts` with tests in `src/features/review/lib/sales-draft.test.ts`: `SaleRowDraft` type and row mapping/creation/total helpers citing `data-model.md` `SaleRowDraft.rowId`, `SaleRowDraft.itemName`, `SaleRowDraft.category`, `SaleRowDraft.quantity`, `SaleRowDraft.unitPrice`, `SaleRowDraft.uncertain`, `SaleRowDraft.lineTotal`
- [ ] T014 [P] Build the app shell in `src/app/layout.tsx` and `src/app/globals.css` with mobile viewport metadata, base styling, and navigation links between `/` and `/summary`

**Checkpoint**: Contract, client, helpers, and shell are ready — user stories can begin.

---

## Phase 3: User Story 1 - Photograph a notebook page and see the extracted sales (Priority: P1) 🎯 MVP

**Goal**: Take or select a photo, compress it in the browser, send it for extraction, and show the
extracted rows in an editable table with uncertain rows highlighted; handle the no-sales-found
result.

**Independent Test**: Upload a photo with the extraction API mocked; confirm a processing indicator,
a completion notice, extracted rows in the table, and highlighted uncertain rows. Upload a photo
with zero rows and confirm the "no sales found" message with both choices.

### Tests for User Story 1

- [ ] T015 [P] [US1] Unit tests for the compression policy in `src/features/upload/lib/compress-image.test.ts`: longest edge ≈2000px, quality loop reaching ≤1 MB, re-shrink loop when still >4 MB, and rejection of non-image input, citing `data-model.md` `Photo.width`, `Photo.height`, `Photo.bytes`
- [ ] T016 [P] [US1] Component tests in `src/features/upload/components/photo-capture.test.tsx`: empty capture state, processing indicator, completion notice, second upload blocked while processing
- [ ] T017 [P] [US1] Component tests in `src/features/review/components/sales-table.test.tsx`: rows shown with item name, category, quantity, unit price; quantity default 1; uncertain rows highlighted with a check explanation; line and page totals

### Implementation for User Story 1

- [ ] T018 [US1] Implement the browser compression pipeline in `src/features/upload/lib/compress-image.ts` using `createImageBitmap`, canvas, and `toBlob` (JPEG, longest edge ≈2000px, under 1 MB target, shrink again if over 4 MB) with a pure testable policy; manage `data-model.md` `Photo.blob`, `Photo.objectUrl` (revoke when done/failed/cancelled), `Photo.width`, `Photo.height`, `Photo.bytes`; never write the photo to any storage
- [ ] T019 [US1] Implement `src/features/upload/hooks/use-photo-upload.ts`: state machine `idle → compressing → uploading → processing → review | no-sales-found | error`; compress then call `extractSales`; map result rows to draft rows; release the photo/object URL when processing ends, fails, or is cancelled
- [ ] T020 [P] [US1] Implement `src/features/upload/components/photo-capture.tsx` and `src/features/upload/components/upload-empty-state.tsx`: camera/gallery file input (`accept="image/*"`, `capture`), empty-state guidance, disabled while processing
- [ ] T021 [P] [US1] Implement `src/features/upload/components/processing-state.tsx`: clear messages for compressing, uploading, processing, and done
- [ ] T022 [US1] Implement `src/features/review/components/sales-table.tsx` and `src/features/review/components/sales-row-editor.tsx`: row cards below `md` and four-field grid at `md+`; labeled inputs for item name, category, quantity, unit price; uncertain badge and short "needs checking" explanation; line and page totals; touch-friendly shadcn/ui controls
- [ ] T023 [US1] Wire capture → processing → review in `src/app/page.tsx` (client page): connect `usePhotoUpload` and draft rows; render the "no sales found" state with "Try another photo" and "Add rows manually" (opens the review table with one blank row)
- [ ] T024 [US1] Add `e2e/fixtures/sample-sales.jpg` and Playwright tests in `e2e/upload-review.spec.ts` mocking `POST /sales/extractions` via `page.route`: processing → done → extracted rows with uncertain row highlighted; zero-rows response → no-sales-found message with both choices

**Checkpoint**: User Story 1 is fully functional and testable with mocked extraction.

---

## Phase 4: User Story 2 - Review, fix, and send the extracted sales (Priority: P1)

**Goal**: Edit any field, add and delete rows, validate rows, pick the sales date (default today),
send with a stable submission ID, and show a clear success message.

**Independent Test**: With rows in the preview table, edit a field, add a row, delete a row, try
Send with invalid data (blocked with explanations), fix the data, press Send, and confirm the
success message and cleared draft.

### Tests for User Story 2

- [ ] T025 [P] [US2] Unit tests for row validation in `src/features/review/lib/row-validation.test.ts`: every rule and message from `data-model.md` (`SaleRowDraft.itemName`, `SaleRowDraft.quantity`, `SaleRowDraft.unitPrice`; optional `SaleRowDraft.category`; at most 2 decimals)
- [ ] T026 [P] [US2] Hook tests for `useSalesDraft` in `src/features/review/hooks/use-sales-draft.test.ts`: edit/add/delete rows, total recalculation, uncertain highlight clears on edit, default date today, validation gating, Send blocked while sending, stable `submissionId` on retry, fresh ID after success
- [ ] T027 [P] [US2] Component tests in `src/features/review/components/review-actions.test.tsx`: date input default and change, Send disabled for invalid or empty table, sending state, success message, empty-table state

### Implementation for User Story 2

- [ ] T028 [US2] Implement `src/features/review/lib/row-validation.ts` returning per-field errors for each row, following `data-model.md` `SaleRowDraft.itemName`, `SaleRowDraft.category`, `SaleRowDraft.quantity`, `SaleRowDraft.unitPrice`, `SaleRowDraft.lineTotal` validation rules
- [ ] T029 [US2] Implement `src/features/review/hooks/use-sales-draft.ts` with `useReducer`: initialize from extracted rows or a manual blank row; `updateField` (clears `uncertain` when the row becomes valid), `addRow`, `deleteRow`, derived `pageTotal` and `hasErrors`; default date `todayIsoDate()`; `sending`/`sendError`/`sent` state; generate `submissionId` with `crypto.randomUUID()` on first Send and reuse it on retries; clear draft and ID on success
- [ ] T030 [US2] Extend `src/features/review/components/sales-table.tsx` and `src/features/review/components/sales-row-editor.tsx`: wire edit handlers, add-row and delete-row buttons, per-field error messages with `aria-invalid`/`aria-describedby`, and highlight clearing
- [ ] T031 [US2] Implement `src/features/review/components/review-actions.tsx` (date input, page total, Send button disabled when invalid/empty/sending, sending indicator, success message) and `src/features/review/components/review-empty-state.tsx`
- [ ] T032 [US2] Integrate review and send in `src/app/page.tsx`: build the `Submission` request with only `SubmissionRow` fields (`data-model.md` `Submission.submissionId`, `Submission.date`, `Submission.rows`) and send through `submitSales`; on success clear the draft and show the success message; prevent duplicate sends on repeated taps
- [ ] T033 [US2] Playwright tests in `e2e/review-send.spec.ts` with mocked `POST /sales/submissions`: edit/add/delete rows, validation blocks Send with field messages, successful send shows the success message, double tap makes one request, manual rows after no-sales-found can be sent, uncertain highlight clears on edit

**Checkpoint**: User Stories 1 and 2 deliver a complete MVP flow (photo → reviewed → saved).

---

## Phase 5: User Story 3 - Upload several photos for the same day (Priority: P2)

**Goal**: After a successful send, the owner can start another photo; every confirmed photo counts
for the same sales date and nothing is overwritten or merged.

**Independent Test**: Send one photo's rows for today, choose "Add another photo", upload and send a
second photo for today; both requests carry today's date with distinct submission IDs and both show
success.

### Tests for User Story 3

- [ ] T034 [P] [US3] Component tests in `src/features/review/components/review-success.test.tsx`: success state shows saved date and total, "Add another photo" and "View daily summary" actions, and reset behavior

### Implementation for User Story 3

- [ ] T035 [US3] Update the success state in `src/features/review/components/review-actions.tsx` to show the saved date, total, and row count from `SubmissionResult` (`data-model.md` `SubmissionResult.date`, `SubmissionResult.total`, `SubmissionResult.rowCount`) with "Add another photo" and "View daily summary" (`/summary?date=YYYY-MM-DD`) actions
- [ ] T036 [US3] Update `src/app/page.tsx` so "Add another photo" resets the flow to `idle`: photo released, draft cleared, date reset to today, and a new submission ID generated for the next send
- [ ] T037 [US3] Playwright tests in `e2e/multiple-photos.spec.ts`: two mocked extraction and submission rounds in one session produce two `POST /sales/submissions` requests with the same date and distinct submission IDs, each followed by a success message

**Checkpoint**: Multiple photos per day accumulate correctly; verified by request assertions.

---

## Phase 6: User Story 4 - Check the daily summary for any date (Priority: P2)

**Goal**: A read-only daily summary page where the owner picks a date and sees the total sold and
number of confirmed rows for that date.

**Independent Test**: Open `/summary` with mocked `GET /sales/daily-summary`; confirm loaded total
and row count, empty state for a date with no sales, error with retry, and date change.

### Tests for User Story 4

- [ ] T038 [P] [US4] Component tests in `src/features/summary/components/daily-summary.test.tsx`: loading state, loaded total and row count, empty state for `rowCount: 0`, error with retry, changing the date

### Implementation for User Story 4

- [ ] T039 [US4] Implement `src/features/summary/hooks/use-daily-summary.ts`: date state defaulting to today or the `?date=` value, call `getDailySummary`, map `DailySummary` (`data-model.md` `DailySummary.date`, `DailySummary.total`, `DailySummary.rowCount`) to `loading`/`loaded`/`empty`/`error`, support retry and ignore stale responses
- [ ] T040 [US4] Implement `src/features/summary/components/daily-summary.tsx` and `src/features/summary/components/summary-empty-state.tsx`: date input, total amount, row count, loading skeleton, empty message "No sales for this date", error alert with retry
- [ ] T041 [US4] Implement `src/app/summary/page.tsx` rendering the daily summary and reading the optional `date` query parameter
- [ ] T042 [US4] Playwright tests in `e2e/summary.spec.ts` with mocked `GET /sales/daily-summary`: loaded date, empty date, error then retry, date change, and arriving from the success screen's "View daily summary" action

**Checkpoint**: Daily summary works independently for any chosen date.

---

## Phase 7: User Story 5 - Recover from failures without losing edits (Priority: P3)

**Goal**: Clear messages and safe retries for unreadable photos, slow processing, failed sends,
and malformed responses, with edits preserved and duplicate submissions prevented.

**Independent Test**: Simulate an unreadable photo, a >15 s extraction, a failed send, and a
malformed response; confirm clear messages, working retries, preserved edits, and one submission ID
reused across send retries.

### Tests for User Story 5

- [ ] T043 [P] [US5] Hook tests in `src/features/upload/hooks/use-photo-upload.test.ts` with fake timers: still-working flag appears at 15 s, "keep waiting" leaves the request running, "try again" aborts and resends the same compressed photo, each error kind maps to its state, and the photo/object URL is released on success and reset
- [ ] T044 [P] [US5] Extend `src/features/review/hooks/use-sales-draft.test.ts` for failed sends: rows and edits preserved, same `submissionId` reused on retry, edits between attempts allowed, retry success recorded once
- [ ] T045 [P] [US5] Component tests in `src/features/review/components/review-error.test.tsx` for the failed-send state: error message, intact rows, Retry action, and the leave-with-unsent-edits confirmation
- [ ] T046 [P] [US5] Playwright tests in `e2e/error-recovery.spec.ts`: unreadable photo error then retry with a new photo; slow extraction (delayed mocked response, using Playwright clock to advance 15 s) shows the still-working message and "keep waiting" finishes the review; failed send keeps edits and Retry reuses the same submission ID (asserted on intercepted requests); malformed 200 response shows a clear invalid-response error instead of a broken screen

### Implementation for User Story 5

- [ ] T047 [US5] Extend `src/features/upload/hooks/use-photo-upload.ts`: 15-second slow-processing timer, `keepWaiting` action, `retry` action that aborts and resends the same compressed photo, `chooseAnotherPhoto` reset, and clear mapped messages for `unreadable-photo`, `network`, `timeout`, `invalid-response`, and `server`
- [ ] T048 [P] [US5] Create `src/features/upload/components/upload-error-state.tsx` and update `src/features/upload/components/photo-capture.tsx` and `processing-state.tsx` to display the slow notice with "Keep waiting"/"Try again" and the error states with a clear message and retry/new-photo actions
- [ ] T049 [US5] Extend `src/features/review/hooks/use-sales-draft.ts` and `src/features/review/components/review-actions.tsx` for failed sends: keep rows, edits, and `submissionId` intact, show a clear error message with a Retry action, and reuse the same ID on retry while Send stays disabled in flight
- [ ] T050 [US5] Implement `src/features/review/hooks/use-unsaved-changes-warning.ts` (`beforeunload` handler and an in-app confirmation using the shadcn `alert-dialog` when the draft has unsent rows) and wire it into `src/app/page.tsx` for navigation to `/summary`

**Checkpoint**: All five user stories are independently functional and recoverable.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Accessibility, responsiveness, documentation, contract sync, and final verification

- [ ] T051 [P] Responsive audit at 360px and 390px widths across `/` and `/summary`: fix any horizontal scrolling or zooming, verify touch targets are usable and sticky action areas do not cover fields or the home indicator (files under `src/features/**` and `src/app/**`)
- [ ] T052 [P] Accessibility pass across upload, review, and summary: labeled fields, `aria-invalid`/`aria-describedby` errors, `aria-live` announcements for processing/slow/errors/success, visible focus, and keyboard-operable controls (files under `src/features/**`)
- [ ] T053 [P] Update `README.md`: environment variable, dev/build/test/e2e commands, feature-folder architecture, free-tier deployment notes on Vercel, and the contract sync procedure from `specs/001-photo-sales-capture/contracts/README.md`
- [ ] T054 Reconcile `specs/001-photo-sales-capture/contracts/openapi.yaml` with the back end repository, regenerate `src/lib/api/openapi.d.ts`, and update `src/lib/api/contract.ts` and its tests if any shape differs
- [ ] T055 Run all manual validation scenarios in `specs/001-photo-sales-capture/quickstart.md` at a phone viewport and fix any defects found in `src/`
- [ ] T056 Run final gates: `npm run lint`, `npm test`, `npm run build`, `npm run test:e2e`; verify no plain `fetch` outside `src/lib/api/client.ts`, no secrets or public env vars other than `NEXT_PUBLIC_API_BASE_URL`, no `src/app/api/` routes, and no photo persistence APIs

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — can start immediately
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS all user stories
- **User Stories (Phases 3–7)**: All depend on Foundational; sequential in priority order
  (US1 → US2 → US3 → US4 → US5) is recommended because US2 extends US1 components and US5 extends
  US1/US2 code
- **Polish (Phase 8)**: Depends on all desired user stories being complete

### User Story Dependencies

- **US1 (P1)**: After Phase 2 — no story dependencies
- **US2 (P1)**: After Phase 2; extends the review components and page introduced in US1
- **US3 (P2)**: After US2 — extends the success state and reset flow
- **US4 (P2)**: After Phase 2 — summary page is independent of US1–US3; the "View daily summary"
  hand-off is exercised in T042
- **US5 (P3)**: After US1 and US2 — extends upload and send state handling

### Within Each User Story

- Tests and implementation can be paired; run the test task right after its implementation task
- Validation/helpers before hooks; hooks before components; components before page wiring; page
  wiring before Playwright coverage
- Stop at each checkpoint to validate the story independently

### Parallel Opportunities

- T005, T006 (Setup) run in parallel after T002
- T007, T008, T012, T013, T014 (Foundational) can run in parallel once setup is complete; T009
  and T010 depend on the contract file
- Within each story, `[P]` tests and independent components (for example T020/T021, T034, T038)
  run in parallel
- US4 can run in parallel with US3 once Phase 2 and the success-screen link are in place

---

## Parallel Example: User Story 1

```bash
# After T018-T019 (compression and upload hook), run these together:
Task T020: Implement photo-capture.tsx and upload-empty-state.tsx
Task T021: Implement processing-state.tsx
Task T022: Implement sales-table.tsx and sales-row-editor.tsx
Task T015-T017: Unit and component tests (separate files)
```

## Parallel Example: Foundational

```bash
# Once contract generation (T009) is done, these can proceed in parallel:
Task T010: Implement src/lib/api/client.ts        # after T009, T007
Task T012: Formatting helpers and tests            # independent
Task T013: Draft model helpers and tests           # independent, after T007
Task T014: App shell layout and globals            # independent
```

---

## Implementation Strategy

### MVP First (User Stories 1 + 2)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational
3. Complete Phase 3: US1 — capture, compress, extract, preview
4. Complete Phase 4: US2 — edit, validate, send
5. **STOP and VALIDATE**: Both P1 stories are the working MVP (photo → confirmed sales)
6. Deploy/demo on Vercel free plan if ready

### Incremental Delivery

1. Setup + Foundational → foundation ready
2. US1 → capture and preview (testable with mocked extraction)
3. US2 → send and success (MVP complete)
4. US3 → several photos per day
5. US4 → daily summary
6. US5 → failure recovery without losing edits
7. Polish → accessibility, responsiveness, docs, contract sync, final gates

---

## Notes

- `[P]` tasks touch different files and have no dependencies on incomplete tasks
- `[Story]` labels map each story-phase task to its user story; Setup, Foundational, and Polish
  tasks carry no story label
- Tests are required by the stack, not TDD-first; keep test files beside the code they cover
- `contracts/openapi.yaml` is provisional — T054 is mandatory before merge
- Avoid: editing the same file from two parallel tasks, adding libraries outside the approved
  stack, adding Next.js API routes, or storing photos or drafts in browser storage
