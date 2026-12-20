# Soroban Budget Dashboard - Documentation

## Stack

React 19, Vite, TypeScript, Tailwind CSS, Recharts for charts, `@octokit/rest` for GitHub access, and React Router.

## Structure

- `src/App.tsx`: routes `/` to `Dashboard`.
- `src/pages/Dashboard.tsx`: the dashboard. Holds the loaded history, the selected functions and the data source URL.
- `src/api.ts`: `fetchSnapshotHistory(url)` and the built-in sample history.
- `src/metrics.ts`: turns snapshots into chart points, one value per metric per snapshot, into the lines of a comparison and the parts of a stack, and into the rows of the per-function tables.
- `src/components/MetricChart.tsx`: one line chart per unit, or per metric when functions are compared.
- `src/components/StackedChart.tsx`: one stacked chart per metric for the **By function** view.
- `src/components/HistoryRange.tsx`: the range selector that chooses which section of the history the charts show.
- `src/axis.ts` and `src/components/AxisModeSwitch.tsx`: each chart's vertical axis (range, ticks and scale) and the switch that chooses it.
- `src/components/FunctionTables.tsx`: the per-function tables under the charts.
- `src/trends.ts` and `src/components/TrendAlerts.tsx`: the trend rules and the Trend alerts panel.

## Loading data

`fetchSnapshotHistory` runs whenever the data source URL changes:

- **No URL:** returns the built-in sample history after 500 ms. The page shows a **Sample data** note above it saying the numbers are examples, not measurements; the note goes away once a data source URL is applied.
- **`github://owner/repo/branch/path`:** calls `repos.getContent` with an unauthenticated Octokit client and the raw media type, so the file arrives whole at any size up to GitHub's 100 MB limit for this API. (GitHub's default JSON response has no content for files over 1 MB.)
- **Any other URL:** `fetch` and parse as JSON.

Every history, including the built-in sample, is checked before anything is drawn. It must be an object with a `snapshots` array, and each snapshot must be an object with a `schema_version` of `1.0` or `2.0` (the versions core reads) and a `functions` array. Otherwise the page shows an error naming the snapshot and its commit, for example `Snapshot 2 (commit v2count) has schema_version "3.0", which this dashboard does not support. Supported versions: 1.0, 2.0.` The dashboard does not try to read a version it does not know.

A 403 or 429 response is shown as **RATE_LIMITED** instead of an error when GitHub's rate-limit rules apply: `x-ratelimit-remaining` is `0`, `retry-after` is set, the status is 429, or the message names a rate limit. The page shows when to try again, taken from `x-ratelimit-reset` or `retry-after`, if the response gave one. Any other 403 is shown as an error. Requests are not retried automatically.

Other errors are shown in place of the charts. A request that fails shows its HTTP status, for example `Failed to fetch history: HTTP 404`, and a URL that returns something other than JSON, such as a web page, says so and asks you to check that it points to a `history.json` file (after dashboard #77; earlier builds showed an empty status or the parser's raw message).

A `github://` history is reused for as long as GitHub's `Cache-Control: max-age` says it is fresh (60 seconds on the Contents API). Without a token, even a conditional request answered with 304 Not Modified costs one of the 60 requests per hour, so the page does not ask again within that time. Above the charts it says when the history was fetched and until when a refresh reuses it. A history that fails its checks is not kept. The refresh button reloads even when the URL is unchanged.

## What the page shows

- **Times** (after dashboard #222): the switch above the page chooses **Local** (your own time zone, named on the button) or **UTC**, and **Readable** (in your browser's language) or **Sortable** (year first, such as `2026-12-03 13:00:00 UTC`, for copying and sorting). Every time on the page follows it: the latest commit's generation time, the History table, the single-snapshot note, the GitHub fetch time and the rate limit's retry time. Each time names its zone (`UTC`, a zone abbreviation, or an offset such as `+01:00`), and a time within the last or next week also says how long ago or until, kept current while the page is open. A missing or invalid time reads "not recorded". The choice is kept in this browser; the default is your own zone, readable.
- **Latest commit:** `commit_sha` of the last snapshot.
- **Regression state:** "Regression Detected" if any function's `cpu_instructions` in the last snapshot is more than 10% above the snapshot before it. Only CPU is checked, and the 10% is fixed.
- **Tab title and icon** (after dashboard #237): the browser tab names the state, the source and the selected function, for example "Regression: owner/repo · bump — Budget Gate", so one dashboard among many tabs is easy to find, and browser history and bookmarks get the same name. Sample data is named "Sample data". Loading, an error, the rate limit, an empty history and a single snapshot have their own words. The icon has a different shape for each state (a tick, a triangle with "!", three dots, a cross, an hourglass), so it can be told apart without colour. Loading a source again whose regression state changed reads "Now regression" (or "Now clear") with a ring on the icon, once. Only a short name is used, never the whole address: a query, fragment, user name or anything shaped like an access token is left out.
- **Tracked functions:** the number of distinct function names across all snapshots.
- **Trend alerts:** a panel above the charts for slow growth that the single-commit regression state misses. It checks each function in the latest snapshot, using the snapshots that contain it (its measurements):
  - **Cap projection:** a least-squares line through `pct_of_network_cap` over the last 5 measurements. The function is flagged when the line reaches 80% within 10 commits, counted from the latest share, or when the share is already 80% or more. All 5 measurements need a cap figure; snapshots made before core read network caps have `0` and do not count, and the panel says when no function has enough. `pct_of_network_cap` is the highest share of any single metric's cap, so the alert cannot say which metric is closing in.

    Each cap alert has a small chart (after dashboard #218): the 5 measured shares as a solid line with dots, a dashed line from the latest share at the fitted slope up to where it meets 80%, and a dotted line at 80%. The line starts at the latest share because that is what the alert counts from; the fitted line itself passes through the middle of the 5 points. Under the chart, the same numbers are given in words: that it is a straight-line estimate from the last 5 measurements, the measurements, the slope, and after how many commits (unrounded) the line reaches 80%. That text is also what screen readers announce for the chart. When the share is already at or above 80%, the chart shows the measurements and the limit only.
  - **Creep:** a metric (CPU, read or write bytes, all or read-write entries) that rose in each of the last 3 measurements and by 10% or more in total, from a starting value above 0.

  80% and 10% are the defaults of core's `--cap-warning-pct` and `--max-delta-pct`; the dashboard does not read your own flags. Each alert shows the numbers it is based on and opens the function's history table.

  **Muting** (after dashboard #217): an alert that has been looked at and accepted can be muted with **Mute: until it changes** or **for good**. The value an alert is judged by is the latest share of the cap for a cap projection, or the latest value of the metric for creep. *Until it changes* hides the alert while that value stays exactly the same; *for good* hides it while the value does not get worse. Either way a higher value brings the alert back, and the mute is then forgotten. The panel counts muted alerts, and **Show muted** lists them with **Restore**.

  Mutes are kept only in this browser's local storage, separately for each data source, so another browser, another data source or cleared site data shows every alert again. A data source whose address holds credentials or a token-like query is never stored; its mutes last until the page is reloaded, and the panel says so.
- **Charts:** one per unit, per snapshot, for all functions summed or for one selected function:
  - CPU instructions (`cpu_instructions`)
  - Ledger bytes: read bytes (`read_bytes`) and write bytes (`write_bytes`)
  - Footprint entries: all entries (`read_entries`) and read-write entries (`write_entries`)

  Each y-axis is labelled with its unit, and the second line in a chart is dashed so the two can be told apart without colour.
- **History range** (after dashboard #205): a strip above the charts with the whole history's total CPU line. Drag its two handles, or the band between them, to choose a section; with the keyboard, focus a handle and use the arrow keys. Every chart shows that section, whether one function, all functions, compared functions or **By function** is shown, and the line charts' vertical axes fit its values instead of starting at 0, unless you choose an axis yourself (see **Vertical axis**). In the **By function** view the order of the parts is then set by each function's total over that section. The line above the strip says which snapshots are shown, and **Show whole history** resets it. Trend alerts, the status cards and the tables always use the whole history, and the strip says so. Loading a data source, or applying the same one again, goes back to the whole history.
- **Absolute or % change** (after dashboard #205): the **% change** switch above the charts shows each line as the percent change since the first snapshot shown, so functions of very different sizes can be compared. When functions are compared, each function's line starts from its own value. A line that is unknown or 0 at that snapshot starts from its first known, non-zero value, and the chart names the commit it starts from; a line that is 0 at every known point has no percent change, and the chart says so. The axis, the tooltip and the screen-reader summary of each chart use percentages, and a dashed line marks 0% (no change). Unknown values stay gaps. The choice is kept when you pick other functions or load another source. The **By function** view always shows absolute values and says so in place of the switch.
- **Comparing functions:** tick up to 5 functions under **Compare** to see them side by side. Each metric then gets its own chart (CPU instructions, read bytes, write bytes, all entries, read-write entries) with one line per function and a legend. Each line has its own dash pattern as well as its own colour. A history table follows the charts for each ticked function, and the filter shows how many are compared. Ticking a single function is the same as selecting it in the filter; selecting all functions clears the ticks.
- **By function:** with all functions selected, **View: By function** splits the sum into each function's part, as one stacked bar chart per metric. The order of the parts is set by each function's total over the whole history, largest at the bottom, so it is the same at every commit. The 5 largest functions are named; when 2 or more are left, they are grouped as "other", and **Show each one** opens the group. Each part has its own texture as well as its own colour. A part is a function's own call, so the height of a bar adds up separate calls and is not the cost of one transaction; the page says so above the charts. **Total** goes back to the summed lines.
- **Vertical axis** (after dashboard #204): each line chart of absolute values has a switch with three choices, and a switch above the charts sets them all at once. The **% change** and **By function** views have no switch. The choice is kept in this browser.
  - **From zero** (the default for the whole history): the axis starts at 0, so a change looks as large as its share of the total.
  - **Fit data** (the default while a range is selected): the axis covers only the range of the values, with some room above and below, so small changes are easier to see. When it does not start at 0, the chart says so ("Axis starts at 1.5K instructions, not at zero").
  - **Log:** each gridline is ten times the one below (10, 100, 1K, …), so a function far above the others no longer flattens them. A value of 0 stays 0: it is drawn on the bottom line, which is labelled 0, and the chart says so. Log is unavailable on a chart whose values span less than a factor of ten, such as a few entries.

  Ticks are always whole numbers, and gaps do not count toward the range. When one value is more than 20 times the median, a note under the chart suggests Log; no value is cut off or hidden.
- **Missing values:** a value that is `null` or absent, or a function missing from a snapshot, is drawn as a gap, not as 0. The all-functions sum is a gap if any function lacks the value, and so is the whole stacked bar for that commit: the stack never shows a partial total. A function missing from a commit has no part in that commit's bar. Snapshots without entry counts (schema `1.0`, including the built-in sample) show "Not reported in these snapshots" in place of the entries chart.
- **Repeated names:** core before v0.2.3 accepted a fixture that measured two calls under one function name, so an older snapshot can contain two entries with the same name. Neither entry is known to be that function's measurement, so for that function the snapshot is a gap in the charts, its history row says "Name repeated in this snapshot, not measured", and trend alerts and the regression card leave it out. The all-functions sum still includes both entries, and so does that function's part in the **By function** view.
- **Memory** (after dashboard #228): `memory_bytes` is charted only when at least one snapshot has a usable value; otherwise the page shows no memory at all. Only a positive number counts. Current RPCs do not report memory, so core records `null`. Core before 2026-10-26 wrote `0` when the RPC sent no value, a meaningless zero. Both are shown as gaps and "not reported", never as 0. When there are values, a **Memory** chart (bytes, with a short note on where the values come from) follows the other charts, also for compared functions and in **% change**, but not in the **By function** view. A **Memory bytes** column, with its change, joins the Functions and History tables. Memory is not part of the regression state, trend alerts or top movers, as core does not compare it. The built-in sample has invented memory numbers, so it shows memory.
- **Functions table** (all functions selected), under the charts: one row per function with its latest measurement, the commit it came from, every metric with its change since the function's previous measurement, and its share of the network cap (`pct_of_network_cap`). Functions in the latest snapshot come first; a function missing from it is marked "not in latest snapshot" and shows its last measurement. Selecting a function's name opens its history.
- **Trend line** (after dashboard #229): a small line in each Functions table row, for the metric chosen in **Trend line** above the table (CPU instructions by default, or **Off**), over the function's last 20 measurements. Each row is scaled to its own range, so it shows the shape of the change, not its size against other functions. A measurement whose value is unknown (the function's name repeated in that snapshot) is a gap in the line, never a zero. Each line has a text alternative such as "rose 12% over 20 measurements, 1 not reported". The column and its picker are not shown on narrow screens.
- **History table** (one function selected from the Functions table or the filter, or one table per compared function): one row per snapshot, newest first, with each metric and its change, so a jump can be traced to the commit that caused it. A snapshot without the function says "Not in this snapshot". **All functions** goes back.

  A change is the percent difference from the last snapshot that contained the function. There is none for the first measurement, from a previous value of 0, or when either value is unknown. Unknown values say "not reported"; a `pct_of_network_cap` of 0 (snapshots made before core read network caps) and an empty `commit_sha` say "not recorded". The sign of a change shows its direction; colour only repeats it.
- **Copying a table** (after dashboard #219): every table (the Functions table, each group's table when **Group by contract** is on, and a function's History table) has **Copy table as: Markdown · CSV · Text**. The copy holds the rows the table shows, in the same order, with the same text, so unknown values stay "not reported", "not recorded" or "not measured" and never become 0.
  - **Markdown** is a GitHub table for issues and pull requests. A line above it gives the data source, network, latest commit and when the latest snapshot was generated. Characters that would break the table or start formatting in a function name (such as `|`, `*` or `_`) are escaped. A table too long for one GitHub comment (65,536 characters) is cut, and its last line says how many rows were left out.
  - **CSV** gives each metric two columns, the number and its change, for a spreadsheet. A value that starts like a formula (`=`, `+`, `-`, `@`) gets a leading apostrophe so a spreadsheet does not run it; plain numbers such as `-12` are left alone.
  - **Text** lines the columns up for a fixed-width font.
  - A function's history starts with one sentence on how its CPU instructions changed between its first and last measurement, and its times are the timestamps recorded in the snapshots rather than your local time.

  The page says when the copy worked. If the browser blocks the clipboard, the text appears in a box below the buttons to copy by hand. A data source address with credentials or a token-like query is written without its query and user part, so a copy never contains a token.

- **Compare projects** (after dashboard #224): a section under the page loads a second history next to the page's own (A), as project B, to compare the latest values of the two projects. Enter its `github://` or `https://` URL and press **Compare**; **Remove second source** clears it. Each project's card shows its network, schema version, latest commit, when it was measured and how many functions it has. Functions with the same name are paired; the others are listed, and two selects with **Pair by hand** pair them (a pair made by hand can be unpaired). For each pair, a table shows every metric of both latest snapshots and **B vs A**, how much more (+) or less (−) B uses in percent. An unknown value reads "not reported" and its difference "not comparable"; a difference from 0 reads "no % of 0". Different networks or snapshot versions show a warning. Snapshots do not record the protocol version, so it cannot be checked: the section says so, and the measurement dates help judge whether a protocol upgrade lies between them. The second source loads on its own: an error in either source leaves the other as it is. The choice is not kept when the page is reloaded.

## Printing

After dashboard #235, printing the page (or saving it as PDF) gives dark text on white, without the background, the scan-line effect or the controls: the source field, the function picker, the history range strip and the view switches are left out. The first page starts with a **Budget Gate cost report** block that gives the source (or says the numbers are sample data), the latest snapshot's network, the latest commit and the time of printing; a value the snapshot lacks says "not recorded". Charts and table rows are not cut between pages, table headers repeat, and chart lines print black with their dash patterns, so series can be told apart without colour. The **By function** stacked bars keep their colours and textures.

## Keyboard shortcuts

After dashboard #236, these keys work anywhere on the page:

| Key | Action |
| --- | --- |
| `u` | Go to the data source URL field |
| `/` | Search functions |
| `j` / `k` | Next / previous function, in the order of the Functions table |
| `a` | Back to all functions |
| `?` | Show the shortcuts |

They do nothing while you type in a field, or with Ctrl, Alt or Cmd held, so they leave browser shortcuts alone; screen readers in browse mode handle letter keys themselves. The help window (`?` or the **Shortcuts** button in the header) lists them and has a **Use keyboard shortcuts** switch to turn them off, which this browser remembers; the button still opens the window when they are off. The window keeps focus inside it while open, and Escape closes it and returns focus to where it was.

## Known limitations

- **Size:** checked at the Action's limit of 200 snapshots, each with 30 functions (a 1.1 MB `history.json`), in headless Chrome on 2026-10-30: the functions table appeared 0.25 s after applying the URL, the charts about 0.85 s later, and a function's 200-row history 0.2 s after selecting it, with no errors. At that size the chart points merge into a thick line, and the x-axis labels every ninth commit.
- In the **By function** view the colour and texture of a function can differ between charts, because each chart orders its parts by that metric. Opening "other" with more than 10 parts repeats a texture; the tooltip still names each part.
- An `https://` source is left to the browser's HTTP cache: raw.githubusercontent.com sends `max-age=300`, so a refresh within 5 minutes may show the same copy.
