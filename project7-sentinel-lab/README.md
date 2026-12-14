# Project 7 — Microsoft Sentinel Lab (Basic)

Practical Microsoft Sentinel practice in two parts. Skills are basic level; the data is sample/lab data, not a production workspace.

## Part 1 — KQL hunting and incident triage (sample logs)

Used a KQL playground with sample Sentinel/Defender-style tables to hunt for authentication attacks:

1. **Failed logons by account** — 206 failed logons; six accounts with exactly 31 failures each stood out from normal users (1–4 each).
2. **Successful logon after failures** — only one account combined many failures with a success: the likely compromised account.
3. **Failure bursts in 10-minute bins** — the six spray accounts appeared together in two short bursts, pointing to a coordinated password spray from one external IP.
4. **Account and group changes** — minutes after the successful logon, a new account was created and added to a local group.

### Incidents triaged

- **INC-001 — True positive (compromise):** service account, 31 failures from an external IP over RDP, then a success, then new-account creation and group addition within minutes. Action: disable the accounts, block the IP, reset credentials, hunt for follow-on activity.
- **INC-002 — True positive (attempted attack):** five other accounts sprayed from the same IP at the same time, no successes. Action: block the IP, confirm no access, enforce lockout/MFA.
- **INC-003 — False positive:** a normal user with a few failures over five days from their own workstation. Benign mistyped-password pattern.

### Detection rules written

Four Sentinel analytics rules with runbooks: high failed logons by account, successful logon after brute force (highest value), password-spray burst, and new account added to a privileged/local group. Queries are in [queries.kql](queries.kql).

## Part 2 — Deploying a Sentinel workspace (CloudLearn lab)

Completed the CloudLearn lab "Deploying Your First Microsoft Sentinel Workspace on Azure" in a provisioned lab environment: enabled Sentinel on a Log Analytics workspace, changed log retention from 30 to 90 days, and explored data connectors, content hub, advanced hunting, analytics and incidents in the Defender portal.

## What this proves

Basic KQL, reading authentication logs, separating true positives from false positives with evidence, and writing detection rules and escalation steps a SOC L1 analyst would use.
