# Human log

Every action a person took on the factory, and which of the three human
decisions it was: **deploy to production**, **spend above the cap**, or
**destructive changes to data**. Anything else a person did is listed too,
marked "not a decision", with the reason it was needed.

Times are UTC. Sources: the GitHub issue, PR, comment, deployment and
ruleset records, plus the Budget log (#19). Entries GitHub does not record
are marked *(not in GitHub records)*.

## How to tell a person from an agent

Several agents act under Alex's GitHub account, so the name "AlexPicior"
alone does not mean a person acted.

- **Kiro Agent app** (writes posts, some reviews): shown as `kiro-agent[bot]`,
  or as AlexPicior with the comment marked *via kiro-agent* (the API field
  `performed_via_github_app`).
- **AUTOMATION_PAT** (the Auto-merge workflow): enables auto-merge and
  merges as AlexPicior. A PR without the `needs-alex` label that merged by
  itself was merged by this token, not by a person.
- **Kiro CLI build session and review chats**: use Alex's `gh` login, so
  their PRs, commits and `REVIEW:` comments show as AlexPicior with no app
  marker. See the last section.

## 1. Decisions

### Deploy to production

Each production deploy waits on the `github-pages` environment until Alex
approves it (required reviewer since 2026-11-28).

| When | Deploy of |
|---|---|
| 2026-11-28 11:53 | PR #8, M1 harness |
| 2026-11-28 12:17 | PR #10, post "Your second day at the gym" |
| 2026-11-30 10:53 | PR #13, review steering change |
| 2026-11-30 11:08 | PR #15, post "Chest workout" |
| 2026-11-30 21:32 | PR #18, post "Back workout" |
| 2027-01-01 20:46 | PR #20, cost cap |
| 2027-01-01 21:14 | PR #22, post "Triceps workout" |

The four deploys before 2026-11-28 (PRs #2, #3, #5, #7) ran without an
approval, because the gate did not exist yet.

### Spend above the cap

| When | Action |
|---|---|
| 2027-01-01 21:05 | Raised `BUDGET_CAP` 0 → 300 with `set-budget.ps1` (Budget log #19). Issue #21 was paused over the cap and was released. |

### Destructive changes to data

None. The agent token cannot force-push or delete branches (ruleset), and
repair rules forbid deleting posts.

## 2. Other human actions (not decisions)

### Setup, once

| When | Action | Why a person |
|---|---|---|
| 2026-11-23 21:30 | Created the public repo `AlexPicior/ap-ssdlc-blog` | Account owner only |
| 2026-11-23 | Gave the Kiro Agent GitHub app access to the repo *(not in GitHub records)* | Account owner only |
| 2026-11-23 | Pages source = GitHub Actions; allowed auto-merge; auto-delete head branches *(not in GitHub records)* | Repo settings |
| 2026-11-23 21:39 | Created the fine-grained token and saved it as secret `AUTOMATION_PAT` | Agents must not hold their own credentials |
| 2026-11-24 | `gh auth login` on the local machine, giving the Kiro CLI build session Alex's GitHub login *(not in GitHub records)* | Needed to push and open PRs |
| 2026-11-24 21:33 | Created ruleset "main protection" | Guardrail |

### Guardrail PRs merged by hand

Auto-merge refuses any PR that touches `.github/` or `.kiro/` and labels it
`needs-alex`. A person reviewed and merged each of these.

| When | PR |
|---|---|
| 2026-11-24 21:19 | #2 Phase 1: site, CI and deploy (before auto-merge existed) |
| 2026-11-24 22:01 | #3 Phase 2: auto-merge, health and repair |
| 2026-11-25 20:00 | #5 Fix Health internal link check |
| 2026-11-28 11:53 | #8 M1 harness |
| 2026-11-30 10:53 | #13 Review steering "approve by default" (written by the Kiro agent; see the note below) |
| 2027-01-01 20:46 | #20 Cost cap |

Note on #13: the Kiro agent reviewer requested changes at 10:51. At 10:53 an
approval was posted under Alex's account with no app marker, and the PR was
merged 19 seconds later. The rule weakened the reviewer, and it is reverted
in the pre-demo hardening PR.

### Ruleset changes

| When | Action |
|---|---|
| 2026-11-28 | Ran `apply-required-checks.ps1`: required `secret-scan` and `agent-review` |
| 2027-01-01 20:54 | Ran `apply-required-checks.ps1`: added `budget` |

### Tickets (the backlog; Alex is the product owner)

| When | Ticket |
|---|---|
| 2026-11-25 20:15 | #6 Post: First day at gym |
| 2026-11-28 12:00 | #9 Post: Second day at gym |
| 2026-11-30 10:35 | #11 Post: Chest workout |
| 2026-11-30 10:59 | #14 Post: Chest workout (second attempt) |
| 2026-11-30 21:20 | #16 Post: Back workout plan |
| 2027-01-01 21:03 | #21 Post: Triceps workout |

### Steering the agents

| When | Action | Why a person |
|---|---|---|
| 2026-11-25 20:23 | Closed #6 by hand after its PR merged | The PR did not close it |
| 2026-11-30 10:49 | Closed PR #12 after the reviewer requested changes | Started over with #14 |
| 2026-11-30 10:54 | Closed #11 | Replaced by #14 |
| 2026-11-30 21:26 | Closed PR #17, a duplicate PR for #16 | Kiro opened two PRs |
| 2027-01-01 21:00 | Lowered `BUDGET_CAP` 300 → 0 | Cost cap test |
| 2027-01-01 21:08 | Added `kiro` to #21 again after the cap was raised | Kiro only starts on a label a person adds |
| 2027-01-01 20:49 / 20:53 | Closed, then reopened, the Budget log #19 | By mistake |

### Kill switch and workflow state *(not in GitHub records)*

| When | Action |
|---|---|
| 2026-11-25 | All workflows off, at Alex's request |
| 2026-11-28 | All workflows on, to build and test M1 |
| After 2026-11-30 21:36 | `toggle-workflows.ps1 off`. The old script missed `Agent review`, so that workflow stayed on |
| 2026-12-30 | All workflows on, to build the cost cap |

## 3. Actions by agents under Alex's login

GitHub shows these as AlexPicior, but no person did them.

- **Kiro CLI build session**, at Alex's request: wrote and pushed the code
  for PRs #1, #2, #3, #5, #8, #20 and the pre-demo PR. Created the labels,
  set the required reviewer on `github-pages`, set the budget variables and
  opened the Budget log (2026-12-30 21:18). On 2026-11-28 it set the
  `agent-review` status on PR #8 directly, because `review.yml` was not on
  `main` yet.
- **Review chats using `gh`** (no app marker): the `REVIEW:` verdicts on
  #8 (Kiro CLI sub-agent), #10, #13 (10:53 approval), #20 and #22. If Alex
  typed any of these by hand, move it to section 2.
- **Kiro Agent app as AlexPicior** (marked *via kiro-agent*): the verdicts
  on #12, #13 (10:51) and #15 and #18, the over-budget reply on #21, and
  PR #15.
- **AUTOMATION_PAT**: enabled auto-merge on, and merged, PRs #7, #10, #15,
  #18 and #22.

## Demo day

Add a row for every action a person takes during the demo.
