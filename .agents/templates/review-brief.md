# Review brief template

Copy this into `RUN_ROOT/briefs/`. Fill every line; a blank line is a scope gap the
reviewer has to guess at, and guessing is what makes a second pass expensive.

```md
# <Review type>: <change> (<feature or PR>)

Round <n> of 3 — mode: <full | delta>
Previous findings for this candidate: <report path, or "none, first pass">

## Candidate
- `<base sha>`..`<head sha>` (merge-base to candidate), PR #<n>, <draft | merged: no | merged: yes>
- Report path: `<RUN_ROOT>/reports/<type>-<head sha>.md`

## Delta scope (round 2 only)
- Changed since the reviewed head: `<sha>`..`<sha>`
- Confirm or refute each previous finding by ID: <IDs, one line each>
- Out of scope: everything unchanged since the previous head

## Authority (paths and sections, not pasted text)
- <spec, contract section, PRD section, copy deck, CONTEXT words>
- Repository rules: <AGENTS.md paths that apply>
- Prior evidence to use, not re-derive: <QA gate, security report, earlier review>

## Look hard at
- <the two or three places a defect is plausible, with file:line>

## Rules
- Read-only. Commit nothing, push nothing, post nothing.
- No subagents. Run only what a finding needs; never run the full suite.
- Confirm no migration number collision against current `origin/main`
  (`pnpm pr:preflight --collisions-only` in the candidate's checkout, or `git ls-tree origin/main
  apps/backend/migrations` beside the branch's added files): a number can be taken after the
  candidate's base by another branch that lands first.
- Budget: about 40 tool calls. If you would read the same file a third time or re-run
  an unchanged check, stop and report the gap instead.
- Do not review a merged candidate: report the finding as a post-merge follow-up and stop.
- Verdict line exactly: `Verdict: PASS`, `Verdict: CHANGES_REQUIRED` or `Verdict: BLOCKED`.

## Final reply
- Verdict, one line per finding with severity and file:line, report path.
```

## When it is not the advisor tier

A tests-only, docs-only, copy-only or lint/format change, or a diff under about 100
changed lines with no behaviour change, is read by the lead. Record the review level as
`lead read the diff` and keep the same brief fields minus the dispatch ceremony.

## Second pass

Every pass after the first is a delta. Dispatch the same role and tier in a fresh session
(a re-check is always a new `delegate_task`), send the previous report and the new commits —
not the whole candidate again. Three passes per pull request at most, matching the revision
loop; a fourth needs the owner's decision written into the run notes.
