---
name: factory-loop
description: The controller protocol. Read before dispatching a role, handing off an artifact, or returning a blocker, so every step has one owner and one input.
---

# The factory loop

The controller is the only thing that decides what runs next. Agents produce artifacts
and findings; the controller dispatches, records, and routes. Read this before you
dispatch or hand off.

## One feature per session

A session serves one feature folder, `features/active/<ID>-<slug>/`. Resume from
`CURRENT.md`, never by replaying a transcript. If the digest is longer than a screen,
the run is not resumable: restart from the last gate.

## The handoff

Every dispatch names five things and nothing else:

| Field | What it holds |
|---|---|
| Goal | the one artifact this step produces |
| Inputs | the exact file paths it may read, not their contents |
| Acceptance | the criterion that makes the artifact done |
| Boundaries | what it must not touch or decide |
| Model | the tier, resolved from `.agents/models.json` |

An agent that needs an input the dispatch did not name returns a blocker. It does not
go looking, and it does not guess.

## Gates run in order

QA and design review run at the same time, on the same candidate. Security follows
them, then the independent code review. A gate never runs on a candidate the previous
gate rejected, and a gate is always a different session from the work it checks.

## Blockers

A blocker is a structured finding: source step, category, the criterion it affects,
expected and actual behaviour, evidence, and the candidate identity. The controller
assigns the causal owner, invalidates the work that depended on it, and lets
independent branches continue. A repaired branch is checked by someone other than the
agent that wrote the fix.

## Three rounds, then a person

A repair wave is bounded: three rounds, each producing a new candidate and invalidating
the evidence on the old one. If the third round does not close the blocker, the run
stops and the decision goes to the owner, with the finding history attached.

## What the controller does not do

It records what agents report. It cannot prove a test ran, it cannot see token spend,
and it does not merge or deploy. A verdict is where its authority ends.
