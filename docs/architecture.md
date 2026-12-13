# Security Architecture

## Overview

Ledger is a single-page, client-side web application for triaging security log entries. It has no backend, no database and no network calls of its own — everything happens inside the browser's JavaScript engine.

```mermaid
flowchart TB
    subgraph Browser [Browser - client only]
        UI[Input panel: textarea + buttons]
        PARSE[Line parser: regex extraction]
        DETECT[Detection engine: rule set]
        RENDER[Findings table + detail panel]
    end
    UI --> PARSE --> DETECT --> RENDER
    RENDER --> UI
```

## Why Client-Side Only

| Decision | Reason |
|---|---|
| No server component | Avoids handling or storing real log data, which could contain sensitive information (usernames, internal IPs, hostnames) |
| No network requests from the app's own logic | Nothing the user pastes can be intercepted or exfiltrated, since it never leaves the tab |
| No persistence | Refreshing clears all state; there is no attack surface for stored data to be stolen from |
| Static hosting | The whole app is one HTML file, so it can be hosted anywhere (GitHub Pages, any static host) with no server to patch or secure |

This mirrors a core lesson from the Web Application Security module: the smallest attack surface is the one that does not exist. A tool that never transmits or stores the data it processes removes entire categories of risk (data breach, injection into a backend, insecure API).

## Components

### 1. Input Layer

A `<textarea>` accepts raw log text. No special characters are rejected at this stage; the parser is responsible for safely handling arbitrary input (see Input Handling below).

### 2. Parser

`parseLine()` uses a single regex to split each line into:

- Timestamp (`YYYY-MM-DD HH:MM:SS`)
- Event type (`auth` or `proc`)
- Key fields (`user=`, `src=`, `name=`) extracted with secondary regexes

Lines that do not match the expected shape are silently skipped rather than crashing the page. This is a deliberate fail-safe choice: malformed input degrades gracefully instead of breaking the tool.

### 3. Detection Engine

`detect()` runs three independent rule passes over the parsed events:

1. **Brute-force detection**, grouped per user, using a sliding time window (<=2 minutes) over consecutive `FAILED` events, escalated to Critical when followed by a `SUCCESS`.
2. **Suspicious process detection**, matching process names against a static list of known attacker tools and living-off-the-land binaries.
3. **Off-hours login detection**, flagging `SUCCESS` events inside a configurable hour range (currently 00:00-05:00 UTC).

Each rule produces a finding object: `{ severity, ts, title, evidence, why, rec }`. Keeping detection logic separate from rendering logic means new rules can be added without touching the UI code.

### 4. Rendering Layer

Findings are sorted by timestamp and rendered into a table. Selecting a row shows the full evidence, the reasoning (`why`) and the recommended response (`rec`) in a detail panel. This structure was chosen deliberately: a flat severity label is not useful to an analyst without the evidence and reasoning behind it.

## Input Handling and XSS Prevention

User-supplied text (log lines) is inserted into the page in two ways:

- As **table cell text**, via `escapeHtml()`, which encodes `&`, `<`, `>` and `"` before the string is placed in `innerHTML`. This directly applies the Module 3 lesson on output encoding: untrusted data is never trusted to be safe HTML.
- As **evidence text**, via `textContent` rather than `innerHTML`, which cannot execute markup at all regardless of content.

This means a log line crafted to contain `<script>` or an `onerror=` attribute is displayed as literal text, not executed.

## Data Flow Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant T as Textarea
    participant P as Parser
    participant D as Detector
    participant R as Renderer
    U->>T: Paste or load sample log
    U->>P: Click Analyze
    T->>P: Raw text
    P->>D: Parsed event objects
    D->>R: Findings (severity, evidence, reasoning)
    R->>U: Table + detail panel
```

## Threat Model (for this tool itself)

| Threat | Mitigation |
|---|---|
| XSS via malicious log content | Output encoding (`escapeHtml`) and `textContent` for evidence |
| Data leakage of pasted logs | No network calls, no storage; data exists only in page memory |
| Supply-chain risk from dependencies | Zero JavaScript dependencies; only Google Fonts stylesheet is external |
| Clickjacking | Static page with no sensitive actions to hijack; can be served behind `X-Frame-Options` by the host if needed |

## Known Limitations

- Detection thresholds (2-minute window, 4+ failures, 00:00-05:00) are fixed in code, not configurable from the UI
- The suspicious-process list is static and illustrative, not a maintained threat-intelligence feed
- Only two log event types (`auth`, `proc`) are recognised by the parser

## Possible Extensions

- Configurable rule thresholds via the UI
- Support for common real log formats (syslog, Windows Event Log XML, Apache/Nginx access logs)
- Export findings as CSV/JSON for import into a real SIEM
- A rules-as-data design, so new detections can be added via a config file instead of code changes
