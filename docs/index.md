# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 20, 2026 5:15 AM**.

## Right now

- **23** of 29 containers and VMs running
- **27** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 11d 15h, RAM 69.6 GB of 91.7 GB
- TrueNAS pools: Safety 86%, protected 32%, tank 90%, tank2 63%

!!! warning "Needs a look"

    - CT 119 frigate is stopped, but it's set to start at boot
    - Uptime Kuma: Frigate is down

## This week in the lab

Multiple services including jarvis-discord, forgejo, frigate, komga, and unifi-os-server experienced failures ranging from exit codes to timeouts over the past week. Significant resource changes occurred on VM 205 ES with CPU cores doubled to 16, RAM increased to 32 GB, and a new 200 GB disk added, alongside the deployment of two new Caddy sites and a container for unreal-dev.

**2026-12-20**

- Incident: jarvis-discord failed on discord (exit-code), and 1 other service

**2026-12-19**

- New Caddy site: nv.example.com → lan-host-2:4533

**2026-12-18**

- VM 205 ES: CPU 8 → 16 cores
- VM 205 ES: RAM 16 GB → 32 GB
- VM 205 ES: new disk scsi1 (200 GB on vm3)
- New Caddy site: chat.example.com → lan-host-3:8080
- Incident: jarvis-discord failed on discord (exit-code)

**2026-12-16**

- New container: CT 140 unreal-dev at unreal-dev
- Incident: forgejo failed on forgejo (exit-code)
- Incident: frigate failed on frigate (timeout)

**2026-12-14**

- Incident: komga failed on komga (exit-code), and 1 other service

**2026-12-13**

- Incident: 5fa804261e600984555e727efe24933d0e4c987557cc9a54829c992b77f4d3a2-61a61193a2bf4202 failed on unifi-os-server (exit-code), and 1 other service
