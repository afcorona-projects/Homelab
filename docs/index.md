# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 13, 2026 5:15 AM**.

## Right now

- **22** of 28 containers and VMs running
- **28** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 4d 15h, RAM 52.0 GB of 91.7 GB
- TrueNAS pools: Safety 79%, protected 32%, tank 91%, tank2 61%

Nothing needs a look.

## This week in the lab

Multiple services including komga, scrypted, frigate, and the Proxmox cluster experienced failures with exit codes or timeouts throughout the week. A new VM named VM 205 ES was added to the infrastructure on December 6th, while the Proxmox host kernel was updated to version 7.0.14-32-pve on December 9th.

**2026-12-13**

- Incident: 5fa804261e600984555e727efe24933d0e4c987557cc9a54829c992b77f4d3a2-61a61193a2bf4202 failed on unifi-os-server (exit-code), and 1 other service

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
