# EXAMPLE-0001 — Design

Consumes: `prd.md` (E1-S01 to E1-S03), `architecture.md` (contract). Produces: the screen
states and copy for the export control.

## Where it lives

Top right of the order list header, beside the filter summary. One control, no menu:
"Export CSV".

## States

| State | Trigger | What the owner sees |
|---|---|---|
| Idle | default | Secondary button, "Export CSV" |
| Busy | click, under 5,000 rows | Button shows "Preparing…", disabled, list still usable |
| Done | download accepted | No toast. The file is the feedback. |
| Too large | 413 from the API | Inline message under the header: "That is more than 5,000 orders. Narrow the filter and try again." |
| Failed | any other error | Same place: "The export did not start. Try again." plus a retry that reuses the filter |

## Copy

- Button: `Export CSV`
- Busy: `Preparing…`
- 413: `That is more than 5,000 orders. Narrow the filter and try again.`
- Failure: `The export did not start. Try again.`

## Rules

- The button is disabled while busy and re-enabled on every exit path.
- The 413 message names the cap, because the owner can act on a number.
- No toast on success. A toast for a download is noise, and a toast cannot be the only
  evidence anything happened.

## Accessibility

- The button keeps its accessible name while busy; "Preparing…" is a status region, not
  a rename.
- The error message is announced, and focus stays on the button.
