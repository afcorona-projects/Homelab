# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 07, 2026 5:15 AM**.

## Right now

- **22** of 28 containers and VMs running
- **28** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 1d 13h, RAM 56.4 GB of 91.7 GB
- TrueNAS pools: Safety 73%, protected 32%, tank 91%, tank2 58%

Nothing needs a look.

## This week in the lab

A new VM named VM 205 ES was added on es, and the Proxmox VE host was updated from version 9.2.32 to 9.3.1 alongside a kernel upgrade. Multiple recurring incidents occurred, specifically with jarvis-snapshot failing repeatedly on the pve host and various unifi and frigate services experiencing timeouts or exit codes.

**2026-12-06**

- New VM: VM 205 ES at es
- Incident: frigate failed on frigate (timeout), and 2 other services
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-2e5a47a102a00323 failed on unifi-os-server (exit-code)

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
