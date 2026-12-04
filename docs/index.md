# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 04, 2026 5:15 AM**.

## Right now

- **22** of 27 containers and VMs running
- **28** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 8d 4h, RAM 50.2 GB of 91.7 GB
- TrueNAS pools: Safety 66%, protected 32%, tank 92%, tank2 56%

Nothing needs a look.

## This week in the lab

A new Caddy site was added for recipes.example.com and a backup job schedule was adjusted, while the Uptime Kuma monitor for llama-ai was removed. The week was dominated by recurring failures of the jarvis-snapshot job on pve and an initial timeout on the pve-cluster, with a Proxmox VE update applied on November 30th.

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

**2026-11-27**

- Incident: jarvis-snapshot failed on pve (exit-code)
