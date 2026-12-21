# Soroban Budget Action - Documentation

::: info Versions
Behaviour marked **(since v0.2.3)** is in the Action's [v0.2.3](https://github.com/BudgetGate/soroban-budget-action/releases/tag/v0.2.3) (2026-12-02) and not in `@v0.2.2` or earlier.
:::

## How it works

1. **Find the binary.** Uses `binary-path` if set. Otherwise, if `binary-version` is set, picks the runner's binary (`budget-core-<os>-<arch>` for Linux, macOS or Windows on x64 or arm64; `.exe` on Windows), downloads `SHA256SUMS` from the core release `v<version>` and fails the step if it has no entry for that binary (core v0.2.1 and earlier only ship Linux x64), then downloads the binary, fails if its SHA-256 differs, and caches it with `@actions/tool-cache`. A cached binary for the resolved version is reused when its SHA-256 still matches; a corrupt cached copy is replaced with a warning. With `binary-version: latest`, the latest release is resolved first, and the resolved version is used for the cache and attestation checks. Any other runner fails before downloading. Otherwise runs `./budget-core`. With `verify-attestation: true`, after the checksum matches, the Action runs `gh attestation verify --repo BudgetGate/soroban-budget-core` against the binary before running it: the checksum proves the file matches the release's `SHA256SUMS`, while the attestation proves the core release workflow built it. A failed verification, a release without an attestation, or a runner without `gh` stops the run with an error. The token is passed to `gh` through its environment, not on the command line or in the log. **(since v0.2.3)** On a pull request, a binary at `binary-path` (or `./budget-core`) that is committed in the repository fails the step, since the pull request could replace it with one that always passes. Build it in an earlier step without committing it, or use `binary-version`.
2. **Pick the baseline.** A file at `baseline-path`, if it exists. Otherwise the snapshot saved in the Actions cache for the PR's base commit, or the most recent one. Otherwise an empty baseline: every function shows as `🆕 NEW` and the PR comment says no baseline was found. **(since v0.2.3)** On a pull request, a baseline file committed in the repository is read from the PR's base commit, so the pull request cannot lower the bar it is measured against: if the pull request changes it, the comment says so and the change applies once merged; if the pull request adds it, it is not used and the cache is. A file an earlier step wrote (not committed) is used as it is. When the cached baseline comes from another commit than the base (for example, after GitHub evicted the base commit's entry), the comment says which commit it is from. If `baseline-release` is set, the snapshot asset of that release (or `latest`) is used as the baseline on pull requests instead. On a merge queue (`merge_group`) event, the baseline for the group's base commit (`merge_group.base_sha`) is used.
3. **Run core.** Passes `--baseline` with the baseline from step 2. With `fixture-path`, it adds `--fixture`, `--rpc-url` (if set), `--output-json new.json` and `--commit-sha` with the workflow's commit, so the snapshot records which commit it measured. Without it, it passes `--new` with `new-path`, or `new.json` if that is empty. **(since v0.2.3)** On a pull request, a `new-path` snapshot committed in the repository fails the step. `rpc-url` is masked in the log, since the runner prints core's command line.
4. **Read the result** from core's exit code: `0` no regression, `1` regression, anything else means core could not compare. In that last case the step fails with core's error message, nothing is cached, and on a pull request the comment is replaced with a "latest run failed" note (see below).
5. **Comment.** On a pull request event, writes core's stdout into the PR's Budget Gate comment with a shields.io badge: it updates the existing comment, or creates one on the first run. **(since v0.2.3)** Every run also writes the report to the job summary, and a comment that cannot be posted (for example, on a pull request from a fork) is a warning, not a failure. With `comment-id`, each measurement keeps its own comment, marker and heading. With `report-path` set, the report is also written to that file, for a fork workflow to upload. With `post-comment: true`, the Action skips measuring and posts the ready report from `report-path` instead.
6. **Save.** On an event listed in `save-on` (default `push`) and on a branch matched by `baseline-branches` (default the default branch), after a result of `0` or `1`, saves the compared snapshot (`new.json`, or `new-path`) to the Actions cache under the key `budgetgate-baseline-<sha>`. Merged code is the new reference, so this happens even after a regression. A `merge_group` run never saves a baseline.
7. **History (optional).** If `history-branch` is set, the same snapshot is appended to `history.json` on that branch through the GitHub API, for the [dashboard](/dashboard/). No history is written from a `merge_group` run. See [Snapshot history](#snapshot-history).

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `github-token` | No | the workflow's `GITHUB_TOKEN` | Token used to post the PR comment. |
| `baseline-path` | No | `baseline.json` | A committed baseline snapshot. Used when the file exists; otherwise the cached baseline is used. On a pull request, a committed file is read from the base commit (since v0.2.3). |
| `fixture-path` | No | — | Fixture to simulate. When set, `new-path` is ignored. |
| `new-path` | No | `new.json` | Existing snapshot to compare when no fixture is given. On a pull request it must not be committed (since v0.2.3). |
| `rpc-url` | No | core's default (testnet) | RPC endpoint, used only with `fixture-path`. Masked in the log (since v0.2.3). The runner prints the step's inputs before the Action starts, so pass a URL with a key from a secret. |
| `binary-path` | No | `./budget-core` | Path to a `budget-core` binary. On a pull request it must not be committed (since v0.2.3). |
| `execute` | No | `false` | **(since v0.2.3, with core 0.2.6 or later)** `true` runs core with `--execute`: after measuring, core submits each fixture call and the step fails when one fails on the network. Needs `fixture-path` and the source account's secret key in the step's `BUDGET_GATE_SECRET_KEY` environment variable. See [Executing the calls](#executing-the-calls). Any value other than `true` or `false` fails the step. |
| `history-branch` | No | — (off) | Branch that keeps `history.json` for the dashboard, for example `budgetgate-history`. Needs `contents: write`. |
| `comment-id` | No | — | Identity for the PR comment, so separate measurements on one pull request keep separate comments. Allowed characters: letters, digits, `.`, `_` and `-`. Without it, the original marker and heading are used, so existing comments keep updating. |
| `post-comment` | No | `false` | `true` posts a ready report from `report-path` instead of measuring, for `workflow_run` posting on fork pull requests. |
| `report-path` | No | — | Path to write the report file when measuring (for a fork workflow to upload), or to read and post when `post-comment` is `true`. |
| `pr-number` | No | — | Pull request number the report belongs to when posting. It must match the pull request GitHub resolves from the workflow run; a mismatch fails the step. |
| `save-on` | No | `push` | Comma-separated events that may save a baseline: `push`, `schedule`, `workflow_dispatch`. By default only pushes save; set this to save on scheduled or manual runs too. |
| `baseline-branches` | No | the default branch | Comma-separated branch names or glob patterns that save and use baselines. Other branches neither save nor restore a baseline. |
| `baseline-release` | No | — | Release tag, or `latest`, whose snapshot asset is used as the baseline on pull requests. |
| `override-label` | No | — | Label that accepts a regression on a pull request (for example `budget-approved`). A pull request carrying it passes even with a regression; the comment and job summary still show the regression and name who added the label and when. It counts only when the latest event adding it was made by someone with write permission or above; if that event cannot be found or checked, the regression still fails the check. The `labeled` event re-runs the check. |
| `binary-version` | No | — | Core release to download, for example `0.2.8` (the latest release; `0.2.2` was the first with macOS, Windows and Linux arm64 binaries; avoid `0.2.0`, built with a Go version that has known vulnerabilities). Linux, macOS and Windows runners on x64 or arm64; other runners fail with a message to use `binary-path`. The download is checked against the release's `SHA256SUMS`. |
| `badge` | No | `false` | `true` with `history-branch` also writes `badge.json` on the history branch in the Shields.io endpoint format, showing the result of the latest default-branch run. The README can show `![Budget Gate](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/<owner>/<repo>/budgetgate-history/badge.json)`. |
| `trend-chart` | No | `false` | `true` with `history-branch` also writes `trend.svg` on the history branch with the CPU instructions of each function over the last measurements. Missing values stay gaps instead of becoming zero. It has a title and description for accessibility, uses `currentColor` so it is readable in light and dark mode, and escapes function names. |
| `verify-attestation` | No | `false` | `true` with `binary-version` verifies the downloaded or cached core binary's build provenance with `gh attestation verify --repo BudgetGate/soroban-budget-core` before running it. The checksum proves the binary matches the release's `SHA256SUMS`; the attestation proves the core release workflow produced it. The GitHub CLI (`gh`) is present on GitHub-hosted runners. A failed check, a release without an attestation, or a missing `gh` stops the run instead of skipping verification. The token reaches `gh` through its environment, never the command line or log. |

## Outputs

| Output | Description |
|---|---|
| `regression_detected` | `"true"` if core exited `1` (a regression, or with `execute` a call that failed on the network), otherwise `"false"`. Also `"false"` when core failed, so check the step's outcome too. |

## PR comment

The comment contains a heading, a "Passing" or "Regression Detected" badge, and core's full stdout, which is the report table. See the [report format](/core/api-reference#report).

### Functions added or removed

**(after v0.2.4)** When a pull request adds or removes functions, the report starts with one line naming them, for example `Functions changed in this pull request: new \`transfer_batch\` (2.5% of the network cap); removed \`legacy_pay\`.`. For each new function it shows `pct_of_network_cap` from the snapshot, because a function with no baseline cannot regress and the check stays green however expensive it is. Up to five names are listed per group, then a count; names are shown as code and cannot mention anyone.

The Action only compares the function names in the two snapshot files. It does not judge the cost, because thresholds belong to core, and the result of the check does not change. The line is left out when the baseline is empty (no baseline found), since every function would be new, and when no function was added or removed. The text follows the `language` input.

There is one Budget Gate comment per pull request and `comment-id`. Its first line is a hidden marker, `<!-- budgetgate-report -->`, or `<!-- budgetgate-report:<comment-id> -->` when an id is set; the heading includes the id so readers can tell the comments apart. Each run looks for a comment containing that marker and updates it, so the PR always shows the latest result instead of a new comment per push. Older duplicate comments from the same identity are removed after the newest is updated; a failure to delete one is a warning. Editing or deleting the marker makes the next run post a fresh comment. **(since v0.2.3)** Only a comment written by the token's own identity counts: the workflow's `github-actions[bot]`, or the user behind a personal token. A comment someone else posts with the marker is left alone. The same marker and heading apply to the in-progress note, the on-change comparison, the previous-runs history lookup and the failed-run comment.

### Fork pull requests

A fork pull request gets a read-only token, so the measuring workflow cannot comment. Use the pair in the Action's `examples/`: `fork-pr.yml` measures with `report-path: budgetgate-report.md` and uploads that report as an artifact, and `post-fork-comment.yml` runs on `workflow_run` with `pull-requests: write` and calls the Action with `post-comment: true`.

Do not switch the measuring workflow to `pull_request_target` to get a comment: it runs with a write token and secrets, and checking out the fork's code there lets the pull request run arbitrary code with those permissions. The posting workflow never checks out or executes code from the pull request; it only downloads the report artifact. The Action strips all HTML comments and any report heading from the artifact, adds its own marker and heading, and finds the pull request from GitHub's workflow-run data or API (such as the open pull request for the run's head branch). The artifact's `pr-number` is only a cross-check: if it differs from the pull request GitHub resolves, the step fails.

### Dependabot and other bot pull requests

**(after v0.2.4)** GitHub treats a pull request that Dependabot opens like one from a fork, although the branch is in your repository: the run gets a read-only token and no Actions secrets. The Action recognises it (the pull request's author or the actor is `dependabot[bot]`), says so in the log, and if the comment is refused it warns with the missing `pull-requests: write` permission and a note about Dependabot secrets. The report is always in the job summary, and the result of the check does not change.

To allow the comment, follow GitHub's guidance for Dependabot:

- Give the workflow `pull-requests: write` in its `permissions:` block. For a Dependabot run this raises the token.
- Store any secret the run needs as a **Dependabot secret** (Settings → Secrets and variables → Dependabot). Actions secrets are not available to these runs.
- Do not switch to `pull_request_target` for this: it has the risks described under fork pull requests above.

Measuring needs no secret. Without `BUDGET_GATE_SECRET_KEY`, the example workflow's build script funds a throwaway key with friendbot, so a Dependabot pull request that updates `soroban-sdk` is measured the same way as any other.

GitHub's special rule is for Dependabot only. A pull request from Renovate or another bot, from a branch of your repository, runs with the workflow's normal permissions and needs nothing extra. If that bot works from a fork, the fork rules above apply.

### Merge queues

On a `merge_group` event, the baseline for the group's base commit is used. The report goes to the job summary, with no PR comment. No baseline or history is saved from a queue run, even if `save-on` names `merge_group`.

When core can't compare (any exit code other than `0` or `1`), the same comment is replaced with a "Run Failed" badge and **The latest run failed**, core's exit code, and a link to the workflow run. The earlier report is removed, so the PR never shows a result the latest run did not produce. Core's error message is not copied into the comment, because it can include the RPC URL; it is in the step's failure message and the run log. If that comment cannot be posted, the Action logs a warning; the step fails with core's error either way.

## Executing the calls

**(since v0.2.3, with core 0.2.6 or later)** A call can simulate without error and still fail when it is applied, because its footprint and resources are fixed at simulation time and the ledger moves before the transaction lands. With `execute: true`, core measures every call as usual, then submits each one with the run's key and adds a table under the report: `✅ RAN`, `❌ FAILED` with the network's error, or `➖ NOT RUN` for a call that needs another account's signature. A failed call fails the step, and the badge reads "Check Failed". See core's [Executing the calls](/core/documentation#executing-the-calls) for what it does and an example from OpenZeppelin `stellar-contracts`.

With the example's `build-fixture.sh`, the run's throwaway key is passed on to later steps (masked in the log), so pull requests need nothing else. A `BUDGET_GATE_SECRET_KEY` repository secret is not passed on; give it to the Action step on pushes:

```yaml
      - name: Run Budget Gate
        uses: BudgetGate/soroban-budget-action@v0.2.4
        with:
          fixture-path: budget/fixture.json
          binary-version: '0.2.8'
          execute: true
        env:
          BUDGET_GATE_SECRET_KEY: ${{ github.event_name == 'push' && secrets.BUDGET_GATE_SECRET_KEY || env.BUDGET_GATE_SECRET_KEY }}
```

Executing changes ledger state and spends fees from that account, so use it only with contracts deployed for the run, as the example does.

Run on 2026-12-02 with `@v0.2.3` and core `0.2.6` on a fork of OpenZeppelin `stellar-contracts`, with the example workflow: the push to the base branch (OpenZeppelin's code before its PR #994) measured every call, then `transfer` failed when executed with "trying to access contract data key outside of the footprint" (OpenZeppelin issue #991), so the step failed and the baseline was still saved; the [pull request with #994](https://github.com/samlogy1/stellar-contracts/pull/1) ran every call and failed on its 10–20% CPU increase.

## Accepting a regression

Set `override-label` (for example `budget-approved`) to let a pull request pass even when core reports a regression. The pull request must carry the label; the comment and job summary still show the regression and name who added the label and when. The Action accepts it only when the latest event adding the label was made by someone with write permission or above; when that event cannot be found or the permission cannot be read, the regression still fails the check. Adding the label triggers the `labeled` event, which re-runs the check.

## Snapshot history

With `history-branch: budgetgate-history` and `permissions: contents: write`, every push to the default branch that core measured (exit `0` or `1`) adds its snapshot to `history.json` on that branch:

- The file is `{"snapshots": [...]}`, oldest first, each entry a [core snapshot](/core/api-reference#snapshot-format). This is the format the [dashboard](/dashboard/) reads.
- The first run creates the branch with a single commit that has no parent, so it shares no history with your code branches.
- Only the last 200 snapshots are kept.
- A file on that branch without a `snapshots` array is left alone, with a warning.
- Any failure to write the history is a warning; the step's result does not change.
- **(since v0.2.3)** A `history.json` over 1 MB is read through the Git blob API, so it keeps growing (`@v0.2.2` stops adding snapshots with a warning once the file passes 1 MB, which 200 snapshots of about 20 functions reach). Writing a file over 1 MB has not been run.
- **(since v0.2.3)** When two default-branch runs write at once, the second rereads the file and retries, up to three times.
- With `badge: true`, the same update also writes `badge.json` in the [Shields.io endpoint format](https://shields.io/badges/endpoint-badge) from the latest default-branch run's result, for example `![Budget Gate](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/<owner>/<repo>/budgetgate-history/badge.json)`.
- With `trend-chart: true`, the same update also writes `trend.svg`, an SVG chart of CPU instructions per function over the snapshots. Gaps where a function was missing stay gaps, function names are escaped, and the SVG has a title and description. Embed it with `![Budget Gate trend](https://raw.githubusercontent.com/<owner>/<repo>/budgetgate-history/trend.svg)`.
- `history.json`, `badge.json` and `trend.svg` are written in one commit, and a conflict retries the whole update up to three times, so the files always describe the same snapshot.

For a public repository, open the dashboard with `https://raw.githubusercontent.com/<owner>/<repo>/budgetgate-history/history.json` as the data source.

## Known limitations

- **Cache lifetime.** GitHub evicts cache entries that haven't been used for 7 days. A repository with no default-branch pushes for longer loses its cached baseline, and the next PR shows the "no baseline" note until the default branch runs again.
- **No retries.** An RPC failure fails the run on the first attempt.
