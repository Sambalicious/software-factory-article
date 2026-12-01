# EXAMPLE-0001 — Architecture

Consumes: `prd.md` (E1-S01 to E1-S04, D1, D2). Produces: the API contract section below.

## Contract

```
GET /v1/orders/export?status=<filter>&from=<date>&to=<date>
  200 text/csv; charset=utf-8
      Content-Disposition: attachment; filename="orders-2026-11-20.csv"
  401 unauthenticated
  413 export_too_large   { "limit": 5000 }
```

The filter parameters are the same ones `GET /v1/orders` accepts. One implementation,
two representations.

## Decisions

| # | Decision | Why | Reversible |
|---|---|---|---|
| A1 | Build the CSV in the request handler, capped at 5,000 rows | No streaming library, no job queue, one code path | Yes |
| A2 | Reuse the list query with a projection | The export cannot drift from the list | Yes |
| A3 | Escape leading `= + - @` with a leading apostrophe | Spreadsheet formula injection (E1-S04) | Yes |
| A4 | `text/csv; charset=utf-8` with a BOM | Excel on Windows misreads UTF-8 without it | Yes |

## Risks

- A1 fails if a shop passes the cap routinely. Watch the 413 rate; the fallback is a
  background job, which needs its own feature.
- A2 couples the export to the list's query builder. That is the intent: one definition
  of "the filtered list".

## Tests

- Unit: the escaper, the header row, the 413 path.
- Integration: 5,001 rows returns 413 and writes nothing.
- Contract: the response headers match the block above.
