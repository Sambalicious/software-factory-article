# Skills

Five skills ship here. They are the ones the workflow depends on:

| Skill | Who reads it | Why it is in the starter |
|---|---|---|
| [`retro/`](retro/SKILL.md) | a human, after a run | Turns a run's artifacts into proposed fixes for the files that steer the next run |
| [`writing-for-agents/`](writing-for-agents/SKILL.md) | whoever edits rules and role files | The style every rule in this repo is written in |
| [`verify/SKILL.md`](verify/SKILL.md) | the agent proving a UI change | The shape of a verification: launch, drive, read back, keep, clean up |
| [`factory-loop/`](factory-loop/SKILL.md) | every agent | The controller protocol: handoffs, gates, blockers, rounds |
| [`code-review/`](code-review/SKILL.md) | the independent reviewer | The review gate, and what a verdict has to say |

## What is not here

The role files name more skills than any starter can carry: `clean-code`, `tdd`,
`nestjs-best-practices`, `typescript-best-practices`, `blast-radius`, `unslop`,
`diagnosing-bugs`, `agent-browser`, `dispatch-worker`, a dozen framework skills and the
rest. They are the working library of one install, most of them tied to a stack you may
not use.

Two ways to handle that:

- **Prune.** Delete the lines in each role file that name skills you will not install.
  A role file that points at a missing file is skipped, not a blocker, but pruning is the cleaner default.
- **Replace.** Write your own short version of the few that matter and point the role
  file at it. A good skill is a page, not a library.

Either way, do not leave a pointer to a file that is not there.
