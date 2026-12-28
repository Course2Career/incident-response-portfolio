# Backup report: February

| System | Backup type | Frequency | Last success | Copy kept off site | Restore tested |
|--------|-------------|-----------|--------------|--------------------|----------------|
| TMS server | Full image | Nightly at 01:00 | 28 Feb 01:00 | Cloud storage (can be deleted or overwritten) | **Failed**: restore took 11 hours, database would not start |
| Domain controller | System state | Nightly at 01:00 | 28 Feb 01:00 | Cloud storage | Not tested |
| File server hbl-fs01 | Incremental, full on Sundays | Nightly at 01:00 | 28 Feb 01:00 | Cloud storage | Tested 12 Feb: OK in 3 hours |
| Customer portal | Database dump | Every 4 hours | 28 Feb 20:00 | Cloud storage | Tested 3 Feb: OK in 2 hours |
| Microsoft 365 | **None** | | | | |

**Other notes**

- The backup server uses the same domain admin accounts as everything else.
- Backups are not immutable. An attacker with the cloud storage password could delete them.
- Retention is 14 days.
