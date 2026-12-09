# Proxmox host

## pve

| Setting | Now |
|---|---|
| Proxmox VE | 9.3.1 |
| Kernel | Linux 7.0.14-32-pve |
| CPU | AMD Ryzen 9 9950X 16-Core Processor, 32 threads, 1% in use |
| RAM | 35.4 GB used of 91.7 GB |
| Uptime | 15h 13m |

### ZFS pools

| Pool | Size | Used | Health |
|---|---|---|---|
| bad1 | 464 GB | 0% | ONLINE |
| bad2 | 464 GB | 51% | ONLINE |
| rpool | 460 GB | 47% | ONLINE |
| vm1 | 928 GB | 24% | ONLINE |
| vm2 | 928 GB | 31% | ONLINE |
| vm3 | 928 GB | 4% | ONLINE |

## Proxmox storage

| Storage | Type | Holds | Size | Used |
|---|---|---|---|---|
| bad1 | zfspool | rootdir, images | 449.6 GB | 0% |
| bad2 | zfspool | rootdir, images | 449.6 GB | 52% |
| local | dir | vztmpl, images, iso | 426.1 GB | 46% |
| pbs | pbs | backup | 899.1 GB | 75% |
| vm1 | zfspool | rootdir, images | 899.4 GB | 43% |
| vm2 | zfspool | rootdir, images | 899.3 GB | 48% |
| vm3 | zfspool | rootdir, images | 899.3 GB | 27% |

## Backup jobs

| Job | When | To | Covers | Notes |
|---|---|---|---|---|
| backup-3b30127f-7238 | 2:00 | pbs | 101,108,109,112,115,116,119,120,124,125,126,128,130,131,132,135,136,138,200,201,202 |  |
