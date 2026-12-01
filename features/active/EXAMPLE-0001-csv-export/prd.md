# EXAMPLE-0001 — Export the order list as CSV

Status: **example artifact set.** Written to show the shape of each file, not a real feature.

## Problem

An owner with a few hundred orders cannot answer "what did I sell last week" without
scrolling. They export the list and open it in a spreadsheet.

## Who it is for

The shop owner, on a laptop, at the end of the day. Not the buyer, not an operator.

## In scope

- Export the current filter of the order list to CSV.
- Columns: order id, date, buyer name, item count, total, status.
- Download starts immediately; no email, no background job.

## Out of scope

- Scheduled exports, email delivery, other formats.
- More than 5,000 rows. The endpoint refuses above the cap rather than truncating.

## Acceptance criteria

- E1-S01: an owner with orders can download a CSV whose row count equals the filtered list.
- E1-S02: the file opens in a spreadsheet with UTF-8 names intact.
- E1-S03: an export over the row cap returns `413` and a message naming the cap.
- E1-S04: a cell beginning with `=`, `+`, `-` or `@` is escaped so it cannot execute.

## Decisions

- D1: CSV, not XLSX. 2026-11-20, product owner. Smaller surface, no library.
- D2: cap at 5,000 rows. 2026-11-20, architect. Fits the memory budget without streaming.

## Open questions

None blocking. The filter semantics are the order list's existing filter, which this feature reuses
rather than redefines.
