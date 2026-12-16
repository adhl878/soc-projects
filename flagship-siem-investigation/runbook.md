# Runbook — Repeated Failed Logons / Suspected Password Spray (L1)

> Basic-level runbook written from my lab investigations
> ([flagship project](README.md)). Sample/lab context, not a production SOP.

## Goal
Decide in minutes: user mistake, attack attempt, or compromise — and escalate
with evidence if it is real.

## Triage decision tree

```text
Alert: repeated failed logons
│
├─ 1. Pattern check
│     ├─ Few failures, 1 user, own workstation, spread over days
│     │    → Likely mistyped password (false positive)
│     │    → Document reason, close. Watch if it repeats.
│     └─ Many failures, even counts across accounts, short bursts,
│        external source
│          → Likely password spray / brute force. Continue.
│
├─ 2. SUCCESS CHECK (deciding step)
│     Any successful logon (4624 / "Accepted password") after failures?
│     ├─ NO  → Attack attempt, no compromise (yet)
│     │        Block/rate-limit source, confirm lockout + MFA,
│     │        check other accounts from same source, monitor.
│     └─ YES → Treat as COMPROMISE until proven otherwise. Continue.
│
├─ 3. Post-login activity (minutes after success)
│     ├─ New account created (4720)? Group added (4728/4732)?
│     ├─ Unusual process, download, or outbound connection?
│     └─ Any YES → Persistence / privilege escalation.
│                  Escalate to L2/IR immediately with timeline.
│
└─ 4. Scope check
      Same source IP against other accounts/hosts?
      Same account from other sources?
      → List every affected account in the ticket, not only the first.
```

## Evidence to collect before escalating
- Timeline: first failure → success → post-login events, with timestamps
- Source IP(s), targeted accounts, failure counts per account
- Successful logon details: account, host, logon type (e.g. RDP)
- Post-login events: 4720 / 4728 / 4732, new account name, group name
- What is still unknown (say it plainly — L2 trusts honest gaps)

## Containment I would recommend (L2/IR approves)
1. Disable compromised account + any attacker-created account
2. Block source IP at perimeter / VPN / RDP gateway
3. Force password reset for all targeted accounts, revoke sessions
4. Enforce MFA + account lockout policy review
5. Hunt: same IP, same accounts, other hosts, last 7–30 days

## False-positive exits (document, then close)
- User mistyping / expired password on own workstation
- Approved penetration test in change log
- Service account with stale credentials after a password change
  (still fix the credential — noisy service accounts hide real attacks)

## Escalation line (one sentence for the ticket)
"Password spray from one external IP hit 6 accounts (31 failures each);
one service account then logged on successfully via RDP and a new local
account was created and added to a group minutes later — treating as
compromise, requesting L2/IR."
