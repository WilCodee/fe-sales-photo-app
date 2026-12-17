# Implementation Plan: Photo Sales Capture

**Branch**: `001-photo-sales-capture` | **Date**: 2026-12-17 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-photo-sales-capture/spec.md`

## Summary

A single-user, mobile-first Next.js (App Router) front end for a shop owner who photographs her
handwritten daily sales page. The app compresses the photo in the browser, sends it to a separate
back end over HTTP through one typed API client, validates the response with Zod, and shows the
extracted rows in an editable review table where uncertain rows are highlighted. The owner fixes,
adds, or deletes rows and submits them with a stable submission ID so retries are recorded once.
A daily summary page shows the total sold for a chosen date. All state is local React state; the
photo is never stored. The UI uses Tailwind CSS and shadcn/ui, with feature folders for upload,
review, and summary. Tests are Vitest + React Testing Library for units/components and Playwright
at a phone viewport with the back end API mocked.

## Technical Context

**Language/Version**: TypeScript 5.x (strict), Node.js 20 LTS

**Primary Dependencies**: Next.js 15 (App Router), React 19, Tailwind CSS v4, shadcn/ui,
`openapi-fetch`, Zod, Vitest, React Testing Library, Playwright

**Storage**: None in the front end. Photos live in memory only and are discarded after processing;
confirmed sales are stored by the back end.

**Testing**: Vitest + React Testing Library (jsdom) for unit and component tests; Playwright for
end-to-end tests at a phone viewport with the back end API mocked

**Target Platform**: Mobile web browsers (iOS Safari, Android Chrome), deployed on the Vercel free
plan

**Project Type**: Web application — front end only, talking to a separate back end repository

**Performance Goals**: Extracted rows visible within 15 seconds for a typical page on a normal
connection; still-working notice at 15 seconds; a 12 MP phone photo compressed in under 2 seconds
on a mid-range phone; first interaction within 2 seconds on 4G

**Constraints**: Photo compressed to approximately 2000px JPEG and under 1 MB, re-shrunk if still
over 4 MB; no horizontal scrolling or zooming at 360px width; only `NEXT_PUBLIC_API_BASE_URL` is
public configuration; no Next.js API routes; all back end calls go through one API client module;
free tier only

**Scale/Scope**: One user, 1–3 photos per day, up to 20 rows per photo, two routes (`/` and
`/summary`)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status |
|-----------|------|--------|
| I. Free Tier Only | Vercel free plan, no paid service or add-on | PASS — static/client Next.js app on Vercel free; no paid services |
| II. Back End API Is the Only Data Path | No direct Gemini or database access; no Next.js API routes | PASS — all traffic goes through `src/lib/api/client.ts` to the external back end |
| III. No Secrets in the Front End | Only public config is the API base URL | PASS — `NEXT_PUBLIC_API_BASE_URL` only; no keys or tokens |
| IV. Photos Are Never Stored | Browser compression, memory only, discarded after processing | PASS — canvas pipeline, object URLs revoked, no storage APIs for photos |
| V. Human-in-the-Loop Preview | Editable preview before submission | PASS — review step is mandatory before Send |
| VI. Validate Every Back End Response | Shape check before render | PASS — Zod parsing in the API client; invalid responses map to an error state |
| VII. Explicit Screen States | Loading, error, empty states everywhere | PASS — upload, review, summary, and success screens each define them |
| VIII. Single Source of Truth for the API Contract | One contract module, `openapi-fetch`, no plain `fetch` | PASS — OpenAPI document + typed client + Zod schemas in one contract module |
| IX. Mobile First | Primary flow works on a phone | PASS — card-based row editing, sticky actions, 390px Playwright viewport |
| X. Simplicity First and Clean Architecture | No unnecessary libraries or abstractions | PASS — React hooks only, feature folders, no state library; Zod and `openapi-fetch` are required by the stack |

**Result**: All gates pass. No complexity exceptions required.

**Post-design re-check (after Phase 1)**: Still passing. The design keeps every back end call in
`src/lib/api/client.ts`, validates all responses with Zod, keeps photos in memory only, routes the
primary flow through the editable review table before Send, and uses one provisional OpenAPI
contract that must be reconciled with the back end repository before merge. The approved new
libraries (`openapi-fetch`, Zod, Vitest, React Testing Library, Playwright) are all required by
the stack or testing constraints and need no exception.

## Project Structure

### Documentation (this feature)

```text
specs/001-photo-sales-capture/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output (OpenAPI document + sync notes)
└── tasks.md             # Phase 2 output (/speckit.tasks — not created here)
```

### Source Code (repository root)

```text
src/
├── app/
│   ├── layout.tsx                 # App shell, fonts, metadata, viewport
│   ├── page.tsx                   # Capture → review → success flow (client page)
│   ├── summary/
│   │   └── page.tsx               # Daily summary route
│   └── globals.css                # Tailwind entry point
├── components/
│   └── ui/                        # shadcn/ui components (generated, owned locally)
├── features/
│   ├── upload/
│   │   ├── components/
│   │   │   ├── photo-capture.tsx  # Camera/gallery input and preview
│   │   │   ├── processing-state.tsx
│   │   │   └── upload-empty-state.tsx
│   │   ├── hooks/
│   │   │   └── use-photo-upload.ts
│   │   └── lib/
│   │       ├── compress-image.ts  # Canvas compression + size policy
│   │       └── compress-image.test.ts
│   ├── review/
│   │   ├── components/
│   │   │   ├── sales-table.tsx    # Editable rows (cards on mobile)
│   │   │   ├── sales-row-editor.tsx
│   │   │   ├── review-actions.tsx # Date, totals, Send
│   │   │   └── review-empty-state.tsx
│   │   ├── hooks/
│   │   │   └── use-sales-draft.ts # Draft rows, validation, submission state
│   │   └── lib/
│   │       ├── row-validation.ts
│   │       └── row-validation.test.ts
│   └── summary/
│       ├── components/
│       │   ├── daily-summary.tsx
│       │   └── summary-empty-state.tsx
│       └── hooks/
│           └── use-daily-summary.ts
├── lib/
│   └── api/
│       ├── client.ts              # The only module that calls the back end
│       ├── contract.ts            # OpenAPI types + Zod schemas (single source)
│       └── contract.test.ts
└── test/
    └── setup.ts                   # Vitest + jest-dom setup

e2e/
├── upload-review.spec.ts          # Photo → review → send, mocked API
├── summary.spec.ts                # Daily summary states, mocked API
└── fixtures/                      # Sample JPEG and JSON responses
```

**Structure Decision**: Single Next.js application with feature folders (`upload`, `review`,
`summary`) as required. Shared back end access lives in exactly one module (`src/lib/api/client.ts`)
with the contract beside it. Two routes: `/` runs the capture → review → success flow in one client
page so the draft survives between steps without a state library or stored photo; `/summary` is the
daily summary. Tests sit next to the code they cover; Playwright lives at the repository root.

## Complexity Tracking

No constitution violations. No additional projects, repositories, or abstraction layers are
introduced beyond the required stack.
