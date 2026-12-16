<!--
Sync Impact Report
==================
Version change: 1.1.0 -> 1.2.0
Modified principles:
  - VIII. Single Source of Truth for the API Contract: now names the back end's
    OpenAPI schema as the source of truth and requires a typed `openapi-fetch`
    client instead of plain `fetch`
Modified sections:
  - Technology & Platform Constraints: HTTP stack now specifies `openapi-fetch`
    (plain `fetch` disallowed); added API contract stack entry; `openapi-fetch`
    listed as the approved exception to the new-library rule
  - Development Workflow & Quality Gates: review checklist requires all API calls
    through the typed `openapi-fetch` client
Added sections: none
Removed sections: none
Follow-up TODOs: none
-->

# Sales Photo App Front End Constitution

## Core Principles

### I. Free Tier Only

The front end MUST run entirely on free-tier services. It MUST deploy to the Vercel
free plan and MUST NOT depend on any paid service, paid add-on, or paid API. Any
dependency or service that requires a paid tier is out of scope.

Rationale: the project must stay cost-free to operate.

### II. Back End API Is the Only Data Path

The front end MUST communicate with the back end exclusively through its HTTP API. It
MUST NOT call Gemini, the database, or any other back-end-internal service directly.
Uploads, extraction results, edits, and submissions MUST all flow through the back
end API.

Rationale: keeps credentials, vendor calls, and data access in one trusted place.

### III. No Secrets in the Front End

The front end MUST NOT contain secrets, API keys, tokens, or credentials in source
code or in browser-exposed environment variables (such as `NEXT_PUBLIC_*`). Any
value exposed to the browser MUST be treated as public. Secrets belong only in the
back end.

Rationale: anything shipped to the browser is readable by anyone.

### IV. Photos Are Never Stored

Uploaded photos MUST NOT be stored by the front end — not on a server, not in
browser storage, and not on disk beyond their in-memory processing lifetime. Before
sending, the photo MUST be compressed in the browser to approximately 2000px JPEG
and under 1 MB. After compressing, the front end MUST check the size and, if it is
still over 4 MB, shrink it again before sending. Photos are sent only for
processing and are discarded afterwards.

Rationale: protects user data and keeps uploads within free-tier limits.

### V. Human-in-the-Loop Preview

After extraction, the user MUST always preview the extracted data as an editable
table and MUST be able to fix any field before sending it to the back end. No
extracted data may be submitted without the user's explicit confirmation of the
preview.

Rationale: handwritten extraction can be wrong; the user owns the final data.

### VI. Validate Every Back End Response

Every response from the back end MUST pass a quick shape check before it is shown
or rendered. A malformed or unexpected response MUST surface as a clear error state
and MUST NOT crash or break the screen.

Rationale: a bad response must never leave the user with a broken screen.

### VII. Explicit Screen States

Every screen MUST handle loading, error, and empty states. When the back end fails
or is slow, the UI MUST show a clear, simple message and keep the user oriented.

Rationale: the back end is a separate service and can fail or lag at any time.

### VIII. Single Source of Truth for the API Contract

The API contract (request and response shapes) MUST be defined in one place in the
codebase and MUST be kept in sync with the back end repository, using the back end's
OpenAPI schema as the source of truth. All API calls MUST go through an
`openapi-fetch` client typed from that schema; plain `fetch` MUST NOT be used for API
calls. UI and API client code MUST consume these shared types rather than
redefining shapes locally.

Rationale: one definition prevents drift between front end and back end.

### IX. Mobile First

The app MUST be designed mobile first: the primary flow — taking or choosing a
photo, previewing, editing, and sending — MUST work well on a phone. Layouts,
controls, and tap targets MUST be usable on small touch screens.

Rationale: the user will most likely take the photo from a phone.

### X. Simplicity First and Clean Architecture

Simplicity comes first: no extra library, abstraction, or layer is added until a
real need appears. Code MUST stay clean and organized with clear separation of
concerns — UI components, state and hooks, API client, and contract/domain types —
in small, well-named modules. Any added complexity MUST be justified.

Rationale: a small app stays maintainable when it does only what it needs.

## Technology & Platform Constraints

### Stack

- **Framework**: Next.js (App Router) with React.
- **Language**: TypeScript for all application code, in strict mode. `any` MUST NOT
  be used to bypass the API contract; unknown data is narrowed by the shape check.
- **UI**: Tailwind CSS for styling and shadcn/ui for all UI components. shadcn/ui
  components are copied into the repository and owned locally. No other component
  library or CSS framework.
- **State**: React state and hooks. No state-management library until a real need
  appears.
- **HTTP**: `openapi-fetch` for all back end API requests, typed from the back end's
  OpenAPI schema. Plain `fetch` MUST NOT be used for API calls. No vendor SDKs and no
  direct Gemini or database client in the front end.
- **API contract**: the back end's OpenAPI schema is the single source of truth;
  generated or derived TypeScript types live in one module and cover requests,
  responses, and errors.
- **Images**: browser-native APIs (Canvas, `createImageBitmap`, `toBlob`) for
  compression and resizing. No image-processing library unless a demonstrated need
  appears.
- **Capture**: the browser file input with `accept="image/*"` (and `capture` where
  useful), so the phone can open its camera directly.
- **Hosting**: the Vercel free plan, within its free build and runtime limits and
  with no paid add-ons.
- **Back end**: a separate repository, reached only over its HTTP API.

### Constraints

- `openapi-fetch` is the approved HTTP client and does not need further
  justification.
- Other new libraries require a demonstrated need that the existing stack cannot meet
  simply, and MUST be justified in the change description.
- No secrets in source or in browser-exposed environment variables (`NEXT_PUBLIC_*`).
  The only public configuration is the back end base URL.
- Free tier only: no paid service, paid add-on, or paid API.

## Development Workflow & Quality Gates

- Changes to the API contract MUST be made in lockstep with the back end repository;
  a change that alters request or response shapes without the matching back end
  change is incomplete.
- Reviews MUST verify: no secrets exposed, no direct Gemini or database calls, all
  API calls through the typed `openapi-fetch` client (no plain `fetch`), no photo
  persistence, compression and the over-4-MB shrink step intact, shape check before
  preview, editable preview gate, loading/error/empty states, mobile-friendly layout,
  free-tier-only services, and no unjustified dependencies or abstractions.
- Code MUST be organized into clear layers: UI components, state and hooks, API
  client, and contract/domain types. The API contract MUST live in one module.
- Before merging, the primary flow MUST be verified at a phone-sized viewport.

## Governance

This constitution supersedes other practices. Amendments MUST be documented in
writing with rationale, approved by the project owner, and applied in this file
together with a version bump. Versioning follows semantic versioning: MAJOR for
backward-incompatible principle removals or redefinitions, MINOR for new principles
or sections or material expansion of guidance, PATCH for clarifications, wording
fixes, and non-semantic refinements. Every change and review MUST verify compliance
with this constitution; any violation MUST be fixed or explicitly justified and
recorded before merge.

**Version**: 1.2.0 | **Ratified**: 2026-12-16 | **Last Amended**: 2026-12-16
