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
5. **Gates** run after them. QA and design review run at the same time, then security,
   then an independent code review. Each gate is a separate session from the work it
   checks.
6. The run ends **verified** or with **blockers**. A blocker goes to its causal owner,
   dependent work is invalidated, and the independent branches carry on. Three rounds,
   then a human decides.
7. Nothing is merged or deployed by the factory. That stays with the person running it,
or with a separate CI gate in the project, which is not part of this repository.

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
  models.json                role → tier → model, per client
  skills/                    five skills, and what is deliberately not shipped
features/
  active/EXAMPLE-0001-…/     one feature walked from PRD to code review
```

## How to use it

1. Copy `.agents/` and `AGENTS.md` into your repository.
2. Read `.agents/reference/team-roster.md` and delete the roles you will not run. The
   four opt-in roles are already marked.
3. Open `.agents/models.json` and set the models you actually have. Every role resolves
   its model from that file, and the tier table in the policy is generated from it.
4. Prune the skills. `.agents/skills/README.md` explains what the role files expect and
   what to do about the pointers you cannot satisfy.
5. Create `features/active/<ID>-<slug>/` for the first feature and let the Product
   Manager write `prd.md` there.
6. Run the retro after the first run. It will tell you which of these files are wrong
   for your repo, which is the point of the whole exercise.

Claude Code reads `CLAUDE.md`, not `AGENTS.md`. If that is your client, point one at the
other: `ln -s AGENTS.md CLAUDE.md`.

## First run

`.agents/reference/invoking-pipeline.md` holds the prompt that starts a run. It is worth
reading before your first one, because it is short and it names the order. The shape:

```
I have a product idea. Run the full startup team pipeline on it.

Idea: [your idea here]

Steps:
1. Derive the next feature ID and a 2–4 word slug. Create
   features/active/<ID>-<slug>/.
2. Follow the instructions in .agents/reference/instructions.md in order, using the
   enabled defaults. The pipeline diagram is in .agents/reference/pipeline.md.
3. Invoke the Copywriter and the SEO Specialist only when their fast-lane triggers apply.
4. Route blockers through bounded repairs, and report verification results and remaining
   blockers rather than release approval.
```

## What is deliberately missing

- **The controller.** It caps concurrency and repair rounds and persists run state. It is
  a separate program, and the pipeline works without it: you enforce the caps yourself.
  `.agents/skills/factory-loop/SKILL.md` describes the protocol it implements, so an agent
  can follow it with or without the binary.
- **The script and hook layer.** `pr-gate`, the dispatch ledger, the model guards. Rules
  04 and 12 describe what they enforce. The scripts ship with the factory install, and
  paths under `scripts/agents/` refer to that install, not to this repository.
- **The skills library.** Five skills ship, the ones the workflow needs. The rest are
  framework-specific and belong to whichever project needs them;
  `.agents/skills/README.md` lists what the role files expect.
- **The factory install itself.** The controller, the hooks and the sync scripts are not
  published. Nothing in this repository requires them.

## Where the rules came from

The files in `.agents/rules/` are the real rules from a working install, with
project-specific references removed. They are short because they are meant to be read in
the middle of a task, not studied. Several record the incident that produced them, which
is why they are testable and not aspirational.

## Licence

MIT.
