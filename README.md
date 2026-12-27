
# Phishing Email Investigation

A hands-on SOC Analyst L1 project investigating a simulated phishing email on Windows 11, focusing on email authentication, indicator extraction and incident documentation.

## Project Objectives

- Analyze suspicious email headers.
- Investigate SPF, DKIM and DMARC results.
- Identify phishing indicators.
- Extract and defang suspicious URLs.
- Document indicators of compromise (IOCs).
- Map findings to MITRE ATT&CK.
- Prepare an incident investigation report.

## Tools and Technologies

- Windows 11
- PowerShell 5.1
- Notepad
- MITRE ATT&CK Framework
- Git and GitHub

## Investigation Workflow

1. Review the suspicious email content.
2. Analyze sender and Reply-To addresses.
3. Examine simulated email authentication results.
4. Identify social engineering techniques.
5. Extract and defang suspicious URLs.
6. Document indicators and assess potential impact.
7. Prepare the final incident report.

## Key Findings

- Sender and Reply-To domain mismatch.
- Simulated email authentication failures.
- Account suspension social engineering.
- Suspicious credential verification URL.
- Suspected credential-harvesting intent.

## Evidence and Findings

The simulated message used an account-suspension theme and a suspicious verification link. The sender and Reply-To mismatch and simulated authentication failures support a phishing assessment. Indicators are synthetic and URLs are defanged to prevent accidental navigation.

## MITRE ATT&CK Mapping

| Field | Mapping |
|---|---|
| Technique | T1566.002 – Spearphishing Link |
| Tactic | Initial Access |

## Incident Assessment

| Category | Assessment |
|---|---|
| Classification | Phishing |
| Severity | Medium (simulated) |
| Credential compromise | Not confirmed |
| URL execution | Not performed |

## Project Structure

- **Evidence:** Original simulated email and analysis.
- **IOCs:** Extracted and defanged indicators.
- **Reports:** Final incident investigation report.
- **Screenshots:** Investigation evidence.

## Skills Demonstrated

- Email header analysis
- Phishing detection
- IOC extraction and defanging
- Threat investigation
- Incident documentation
- MITRE ATT&CK mapping

## Disclaimer

This project uses synthetic phishing indicators and simulated authentication results. No malicious URL was accessed during the investigation.

## Author

[GitHub Profile](https://github.com/bhanutejabatchu)
