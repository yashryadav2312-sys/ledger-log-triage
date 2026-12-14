# Ledger — Security Log Triage Dashboard

**Capstone Project — Cybersecurity Program**

Ledger is a browser-based security log triage dashboard. Paste raw authentication and process logs, and it parses each line, flags suspicious patterns, scores them by severity, and explains why each finding matters and how to respond.

**Live demo:** https://claude.ai/artifact/NE5p5F42k2D7jyNCDq52oL

**Author:** Yash, S.E. Electronics & Telecommunication, Shree L. R. Tiwari College of Engineering

> Ledger runs entirely in the browser. Nothing pasted into it is sent anywhere. It is a learning project and demonstration tool, not a production SIEM.

## Why This Project

Earlier modules in this program covered log analysis, SIEM fundamentals, event correlation and Indicators of Compromise in theory. Ledger applies that directly: it is a small, working triage tool that turns raw log lines into prioritised, explained findings, the same way a SOC analyst's first triage pass works.

## Features

- Paste logs, or load a built-in sample, and click **Analyze logs**
- Detects:
  - **Brute-force attempts**: 4 or more failed logins for one account from the same source IP within 2 minutes, escalated to a higher risk score if a successful login follows
  - **Suspicious process launches**: known attacker tools and living-off-the-land binaries, each mapped to a MITRE ATT&CK technique
  - **Off-hours logins**: successful logins between 00:00 and 04:59 UTC
- Risk score (0-100) per finding, driving severity (Critical/High/Medium/Low)
- Search box and severity filter to narrow down findings
- Event timeline view showing every parsed log line in order, color-coded by severity
- Export all findings to CSV for reporting
- Unparsed-line counter, so malformed input is visible rather than silently dropped
- Light/dark theme toggle

## How It Works

```mermaid
flowchart LR
    I[Paste / load log text] --> P[Parse each line]
    P --> D[Detection rules]
    D --> S[Score severity]
    S --> F[Findings list]
    F --> E[Evidence + reasoning + recommendation]
```

## Detection Rules

| Rule | Logic | Severity |
|---|---|---|
| Brute-force attempt | 4+ `FAILED` auth events for the same user within a 2-minute window | High |
| Brute-force success | Brute-force pattern above, immediately followed by a `SUCCESS` for the same user | Critical |
| Suspicious process | A `proc` event whose process name matches a known attacker-tool list | High |
| Off-hours login | A `SUCCESS` auth event between 00:00 and 05:00 UTC | Medium |

## Expected Log Format

Ledger's parser expects lines shaped like this (one event per line):

```
2026-12-31 02:14:03 auth FAILED user=admin src=203.0.113.45
2026-12-31 02:14:11 auth SUCCESS user=admin src=203.0.113.45
2026-12-31 02:20:12 proc NEW name=nc.exe host=WIN-SRV02 user=admin
```

| Field | Meaning |
|---|---|
| Timestamp | `YYYY-MM-DD HH:MM:SS`, interpreted as UTC |
| Event type | `auth` or `proc` |
| `user=` | Account involved |
| `src=` | Source IP (for auth events) |
| `name=` | Process name (for proc events) |
| `FAILED` / `SUCCESS` | Outcome of an auth event |

## Repository Structure

| Path | Contents |
|---|---|
| `src/ledger.html` | Full application source (single self-contained file) |
| `docs/architecture.md` | Security architecture and design decisions |
| `docs/testing-report.md` | Test cases and results |
| `docs/demo-script.md` | Script for the demo video walkthrough |

## Running Locally

No build step or server required.

```bash
git clone https://github.com/yashryadav2312-sys/ledger-log-triage.git
cd ledger-log-triage
# open src/ledger.html directly in a browser, or:
python3 -m http.server 8000
# then visit http://localhost:8000/src/ledger.html
```

## Tech Stack

- Plain HTML, CSS and JavaScript — no frameworks, no build tools, no external APIs
- Google Fonts (IBM Plex Mono, Inter) for typography
- All parsing, detection and rendering happens client-side

## Limitations and Future Work

- Detection rules are illustrative and rule-based, not machine-learning based
- Parser expects a specific log format; a production tool would support multiple formats
- No persistence: refreshing the page clears the analysis
- Future ideas: CSV/JSON export, configurable thresholds, support for firewall and DNS log formats

## Learning Outcomes

- Applied log parsing, event correlation and IOC detection concepts from earlier modules in a working tool
- Practiced translating detection logic into clear, explained findings for a non-expert reader
- Built and documented a complete small security project: design, implementation, testing and reporting

## References

- NIST SP 800-61: Computer Security Incident Handling Guide
- MITRE ATT&CK: https://attack.mitre.org/
- OWASP Logging Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
