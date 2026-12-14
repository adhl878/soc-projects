# Project 6 — IP Reputation Checker (Python)

> Basic-level automation of one SOC triage step: enriching a suspicious IP before deciding what to do with an alert.

## Why this exists

In alert triage, “is this source IP known-bad?” comes up constantly — brute-force sources, phishing sender IPs, C2 candidates. Checking each one manually in a browser is slow, so I wrote a small Python script that queries the AbuseIPDB API and returns a verdict I can paste into a ticket.

## How it works

1. Reads IP addresses from `ips.txt` (one per line).
2. Queries the AbuseIPDB `check` endpoint for each IP (90-day report window).
3. Prints abuse confidence score, report count, country and verdict.
4. Saves all results to `results.csv` for the ticket record.

## Verdict thresholds

| Abuse confidence score | Verdict |
| --- | --- |
| 75–100 | MALICIOUS |
| 25–74 | SUSPICIOUS |
| 0–24 | CLEAN |

## Usage

```bash
pip install requests
# add IPs to ips.txt, one per line
python checker.py
```

**API key handling:** the script currently reads the key from a local `api_key.txt` file. That file must never be committed to Git — keys belong in an environment variable or a gitignored local file, and any key that has been pushed to a public repo should be treated as exposed and rotated.

## Sample input

```text
8.8.8.8
1.1.1.1
```

(Public DNS resolvers — a sanity check that known-clean IPs come back CLEAN. I have not saved a sample `results.csv` in the repo yet.)

## Limitations
- One reputation source only; a CLEAN result is not proof an IP is safe.
- No input validation for malformed IPs yet.
- Verdict is a triage aid, not a blocking decision on its own.

## What I learned
- Calling a REST API with headers/params and handling its JSON response.
- Turning a raw score into a documented, repeatable verdict threshold.
- Writing results to CSV so enrichment becomes part of the ticket evidence.

**Tools (basic):** Python, REST APIs, AbuseIPDB, CSV reporting
