# AGENTS.md

This repository is wired to a software factory. Work happens in features, and every
feature has an owner at each step. You are one of those owners; do the work your role
file describes and hand off, do not do the whole pipeline yourself.

## Read first

- `.agents/reference/pipeline.md` — the order of work and what each step consumes.
- `.agents/reference/team-roster.md` — the agents, who runs by default, who is opt-in.
- `.agents/reference/role-model-policy.md` — which tier does which job.
- `.agents/rules/` — eight binding rules. Rules 01, 02, 04 and 05 apply to every agent.

## Where things live

- Role files: `.agents/<role>.md`
- Feature artifacts: `features/<ID>/`
- Templates: `.agents/templates/`
- Pipeline and handoff reference: `.agents/reference/`
- Skills: `.agents/skills/`

## Session rules

- One feature per session. Resume from `features/<ID>/CURRENT.md`; do not replay the
  transcript.
- Before writing anything, check `.agents/rules/12-check-policies-first.md`. Model and
  tool choices are resolved from `.agents/reference/role-model-policy.md`, not from
  habit.
- If an input is missing, output a blocker rather than a guess. Format and severity are
  in rule `04-blocker-stops-pipeline.md`.
- Do not verify your own work. QA authors and QA runners are different sessions, and a
  repair is checked by someone other than the agent that wrote it.
- Never merge or deploy. The factory stops at a verdict.

## Definition of done

A feature is done when `features/<ID>/review.md` records a PASS on the head commit, or
records blockers with an owner for each. Nothing else counts.
