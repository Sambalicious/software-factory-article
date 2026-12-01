# EXAMPLE-0001 — Code review

Reviewer: a session that did not write the code. Reviewed commit: `4f2a1c9`.

## Round 1 — blockers

- **BLOCKER[backend-engineer]:** `orders-export.ts:88` builds the header with
  `Object.keys(row)`. Column order is then whatever the driver returns, which contradicts
  `architecture.md` A2 (the list's projection order). Fix: name the columns explicitly.
- **BLOCKER[frontend-engineer]:** the 413 branch resets `busy` before the message renders,
  so the button flashes enabled. `ExportButton.tsx:41`.
- **Nice-to-have:** the failure copy says "Try again" but the retry reuses a stale filter.
  Either re-read the filter or change the copy. Not blocking.

## Round 2 — after repair

Reviewed commit: `9b7e04d`. Both blockers are closed.

- Columns are named in one place and the export test asserts the header string.
- The busy flag is cleared in `finally`, and a test covers the 413 path.
- The stale-filter note was fixed by re-reading the filter at retry time.

Verdict: PASS

Commit `9b7e04d`. The reviewer wrote none of the three changes. QA and security reports
are omitted here for brevity; a real run would name them above the verdict.

## What this file is for

It is the only thing that counts as done. A run without a PASS here is not finished, and
the PASS names the commit, because a later edit invalidates it.
