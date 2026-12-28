# Project 2: Phishing investigation

**Module 2: Threats, vulnerabilities and attacks** · Objectives 2.2, 2.3, 2.5 · About 3 hours

## Scenario

It is Tuesday 9 March, 11:40. Aisha on the IT help desk calls you: a member of the accounts team, **Lewis Grant**, says he opened an invoice from a supplier this morning and "nothing happened". Shortly afterwards the endpoint detection and response (EDR) tool raised several alerts on his PC, **HBL-ACC-07** (10.20.4.37).

You have been given three pieces of evidence in the [evidence](evidence/) folder:

| File | What it is |
|------|------------|
| [email.eml](evidence/email.eml) | The email Lewis received, with full headers |
| [proxy-log.csv](evidence/proxy-log.csv) | Extract from the web proxy log for Lewis's PC this morning |
| [edr-alerts.csv](evidence/edr-alerts.csv) | Alerts from the EDR tool on HBL-ACC-07 |

## Your tasks

1. **Analyse the email.** Find every sign that it is malicious: check the sender, the SPF, DKIM and DMARC results, the reply-to address, the link and the attachment.
2. **Build the timeline of what happened** using the proxy log and the EDR alerts.
3. **Complete [iocs.csv](iocs.csv)**: list every indicator of compromise (domains, IP addresses, file names, file hashes, email addresses) so the team can block and hunt for them.
4. **Complete [attack-mapping.md](attack-mapping.md)**: map each stage of the attack to a MITRE ATT&CK tactic and technique.
5. **Complete [findings.md](findings.md)**: your investigation report. Say what happened, how serious it is, what was stopped and what you recommend next.

## Checklist

- [ ] At least five warning signs in the email, each with the header line or detail that proves it
- [ ] The malware type is identified, with a reason
- [ ] The command and control (C2) traffic is found in the proxy log, including how often it calls out
- [ ] At least eight IOCs, each with a type and a note on where you found it
- [ ] At least five ATT&CK techniques, each with the evidence line that supports it
- [ ] A severity level from the Project 1 matrix, with a reason
- [ ] Clear next steps: containment, hunting for the same IOCs on other PCs, and password resets

## Tip

Never click a link or open an attachment from evidence. Read it as text. In this project the domains end in `.example`, so they go nowhere, but get into the habit now.
