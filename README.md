# .github

Default community health files and organization-wide reusable GitHub Actions workflows for `hearsttv`.

## Reusable Workflows

### PR Merge Gate (`.github/workflows/pr-merge-gate.yml`)

Guards pull requests against stacked-PR retargeting, parent-branch advance races, stale stack-base pin files, and unverified external CI commit statuses (such as CircleCI jobs).

#### What it enforces
- Rejects non-`pull_request` events and cross-repository/fork PRs before checkout.
- Verifies live GitHub PR metadata (`open`, `head.ref`, `head.sha`, `base.ref`, `base.sha`) and fetches `origin/<base.ref>` to confirm the base branch has not advanced.
- Rejects empty PRs (`base.sha === head.sha`) and non-ancestor bases (`git merge-base --is-ancestor`).
- When `require-stack-base-pin` is `true` (default): forbids `stack-base-path` on PRs targeting `default-base-branch`, and requires a valid pin matching `(headBranch, baseBranch, baseSha)` (with optional positive integer `basePrNumber`) on stacked PRs.
- When `required-status-contexts` is provided: polls GitHub commit statuses on `head.sha` until all listed contexts report `success` (failing fast on `failure`/`error`), then re-verifies live PR coordinates and `origin/<base.ref>` to close concurrent retarget/advance races.

#### Caller Usage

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
    uses: hearsttv/.github/.github/workflows/pr-merge-gate.yml@main
    with:
      default-base-branch: develop
      required-status-contexts: |
        ci/circleci: static-checks
        ci/circleci: mutation
```

#### Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `default-base-branch` | `string` | `''` (repo default branch) | Trunk branch where the stack-base pin file must be absent. |
| `require-stack-base-pin` | `boolean` | `true` | Enforce stack-base pin validation on stacked PRs and absence on the default base branch. |
| `stack-base-path` | `string` | `budgets/stack-base.json` | Repository-relative path to the stack-base pin JSON file. |
| `required-status-contexts` | `string` | `''` | Newline- or comma-separated GitHub commit status contexts that must report `success` on `head.sha`. Empty skips status polling. |
| `status-poll-timeout-seconds` | `number` | `1200` | Maximum seconds to wait for required commit statuses. |
| `status-poll-interval-seconds` | `number` | `15` | Seconds between status polls while pending or missing. |
| `timeout-minutes` | `number` | `25` | GitHub Actions job timeout in minutes. |
