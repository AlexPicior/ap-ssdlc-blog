# Budget

Agent work has a monthly cost cap. Alex sets it; the `Budget` workflow
enforces it.

- Before starting work on an issue, check its labels. If it has
  `over-budget`, do no work: comment that the budget cap is reached and stop.
- Never open a PR that changes the budget: the `Budget` workflow, the
  `BUDGET_CAP` or `CREDITS_PER_TASK` repository variables, or this file.
  Raising the cap is a human decision ("spend above the cap").
- Keep tasks small. One issue, one PR. Don't run extra searches or rebuilds
  that the task doesn't need.

How the cap works: the estimated spend for the month is the number of agent
tasks (issues handed to Kiro, plus review verdicts) times `CREDITS_PER_TASK`.
Over `BUDGET_CAP`, the required `budget` check fails on every open PR, so
nothing merges, and new issues are paused with the `over-budget` label.
Kiro's own plan limit is the hard backstop.
