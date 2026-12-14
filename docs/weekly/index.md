# Weekly reports

Every Sunday at 5:15 AM Jarvis writes up the lab's week: backups, disks, storage, the library, changes and incidents, and sends the note to your phone.

## This week so far

Since Sun Dec 13, 5:15 AM:

- Backups: the one run was clean; 21 guests with no backup in 8 days
- Disks: no problems
- Storage: Safety (TrueNAS) 80% (+60.3 GB this week), full in about 3 weeks at this rate; bad1 (Proxmox host) 0%; bad2 (Proxmox host) 59% (+39.1 GB this week), full in about 8 weeks at this rate; protected (TrueNAS) 32%; rpool (Proxmox host) 47% (+1.2 GB this week); tank (TrueNAS) 90% (−74.4 GB this week); tank2 (TrueNAS) 60% (+437 GB this week), full in about 14 weeks at this rate; vm1 (Proxmox host) 25% (+2.4 GB this week); vm2 (Proxmox host) 36% (+47.2 GB this week); vm3 (Proxmox host) 4% (+1.4 GB this week)
- Library: 3 new movies (1 in 4K), 2 new episodes of 2 shows, 168 of 820 movies still without Latin American Spanish
- Docker images: 13 of 26 containers with a newer image waiting (hassio_observer, patchmon-database-1, patchmon-guacd-1, patchmon-redis-1, gluetun, …)
- Changes: none
- Incidents: 1 (komga failed on komga (exit-code), and 1 other service)

## Past weeks

| Week ending | Backups | Disks | Changes | Incidents |
|---|---|---|---|---|
| [Dec 13, 2026](2026-W50.md) | all 7 runs clean; 21 guests with no backup in 8 days | no problems | 1 in the lab | 4 (5fa804261e600984555e727efe24933d0e4c987557cc9a54829c992b7 |
| [Dec 6, 2026](2026-W49.md) | all 7 runs clean; 21 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 6 in the lab | 9 (bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae |
| [Nov 29, 2026](2026-W48.md) | all 6 runs clean; 7 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 4 in the lab | 7 (jarvis-snapshot failed on pve (exit-code); hb-dv-build fa |
| [Nov 22, 2026](2026-W47.md) | all 8 runs clean; 7 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 22 in the lab | 5 (logrotate failed on monitoring (exit-code); OOM kill: a p |
| [Nov 15, 2026](2026-W46.md) | all 20 runs clean; 11 guests with no backup in 8 days | 3 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 21 in the lab | 6 (komga failed on komga (exit-code), and 2 other services; |
| [Nov 8, 2026](2026-W45.md) | all 7 runs clean; 11 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 7 in the lab | 2 (bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae |
