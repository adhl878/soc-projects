# Project 8 — Phishing Triage Pack (Basic)

SOC-style triage of 5 published phishing samples. These are previously analysed public samples — I did not receive them, click live links, or open live attachments. Each sample is documented the way a SOC L1 analyst would record it: sender/header checks, domain and URL analysis, attachment check, IOCs (defanged), verdict with reasoning, and escalation steps.

## Samples

1. **Fake Microsoft 365 "held messages"** — credential harvest timed to a real Microsoft outage. The restore button went through a tracking domain to a fake Microsoft login; the first password attempt showed a fake error, the second redirected to the real Microsoft site to hide the theft. Verdict: **Malicious**.
2. **Invoice dispute from a compromised mailbox** — a real business mailbox sent a vague invoice dispute; the "PDF" link led through cloud storage to a fake Google login. Verdict: **Malicious**. Lesson: a legitimate sender does not make a message safe.
3. **Fake DHL delivery with fake OTP** — display name said DHL, sender domain did not. A locally generated OTP step added false trust before a fake login page. Verdict: **Malicious**.
4. **Fake "Code of Conduct" PDF (AiTM)** — the PDF link passed the mail gateway, then an adversary-in-the-middle proxy stole the live session token, so MFA alone did not stop it. Verdict: **Malicious, highest severity**. Escalation must revoke sessions/tokens, not just reset the password.
5. **QR-code phishing (quishing)** — a QR code in an attachment hid the URL; scanning on a personal phone bypassed company controls and led to a fake Microsoft 365 portal. Verdict: **Malicious**.

## 5-minute phishing triage checklist

1. Sender: display name vs actual domain — do they match the real organisation?
2. Links: hover/inspect the real destination domain; beware tracking/redirect domains and QR codes.
3. Attachment: type, name, and whether the request makes sense; never open to "check".
4. Urgency and context: outages, invoices, deliveries and policy documents are common lures.
5. IOCs: record sender, domains, URLs and hashes defanged (e.g. `evil[.]com`).
6. Verdict: malicious / suspicious / benign, with the evidence that decided it.
7. Action: block sender/domain/URL, search for other recipients, reset credentials and revoke sessions if anyone entered details, escalate with the record attached.

## What this proves

Basic phishing analysis, header/domain/URL checking, IOC extraction, clear verdicts, and knowing when an incident needs session revocation and escalation rather than a simple password reset.
