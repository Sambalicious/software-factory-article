# Features

One folder per feature, named for its ticket. The folder is the unit of work: an agent
reads it to resume, a reviewer reads it to check, and a human reads it to decide.

```
features/active/<ID>-<slug>/
  prd.md           product manager   — the problem, the users, the criteria
  spec.md          spec writer       — criteria as test cases (when the feature needs it)
  architecture.md  architect         — the contract, decisions, risks, tests
  design.md        designer          — screens, states, copy, accessibility
  review.md        code reviewer     — the verdict, and the commit it applies to
  CURRENT.md       whoever resumes   — where the run got to, and what is next
```

Not every feature needs every file. A backend-only change has no `design.md`; a copy
change has no `architecture.md`. What no feature skips is `review.md`: a run without a
PASS on the head commit is not finished.

## Rules for these files

- The PRD is agreed once. Changes after that are a new decision with a date and a name.
- `architecture.md` records the contract the architect agreed. The Backend Engineer
  publishes it; no other file may define a field.
- `review.md` names its commit. A later edit invalidates the PASS.
- `CURRENT.md` is a digest, not a transcript. If it needs more than a screen, the run is
  not resumable and should be restarted from the last gate.

This is the minimum layout. A larger feature also carries `verify.md`,
`design-consult.md`, `api-contract.md`, `test-plan.md`, `security-review.md` and
`design-review.md`; the full list is in `.agents/reference/output-files.md`. Whichever
layout you use, the review file is the one that decides whether the feature is done.

`active/EXAMPLE-0001-csv-export/` is a worked example of a small feature taken from
PRD to code review.
