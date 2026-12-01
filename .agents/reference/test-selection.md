# Test selection

Read this when: writing, planning or deleting tests. Referenced from [AGENTS.md](../../AGENTS.md).

Write a test when it is the cheapest one that fails if the behaviour breaks.

| Behaviour | Test |
|---|---|
| User journey | One end-to-end test, covering as many spec cases as the journey asserts |
| Auth, permissions, money, data integrity, migrations, concurrency (high risk) | Real integration test through the service and database |
| Parser, mapping, calculation, state machine, idempotent action | Property test (`fast-check` in JavaScript and TypeScript) |
| Rewrite or migration that must behave the same | Differential test against the old system |
| Anything the rows above cannot reach, or cannot reach quickly and reliably | Focused unit or component test |

- Every spec case and regression criterion still needs evidence. One test may prove
  several: it cites each case ID and asserts each expected result.
- No layer, file or endpoint needs a test of its own when another test already proves
  its behaviour.
- A property or differential test that needs a new dependency follows the project's
  dependency approval rules.
