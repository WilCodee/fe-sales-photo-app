# Feature Specification: Photo Sales Capture

**Feature Branch**: `001-photo-sales-capture`

**Created**: 2026-12-16

**Status**: Draft

**Input**: User description: "Build the front end of a sales photo app for a small clothing,
cosmetics, groceries, CDs and gifts shop owner. Every day she writes her sales by hand in a
notebook, as a table: item name on the left, price on the right. Today she has to total and
record them manually. The app lets her photograph the page and get the data entered for her.

Main flow:
- She takes or selects a photo of her notebook page, mostly from her phone.
- The app shows the photo is being processed and tells her when it is done.
- She sees the extracted sales as an editable table: item name, category, quantity (default 1),
  and unit price per item.
- Rows the system is unsure about are highlighted so she checks them first.
- She can fix any field, add a missing row, or delete a wrong one.
- She presses Send to confirm, and sees a clear success message.
- She can upload several photos on the same day, and they all count for that date.

Why: she saves time at the end of each day, and the data is accurate because she reviews it
before it is saved.

Also needed:
- A simple daily summary showing the total sold for a chosen date.
- Clear messages if the photo cannot be read, the service is slow, or the send fails, with a
  way to retry without losing her edits.
- The photo is never kept, only the confirmed data.
- Single user, no login or payments."

## Clarifications

### Session 2026-12-16

- Q: If pressing Send appears to fail or hangs, how should the app make sure a retry does not record
  the same sales twice? → A: Each send carries a unique submission ID; the back end ignores a
  repeated submission with the same ID, so retrying is always safe and the sales are recorded once.
- Q: After how long should the app tell the owner that photo processing is taking longer than
  usual and offer to keep waiting or try again? → A: 15 seconds.
- Q: When a photo is processed successfully but no sales lines are found, what should the owner
  see? → A: A clear message that no sales were found, with two choices: try another photo, or
  add the rows manually.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Photograph a notebook page and see the extracted sales (Priority: P1)

The shop owner opens the app on her phone, takes a photo of today's handwritten sales page (or
picks one from her gallery), and waits while it is processed. When processing finishes she is
told it is done and sees the sales from the page laid out as an editable table: item name,
category, quantity (default 1), and unit price per item. Rows the system was unsure about are
highlighted so she checks them first.

**Why this priority**: This is the core value of the app — turning a handwritten notebook page
into structured sales entries without typing them by hand.

**Independent Test**: Upload a photo of a handwritten sales page and confirm that a processing
indicator appears, a completion notice is shown, and the extracted rows appear in the editable
table with uncertain rows visually highlighted.

**Acceptance Scenarios**:

1. **Given** the owner is on the capture screen, **When** she takes or selects a photo of a
   notebook page, **Then** the app shows that the photo is being processed and prevents
   starting a second upload until processing ends.
2. **Given** a photo is being processed, **When** processing completes successfully, **Then**
   the app tells her it is done and shows the extracted sales as an editable table.
3. **Given** extracted rows are shown, **When** the system was unsure about a row, **Then**
   that row is visibly highlighted with a short explanation that it needs checking.
4. **Given** extracted rows are shown, **When** the page has a price but no quantity written,
   **Then** the quantity defaults to 1.
5. **Given** the owner is on the capture screen, **When** she decides not to upload, **Then**
   she sees an empty state explaining how to take or select a photo.
6. **Given** processing finishes with no sales lines found, **When** the owner sees the result,
   **Then** a clear message says no sales were found and offers two choices: try another photo,
   or add the rows manually.

---

### User Story 2 - Review, fix, and send the extracted sales (Priority: P1)

Before anything is saved, the owner reviews the editable table. She can change item names,
categories, quantities, and unit prices, add a row that was missed, and delete a row that was
read wrongly. She checks the highlighted rows first. When she is satisfied she presses Send,
chooses the sales date (today by default), and sees a clear success message.

**Why this priority**: Data accuracy depends on the owner reviewing and correcting the data
before it is saved; without Send nothing is recorded.

**Independent Test**: With rows on the preview table, edit a field, add a row, delete a row,
press Send, and confirm the success message appears and the confirmed rows are kept.

**Acceptance Scenarios**:

1. **Given** the preview table is shown, **When** the owner edits any field of a row, **Then**
   the change is kept in the table and the row's line total and the page total update.
2. **Given** the preview table is shown, **When** the owner adds a row, **Then** a new editable
   row appears with an empty item name, an empty category, and quantity 1.
3. **Given** the preview table is shown, **When** the owner deletes a row, **Then** the row is
   removed and the page total updates.
4. **Given** the owner changes a highlighted row, **When** the row now has valid values, **Then**
   the highlight clears so she can see what still needs checking.
5. **Given** all rows are valid, **When** the owner presses Send, **Then** the confirmed rows
   are recorded for the selected sales date and a clear success message is shown.
6. **Given** a row is missing an item name, has a non-positive or non-whole quantity, or has an
   empty or invalid unit price, **When** the owner tries to send, **Then** the app explains
   which fields need fixing and does not send.
7. **Given** the preview has no rows, **When** the owner is on the preview screen, **Then** she
   sees an empty state and cannot send.
8. **Given** sending is already in progress, **When** the owner taps Send again, **Then** no
   duplicate sales are recorded.

---

### User Story 3 - Upload several photos for the same day (Priority: P2)

The owner finishes one notebook page and sends it. She then photographs the next page from the
same day, or comes back later with another photo. Every confirmed photo counts toward the same
sales date, and none of them overwrite or replace the earlier ones.

**Why this priority**: A busy day often spans more than one notebook page; all of it must count
for that day.

**Independent Test**: Send confirmed sales from one photo for today, then upload a second photo
for the same date and send it; confirm the daily summary for today reflects both sets of sales.

**Acceptance Scenarios**:

1. **Given** one photo's sales were already sent for today, **When** the owner sends sales from
   a second photo for today, **Then** both sets of sales count toward today's total.
2. **Given** a photo's sales were just sent, **When** the success message is shown, **Then** the
   owner can start another photo or go to the daily summary.
3. **Given** two photos contain the same item, **When** both are confirmed for the same date,
   **Then** the item appears as separate sale lines and nothing is merged or dropped.
4. **Given** the owner uploading another page for the same day, **When** she is on the capture
   screen, **Then** the sales date defaults to today.

---

### User Story 4 - Check the daily summary for any date (Priority: P2)

The owner opens a simple daily summary, picks a date, and sees the total sold for that day — the
sum of all confirmed sales lines for that date, from every photo sent that day.

**Why this priority**: The daily total is the number she needs for her records and the reason
she photographs her notebook.

**Independent Test**: With confirmed sales on one or more dates, open the summary, choose a
date, and confirm the total shown equals the sum of the confirmed line totals for that date.

**Acceptance Scenarios**:

1. **Given** confirmed sales exist for a date, **When** the owner picks that date on the
   summary, **Then** she sees the total sold for that date.
2. **Given** no sales exist for a chosen date, **When** the owner picks that date, **Then** she
   sees a clear empty state saying there are no sales for that date.
3. **Given** the owner is on the summary, **When** she changes the date, **Then** the summary
   updates to show the total for the newly chosen date.

---

### User Story 5 - Recover from failures without losing edits (Priority: P3)

Sometimes the photo cannot be read, the service is slow, or sending fails. In every case the
owner sees a clear, simple message explaining what happened and what she can do, and she can
retry without losing the edits she has already made.

**Why this priority**: Failures are unavoidable in real use; recovering gracefully keeps the
reviewed data safe and the app trustworthy.

**Independent Test**: Simulate an unreadable photo, a slow processing response, and a failed
send; confirm each shows a clear message and that retrying after a failed send keeps all edits.

**Acceptance Scenarios**:

1. **Given** the photo cannot be read, **When** processing fails, **Then** the owner sees a
   clear message and can retry with a new photo.
2. **Given** processing is taking longer than usual, **When** 15 seconds pass without it
   finishing, **Then** the app shows a clear message that it is still working and offers to keep
   waiting or try again.
3. **Given** the owner presses Send, **When** sending fails, **Then** the app shows a clear
   message, keeps every row and edit exactly as it was, and offers a retry.
4. **Given** a send failed or hung, **When** the owner retries, **Then** the retry reuses the
   same submission identifier, the confirmed sales are recorded once even if the first attempt
   also reached the back end, and the success message is shown.
5. **Given** the owner has unsent edits in the preview, **When** she navigates away, **Then**
   the app warns her that unsent changes will be lost.

---

### Edge Cases

- What happens when processing succeeds but the page has no sales lines (blank or unreadable)?
  The app shows a clear message that no sales were found and offers two choices: try another
  photo, or add the rows manually; nothing is saved until the owner sends.
- What happens when the owner adds rows manually after a no-sales-found result? She enters them in
  the same editable preview table and sends them like any other photo's rows.
- What happens when only some lines are uncertain? Only those rows are highlighted; the rest
  are shown normally and can still be edited.
- What happens when the owner leaves prices or categories blank, or writes prices with decimals
  or comma separators? Prices with decimal or comma separators are accepted when valid; blank
  item names, invalid quantities, and missing or invalid unit prices block sending with an
  explanation.
- What happens when the owner sends a preview with a highlighted row she did not change? The
  row is still sent if it has valid values; highlighting is a prompt to check, not a block.
- What happens if the connection is lost while the photo is being processed or while sending?
  The app shows a clear failure message and offers a retry without losing edits; a retried send
  keeps its original submission identifier, so it is not recorded twice if the first attempt
  actually succeeded.
- What happens when a photo is too large or not an image? The app handles it before processing
  and shows a clear message instead of failing silently.
- What happens when the daily summary is opened for a date far in the past or future? The owner
  can pick any date; dates with no confirmed sales show the empty state.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST let the owner take a photo with the device camera or select a photo
  from her device, on the capture screen.
- **FR-002**: System MUST show a processing state while the photo is being read and tell the
  owner clearly when processing is done.
- **FR-003**: System MUST present the extracted sales as an editable table with columns: item
  name, category, quantity, and unit price per item.
- **FR-004**: System MUST default the quantity of each extracted row to 1 when no quantity is
  present on the page, and allow it to be edited.
- **FR-005**: System MUST visibly highlight rows the system was unsure about, with a short
  explanation that they need checking, and clear the highlight once the row is corrected.
- **FR-006**: System MUST let the owner edit any field, add a missing row, and delete a wrong
  row before sending.
- **FR-007**: System MUST compute each row's line total as quantity × unit price and show the
  total for the current photo's table.
- **FR-008**: System MUST allow the owner to choose the sales date for a photo, defaulting to
  today, before sending.
- **FR-009**: System MUST block sending and explain which fields need fixing when any row has a
  blank item name, a quantity that is not a positive whole number, or a missing or invalid unit
  price; it MUST block sending when the table has no rows.
- **FR-010**: System MUST record the confirmed rows for the chosen sales date when the owner
  presses Send, and show a clear success message afterwards.
- **FR-011**: System MUST allow several photos to be confirmed for the same sales date, with all
  of their rows counting toward that date and none overwriting or merging with earlier rows.
- **FR-012**: System MUST give each confirmed send a unique submission identifier and reuse that
  same identifier on every retry of that send, so that repeated taps and retries never record the
  same sales twice; the back end MUST ignore duplicate submissions with the same identifier.
- **FR-013**: System MUST NOT keep the photo after processing; only the confirmed sales rows
  are retained.
- **FR-014**: System MUST provide a daily summary where the owner chooses a date and sees the
  total sold for that date, calculated from all confirmed sales rows for that date.
- **FR-015**: System MUST show a clear empty state on the daily summary when the chosen date has
  no confirmed sales.
- **FR-016**: System MUST show clear, simple messages when the photo cannot be read, when
  processing is slow, or when sending fails, and MUST offer a way to retry. Processing counts as
  slow when it has not finished 15 seconds after the owner submits the photo; at that point the
  app MUST show a still-working message and offer to keep waiting or try again.
- **FR-017**: System MUST preserve all rows and edits in the preview when sending fails or is
  retried, and MUST warn before leaving if there are unsent edits.
- **FR-018**: System MUST handle loading, error, and empty states on every screen.
- **FR-019**: System MUST require no login, account, or payment from the owner.
- **FR-020**: System MUST be usable on a phone: the full capture, review, send, and summary flow
  MUST work on a small touch screen without zooming or horizontal scrolling.
- **FR-021**: System MUST handle a successful processing result with no sales lines by showing a
  clear "no sales found" message and offering two choices: try another photo, or add the rows
  manually in the editable preview table.

### Key Entities

- **Sale row**: One line the owner confirms before sending — item name, category, quantity,
  and unit price per item, with a flag for whether the system was unsure about it and the
  computed line total.
- **Photo upload**: One photo submitted for processing, together with its processing status
  (in progress, done, failed) and the extracted rows. The photo itself is not retained after
  processing.
- **Submission**: One confirmed set of sale rows sent for a sales date, identified by a unique
  submission identifier that stays the same across retries so a send is recorded at most once.
- **Confirmed sale**: A sale row that the owner sent and that was saved for a sales date.
- **Sales date**: The day the confirmed sales belong to; several photo uploads can contribute to
  the same sales date.
- **Daily summary**: The total sold for a chosen sales date, summed over all confirmed sales for
  that date.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A shop owner can go from taking a photo of a typical notebook page (up to 20
  lines) to seeing the editable table in under 15 seconds on a normal connection, and from
  photo to confirmed sales in under 2 minutes.
- **SC-002**: 100% of saved sales match exactly what the owner confirmed in the editable table
  before pressing Send.
- **SC-003**: 100% of photos are discarded after processing; no photo is retained after the
  owner leaves the review flow or processing ends.
- **SC-004**: The owner can correct any row, add a row, or delete a row in the preview and send
  the result without re-uploading the photo.
- **SC-005**: The daily total shown for a chosen date matches the sum of all confirmed sale
  rows for that date in 100% of cases, including days with several confirmed photos.
- **SC-006**: Every failed or slow case (unreadable photo, slow processing, failed send) shows a
  clear message and a retry path, and a failed send never loses the owner's edits.
- **SC-007**: The complete primary flow can be finished on a phone screen sized 360 px wide with
  no zooming and no horizontal scrolling.
- **SC-008**: A first-time user can complete a photo upload and confirm the sales on her own
  without written instructions, in a usability check with at least 4 of 5 testers succeeding.

## Assumptions

- The shop operates in one local currency; prices may include decimals and comma separators.
- Default category values come from a small fixed list relevant to the shop's goods (clothing,
  cosmetics, groceries, CDs, gifts), with the owner able to type another category.
- The sales date defaults to today; the owner may change it before sending.
- Multiple photos for the same day accumulate; identical item names are kept as separate rows
  and are not merged.
- Highlighting an uncertain row is a prompt to check, not a blocker; a highlighted row with
  valid values can be sent unchanged.
- The daily summary shows the total amount sold and the number of confirmed sale rows for the
  chosen date; editing or deleting already-confirmed sales, tax, discounts, refunds, and
  inventory tracking are out of scope.
- The app is single-user with no login, accounts, or payments.
- The app relies on a separate existing back-end service for extracting sales from the photo and
  for storing and retrieving confirmed sales; the back-end contract, its validation, and any
  size or format limits it imposes are defined outside this feature.
- Photos are compressed in the browser before sending and handled per the project constitution;
  the owner sees a clear message if a selected file cannot be used as a photo.
