# Flagship Project — SIEM Investigation: Password Spray to Account Compromise

> **Honest scope:** This is a lab/sample-data investigation, not production experience. I worked the same authentication-attack scenario in two SIEMs — Microsoft Sentinel (KQL, sample logs) and Splunk (SPL, home lab) — and documented it the way a SOC L1 analyst would: alert → evidence → timeline → verdict → escalation. The value is the investigation method, not a claim about a real company network.

**Tools (basic):** Microsoft Sentinel / KQL · Splunk / SPL · Windows Security events (4624/4625/4720/4732) · Linux `auth.log`

**Files in this folder**
- [queries.kql](queries.kql) — Sentinel hunting + detection queries
- [queries.spl](queries.spl) — the same logic in Splunk SPL
- [runbook.md](runbook.md) — triage decision tree I would follow on shift
- [escalation-ticket.md](escalation-ticket.md) — the ticket I would hand to L2

---

## 1. The alert

A SIEM alert fired on **repeated failed logons**. On its own that means little — users mistype passwords every day. The investigation question was not "were there failures?" but three sharper ones:

1. Is the pattern human (mistakes) or automated (attack)?
2. Did any attempt **succeed**?
3. If yes, what did the attacker do next?

## 2. Evidence

### Sentinel sample logs (KQL)

| Finding | Evidence |
| --- | --- |
| Total failed logons (Event 4625) | **206** |
| Accounts targeted | **6 accounts with exactly 31 failures each**; normal users had 1–4 |
| Timing | Failures concentrated in **two short bursts** (10-minute bins), all six accounts together |
| Source | One external IP, RDP logons |
| Success check (Event 4624 after failures) | **1 account** combined many failures with a success — a service account |
| Post-login activity | Minutes after the success: **new account created (4720)** and **added to a local group (4732)** |

The "exactly 31 each" pattern is the tell. Humans fail unevenly — 2 times, then they stop or call IT. A script trying a password list against many accounts fails evenly. That is a **password spray**: few passwords, many accounts, staying under per-account lockout thresholds.

### Splunk home lab (SPL) — same attack shape, Linux side

In my Splunk lab (Ubuntu SSH server → Universal Forwarder → Splunk), I generated **30+ failed SSH logins in ~15 seconds** against an invalid user and worked the alert manually ([Project 1](../project1-soc-lab/)). Key difference from the Sentinel case: **no successful login followed**, so the verdict was "attack attempt, no compromise." Comparing the two cases taught me the deciding step in every brute-force triage: **the success check**.

## 3. Timeline (Sentinel case)

| Step | Event | Meaning |
| --- | --- | --- |
| 1 | Password spray begins: 6 accounts, 31 failures each, two bursts, one external IP | Coordinated credential attack, not user error |
| 2 | Service account: failures **then a successful RDP logon (4624)** | Attacker got in — this changes severity completely |
| 3 | Minutes later: new account created (4720) | Persistence — attacker preparing a way back in |
| 4 | New account added to local group (4732) | Privilege escalation attempt |
| 5 | Five other sprayed accounts: no successes | Attack contained to one account so far |

## 4. Verdicts — three incidents, not one

Splitting one alert into separate incidents with separate verdicts is the core L1 skill here:

| Incident | Verdict | Reasoning | Action |
| --- | --- | --- | --- |
| INC-001 | **True positive — compromise** | Spray + success + account creation + group add, all minutes apart | Escalate to L2/IR immediately; disable compromised + new accounts, block source IP, force credential reset, hunt for follow-on activity |
| INC-002 | **True positive — attempted attack** | 5 accounts sprayed from same IP, no successes | Block IP, confirm no access, enforce lockout/MFA, watch for retry |
| INC-003 | **False positive** | Normal user, few failures over 5 days, own workstation | Close with documented reason; no action |

## 5. MITRE ATT&CK mapping

| Tactic | Technique | Where it appears here |
| --- | --- | --- |
| Credential Access | T1110.003 Password Spraying | 31 failures × 6 accounts, even distribution, two bursts |
| Initial Access | T1078 Valid Accounts | Successful RDP logon with sprayed service-account credentials |
| Persistence | T1136.001 Create Account: Local Account | Event 4720 minutes after logon |
| Privilege Escalation | T1098 Account Manipulation | Event 4732, new account added to local group |
| Defense Evasion | T1078 / valid-account use | Attacker operates as a legitimate service account, blending with normal logons |

## 6. Indicators (IOCs, defanged)

Sample/lab indicators — documented the way I would hand them over, defanged so nothing is clickable:

| Type | Indicator | Context |
| --- | --- | --- |
| Source IP | `203[.]0[.]113[.]x` (sample external IP) | Single source for all spray bursts; block + hunt |
| Accounts | 6 sprayed accounts (1 service account compromised) | Reset + review all six, not only the compromised one |
| New account | Created post-compromise (4720) | Disable/delete after L2 approval; check group membership |
| Event pattern | 4625 burst → 4624 → 4720 → 4732 | Detection chain, see queries |

## 7. Detection logic — what I would alert on

| # | Rule | Logic | Why | Severity |
| --- | --- | --- | --- | --- |
| 1 | High failed logons by account | ≥10 failures, one account, 10 min | Catches brute force early | Medium |
| 2 | **Success after failures** | Many 4625 then 4624, same account | Highest value: separates attempt from compromise | **High** |
| 3 | Password-spray burst | Many accounts failing from one source, short window | Spray hides under per-account thresholds; source view catches it | High |
| 4 | New account in privileged/local group | 4720 followed by 4728/4732 | Persistence + privilege escalation | High |

Rule 2 is the one I would defend in an interview: failures alone are noise, but **failures + success** is the moment an attempt becomes an incident.

## 8. False-positive tuning — lessons

- **Mistyped passwords** look like INC-003: few failures, one user, own workstation, spread over days. Thresholds + source context filter these out.
- **Service accounts** are dangerous twice: they often have weak/old passwords and no MFA, and their logons look "normal." The compromised account here was a service account — that is realistic, not a lab shortcut.
- **Per-account lockout is not enough** against spraying, because the attacker spreads attempts across accounts. Detection must also group **by source IP**.
- **Tune with context, not just counts:** known internal hosts, change windows, and approved testing (see [Project 5 shift log](../project5-soc-shift-log/)) prevented several false escalations there.

## 9. What I learned

- The success check (4624 after 4625) is the single most important step in credential-attack triage.
- Even failure counts across accounts = script; uneven = humans. Pattern shape matters as much as volume.
- One alert can contain a compromise, an attempt, and a false positive at the same time — verdicts belong to incidents, not alerts.
- The same investigation logic works in KQL and SPL; the SIEM changes, the questions do not.
- Documentation is part of detection: timeline, IOCs, and a clean escalation ticket are what let L2 act in minutes.

## 10. Limitations

- Sample/lab data only; no production tenant, no real users affected.
- Sentinel work was KQL sample logs plus a provisioned CloudLearn lab workspace — I do not run my own production Sentinel.
- Splunk lab attack was self-generated locally (source `127.0.0.1` in logs).
- Basic level throughout; QRadar/EDR are concepts I understand, not tools I claim hands-on.
