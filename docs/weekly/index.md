# Weekly reports

Every Sunday at 5:15 AM Jarvis writes up the lab's week: backups, disks, storage, the library, changes and incidents, and sends the note to your phone.

## This week so far

Since Sun Dec 6, 5:15 AM:

- Backups: all 3 runs clean; 21 guests with no backup in 8 days
- Disks: no problems
- Storage: Safety (TrueNAS) 75% (+107.3 GB this week), full in about 4 weeks at this rate; bad1 (Proxmox host) 0%; bad2 (Proxmox host) 51% (+5.5 GB this week); protected (TrueNAS) 32%; rpool (Proxmox host) 47% (+5.8 GB this week); tank (TrueNAS) 91% (−165.5 GB this week); tank2 (TrueNAS) 58% (+394.4 GB this week), full in about 16 weeks at this rate; vm1 (Proxmox host) 24% (+75.7 GB this week); vm2 (Proxmox host) 31% (−66.7 GB this week); vm3 (Proxmox host) 4%
- Library: 15 new movies (14 in 4K), 10 new episodes of 6 shows, 152 of 788 movies still without Latin American Spanish
- Docker images: 10 of 25 containers with a newer image waiting (hassio_observer, patchmon-database-1, patchmon-guacd-1, patchmon-redis-1, hassio_supervisor, …); you updated 1 this week
- Changes: 1 in the lab
- Incidents: 1 (pve-cluster failed on pve (timeout), and 5 other services)

## Past weeks

| Week ending | Backups | Disks | Changes | Incidents |
|---|---|---|---|---|
| [Dec 6, 2026](2026-W49.md) | all 7 runs clean; 21 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 6 in the lab | 9 (bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae |
| [Nov 29, 2026](2026-W48.md) | all 6 runs clean; 7 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 4 in the lab | 7 (jarvis-snapshot failed on pve (exit-code); hb-dv-build fa |
| [Nov 22, 2026](2026-W47.md) | all 8 runs clean; 7 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 22 in the lab | 5 (logrotate failed on monitoring (exit-code); OOM kill: a p |
| [Nov 15, 2026](2026-W46.md) | all 20 runs clean; 11 guests with no backup in 8 days | 3 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 21 in the lab | 6 (komga failed on komga (exit-code), and 2 other services; |
| [Nov 8, 2026](2026-W45.md) | all 7 runs clean; 11 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 7 in the lab | 2 (bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae |
