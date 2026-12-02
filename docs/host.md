# Proxmox host

## pve

| Setting | Now |
|---|---|
| Proxmox VE | 9.3.1 |
| Kernel | Linux 7.0.14-30-pve |
| CPU | AMD Ryzen 9 9950X 16-Core Processor, 32 threads, 54% in use |
| RAM | 60.3 GB used of 91.7 GB |
| Uptime | 6d 4h |

### ZFS pools

| Pool | Size | Used | Health |
|---|---|---|---|
| bad1 | 464 GB | 0% | ONLINE |
| bad2 | 464 GB | 50% | ONLINE |
| rpool | 460 GB | 45% | ONLINE |
| vm1 | 928 GB | 16% | ONLINE |
| vm2 | 928 GB | 38% | ONLINE |
| vm3 | 928 GB | 4% | ONLINE |

## Proxmox storage

| Storage | Type | Holds | Size | Used |
|---|---|---|---|---|
| bad1 | zfspool | images, rootdir | 449.6 GB | 0% |
| bad2 | zfspool | images, rootdir | 449.6 GB | 51% |
| local | dir | iso, vztmpl, images | 427.2 GB | 45% |
| pbs | pbs | backup | 899.1 GB | 63% |
| vm1 | zfspool | images, rootdir | 899.4 GB | 21% |
| vm2 | zfspool | images, rootdir | 899.3 GB | 55% |
| vm3 | zfspool | images, rootdir | 899.3 GB | 27% |

## Backup jobs

| Job | When | To | Covers | Notes |
|---|---|---|---|---|
| backup-3b30127f-7238 | 2:00 | pbs | 101,108,109,112,200,201,202 |  |
