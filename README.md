# .github

Default community health files and organization-wide reusable GitHub Actions workflows for `hearsttv`.

## Reusable Workflows

### PR Merge Gate (`.github/workflows/pr-merge-gate.yml`)

Guards pull requests against stacked-PR retargeting, parent-branch advance races, stale stack-base pin files, and unverified external CI commit statuses (such as CircleCI jobs).

#### What it enforces
- Rejects non-`pull_request` events and cross-repository/fork PRs before checkout.
- Verifies `origin/<base.ref>` has not advanced and confirms live GitHub PR metadata (`open`, `head.ref`, `head.sha`, `base.ref`, `base.sha`).
- Rejects empty PRs (`base.sha === head.sha`) and non-ancestor bases (`git merge-base --is-ancestor`).
- When `require-stack-base-pin` is `true` (default): inspects the verified `head.sha` Git commit tree directly (not the working directory). Forbids any entry at `stack-base-path` on PRs targeting `default-base-branch`, and requires a committed regular file (`100644`/`100755`) matching `(headBranch, baseBranch, baseSha)` (with optional positive integer `basePrNumber`) on stacked PRs.
- When `required-status-contexts` is provided: polls GitHub **Commit Statuses** (`/repos/{owner}/{repo}/commits/{sha}/status`, not Check Runs) on `head.sha` until every listed context reports `success` (failing fast on `failure`/`error`), then re-verifies `origin/<base.ref>` and live PR coordinates to detect retargets or base advances observed during polling. Pair with GitHub branch protection ("Require branches to be up to date before merging") for merge-time atomicity.

#### Caller Usage

Pin the reusable workflow to a reviewed commit SHA (or `@main` after publication). Context names in `required-status-contexts` are matched **exactly** against the caller repository's CircleCI / commit status names — verify your repository's exact names via `gh api repos/<owner>/<repo>/commits/<head-sha>/status --jq '.statuses[].context'`.

**Example — repositories with hyphenated CircleCI job names (e.g. `audrey2-v2`, `audrey2-v2-admin`):**

```yaml
name: PR Merge Gate

on:
  pull_request:
    types: [opened, reopened, synchronize, edited]

concurrency:
  group: pr-merge-gate-${{ github.event.pull_request.number }}
  cancel-in-progress: true

permissions:
  contents: read
  pull-requests: read
  statuses: read

jobs:
  pr-merge-gate:
    uses: hearsttv/.github/.github/workflows/pr-merge-gate.yml@<pinned-sha>
    with:
      default-base-branch: develop
      required-status-contexts: |
        ci/circleci: static-checks
        ci/circleci: mutation
```

**Example — repositories with underscored CircleCI job names (e.g. `audrey2-v2-warmer`):**

```yaml
jobs:
  pr-merge-gate:
    uses: hearsttv/.github/.github/workflows/pr-merge-gate.yml@<pinned-sha>
    with:
      default-base-branch: develop
      required-status-contexts: |
        ci/circleci: static_checks
        ci/circleci: mutation
```

#### Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `default-base-branch` | `string` | `''` (repo default branch) | Trunk branch where the stack-base pin file must be absent. |
| `require-stack-base-pin` | `boolean` | `true` | Enforce stack-base pin validation on stacked PRs and absence on the default base branch. |
| `stack-base-path` | `string` | `budgets/stack-base.json` | Repository-relative POSIX path to the stack-base pin JSON file in the PR head commit tree. |
| `required-status-contexts` | `string` | `''` | Newline- or comma-separated exact GitHub commit status contexts that must report `success` on `head.sha`. Empty skips status polling. |
| `status-poll-timeout-seconds` | `number` | `1200` | Maximum seconds to wait for required commit statuses (enforced strictly across requests). |
| `status-poll-interval-seconds` | `number` | `15` | Seconds between status polls while pending or missing (minimum `5`). |
| `timeout-minutes` | `number` | `25` | GitHub Actions job timeout in minutes. |
