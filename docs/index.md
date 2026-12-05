# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 05, 2026 5:15 AM**.

## Right now

- **21** of 27 containers and VMs running
- **23** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 2h 3m, RAM 29.6 GB of 91.7 GB
- TrueNAS pools: Safety 72%, protected 32%, tank 92%, tank2 56%

!!! warning "Needs a look"

    - Uptime Kuma: bazarr is down
    - Uptime Kuma: qbittorrent is down
    - Uptime Kuma: radarr is down
    - Uptime Kuma: sabnzbd is down
    - Uptime Kuma: sonarr is down

## This week in the lab

The Proxmox VE node received a major update from version 9.2.32 to 9.3.1, and a new Caddy site was configured to route traffic from recipes.example.com to a specific internal IP. A backup schedule adjustment was made for job backup-3b30127f-7238, while a Uptime Kuma monitor was removed for llama-ai. Multiple jarvis-snapshot incidents failed on pve with an exit code over the last several days, and a separate timeout error occurred on pve2 regarding the pve-cluster job. Additionally, a unifi-os-server deployment failed on the specified container, and an hb-dv-build task failed on the encoder node.

**2026-12-05**

- Kernel on pve: Linux 7.0.14-30-pve → Linux 7.0.14-31-pve
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-17b1cce9deea6bab failed on unifi-os-server (exit-code)

**2026-12-04**

- New Caddy site: recipes.example.com → lan-host-2:9000
- Backup job backup-3b30127f-7238 changed (now 2:00 to pbs)
- Incident: jarvis-snapshot failed on pve (exit-code)

**2026-12-03**

- Incident: jarvis-snapshot failed on pve (exit-code)

**2026-12-02**

- Uptime Kuma monitor removed: llama-ai
- Incident: jarvis-snapshot failed on pve (exit-code)

**2026-12-01**

- Incident: jarvis-snapshot failed on pve (exit-code)

**2026-11-30**

- Proxmox VE on pve updated: 9.2.32 → 9.3.1
- Incident: jarvis-snapshot failed on pve (exit-code)
- Incident: pve-cluster failed on pve2 (timeout)

**2026-11-29**

- Incident: jarvis-snapshot failed on pve (exit-code)

**2026-11-28**

- Incident: jarvis-snapshot failed on pve (exit-code)
- Incident: hb-dv-build failed on encoder (exit-code)
