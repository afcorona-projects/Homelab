# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 01, 2026 5:15 AM**.

## Right now

- **21** of 27 containers and VMs running
- **28** of 29 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 5d 4h, RAM 43.3 GB of 91.7 GB
- TrueNAS pools: Safety 62%, protected 32%, tank 92%, tank2 56%

!!! warning "Needs a look"

    - Uptime Kuma: llama-ai is down

## This week in the lab

The week was marked by persistent failures of the jarvis-snapshot job on the pve host and a timeout on the pve-cluster on pve2, alongside a failed build on the encoder. A new container named dispatcharr was added, while the Proxmox VE host received a major update from version 9.2.32 to 9.3.1 and a kernel update.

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

**2026-11-27**

- Incident: jarvis-snapshot failed on pve (exit-code)

**2026-11-26**

- Kernel on pve: Linux 7.0.14-29-pve → Linux 7.0.14-30-pve
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-4f47cf8f3c0ba540 failed on unifi-os-server (exit-code)

**2026-11-25**

- New container: CT 138 dispatcharr at dispatcharr
- Incident: scrypted failed on scrypted (exit-code)
