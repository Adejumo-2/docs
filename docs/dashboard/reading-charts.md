# Reading the charts

A chart shows that a cost moved. This page helps with the next questions: is it bad, why did it happen, and what should you look at?

Each point is one snapshot, usually one commit. The number is what the network's RPC reported when it simulated the function's call. The charts' own settings are described in the [in-depth documentation](/dashboard/documentation#what-the-page-shows).

All numbers on this page are testnet measurements, listed with links under [Sources](#sources).

## What each metric tells you

| Chart | Goes up when | Good to know |
|---|---|---|
| CPU instructions | The code does more work: loops, hashing, signature checks, calls to other contracts, more storage access. | The stored state matters too: the same code can cost more once an entry exists. |
| Ledger bytes, read | The call reads classic entries (accounts, trustlines) or archived ones. | Since protocol 23, reads of live contract storage are **not** counted. A flat line at 0 does not mean the function reads nothing. |
| Ledger bytes, write | The call writes more or larger entries. | |
| Footprint entries, all | The call touches more ledger entries, to read or to write. | This is where an added storage read shows up, because read bytes miss it. |
| Footprint entries, read-write | The call can change more entries. | Each one also counts in "all". |

**Is a step in all entries bad?** Not by itself. One more entry can be the price of a feature you wanted. It deserves a look when nobody expected it, when it grows with the number of users or items, or when it comes close to a [network limit](#trend-alerts).

## A step

![CPU instructions at two commits: 291,573 at afdacc9, then 412,872 at 330eb37](/reading-charts/step-cpu.png)

![Footprint entries at the same commits: all entries go from 3 to 6, read-write entries from 1 to 4](/reading-charts/step-entries.png)

The line jumps at one commit and stays there. Here commit `330eb37` made `bump` write three more storage entries: CPU went from 291,573 to 412,872 (+41.6%), write bytes from 80 to 380, all entries from 3 to 6 and read-write entries from 1 to 4.

**Usual causes:** a code change in that commit, a new compiler or SDK version, or a fixture that now makes a different call.

**What to look at next:**

1. Select the function and find the commit in its **History** table.
2. Compare the charts at that commit. Entries and bytes moved as well: storage access changed, as here. Only CPU moved: look at computation, dependencies and the stored state.
3. Read that commit's changes, the fixture included.
4. If the cost is intended, nothing needs fixing. The next snapshots compare with the new level.

With **all functions** selected, the line is a sum. It also steps when a function is added or removed, without any function getting more expensive. Check **Function changes**, or select one function, before you look for a regression.

## A slow climb

![CPU instructions of four measurements, rising from 291,573 to 449,005](/reading-charts/climb.png)

The cost goes up over several commits. In a typical climb each step looks harmless, but together they add up.

::: info How this picture was made
The public test history has no slow climb. The picture shows four real measurements of the same small counter contract, **put in order of cost**. They are not four commits in a row, so the labels under the chart are names, not commits:

- `fresh`: 291,573, before the contract was ever called;
- `called`: 301,254, the same code once its counter was stored;
- `PR-28`: 412,872, with three more storage writes;
- `v2`: 449,005, with the same three writes and three `sha256` calls.
:::

**Usual causes:** many small additions, each below the limit that fails a pull request; or stored data that grows, such as a list that is read whole on every call.

**What to look at next:**

1. Open the function's history and compare the first and last value of the climb, not two neighbours. The **% change** switch does this for the section you choose.
2. Find out whether the code or the state changed. If the cost rises across commits that did not touch the function, suspect the stored state or the fixture.
3. If state is the cause, look for a list or map that grows in one entry, and store its items separately.

## A gap

![CPU instructions of deposit_alice: nothing for the first 11 snapshots, then a flat line at 1,258,736 from commit 79c99ec on](/reading-charts/gap.png)

A gap means **unknown**, never 0. In the test history, `deposit_alice` was added to the fixture at commit `79c99ec`, so there is nothing to draw for the 11 snapshots before it.

| Where the line is missing | Usual cause |
|---|---|
| At the start | The function did not exist yet, or was not in the fixture. |
| In the middle | The function was missing from that snapshot, its name appeared twice in it, or the value was not reported. |
| At the end | The function was removed, renamed, or taken out of the fixture. |
| The whole entries chart | Snapshots with schema `1.0` have no entry counts; the chart says "Not reported in these snapshots". |

**What to look at next:** the function's history table gives the reason for each snapshot: "Not in this snapshot", "Name repeated in this snapshot, not measured" or "not reported". If the line stops at the end, look at **Function changes**: a renamed function starts a new line under its new name. With all functions selected, one unknown value makes the whole sum a gap, so select the functions one at a time.

## Back to normal

![CPU instructions at three commits: 291,573, then 412,872, then 291,573 again](/reading-charts/return.png)

The line jumps and then comes back to the old level. Here `330eb37` added three storage writes and `405af34` reverted it: CPU went from 291,573 to 412,872 and back to exactly 291,573.

**Usual causes:** a revert or a fix; or one measurement made under other conditions, such as a different fixture or other stored state.

**What to look at next:**

1. Check that **every** metric came back. If CPU is back but entries are not, part of the change is still there.
2. If neither commit changed the code, find out what was different about that one measurement before you trust the next one.

The regression card compares only the last two snapshots, so it says **Clear** once the cost is back down. The jump stays visible in the chart and the history table.

## Trend alerts

The **Trend alerts** panel looks at the last few measurements of each function in the latest snapshot. It knows two rules, and the numbers in them are fixed.

### Creep

A metric rose in each of the last 3 measurements, and by 10% or more in total.

![The Trend alerts panel: CPU instructions of bump rose in each of the last 3 measurements, +54% in total](/reading-charts/alert.png)

**Worked example,** with the four measurements from [A slow climb](#a-slow-climb):

| Measurement | CPU instructions | Step |
|---|--:|--:|
| `fresh` | 291,573 | |
| `called` | 301,254 | +3.3% |
| `PR-28` | 412,872 | +37.1% |
| `v2` | 449,005 | +8.8% |

1. Three rises need four values. All three steps go up, so the first half of the rule holds.
2. In total: (449,005 − 291,573) ÷ 291,573 = 54.0%. That is more than 10%, so the alert appears.
3. Had the steps been equal, each would have been about 15%. With four values that add up to just 10%, each step is only about 3.2%, which a check of one commit at a time lets pass. That is what this alert is for.
4. Write bytes and entries also rose between these measurements, but not at every step, so only CPU is listed.

**What to do:** follow the steps under [A slow climb](#a-slow-climb). The alert goes away when one measurement does not rise, which does not mean that the cost came down again.

### Cap projection

The network limits what one transaction may use. `pct_of_network_cap` is the function's share of the limit it is closest to. The alert draws a straight line through the last 5 shares and appears when the line reaches 80% within 10 commits, or when the share is already 80% or more. A transaction that goes over a limit fails, so this alert is about calls that will stop working, not only about fees.

No public history has come close to a limit, so there is no measured example to show. For scale: `v2` above is at 2%, because it writes 4 of the 200 entries a transaction may write.

**What to do about a cap alert:**

1. Find out which limit it is. The alert cannot say, because a snapshot holds only the highest share. The pull request report of the [GitHub Action](/action/documentation) has a **% of Cap** column for each metric.
2. Look at the chart of that metric: a step in one commit calls for a look at that commit, a climb for a look at growing data.
3. Make the call smaller: read and write fewer entries, split the work over several transactions, or page through long lists.
4. The projection is a straight line through five points. One large step can trigger it without a lasting trend, so look at the chart before you act.

## Sources

All measured on testnet with `soroban-budget-core`.

| Example | Measurements |
|---|---|
| A step, Back to normal | [budgetgate-action-test #28](https://github.com/BudgetGate/budgetgate-action-test/pull/28), 2026-12-16, protocol 30: the [run with the extra writes](https://github.com/BudgetGate/budgetgate-action-test/actions/runs/49845647906) and the [run after the revert](https://github.com/BudgetGate/budgetgate-action-test/actions/runs/49846030597). |
| A gap | [`history.json`](https://github.com/BudgetGate/budgetgate-action-test/blob/budgetgate-history/history.json) of the same repository, 21 snapshots from 2026-10-28 to 2026-12-16. |
| A slow climb, Creep | The [counter contract's README](https://github.com/BudgetGate/soroban-budget-core/blob/main/testdata/counter/README.md) in core: `fresh` and `v2` (2026-10-27, protocol 29) and `called` (2026-11-06, protocol 30). `PR-28` is the run above. |
| What each metric counts | Core's [`SCHEMA.md`](https://github.com/BudgetGate/soroban-budget-core/blob/main/SCHEMA.md). |
| The alert rules | [`src/trends.ts`](https://github.com/BudgetGate/soroban-budget-dashboard/blob/main/src/trends.ts) in the dashboard. |
