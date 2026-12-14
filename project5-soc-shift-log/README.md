# Project 5 — SOC Shift Log: One Week of Alert Triage (Simulated)

> Simulated exercise. I wrote a week of realistic SOC alerts and triaged each one — investigation, classification, action, escalation. The hosts, users and tool names are scenario data, not a real employer's environment; the skill being practised is the triage decision and its documentation.

Full log: [SOC_SHIFT_LOG_001.md.txt](SOC_SHIFT_LOG_001.md.txt)

## Results at a glance

| Metric | Count |
| --- | --- |
| Alerts triaged in detail | 13 |
| True positives | 3 |
| False positives | 10 |
| Escalations | 3 (Alerts 002, 005, 011) |
| Critical severity | 2 |

## The 13 alerts

| # | Alert | Verdict | Why / action |
| --- | --- | --- | --- |
| 001 | Multiple failed SSH logins | False positive | Internal dev forgot SSH key passphrase; helped reset |
| 002 | `rundll32.exe` suspicious execution | **True positive** | Phishing link; host isolated, escalated to IR |
| 003 | External port scan | False positive | Approved penetration test in change log |
| 004 | 2.4 GB upload to personal cloud | False positive | DBA's approved test backup, no customer data |
| 005 | VPN brute force, 156 attempts | **True positive** | Credential stuffing; IP blocked, rate limiting on |
| 006 | DNS query to malware domain | False positive | Blocked by DNS filter, no connection made |
| 007 | Single admin login failure | False positive | User mistyped password |
| 008 | 450 MB outbound HTTPS | False positive | Approved SharePoint upload to Microsoft IP |
| 009 | Privilege-escalation attempt on DB server | False positive | Expected backup service-account behaviour |
| 010 | System32 file modified | False positive | Legitimate Windows Update, hash verified |
| 011 | Ransomware behaviour, 150+ files | **True positive** | Host isolated immediately, full IR escalation |
| 012 | Certificate expiry warning | False positive | Renewal already in progress |
| 013 | PowerShell AD user export | False positive | HR analyst's legitimate audit task |

## How I triaged

For every alert the log records the same chain: **alert → investigation → verdict → action → escalation decision**. The pattern I practised:

1. **Check context before severity.** A critical EDR alert (009) was a backup script; a medium VPN alert (005) was a real attack. Change logs, known hosts and the user's actual job decided most verdicts.
2. **Contain first on true positives.** Phishing host and ransomware host were isolated before deeper analysis.
3. **Escalate with evidence.** Each escalation states what was confirmed, what was blocked, and what remains unknown.

## What I learned
- Most alerts are false positives (10 of 13 here) — closing them with a documented reason is real SOC work, not failure.
- “Blocked by a control” still needs a check for other recipients/hosts before closing.
- Tuning matters: updating EDR/FIM baselines after patches and approved scripts would have prevented several of these alerts.

**Skills (basic):** Alert triage, true/false-positive classification, escalation, incident documentation
