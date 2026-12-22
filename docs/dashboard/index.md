# Dashboard (`soroban-budget-dashboard`)

`soroban-budget-dashboard` is a React and Vite web app that charts a history of BudgetGate snapshots over time. It runs entirely in the browser, with no backend.

The deployed app is at [budgetgate-dashboard.vercel.app](https://budgetgate-dashboard.vercel.app/).

::: info Sample data until you load your own
Until you enter a data source URL, the dashboard shows built-in sample snapshots under a **Sample data** note. They are examples, not measurements of any contract.
:::

## Data source

Enter a URL in the **Data source URL** box. Two URL schemes are accepted:

- `https://...`: any URL that returns the JSON.
- `github://owner/repo/branch/path/to/history.json`: a file read from a public GitHub repository through the GitHub REST API, without authentication. Unauthenticated requests are limited to 60 per hour per IP address.

`owner/repo` is short for `github://owner/repo/budgetgate-history/history.json`, the file the Action writes. After dashboard #270, a link can open the dashboard with a repository: `https://budgetgate-dashboard.vercel.app/?source=owner/repo`. Only this short form works in a link, so that no link has to carry a full address, which could contain a token.

The file can be:

- a history: an object with a `snapshots` array;
- a single snapshot: an object with `schema_version`, `functions` and the other [core snapshot](/core/api-reference#snapshot-format) fields at the top level;
- a list of snapshots: a JSON array of snapshots without the wrapper object. The dashboard becomes a history ordered by each snapshot's `generated_at` time.

Each snapshot must have `schema_version` `1.0` or `2.0` and a `functions` array. Any other version is rejected with an error. When GitHub rate-limits the request, the page says so and shows when to try again.

```json
{ "snapshots": [ { "schema_version": "1.0", "commit_sha": "…", "functions": [ … ] } ] }
```

A single snapshot is shown as a history with one entry. A **Single snapshot** guide explains what its numbers mean; because there is nothing to compare yet, change percentages are empty, the regression card says **Not enough snapshots** instead of **Clear**, and trend alerts say they need at least two snapshots. To start a history, use the [GitHub Action](/action/documentation#snapshot-history) with `history-branch` set, or load two or more snapshots together as a list.

The [GitHub Action](/action/documentation#snapshot-history) writes this file when its `history-branch` input is set. For a public repository, use `https://raw.githubusercontent.com/<owner>/<repo>/budgetgate-history/history.json`. GitHub serves raw files to browsers on other sites and may cache them for up to 5 minutes.

::: warning
`history-branch` is in the Action since `v0.2.0`. Private repositories cannot be read: the dashboard has no token.
:::

New to the charts? [Reading the charts](/dashboard/reading-charts) explains the typical shapes, what causes them and what to do about an alert.

## Recent sources

After a data source loads successfully, the dashboard keeps up to the last 5 addresses in this browser's `localStorage` (newest first) and offers them in a list when the **Data source URL** box has focus. The list works with the keyboard: Arrow Up/Down moves through the sources, Enter chooses one, and Escape closes the list.

Each source can be removed, and all can be cleared. Addresses containing a user name, password or token-like query are not stored. Failed loads and the built-in sample data are not stored. If browser storage is blocked, the page still works and keeps the list only for the current visit.

## Version, changes and problems

After dashboard #270:

- **Version.** The footer names the commit the page was built from and links to it. A copy built without Git information, for example from an archive, says that its version is unknown.
- **Newer version.** When a newer version is deployed while the page is open, a notice offers to load it. Loading it starts the page again, so the data source has to be loaded again. The page asks only its own site, every 15 minutes while it is visible and when you return to the tab.
- **What is new.** The newest entries of the [changelog](https://github.com/BudgetGate/soroban-budget-dashboard/blob/main/CHANGELOG.md) are folded at the top of the page until you choose **Mark as read**. That choice is kept in this browser's `localStorage`.
- **Report a problem.** The footer shows the version, your browser, the kind of data source and where you saw the page, then opens the bug form on GitHub with them filled in. The address of the data source is never included, and nothing is sent until you submit the form.
- **Wrong addresses.** An address that does not exist gets a page with links to the dashboard and these docs. One that looks like a repository, such as `/owner/repo`, can be opened as a data source from there. Old `/docs` addresses lead here.

## Local development

```bash
git clone https://github.com/BudgetGate/soroban-budget-dashboard.git
cd soroban-budget-dashboard
npm ci
npm run dev
```
