# Software factory: starter project

A starter repository for a software factory. It is the part that lives in **your**
project: the rules, the roles, the pipeline reference, the templates, and the artifacts a
run leaves behind.

It contains nothing about any particular product. There is one worked feature, invented
for the purpose, that shows the shape of each artifact.

## What a run looks like

1. **Product** writes a PRD from your idea.
2. **Spec, architecture and design** run in parallel, each from the PRD.
3. The **API contract** is published. Nobody builds before this exists.
4. **Builders** run in parallel from the same contract: backend, frontend, infrastructure,
   threat model, tests.
5. **Gates** run in order: QA, design review, security, code review. Each gate is a
   separate session from the work it checks.
6. The run ends **verified** or with **blockers**. A blocker goes to its causal owner,
   dependent work is invalidated, and the gates run again. Three rounds, then a human
   decides.
7. Nothing is merged or deployed by the factory. That stays with the person running it.

## Layout

```
AGENTS.md                    navigation pointers the agent reads first
.agents/
  rules/                     eight binding rules, numbered
  reference/                 pipeline, roster, model policy, handoff, revisions
  *.md                       one role file per agent
  agents/                    advisor, audit and explore subagents
  commands/                  overnight, retro, complete-feature
  templates/                 CURRENT, DESIGN, review brief
  skills/                    three examples: retro, writing-for-agents, verify
features/
  active/EXAMPLE-0001-…/     one feature walked through the whole pipeline
```

## How to use it

1. Copy `.agents/` and `AGENTS.md` into your repository.
2. Replace the pointers in `AGENTS.md` that name paths from this project, if any.
3. Read `.agents/reference/role-model-policy.md` and set the models you actually have.
   Nothing else in the pipeline names a model.
4. Create `features/active/<ID>-<slug>/` for the first feature and let the Product
   Manager write `prd.md` there.
5. Run the retro after the first run. It will tell you which of these files are wrong for
   your repo, which is the point of the whole exercise.

## What is deliberately missing

- **The controller.** It caps concurrency and repair rounds and persists run state. It is
  a separate program, and the pipeline works without it; you enforce the caps yourself.
- **The script and hook layer.** `pr-gate`, the dispatch ledger, the model guards. Rule 04
  and 12 describe what they enforce. The scripts ship with the factory install, and paths
  under `scripts/agents/` refer to that install, not to this repository.
- **The skills library.** Three skills are included to show the shape. The rest are
  framework-specific and belong to whichever project needs them.

## Where the rules came from

The files in `.agents/rules/` are the real rules from a working install, with
project-specific references removed. They are short because they are meant to be read in
the middle of a task, not studied.

## Licence

MIT, apart from anything a contributor adds under their own name.
