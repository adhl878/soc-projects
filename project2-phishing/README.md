# Project 2 — Phishing Email Analysis

> Basic-level analysis exercise on a sample phishing email. I did not click the links or open the attachment; the checks below are header, domain and URL inspection only.

Full report: [PHISHING_ANALYSIS_001.md.txt](PHISHING_ANALYSIS_001.md.txt)

## SOC ticket

### 1. Alert
A user-reported style email impersonating Amazon:

| Field | Value |
| --- | --- |
| From | `noreply@amaz0n-security[.]com` |
| Subject | URGENT: Your Amazon Account Has Been Compromised - Action Required |
| Attachment | `Amazon_Urgent_Alert.exe` |
| Reply-To | `verify-account@amaz0n-verify[.]tk` |

### 2. Investigation
- **Sender domain:** `amaz0n-security[.]com` — typosquat of amazon.com (zero instead of “o”); recorded in my report as 3 days old with anonymous registration.
- **Authentication:** SPF fail, DKIM fail, DMARC fail.
- **Sender IP:** `45.142.182[.]99`, not an Amazon range.
- **Links:** display text hid the real destinations — one to `amaz0n-verify[.]tk`, one directly to a raw IP address.
- **Social engineering:** 24-hour closure threat, generic “Dear Customer” greeting, grammar errors.
- **Attachment:** an `.exe` file, which has no legitimate place in an account-alert email. I did not detonate it, so I have no file hash for it — that gap is noted in the original report.

### 3. Verdict
**Phishing — high confidence.** Credential harvesting combined with malware delivery, targeting Amazon users.

### 4. Action (recommended in the report)
1. Block the sender domain and IP at the mail gateway.
2. Quarantine other copies of the message and search for recipients who clicked.
3. Warn users; add the domains to phishing filter rules.
4. Report the impersonation to Amazon's abuse team.

### IOCs (defanged)

| Type | Indicator |
| --- | --- |
| Domain | `amaz0n-security[.]com` |
| Domain | `amaz0n-verify[.]tk` |
| IP | `45.142.182[.]99` |
| Email | `verify-account@amaz0n-verify[.]tk` |
| Attachment | `Amazon_Urgent_Alert.exe` (hash not obtained) |

### 5. What I learned
- Read the real URL, not the display text — and defang IOCs before sharing them.
- SPF/DKIM/DMARC failures plus a lookalike domain are enough to verdict without touching the payload.
- A complete phishing ticket still needs the click/recipient search, not just “it's phishing”.

**Skills (basic):** Email header analysis, URL inspection, IOC extraction
