# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 11, 2026 5:15 AM**.

## Right now

- **22** of 28 containers and VMs running
- **28** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 2d 15h, RAM 50.0 GB of 91.7 GB
- TrueNAS pools: Safety 77%, protected 32%, tank 91%, tank2 59%

Nothing needs a look.

## This week in the lab

The Proxmox host experienced kernel updates and a cluster timeout incident affecting multiple services on December 9th. Several other VMs and services, including Komga, Scrypted, and Frigate, reported failures with exit codes or timeouts throughout the week. A new VM named ES was added on December 6th, and a new Caddy site for recipes was configured on December 4th.

**2026-12-11**

- Incident: komga failed on komga (exit-code)
- Incident: scrypted failed on scrypted (exit-code)

**2026-12-09**

- Kernel on pve: Linux 7.0.14-31-pve → Linux 7.0.14-32-pve
- Incident: pve-cluster failed on pve (timeout), and 5 other services

**2026-12-06**

- New VM: VM 205 ES at lan-host-2
- Incident: frigate failed on frigate (timeout), and 2 other services
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-2e5a47a102a00323 failed on unifi-os-server (exit-code)

**2026-12-05**

- Kernel on pve: Linux 7.0.14-30-pve → Linux 7.0.14-31-pve
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-17b1cce9deea6bab failed on unifi-os-server (exit-code)

**2026-12-04**

- New Caddy site: recipes.example.com → lan-host-3:9000
- Backup job backup-3b30127f-7238 changed (now 2:00 to pbs)
- Incident: jarvis-snapshot failed on pve (exit-code)
