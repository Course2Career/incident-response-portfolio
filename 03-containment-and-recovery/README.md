# Project 3: Containment and recovery

**Module 3: Security architecture** · Objectives 3.1, 3.2, 3.4 · About 2 to 3 hours

## Scenario

Your investigation in Project 2 showed that HBL-ACC-07 was infected, customer files were copied out, and the malware tried to encrypt the Finance share. The EDR blocked the encryption this time, but Priya Nair wants a runbook so the team knows exactly how to contain an outbreak and recover if the next one succeeds.

Read the evidence first:

| File | What it is |
|------|------------|
| [network.md](evidence/network.md) | How Harbourside's network is laid out, including what can talk to what |
| [bia.csv](evidence/bia.csv) | The business impact analysis: each system's recovery time objective (RTO) and recovery point objective (RPO) |
| [backup-report.md](evidence/backup-report.md) | Last month's backup report, including a failed restore test |

## Your tasks

1. **Complete [runbook.md](runbook.md):** a step-by-step containment and recovery runbook for a ransomware outbreak at Harbourside.
2. **Complete [recovery-priorities.csv](recovery-priorities.csv):** put the systems in the order they should be restored, and say whether the current backups can meet each RTO and RPO.
3. **Complete [network-changes.md](network-changes.md):** recommend at least four changes to the network design that would have slowed or stopped this attack.

## Checklist

- [ ] Containment isolates infected devices without destroying evidence (no switching off before memory is captured, if possible)
- [ ] The runbook says who can approve isolating a whole site
- [ ] Backups are checked for infection before anything is restored
- [ ] Restore order follows the BIA, starting with the most critical system
- [ ] Every system has a yes or no answer on whether its RTO and RPO can be met today, with a reason
- [ ] At least one gap in the backups is identified and fixed in your recommendations
- [ ] Network changes include segmentation and least privilege between zones

## What employers see

Containment and recovery are where incidents are won or lost. A runbook shows you can turn theory into steps someone else can follow under pressure.
