# Escalation Ticket — INC-001 (sample/lab scenario)

> Written from the flagship lab investigation to practise L1 → L2 handover.
> Sample data, not a real employer's incident.

| Field | Detail |
| --- | --- |
| Ticket | INC-001 |
| Severity | **High** |
| Category | Credential access / account compromise |
| Status | Escalated to L2 / IR |
| Analyst | Muhammed Adil Rabeeh (L1, lab exercise) |
| MITRE | T1110.003 Password Spraying · T1078 Valid Accounts · T1136.001 Create Account · T1098 Account Manipulation |

## Summary
Password spray from one external IP targeted 6 accounts (31 failed logons
each, 206 total, two short bursts). One service account then logged on
successfully via RDP. Minutes later a new account was created (4720) and
added to a local group (4732). Treating as account compromise with
persistence.

## Timeline
1. Spray bursts: 6 accounts × 31 failures (4625), single external source
2. Service account successful RDP logon (4624) after failures
3. New local account created (4720)
4. New account added to local group (4732)
5. Other 5 sprayed accounts: no successful logons found

## Evidence
- KQL Q1–Q4 outputs: failure counts, success-after-failures, spray bursts,
  account/group events — see [queries.kql](queries.kql)
- Related incidents: INC-002 (attempt, 5 accounts, no success),
  INC-003 (false positive, user password mistakes)

## Impact / scope
- Confirmed: 1 service account compromised, 1 attacker-created account
- Targeted but not compromised: 5 accounts
- Unknown: whether attacker accessed data or other hosts after logon;
  whether the new account was used; full dwell time before detection

## Actions taken (L1)
- [x] Triaged alert, separated INC-001 / INC-002 / INC-003 verdicts
- [x] Collected timeline + IOCs (source IP defanged in report)
- [x] Escalated to L2/IR with this ticket

## Requested from L2/IR
1. Approve disabling compromised service account + new local account
2. Block source IP; hunt same IP/accounts across hosts (7–30 days)
3. Force credential reset + session revocation for all 6 targeted accounts
4. Review service-account password age, MFA, and RDP exposure
5. Confirm whether data access occurred post-logon

## Handover note for next shift
Watch for spray retry from new IPs against the same 6 accounts.
INC-002 remains open for monitoring; INC-003 closed as false positive
with documented reason.
