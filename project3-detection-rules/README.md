# Project 3 — Detection Rules in Splunk (SPL)

> Basic-level detection engineering practice: turning the attacks from Projects 1 and 2 into Splunk searches with thresholds I can justify.

Full queries: [DETECTION_RULES_001.md.txt](DETECTION_RULES_001.md.txt)

## Rules

| # | Rule | Logic | Severity |
| --- | --- | --- | --- |
| 1 | SSH brute force | 5+ failed logins, same source IP + user, 5-minute window | Medium |
| 2 | Phishing email | Typosquatted sender domain + failed authentication + risky attachment | — |
| 3 | Credential stuffing | Repeated failures across multiple accounts (outlined, query not yet written) | — |

### Rule 1 — SSH brute force

```spl
index=main sourcetype=linux_secure "Failed password"
| stats count by src_ip, user
| where count > 5
```

**Why this threshold:** a real user mistypes a password once or twice. Five or more failures from one source against one account in five minutes looks automated. This is the rule form of the alert I worked manually in [Project 1](../project1-soc-lab/), where the lab generated 30 failures.

**False positives:** a legitimate user repeatedly entering a wrong or expired password. Triage step: check whether a successful login followed, and whether the source is a known internal host.

### Rule 2 — Phishing email

```spl
index=email
| regex sender_domain="(amaz0n|paypa1|microsof)"
| where !authenticated
| regex attachment=".exe|.zip|.scr"
| stats count by sender_domain, attachment, recipient
| where count > 1
```

**Why these conditions:** any one signal is weak on its own. A lookalike domain *plus* failed SPF/DKIM/DMARC *plus* an executable-style attachment is the combination I found in [Project 2](../project2-phishing/).

**Known limitation:** the typosquat list is hardcoded, so it only catches brands I already thought of. A production version would need a maintained lookalike-domain list instead.

### Rule 3 — Credential stuffing (planned)
The idea is documented in my notes — many failed logins spread across multiple usernames from one source — but I have not written or tested this query yet, so I am not presenting it as finished work.

## What I learned
- A detection rule is a threshold plus a reason. “Count > 5” only means something with the mistyped-password argument behind it.
- Combining weak signals (domain + authentication + attachment) beats alerting on any single one.
- Every rule needs its false-positive story written down before it goes near a real queue.

**Tools (basic):** Splunk, SPL
