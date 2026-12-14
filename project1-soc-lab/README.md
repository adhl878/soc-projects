# Project 1 — SOC Lab with Splunk: SSH Brute-Force Detection

> Basic-level lab work. I built a small home lab, generated the attack myself, and worked the resulting alert like a SOC ticket. This is practice, not production experience.

## Lab setup

| Component | Role |
| --- | --- |
| Windows VM | Splunk Enterprise (SIEM) |
| Ubuntu Linux VM | SSH server generating authentication logs |
| Splunk Universal Forwarder | Ships Linux auth logs into Splunk |

## SOC ticket

**Ticket:** SOC-2026-001 · **Severity:** Medium · **Status:** Closed
Full ticket: [SOC_TICKET_001.md](SOC_TICKET_001.md)

### 1. Alert
Multiple failed SSH logins against the Linux server (`192.168.2.10`): 30+ attempts in about 15 seconds, all for the invalid user `baduser`.

Splunk search used:

```spl
index=main sourcetype=linux_secure "Failed password"
```

Example log line from the lab:

```text
sshd[8655]: Failed password for invalid user baduser from 127.0.0.1 port 53122 ssh2
```

### 2. Investigation
- Attempts came at automated speed (30 in ~15 seconds), not human typing speed.
- Every attempt targeted the same invalid username, `baduser`.
- Source in the logs was `127.0.0.1` because I generated the attempts locally in the lab.
- Checked for a successful authentication after the failures — none occurred.

### 3. Verdict
**True positive (simulated attack), no compromise.** The pattern is consistent with SSH brute force, and no unauthorized access was gained.

### 4. Action
- Reviewed the authentication logs in Splunk and confirmed the pattern.
- Verified no successful login followed the failures.
- Closed the ticket with a hardening recommendation: SSH rate limiting / fail2ban.

### 5. What I learned
- How Linux `auth.log` data reaches Splunk through a Universal Forwarder.
- How to separate “many failures” from “actual compromise” — the successful-login check is the deciding step.
- Why a threshold (see [Project 3](../project3-detection-rules/)) turns raw logs into an alert worth triaging.

**Tools (basic):** Splunk, SPL, Ubuntu Linux, SSH
