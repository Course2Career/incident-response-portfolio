# Project 4: Detection and response

**Module 4: Security operations** · Objectives 4.4, 4.5, 4.6, 4.7, 4.8 · About 3 to 4 hours

## Scenario

Two weeks after the phishing incident, Harbourside has a SIEM collecting logs from Microsoft 365, the VPN and the Windows servers. On Saturday 27 March the overnight alerts look odd, and Priya asks you to investigate, write detection rules so the SIEM catches this next time, and write the playbook the team should have had.

| File | What it is |
|------|------------|
| [signin-log.csv](evidence/signin-log.csv) | Microsoft 365 sign-in log |
| [vpn-log.csv](evidence/vpn-log.csv) | VPN connection log |
| [windows-security.csv](evidence/windows-security.csv) | Windows Security event log from server HBL-SRV-TMS |
| [event-ids.md](evidence/event-ids.md) | What each Windows event ID means |

## Your tasks

1. **Complete [timeline.csv](timeline.csv):** rebuild the attack in time order across all three logs. Name the attack at each step.
2. **Write three detection rules** in the [detections](detections/) folder, using the Sigma format. One example rule is already written for you ([example-rdp-from-internet.yml](detections/example-rdp-from-internet.yml)). Complete:
   - [password-spray.yml](detections/password-spray.yml)
   - [new-admin-account.yml](detections/new-admin-account.yml)
   - [security-log-cleared.yml](detections/security-log-cleared.yml)
3. **Complete [playbook.md](playbook.md):** a response playbook for a compromised account, marking which steps a SOAR tool could automate and which need a person.
4. **Complete [chain-of-custody.md](chain-of-custody.md)** for the evidence you would collect from HBL-SRV-TMS.

## Checklist

- [ ] The timeline names password spraying, MFA fatigue, VPN access with stolen credentials, account creation and log clearing
- [ ] Each detection rule has a title, a description, the log source, the condition and a severity level
- [ ] Each rule notes one likely false positive and how to handle it
- [ ] The playbook covers disabling the account, revoking sessions and MFA tokens, and checking for new accounts
- [ ] Automated steps are separated from steps that need human approval
- [ ] The chain of custody records who collected each item, when, and its hash
- [ ] You recommend at least two fixes, for example MFA on the VPN and number matching for push prompts

## What employers see

SOC and incident response jobs ask for SIEM, detection and playbook experience. Sigma rules in a public repository are real evidence that you can do this.
