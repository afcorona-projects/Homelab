# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 18, 2026 5:15 AM**.

## Right now

- **24** of 29 containers and VMs running
- **28** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 9d 15h, RAM 70.3 GB of 91.7 GB
- TrueNAS pools: Safety 84%, protected 32%, tank 90%, tank2 63%

Nothing needs a look.

## This week in the lab

This week involved scaling VM 205 ES by doubling its CPU cores and RAM while adding a new 200 GB disk, alongside the deployment of a new Caddy site for chat.example.com and an Unreal Engine development container. Troubleshooting efforts focused on resolving multiple recurring service failures, including incidents with jarvis-discord, forgejo, frigate, komga, scrypted, and a specific unifi-os-server entry that triggered two other services.

**2026-12-18**

- VM 205 ES: CPU 8 → 16 cores
- VM 205 ES: RAM 16 GB → 32 GB
- VM 205 ES: new disk scsi1 (200 GB on vm3)
- New Caddy site: chat.example.com → lan-host-2:8080
- Incident: jarvis-discord failed on discord (exit-code)

**2026-12-16**

- New container: CT 140 unreal-dev at unreal-dev
- Incident: forgejo failed on forgejo (exit-code)
- Incident: frigate failed on frigate (timeout)

**2026-12-14**

- Incident: komga failed on komga (exit-code), and 1 other service

**2026-12-13**

- Incident: 5fa804261e600984555e727efe24933d0e4c987557cc9a54829c992b77f4d3a2-61a61193a2bf4202 failed on unifi-os-server (exit-code), and 1 other service

**2026-12-11**

- Incident: komga failed on komga (exit-code)
- Incident: scrypted failed on scrypted (exit-code)
