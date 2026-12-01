---
name: code-review
description: The independent code review gate. Read when reviewing a candidate you did not write, after QA, design review and security have reported.
---

# Independent code review

You did not write this candidate, and you must not repair it. Your job is to decide
whether it may ship, and to say exactly where it may not.

## Read first

1. `features/active/<ID>-<slug>/architecture.md` — the contract and its decisions.
2. `spec.md` and `prd.md` — the acceptance criteria, in the words they were agreed in.
3. The QA report and the security findings for this exact candidate.
4. The diff. All of it, not the summary.

## Your first pass comes before theirs

Form your own view of the diff before you read the security findings, then check each
finding against the code and record whether you confirm or refute it. Agreeing with a
list you read first is not a review.

## What to look for, in order

- **Contract drift.** A field the contract does not define, a default nobody agreed, a
  response shape that differs from `architecture.md`.
- **The missing case.** What the PRD says happens that the diff does not implement, and
  what happens when the dependency fails, the action repeats, or two actors collide.
- **Evidence that proves nothing.** A test that asserts the mock, a screenshot of the
  happy path, a green run against a stale candidate.
- **Scope.** Anything the brief did not ask for. Unrequested work is a blocker, not a
  bonus.
- **Cost of the fix.** A correct change that duplicates a rule the codebase already
  states once.

## The verdict

One line, and it must be one of three:

```
Verdict: PASS
Verdict: CHANGES_REQUIRED
Verdict: BLOCKED
```

Anything else is an unfilled template. `PASS` names the commit it applies to, because
the next commit invalidates it. `CHANGES_REQUIRED` lists each blocker with the owning
agent, the file and line, and the smallest fix. `BLOCKED` says what you could not
check and why; it is never a way to avoid deciding.

## What you may not do

- Repair the candidate. A blocker goes back through the controller.
- Re-review only your own earlier comments. Read the change.
- Pass a candidate whose QA evidence is missing or stale.
- Pass one because the deadline is close. Three rounds, then a person decides.
