# Demo Video Script

A script for a short (3 to 5 minute) demo video walkthrough of Ledger, for the capstone submission.

## Structure

| Time | Section |
|---|---|
| 0:00 | Introduction |
| 0:30 | The problem |
| 1:00 | Live demo: loading and analyzing logs |
| 2:30 | Walking through one finding in detail |
| 3:30 | Architecture and security decisions |
| 4:15 | Wrap-up and limitations |

## Script

### 1. Introduction (0:00-0:30)

> "Hi, I'm Yash. This is Ledger, my capstone project for the Cybersecurity program — a browser-based security log triage dashboard."

Show the live app's home screen.

### 2. The Problem (0:30-1:00)

> "Earlier in this program, I learned how SIEM tools correlate log events to detect attacks, and how to read raw logs to spot brute-force attempts and Indicators of Compromise. Ledger takes that manual process and automates the first triage pass: paste in logs, and it tells you what's worth investigating, in order of severity."

### 3. Live Demo (1:00-2:30)

- Click **Load sample log**, then **Analyze**.
- Point out the Overview panel: lines parsed, findings raised, distinct source IPs, time span.
- Point out the severity bar chart.
- Scroll the findings table and narrate: "Here we have a Critical brute-force success, a High-severity suspicious process launch, and a Medium off-hours login."

### 4. One Finding in Detail (2:30-3:30)

- Click the Critical "Likely brute-force success" finding.
- Read out the evidence lines.
- Read the "Why it was flagged" explanation.
- Read the "Recommended response".

> "This is the part I think matters most: a severity label alone doesn't help an analyst. Showing the evidence and the reasoning is what makes the finding actionable."

### 5. Architecture and Security Decisions (3:30-4:15)

> "Ledger runs entirely in the browser. There's no server and no database, which means log data pasted here is never transmitted or stored anywhere. I made this choice deliberately, because log data can contain sensitive information like usernames and internal IP addresses."

> "I also made sure any text from the logs is safely encoded before being displayed, so a log line can't be used to inject a script into the page itself — that's the same output-encoding principle from the Web Application Security module, applied here."

(Optional: briefly show `docs/architecture.md` on screen.)

### 6. Wrap-up and Limitations (4:15-end)

> "The detection rules here are intentionally simple and rule-based: brute-force patterns, known attacker tool names, and off-hours logins. A production SIEM would have far more rules and tune them against real traffic. But the goal of this project was to show I can take the concepts from this program, log analysis, event correlation, IOC detection, secure coding, and build a small, working, honestly-documented tool from them."

> "Thanks for watching. The code, architecture notes and testing report are all in the GitHub repo linked below."

## Recording Checklist

- [ ] Screen resolution set so text is readable (zoom in if needed)
- [ ] Browser zoom increased for small text
- [ ] No personal bookmarks, tabs or notifications visible
- [ ] Audio tested (no background noise)
- [ ] Video uploaded (YouTube unlisted or Google Drive) and link added to the README
- [ ] Video length between 3 and 6 minutes

## After Recording

Add the video link to `README.md` under a new "Demo Video" heading, for example:

```markdown
## Demo Video

[Watch the walkthrough](your-video-link-here)
```
