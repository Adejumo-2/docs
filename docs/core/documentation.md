# Soroban Budget Core - Documentation

How `soroban-budget-core` measures cost, compares snapshots, and where it falls short today.

## Measurement

For each fixture entry, core calls `simulateTransaction` on the RPC and decodes the returned `transactionData` XDR with the Stellar Go SDK.

### CPU instructions

The instruction count an RPC returns is what it recommends *declaring*, not what was used: the simulation's usage plus `max(instructionLeeway, provider pad)`. On soroban-testnet the pad is 50,000, which hides real changes. A 10% increase in a function that uses 91,406 instructions shows up as about 6.5%.

Core removes the pad by simulating each entry twice, with `instructionLeeway` set to 1,000,000 and to 2,000,000, and subtracting:

```
used = declared(1,000,000) − 1,000,000
```

It checks that the two declared values differ by exactly 1,000,000. If they don't, the provider pads some other way, and core stops with an error instead of reporting a wrong number. Each fixture entry therefore costs two RPC calls.

Some contracts cost slightly more or less depending on the ledger they run on (OpenZeppelin's `fungible-votes` varies by a few hundred instructions). If a ledger closes between the two simulations, they measure different states and the check fails for a reason that has nothing to do with padding. Since v0.2.7 ([core #100](https://github.com/BudgetGate/soroban-budget-core/pull/100)), core compares the `latestLedger` of the two responses and simulates the pair again when they differ, up to three times; v0.2.6 and earlier stop with exit code `2`.

The result is what the **simulation** used. Executing the same call uses slightly fewer instructions. On testnet (protocol 29, 2026-10-29), three calls that core measured were then submitted, and the instructions each one used were read from the transaction's `core_metrics` diagnostic events:

| Call | Core (simulated) | Executed |
|---|---|---|
| A counter `bump` (one storage write) | 291,573 | 288,297 (−1.14%) |
| A `deposit` with a constructor-set limit and `require_auth` | 411,511 | 409,658 (−0.45%) |
| A `relay` that calls the counter | 559,224 | 555,007 (−0.76%) |

Read and write bytes and entries matched exactly, and each transaction declared core's figure plus the CLI's 50,000 leeway. Both sides of a comparison are simulated, so regressions and percentages are unaffected; treat the figure as slightly above what execution uses, and not as what a transaction declares or pays for. A simulation response does not include `core_metrics`, so core cannot report the executed figure without submitting transactions. Measurement never submits; [`--execute`](#executing-the-calls) submits calls after measuring them, but reports whether each one ran, not its executed cost.

### Read and write bytes

`read_bytes` is the RPC's `diskReadBytes`. Since protocol 23, reads of live contract storage are not charged as disk reads, so **`read_bytes` does not change when a contract reads more of its own storage.** Use `read_entries` for that.

`write_bytes` is the bytes written by the transaction.

### Footprint entries

`read_entries` is the number of ledger entries in the transaction's footprint (read-only plus read-write); `write_entries` is the number of read-write entries. They come from the decoded footprint and are the signal for added storage access.

### Memory

Current `simulateTransaction` responses do not report memory. `memory_bytes` is recorded as `null` and is not compared.

### Archived contract state

A contract and its wasm are archived when their TTL runs out; on testnet the minimum for persistent entries is 120,960 ledgers, about 7 days. Since protocol 23 a simulation restores archived entries automatically, and its figures include that work. They are not the cost of the call: on testnet at protocol 30 a counter measured 474,777 CPU instructions and 788 write bytes archived, and 291,573 and 80 live.

So since v0.2.4 ([core #79](https://github.com/BudgetGate/soroban-budget-core/pull/79)), a fixture run that would restore entries stops with exit code `2`, prints no report and writes no snapshot. v0.2.3 and earlier report the inflated figures, which show as a regression the code did not cause.

Building and deploying the contract in each run avoids this. For a fixture that calls an existing deployment, keep it alive. Restore both the contract and its wasm, since `--id` alone leaves the wasm archived, then extend both:

```bash
stellar contract restore --id <contract> --source <key> --network testnet
stellar contract restore --wasm-hash <hash> --source <key> --network testnet
stellar contract extend --id <contract> --ledgers-to-extend 1500000 --source <key> --network testnet
stellar contract extend --wasm-hash <hash> --ledgers-to-extend 1500000 --source <key> --network testnet
```

## Failed simulations

After v0.2.8 ([core #234](https://github.com/BudgetGate/soroban-budget-core/pull/234)), when a simulation fails, core prints the response's diagnostic events on stderr after the error, in order. They often say which contract failed and with what values. From testnet (protocol 30, 2026-12-18), a transfer of more than the account holds:

```
Failed to measure resources for transfer_too_much: simulation failed: HostError: Error(Contract, #10)
Diagnostic events of the failed simulation, in order:
  1. fn_call, CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC, transfer: [GAUCRY35HXVR46RCJVZ6TEDTWAKIAYEXBC25POJ4MPEPEBELU2RDCQJJ, CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC, 1000000000000000]
  2. [CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC] error, Error(Contract, #10): ["resulting balance is not within the allowed range", 10000000, -999900000000000, 9223372036854775807]
```

At most the last 20 events are shown, each cut at 300 characters, and core says when something was cut. Events it cannot decode are skipped with a note. The exit code is still `2`.

### Measuring past a failure

By default a run stops at the first call that cannot be measured. With `--keep-going` (after v0.2.8), core measures the rest:

- The report shows the calls that worked and marks each failed one `❗ NOT MEASURED`, never `🗑️ REMOVED`.
- stderr ends with a list of every failed call and its error, and the run exits `2`.
- `--output-json` is not written, since a partial snapshot must not become a baseline.
- With `--execute`, nothing is submitted when a call could not be measured.

If a request gets no usable answer, core sends the RPC a `getNetwork` request. When that fails too, every later call would fail the same way, so the run stops early without a report and says how many calls were not tried.

## Return values and state changes

Two optional sections follow the report of a fixture run (after v0.2.8). They change neither the snapshot nor the exit code. The examples are from core's `testdata/fixture.json` on testnet (protocol 30, 2026-12-18), run with `--show-results --show-state-changes`.

### Return values

A call can simulate successfully and still return an error value early, and its low cost then looks like an improvement. `--show-results` shows what each call returned:

```
| Function | Returned |
|----------|----------|
| balance_check | 100000000000 |
| transfer_to_contract | void |
```

An error value is marked `⚠️ ERROR RETURNED`, or `⚠️ CONTAINS AN ERROR` when it is inside a vector or map. Values are escaped and cut at 200 characters. A value that cannot be decoded says so and does not stop the run. Core does not check values against an expectation.

### State changes

`--show-state-changes` lists the ledger entries each call creates, updates and deletes, with each entry's size in bytes before and after. It shows whether a rise in write bytes is a new record or an old one that grew:

```
| Function | Change | Entry | Before | After |
|----------|--------|-------|--------|-------|
| balance_check | none | — | — | — |
| transfer_to_contract | updated | account GAUCRY35HXVR46RCJVZ6TEDTWAKIAYEXBC25POJ4MPEPEBELU2RDCQJJ | 144 | 144 |
| transfer_to_contract | updated | persistent data \[Balance, CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC\] of CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC | 224 | 224 |
```

The list comes from `stateChanges` in the simulation response, and shows at most 50 entries per call. When a call declares written entries but the server sends no state changes, the row says `not reported`, with a note that the server may not support them.

## Simulation hints

After v0.2.8 ([core #235](https://github.com/BudgetGate/soroban-budget-core/pull/235)), a simulation that fails for a reason core recognises gets one `Hint:` line after the error. From testnet (protocol 30, 2026-12-18), a call to a contract ID that is not deployed:

```
Failed to measure resources for missing_contract: simulation failed: HostError: Error(Storage, MissingValue)
Hint: the contract was not found on this network. Check the contract ID and that --rpc-url points to the network it is deployed on; after a testnet reset, deploy it again.
```

Hints cover an account that does not exist, a contract that is not on the network, a value of the wrong type, a missing authorization and a contract panic. The network's own text is always kept, and any other failure is printed without a guess. The network reports a panic and an argument the contract cannot decode in the same way, so that hint names both. The exit code is still `2`.

## Limiting the whole run

After v0.2.8 ([core #235](https://github.com/BudgetGate/soroban-budget-core/pull/235)), `--max-duration` takes a duration such as `5m` and covers every network call of the run. Without it, or at `0`, there is no limit. When time runs out, core exits `2`, says how many calls were measured and which one was in progress, and writes no snapshot:

```
The run took longer than --max-duration 4s and was stopped: 1 of 3 calls were measured, measuring "ok_both" was in progress; no transaction was submitted. No snapshot was written.
```

If time runs out while `--execute` is submitting calls, the transactions already submitted may still be applied. Core says so and lists their hashes.

## Executing the calls

Since v0.2.6 ([core #98](https://github.com/BudgetGate/soroban-budget-core/pull/98)). A simulation can succeed for a call that then fails on the network: the footprint and resources are fixed when the transaction is simulated, and the ledger can change before it is applied. With `--execute`, core first measures every fixture call exactly as without the flag, then submits each call in fixture order:

1. It reads the source account's sequence number and simulates the call again on the current state.
2. It attaches that simulation's resources, fee and authorization, signs with the key in the `BUDGET_GATE_SECRET_KEY` environment variable, and submits with `sendTransaction`.
3. It polls `getTransaction` for up to 90 seconds.

The key must be the source account of the fixture's transactions; it is read from the environment only, never from a flag. A call that needs a signature from another account is reported as `➖ NOT RUN`, unless core has that account's key (after v0.2.8, see [Signing for other accounts](#signing-for-other-accounts)). A call the network applies and fails is `❌ FAILED` with its result code and the host's error message, and the run exits `1`. A call that cannot be tried at all exits `2`.

Executing changes ledger state and spends the account's fees, so use it only on contracts deployed for the run, with a throwaway testnet key. Core refuses to run it on the public network.

On OpenZeppelin `stellar-contracts` before its PR #994 (testnet, protocol 30, 2026-12-02), `transfer` measured normally and then failed when executed, in two runs out of two:

```
| transfer | ❌ FAILED: Trapped: Storage(ExceededLimit) trying to access contract data key outside of the footprint CCFYI2IDR3E55F2RZHBW4O2BNOLIWWEHLUA5RX4HP7YFEKMPDKOZO22V \[DelegateCheckpoint GDPYDKDKLVXJKYXBLFRTG2PZYOQLPSUNM3VRHRB5MAWIHMRO5QAPKL2I 4\] (tx `8236922d5c6a`) |
```

That is the bug #994 fixes (issue #991: the storage key of a vote checkpoint depends on the ledger the call lands in). With #994 applied, every call ran. Simulation alone cannot show this: both versions simulate without error.

### Signing for other accounts

After v0.2.8 ([core #235](https://github.com/BudgetGate/soroban-budget-core/pull/235)), put the secret keys of other accounts that must approve a call in the `BUDGET_GATE_AUTH_KEYS` environment variable, separated by commas or whitespace. There is no flag for it, and core never prints a key. Each key signs the authorization entries of its own address, and core simulates the call again with the signatures before submitting it, so the resources include checking them. When a key is missing, the call is `➖ NOT RUN` with every address that still needs one.

Contract addresses, delegated signatures and accounts that need more than one signature are not supported. As with the source key, use throwaway testnet keys only.

### Executed cost

After v0.2.8 ([core #235](https://github.com/BudgetGate/soroban-budget-core/pull/235)), the execution table shows what each call really used, from the `core_metrics` events of its transaction (`cpu_insn` and `mem_byte`). From a run with `--execute` on a throwaway testnet contract (protocol 30, 2026-12-18); a second account approved the last two calls:

| Function | Simulated CPU | Executed CPU | vs Simulated CPU | Memory (bytes) |
|---|---|---|---|---|
| ok_typed | 275352 | 275976 | +624 (+0.23%) | 1133236 |
| ok_both | 1177257 | 1155545 | -21712 (-1.84%) | 1151106 |
| ok_bobpays | 996584 | 967500 | -29084 (-2.92%) | 52123 |

The simulated figure is the one in the report above the table. These columns never change the comparison, the snapshot or the exit code.

## Comparison

Functions are matched by `name`. For each compared metric:

```
delta    = new − baseline
% change = delta / baseline × 100
```

If the baseline value is `0` and the new value is higher, the change counts as 100% for the regression check; since v0.2.5 the report shows `from 0` instead of a percentage. A metric is a regression when `% change > --max-delta-pct`, or when `delta` is above that metric's `--max-*-increase` limit. Absolute limits are per metric because the scales differ: CPU is in the hundreds of thousands, entry counts in single digits.

### Network caps

The `% of Cap` column divides the new value by the network's per-transaction limit for that metric. Core reads the limits from `--rpc-url` on every run, with one `getLedgerEntries` call for the network's config settings and one `getNetwork` call for the protocol version, so they follow protocol upgrades and match the network you test against. Nothing is hardcoded.

| Metric | Network limit | Testnet, protocol 29 |
|---|---|---|
| CPUInstructions | `txMaxInstructions` | 400,000,000 |
| ReadBytes | `txMaxDiskReadBytes` | 200,000 |
| WriteBytes | `txMaxWriteBytes` | 132,096 |
| ReadEntries | `txMaxFootprintEntries` | 400 |
| WriteEntries | `txMaxWriteLedgerEntries` | 200 |

`read_entries` counts every footprint entry, so its limit is the footprint limit, not the disk-read-entries limit.

If the limits can't be read, the run stops with exit code `2`; core never falls back to built-in numbers. A `--new` run with `--cap-warning-pct 0` skips the lookup and needs no network; `% of Cap` then shows `n/a`.

Going above `--cap-warning-pct` (default 80%) of a cap shows a warning. It fails the run only with `--fail-on-cap-warning`. A transaction over a real limit is expected to fail in simulation itself, which core reports as an error (exit `2`).

## Known limitations

- Measuring a changed contract has been verified on testnet only. On mainnet, a read-only call measured the same on three public RPC providers (91,406 CPU instructions, caps read at protocol 29, `network: mainnet`); see core's README. Any Soroban RPC that serves `simulateTransaction`, `getLedgerEntries` and `getNetwork` works, and each fixture entry's source account must exist on that network.
- Memory is not measured: simulation responses do not report it, so snapshots record `memory_bytes` as `null` and it is never compared. Executed transactions do report it, in their `core_metrics` events, and it repeated exactly: the counter's v1 used 1,134,567 bytes in four runs and v2 1,150,869 in three (testnet, protocol 30, 2026-11-06). Reading it means submitting each call; [`--execute`](#executing-the-calls) submits them and, after v0.2.8, shows the [executed cost](#executed-cost), but does not record or compare it.
- A contract's cost depends on its stored state, and a fixture measures whatever state the contract is in. On a fresh counter, `bump` simulated at 291,573 instructions before any real call and 301,254 once a real call had stored its count (testnet, protocol 30, 2026-11-06); bytes and entries did not change. Deploy the contract fresh in each run, as the Action's example workflow does, so both sides of a comparison start from the same state.
- The CPU figure is the simulation's usage, slightly above what an executed call uses (0.45%–1.14% in the three checks under [CPU instructions](#cpu-instructions) at protocol 29; 1.65% and 3.37% for the counter's v1 and v2 at protocol 30, with its count already stored; 2.0% for a call authorized by a second account, see [Workflow Setup](/action/setup)). It is not always above: one small call used 0.23% more when executed (see [Executed cost](#executed-cost)). Comparisons are unaffected because both sides are simulated.
