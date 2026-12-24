# Weekly reports

Every Sunday at 5:15 AM Jarvis writes up the lab's week: backups, disks, storage, the library, changes and incidents, and sends the note to your phone.

## This week so far

Since Sun Dec 20, 5:15 AM:

- Backups: no backup ran this week; 21 guests with no backup in 8 days
- Disks: 2 problems this week: TrueNAS warning: homepage: API key has been revoked and must either be renewed or deleted. Revoke reason: Attempt to use over an insecure transport. Once the maintenance is complete, API client configuration must be u; ZFS pool bad2 on pve: /dev/disk/by-id/ata-CT500MX500SSD1_2213E621E335-part1 has errors (write 2)
- Storage: Safety (TrueNAS) 90% (+63.3 GB this week), full in about 1 weeks at this rate; bad1 (Proxmox host) 0%; bad2 (Proxmox host) 53% (−17.3 GB this week), full in about 20 weeks at this rate; protected (TrueNAS) 32%; rpool (Proxmox host) 47%; tank (TrueNAS) 90% (−1.6 GB this week); tank2 (TrueNAS) 65% (+278.4 GB this week), full in about 9 weeks at this rate; vm1 (Proxmox host) 28% (+31.2 GB this week), full in about 24 weeks at this rate; vm2 (Proxmox host) 47% (+91.7 GB this week), full in about 16 weeks at this rate; vm3 (Proxmox host) 7% (+26.2 GB this week)
- Library: 11 new movies (2 in 4K), 171 new episodes of 4 shows, 169 of 834 movies still without Latin American Spanish
- Docker images: 9 of 25 containers with a newer image waiting (hassio_observer, patchmon-database-1, patchmon-guacd-1, patchmon-redis-1, handbrake, …); you updated 5 this week
- Changes: 7 in the lab
- Incidents: 4 (frigate failed on frigate (timeout), and 3 other services; 15457b7c4af10ab497fc86672fa844e9ae86898290269b47197bbc125e310fd5-c16d30772ab5eb5 failed on unifi-os-server (exit-code), and 4 other services; 15457b7c4af10ab497fc86672fa844e9ae86898290269b47197bbc125e310fd5-54afc69f65ad6ae1 failed on unifi-os-server (exit-code), and 3 other services)

## Past weeks

| Week ending | Backups | Disks | Changes | Incidents |
|---|---|---|---|---|
| [Dec 20, 2026](2026-W51.md) | all 7 runs clean; 21 guests with no backup in 8 days | no problems | 6 in the lab | 5 (jarvis-discord failed on discord (exit-code), and 1 other |
| [Dec 13, 2026](2026-W50.md) | all 7 runs clean; 21 guests with no backup in 8 days | no problems | 1 in the lab | 4 (5fa804261e600984555e727efe24933d0e4c987557cc9a54829c992b7 |
| [Dec 6, 2026](2026-W49.md) | all 7 runs clean; 21 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 6 in the lab | 9 (bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae |
| [Nov 29, 2026](2026-W48.md) | all 6 runs clean; 7 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 4 in the lab | 7 (jarvis-snapshot failed on pve (exit-code); hb-dv-build fa |
| [Nov 22, 2026](2026-W47.md) | all 8 runs clean; 7 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 22 in the lab | 5 (logrotate failed on monitoring (exit-code); OOM kill: a p |
| [Nov 15, 2026](2026-W46.md) | all 20 runs clean; 11 guests with no backup in 8 days | 3 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 21 in the lab | 6 (komga failed on komga (exit-code), and 2 other services; |
| [Nov 8, 2026](2026-W45.md) | all 7 runs clean; 11 guests with no backup in 8 days | 2 problems this week: TrueNAS warning: homepage: API key has been revoked and mu | 7 in the lab | 2 (bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae |
