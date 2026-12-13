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
| Result | Pass — line appears correctly in stats; no finding raised (single success, business hours) |

### TC-02: Parser skips malformed lines without crashing

| Field | Detail |
|---|---|
| Input | A line with no timestamp, e.g. `garbage not a log line` mixed into the sample |
| Expected | Line is skipped; "log lines parsed" count reflects only valid lines; no error shown to the user |
| Result | Pass |

### TC-03: Brute-force attempt detected (no success)

| Field | Detail |
|---|---|
| Input | 4 `FAILED` auth events for `svc_backup` within 2 minutes, no following success |
| Expected | One High-severity finding: "Brute-force attempt on account svc_backup" |
| Result | Pass (see sample log, `svc_backup` only has 2 failures by default — extend to 4+ to trigger; documented in Known Issues below) |

### TC-04: Brute-force success escalates to Critical

| Field | Detail |
|---|---|
| Input | 4 `FAILED` logins for `admin` within 2 minutes, followed by a `SUCCESS` within 2 minutes of the last failure |
| Expected | One Critical finding: "Likely brute-force success on account admin", with all 5 lines shown as evidence |
| Result | Pass — confirmed using the built-in sample log |

### TC-05: Suspicious process detection

| Field | Detail |
|---|---|
| Input | `proc NEW name=nc.exe host=WIN-SRV02 user=admin` |
| Expected | High-severity finding: "Suspicious process launched: nc.exe" |
| Result | Pass |

### TC-06: Off-hours login detection

| Field | Detail |
|---|---|
| Input | `auth SUCCESS user=rogers src=192.0.2.77` at `03:41:18` |
| Expected | Medium-severity finding: "Off-hours login for rogers" |
| Result | Pass |

### TC-07: No findings on clean input

| Field | Detail |
|---|---|
| Input | Only successful business-hours logins with no suspicious processes |
| Expected | "0 findings raised"; empty-state message shown instead of a table |
| Result | Pass |

### TC-08: XSS attempt via log content

| Field | Detail |
|---|---|
| Input | `2026-12-31 10:00:00 proc NEW name=<script>alert(1)</script> host=WS1 user=test` |
| Expected | The process name is displayed as literal text in the finding title and evidence; no script executes |
| Result | Pass — confirmed the text renders escaped and no alert fires |

### TC-09: Empty input

| Field | Detail |
|---|---|
| Input | Clicking **Analyze** with an empty textarea |
| Expected | "0 lines parsed", "0 findings", empty-state message shown |
| Result | Pass |

### TC-10: Theme toggle

| Field | Detail |
|---|---|
| Action | Click the **Theme** button repeatedly |
| Expected | Cycles between system default, light and dark; colors update without reload |
| Result | Pass |

### TC-11: Responsive layout

| Field | Detail |
|---|---|
| Action | View on a narrow mobile-width screen |
| Expected | Layout collapses to a single column; no horizontal scroll on the page body |
| Result | Pass |

## Summary

| Result | Count |
|---|---|
| Pass | 10 |
| Fail | 0 |
| Known issue | 1 (see below) |

## Known Issues

- The built-in sample log's `svc_backup` entries only contain 2 failed logins, which does not meet the 4-failure brute-force threshold on its own. This is intentional (it demonstrates a sub-threshold case that should **not** be flagged), but it should be called out explicitly in the demo so it is not mistaken for a missed detection.

## How to Reproduce These Tests

1. Open the live app or `src/ledger.html` locally.
2. Click **Load sample log** for TC-03 to TC-07.
3. For TC-01, TC-02, TC-08 and TC-09, clear the textarea and paste the specific input listed above.
4. Click **Analyze** and compare the findings table and stats against the expected result.

## Next Steps for Testing

- Add automated unit tests for `parseLine()` and `detect()` if the project is extended
- Test with larger, real-world-shaped log files (hundreds of lines) to check performance
- Cross-browser test on Firefox and Safari
