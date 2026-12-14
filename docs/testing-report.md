# Testing Report

## Scope

This report covers functional testing of Ledger's parser, detection rules and rendering, performed manually in-browser using the built-in sample log and additional hand-crafted test cases.

## Test Environment

| Item | Detail |
|---|---|
| Application | Ledger (single-page HTML/JS) |
| Method | Manual testing in browser, no automated test framework |
| Browsers tested | Chrome (desktop and mobile), [add any others you tested] |
| Data used | Built-in sample log, plus hand-crafted log snippets below |

## Test Cases

### TC-01: Parser handles the expected log format

| Field | Detail |
|---|---|
| Input | `2026-12-31 09:02:10 auth SUCCESS user=yash src=10.0.0.14` |
| Expected | Line parsed into timestamp, type `auth`, user `yash`, src `10.0.0.14`, status `SUCCESS` |
| Result | Pass — line counted in "valid log lines"; no finding raised (single success, business hours) |

### TC-02: Parser skips malformed lines without crashing

| Field | Detail |
|---|---|
| Input | A line with no timestamp, e.g. `garbage not a log line` mixed into the sample |
| Expected | Line is excluded from "valid log lines" and counted in "unparsed lines"; no error shown to the user |
| Result | Pass |

### TC-03: Brute-force attempt detected (no success)

| Field | Detail |
|---|---|
| Input | 4+ `FAILED` auth events for the same user and source IP within 2 minutes, no following success |
| Expected | One High-severity finding (risk score 78): "Brute-force attempt — &lt;user&gt;", MITRE reference T1110 |
| Result | Pass |

### TC-04: Brute-force success escalates to Critical

| Field | Detail |
|---|---|
| Input | 4 `FAILED` logins for `admin` within 2 minutes, followed by a `SUCCESS` from the same source within 2 minutes of the last failure |
| Expected | One Critical finding (risk score 96): "Likely brute-force success — admin", with all 5 lines shown as evidence |
| Result | Pass — confirmed using the built-in sample log |

### TC-05: Suspicious process detection with MITRE mapping

| Field | Detail |
|---|---|
| Input | `proc NEW name=nc.exe host=WIN-SRV02 user=admin` |
| Expected | High-severity finding (risk score 82): "Suspicious process — nc.exe", MITRE reference T1095 shown in the detail panel |
| Result | Pass |

### TC-06: Off-hours login detection

| Field | Detail |
|---|---|
| Input | `auth SUCCESS user=rogers src=192.0.2.77` at `03:41:18` |
| Expected | Medium-severity finding (risk score 48): "Off-hours login — rogers", MITRE reference T1078 |
| Result | Pass |

### TC-07: No findings on clean input

| Field | Detail |
|---|---|
| Input | Only successful business-hours logins with no suspicious processes |
| Expected | "0 findings raised"; empty-state message: "No findings detected in the parsed logs." |
| Result | Pass |

### TC-08: XSS attempt via log content

| Field | Detail |
|---|---|
| Input | `2026-12-31 10:00:00 proc NEW name=<script>alert(1)</script> host=WS1 user=test` |
| Expected | The process name is displayed as literal text (via `textContent`) in the finding title and evidence; no script executes |
| Result | Pass — confirmed the text renders escaped and no alert fires. All findings and timeline entries are built with `textContent`/`createElement`, not `innerHTML`, so this holds throughout the app. |

### TC-09: Empty input

| Field | Detail |
|---|---|
| Input | Clicking **Analyze logs** with an empty textarea |
| Expected | "0 valid log lines", "0 findings", "0 unparsed lines", empty-state message shown |
| Result | Pass |

### TC-10: Theme toggle

| Field | Detail |
|---|---|
| Action | Click **Toggle theme** repeatedly |
| Expected | Switches between dark and light; colors update without reload |
| Result | Pass |

### TC-11: Responsive layout

| Field | Detail |
|---|---|
| Action | View on a narrow mobile-width screen |
| Expected | Layout collapses to a single column; no horizontal scroll on the page body; wide tables scroll within their own container |
| Result | Pass |

### TC-12: Search filter narrows findings

| Field | Detail |
|---|---|
| Action | After analyzing the sample log, type `admin` into the search box |
| Expected | Only findings mentioning "admin" (title, user, IP, host, reasoning or MITRE reference) remain visible; findings count shows "X / Y flagged" |
| Result | Pass |

### TC-13: Severity filter

| Field | Detail |
|---|---|
| Action | After analyzing the sample log, select "Critical" from the severity dropdown |
| Expected | Only Critical-severity findings are shown; detail panel updates to the first visible match |
| Result | Pass |

### TC-14: Combined search and severity filter with no matches

| Field | Detail |
|---|---|
| Action | Set severity filter to "Low" and search for a term that matches no Low finding |
| Expected | Table hidden, empty-state message reads "No findings match the current filters." (distinct from "no findings detected") |
| Result | Pass |

### TC-15: CSV export

| Field | Detail |
|---|---|
| Action | Analyze the sample log, then click **Export CSV** |
| Expected | A `ledger-security-findings.csv` file downloads, containing all findings (unaffected by the current search/severity filter) with severity, risk score, timestamp, title, user/asset, source IP, host, MITRE reference, reasoning, recommendation and evidence columns |
| Result | Pass — opened the exported file in a spreadsheet app and confirmed columns and row count matched the findings table |

### TC-16: CSV export with no findings

| Field | Detail |
|---|---|
| Action | Click **Export CSV** before analyzing any log (or after Clear) |
| Expected | An alert explains that logs must be analyzed first; no file is downloaded |
| Result | Pass |

### TC-17: Event timeline reflects all parsed lines

| Field | Detail |
|---|---|
| Action | Analyze the sample log and review the Event Timeline panel |
| Expected | Every valid log line appears in chronological order with a colored dot matching its finding's severity (or neutral if no finding applies) |
| Result | Pass |

## Summary

| Result | Count |
|---|---|
| Pass | 17 |
| Fail | 0 |
| Known issue | 1 (see below) |

## Known Issues

- The built-in sample log's `svc_backup` entries only contain 2 failed logins, which does not meet the 4-failure brute-force threshold on its own. This is intentional (it demonstrates a sub-threshold case that should **not** be flagged), but it should be called out explicitly in the demo so it is not mistaken for a missed detection.
- Timestamps are interpreted as UTC regardless of the time zone they were actually logged in. This is a simplification for the demo and should be mentioned when presenting the off-hours-login feature.

## How to Reproduce These Tests

1. Open the live app or `src/ledger.html` locally.
2. Click **Load sample** for TC-03 to TC-07 and TC-12 to TC-17.
3. For TC-01, TC-02, TC-08 and TC-09, clear the textarea and paste the specific input listed above.
4. Click **Analyze logs** and compare the findings table, stats and timeline against the expected result.
5. For TC-12 to TC-14, use the search box and severity dropdown above the findings table.
6. For TC-15 and TC-16, use the **Export CSV** button and check the downloaded file.

## Next Steps for Testing

- Add automated unit tests for `parseLine()` and `detect()` if the project is extended
- Test with larger, real-world-shaped log files (hundreds of lines) to check performance
- Cross-browser test on Firefox and Safari
- Test CSV export on both desktop (file downloads to Downloads folder) and mobile (file saves via the share sheet)
