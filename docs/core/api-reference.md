# API & CLI Reference

## Flags

| Flag | Type | Default | Description |
|---|---|---|---|
| `--baseline` | string | — | **Required.** Path to the baseline snapshot JSON. |
| `--fixture` | string | — | Path to a fixture JSON. Each entry is simulated over RPC. Takes precedence over `--new`. |
| `--new` | string | — | Path to an existing snapshot JSON to compare instead of simulating. |
| `--rpc-url` | string | `SOROBAN_RPC_URL`, else `https://soroban-testnet.stellar.org` | Soroban RPC endpoint. Without the flag, core uses the `SOROBAN_RPC_URL` environment variable when it is set and not empty (since v0.2.5). Messages show only the URL's scheme and host, so a key in its path, query or user part is not printed. |
| `--max-duration` | duration | no limit | After v0.2.8. Stops the whole run with exit code `2` when it takes longer than this, for example `5m`. See [Limiting the whole run](./documentation#limiting-the-whole-run). |
| `--version` | bool | — | Prints `budget-core <version>` and exits `0`, with no other flags or network calls. Releases from v0.2.5 report their tag; a local build reports `dev`. |
| `--output-json` | string | — | Where to write the new snapshot. If it cannot be written, the run exits `2`. |
| `--commit-sha` | string | — | The commit of your contract code that was measured. Recorded in the snapshot's `commit_sha` (fixture runs). |
| `--max-delta-pct` | float | `10` | A metric is a regression when it rises by more than this percentage. `0` turns the check off. |
| `--max-cpu-increase` | int | `0` | A regression when CPU instructions rise by more than this many. `0` turns it off. |
| `--max-read-bytes-increase` | int | `0` | Same for read bytes. |
| `--max-write-bytes-increase` | int | `0` | Same for write bytes. |
| `--max-read-entries-increase` | int | `0` | Same for read entries. |
| `--max-write-entries-increase` | int | `0` | Same for write entries. |
| `--cap-warning-pct` | float | `80` | Show `⚠️ CAP WARNING` when a metric is above this percentage of the network's per-transaction cap. `0` turns it off. |
| `--fail-on-cap-warning` | bool | off | Exit `1` when any metric has a cap warning. Needs `--cap-warning-pct` above `0`. |
| `--execute` | bool | off | Since v0.2.6. After measuring, submits each fixture call signed with the key in `BUDGET_GATE_SECRET_KEY` and exits `1` if one fails on the network. Needs `--fixture`. Changes ledger state; refused on the public network. See [Executing the calls](./documentation#executing-the-calls). |
| `--keep-going` | bool | off | After v0.2.8. Measures the remaining calls after one that cannot be measured, and lists every failure. Still exits `2`, and writes no `--output-json`. Needs `--fixture`. See [Measuring past a failure](./documentation#measuring-past-a-failure). |
| `--show-results` | bool | off | After v0.2.8. Adds a section with the value each call returned. Display only. Needs `--fixture`. See [Return values](./documentation#return-values). |
| `--show-state-changes` | bool | off | After v0.2.8. Adds a section with the ledger entries each call creates, updates and deletes, with their sizes. Needs `--fixture`. See [State changes](./documentation#state-changes). |

One of `--fixture` or `--new` is required. Negative threshold values are rejected with exit code `2`, and so are `NaN` and infinite ones since v0.2.6 (v0.2.5 and earlier accept `NaN`, which silently turns the check off). A metric regresses if it breaks either its percentage limit or its absolute limit.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | No regression. Also `-h`. |
| `1` | At least one metric regressed, a cap warning with `--fail-on-cap-warning`, or (with `--execute`, since v0.2.6) a call failed on the network. |
| `2` | The run could not compare: missing or undefined flags, an unreadable or invalid file, an unsupported `schema_version`, a fixture or `--new` snapshot that repeats a function name, a call whose simulation would restore [archived state](./documentation#archived-contract-state) (since v0.2.4), an RPC failure (since v0.2.6, also an RPC response over 16 MiB), a `NaN` or infinite threshold (since v0.2.6), a `--output-json` file that could not be written, or, with `--execute` (since v0.2.6), a missing or invalid key, a fixture transaction from another account, the public network, or a call that could not be submitted or was not applied within 90 seconds. After v0.2.8, also a run that passed `--max-duration`, or an invalid key in `BUDGET_GATE_AUTH_KEYS` with `--execute`. |

stdout carries only the Markdown report, so it can be redirected or posted as-is. Usage, progress and error messages go to stderr; on an error, stdout is empty, except when only writing `--output-json` failed: the report is printed first, then the run exits `2`. After v0.2.8, a `--keep-going` run with failed calls also prints the report for the calls that worked before it exits `2`, unless it stopped early.

## Fixture format

```json
[
  {
    "name": "balance_check",
    "fixture_id": "test_balance",
    "xdr": "AAAAAgAAAA..."
  }
]
```

| Field | Description |
|---|---|
| `name` | Function or test name. Snapshots are matched on this, so each entry needs its own: a fixture that repeats a name stops the run with exit code `2` before anything is simulated. To measure one function with different arguments, give each call a different name. |
| `fixture_id` | Identifier copied into the snapshot. |
| `xdr` | Base64 transaction envelope XDR that invokes the contract. |

`stellar contract invoke --id <contract> --source <key> --network testnet --build-only -- <function> [args]` prints a suitable XDR for a deployed contract. The source account must exist on the network when core simulates the call. To measure each commit's code in CI rather than a contract deployed once, see [Measure each commit's contract code](/action/setup#measure-each-commit-s-contract-code).

## Snapshot format

Schema version `2.0`. Core writes `2.0` and reads `1.0` and `2.0` snapshots, as a baseline or with `--new`. A `1.0` baseline compares cleanly: its memory value is ignored, and missing entry counts show as `➖ NOT REPORTED`. Any other version, or none, stops the run with exit code `2`.

Function names are unique within a snapshot. A `--new` snapshot that repeats one stops the run with exit code `2`. A baseline that repeats one (core did not check this before [core #45](https://github.com/BudgetGate/soroban-budget-core/pull/45), so a fixture that measured one function twice under the same name wrote such baselines) is still read: core prints a warning and compares those functions as `🆕 NEW`, since either entry would be a guess. The next baseline saved no longer has the repeat.

Snapshots written before 2.0 existed say `1.0` even when they contain the newer fields. Version history: [`SCHEMA.md`](https://github.com/BudgetGate/soroban-budget-core/blob/main/SCHEMA.md#versions).

```json
{
  "schema_version": "2.0",
  "network": "testnet",
  "generated_at": "2026-10-26T23:21:33Z",
  "commit_sha": "7810b21f631ce73302472b915992957f1317eb8f",
  "functions": [
    {
      "name": "transfer_to_contract",
      "fixture_id": "test_transfer_to_contract",
      "cpu_instructions": 218663,
      "memory_bytes": null,
      "read_bytes": 144,
      "write_bytes": 368,
      "read_entries": 3,
      "write_entries": 2,
      "pct_of_network_cap": 1
    }
  ]
}
```

| Field | Description |
|---|---|
| `cpu_instructions` | CPU instructions the simulation used, without the RPC's declaration pad; slightly above what an executed call uses (see [measurement](/core/documentation#cpu-instructions)). |
| `memory_bytes` | `null` when the RPC does not report memory, which current RPCs do not. Not compared. |
| `read_bytes` | The RPC's `diskReadBytes`. Does not include reads of live contract storage. |
| `write_bytes` | Bytes written. |
| `read_entries` | Number of ledger entries in the footprint (read-only plus read-write). |
| `write_entries` | Number of read-write footprint entries. |
| `pct_of_network_cap` | The highest percentage of any metric's network cap that the function uses (here 1%: 2 write entries of 200). Filled in when the snapshot is measured from a fixture; `0` in older snapshots. |

When core simulates a fixture, it fills in:

- `network` from the RPC's network passphrase: `testnet`, `mainnet` or `futurenet`, or the passphrase itself for any other network;
- `generated_at` with the time of the run, RFC 3339 in UTC;
- `commit_sha` with the `--commit-sha` value, or `""` if you didn't pass one.

Snapshots written by older versions of core have `"testnet"`, `""` and `"dynamic"` there, whatever network was used.

## Report

Core prints one row per function and metric:

```
| Function | Metric | Baseline | New | Delta | % Change | % of Cap | Status |
|----------|--------|----------|-----|-------|----------|----------|--------|
| balance_check | CPUInstructions | 91406 | 91406 | 0 | 0.00% | 0.02% | ✅ OK |

When a metric rises from a baseline of `0`, `% Change` shows `from 0`, since a percentage of zero is undefined (since v0.2.5; earlier versions show `100.00%`). The regression check is unchanged.

% of Cap uses the network's per-transaction limits at protocol 29, ledger 5406551.
```

The last line names the protocol version and ledger the caps were read at. It is left out when caps were not read, and `% of Cap` then shows `n/a`.

Metrics compared: `CPUInstructions`, `ReadBytes`, `WriteBytes`, `ReadEntries`, `WriteEntries`.

| Status | Meaning |
|---|---|
| `✅ OK` | Within the threshold. |
| `❌ REGRESSION` | Rose by more than `--max-delta-pct`, or by more than its `--max-*-increase` limit. Fails the run. |
| `⚠️ CAP WARNING` | Above `--cap-warning-pct` (default 80%) of the network's cap. Fails the run only with `--fail-on-cap-warning`. |
| `➖ NOT REPORTED` | Missing from the baseline or the new snapshot (for example, a baseline written before entry counts existed). |
| `🆕 NEW` | The function is not in the baseline. The row shows its value and `% of Cap`; `Baseline`, `Delta` and `% Change` are `n/a`. Can carry `& ⚠️ CAP WARNING`. Never fails the run. |
| `🗑️ REMOVED` | The function is in the baseline but not in the new snapshot. One row with `—` as the metric. Never fails the run. |
| `❗ NOT MEASURED` | After v0.2.8, with `--keep-going`. The call could not be measured; its error is on stderr. One row with `—` as the metric. The run exits `2`. |

A renamed function shows up as one `🆕 NEW` function and one `🗑️ REMOVED` function.

With `--execute` (since v0.2.6), a second table follows the report, one row per fixture call in fixture order:

| Execution | Meaning |
|---|---|
| `✅ RAN` | The call was applied on the network. Shows the first 12 characters of the transaction hash. |
| `❌ FAILED` | The call simulated, but failed when applied. Shows the result code and the host's error message (for example `Trapped: Storage(ExceededLimit) trying to access contract data key outside of the footprint …`) and the transaction hash. Fails the run. |
| `➖ NOT RUN` | The call needs a signature from an account other than the source, which core does not hold. Never fails the run by itself. After v0.2.8, every call also shows this when `--keep-going` could not measure all of them; that run exits `2`. After v0.2.8, core can sign for other accounts with the keys in `BUDGET_GATE_AUTH_KEYS`, and the row names every address that still has no key. |

After v0.2.8, the table has three more columns. They are for information only: the comparison, the snapshot and the exit code use simulated values.

| Column | Meaning |
|---|---|
| `Executed CPU` | The CPU instructions the network reported for the executed call. |
| `vs Simulated CPU` | The difference from the simulated figure in the report. Shown only for calls that ran: a failed call stopped early. |
| `Memory (bytes)` | The memory the network reported, which a simulation does not give. |

A figure the RPC does not return shows as `not reported`. See [Executed cost](./documentation#executed-cost).

Since v0.2.6:

- **Function names are escaped** in the table: `\`, `|`, backticks, `[`, `]`, `&`, `<`, `>` and line breaks. A fixture can come from a pull request, and the report is posted as a PR comment, so a name could otherwise add rows, HTML, images or a fake status. Ordinary names look the same. A bare URL in a name is still shown as a link.
- **A baseline from another network** is not compared. When the baseline and the new snapshot both record a `network` and they differ, core prints a warning on stderr, adds `The baseline was measured on <network>, not <network>, so every function is compared as new.` under the table, and reports every function as `🆕 NEW` (exit `0` unless a cap warning fails the run). The next baseline saved from that run is from the right network, so the Action recovers on its next default-branch run. Snapshots with an empty `generated_at` (written by older versions of core, which always said `"testnet"`) count as an unknown network and are compared as before.
