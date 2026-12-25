# Phishing Email Investigation Report

## Incident Summary
- Incident ID: SOC-INC-002
- Date: 25 December 2026
- Incident Type: Phishing
- Severity: Medium (simulated)
- Status: Closed - Training Investigation
- Analyst: Bhanuteja Batchu

## 1. Trigger
A simulated suspicious email impersonating IT Support
was identified during a phishing investigation exercise.

The email claimed that the recipient's account would
be suspended within 24 hours.

## 2. Evidence
- Sender: security@company-example.com
- Reply-To: attacker@malicious-example.com
- Subject: Urgent account suspension warning
- SPF: Simulated failure
- DKIM: Simulated failure
- DMARC: Simulated failure
- Suspicious URL:
  hxxp://login-security[.]example[.]invalid/verify

## 3. Investigation
The email headers were examined to identify sender
impersonation and authentication failures.

The sender and Reply-To domains were different.
The email used urgency to pressure the recipient.

The suspicious URL was extracted and defanged without
opening it.

MITRE ATT&CK technique T1566.002 was identified as
the primary applicable technique.

## 4. Conclusion
The simulated email was classified as phishing with
suspected credential-harvesting intent.

No evidence of successful credential compromise or
malicious execution was identified.

## 5. Recommendations
- Block confirmed malicious sender addresses and domains.
- Remove malicious emails from affected mailboxes.
- Enforce SPF, DKIM and DMARC policies.
- Provide phishing awareness training.
- Investigate proxy and email gateway logs for clicks.
- Reset affected credentials if compromise is confirmed.

## Evidence Files
- suspicious-email.eml
- email-headers.txt
- phishing-iocs.csv
- defanged-url.txt
- mitre-attack-mapping.md

## Scope
All indicators and authentication results were
synthetically created for this training exercise.
No live malicious infrastructure was contacted.
