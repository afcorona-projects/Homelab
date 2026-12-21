# Proxmox host

## pve

| Setting | Now |
|---|---|
| Proxmox VE | 9.3.1 |
| Kernel | Linux 7.0.14-32-pve |
| CPU | AMD Ryzen 9 9950X 16-Core Processor, 32 threads, 7% in use |
| RAM | 70.2 GB used of 91.7 GB |
| Uptime | 12d 15h |

### ZFS pools

| Pool | Size | Used | Health |
|---|---|---|---|
| bad1 | 464 GB | 0% | ONLINE |
| bad2 | 464 GB | 57% | ONLINE |
| rpool | 460 GB | 47% | ONLINE |
| vm1 | 928 GB | 29% | ONLINE |
| vm2 | 928 GB | 37% | ONLINE |
| vm3 | 928 GB | 7% | ONLINE |

## Proxmox storage

| Storage | Type | Holds | Size | Used |
|---|---|---|---|---|
| bad1 | zfspool | rootdir, images | 449.6 GB | 0% |
| bad2 | zfspool | rootdir, images | 449.6 GB | 58% |
| local | dir | iso, vztmpl, images | 424.6 GB | 46% |
| pbs | pbs | backup | 899.1 GB | 87% |
| vm1 | zfspool | images, rootdir | 899.4 GB | 44% |
| vm2 | zfspool | images, rootdir | 899.3 GB | 54% |
| vm3 | zfspool | rootdir, images | 899.3 GB | 49% |

## Backup jobs

| Job | When | To | Covers | Notes |
|---|---|---|---|---|
| backup-3b30127f-7238 | 2:00 | pbs | 101,108,109,112,115,116,119,120,124,125,126,128,130,131,132,135,136,138,200,201,202 |  |
