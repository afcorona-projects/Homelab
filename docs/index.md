# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 17, 2026 5:15 AM**.

## Right now

- **23** of 29 containers and VMs running
- **23** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 8d 15h, RAM 33.3 GB of 91.7 GB
- TrueNAS pools: Safety 83%, protected 32%, tank 90%, tank2 63%

!!! warning "Needs a look"

    - Uptime Kuma: bazarr is down
    - Uptime Kuma: qbittorrent is down
    - Uptime Kuma: radarr is down
    - Uptime Kuma: sabnzbd is down
    - Uptime Kuma: sonarr is down

## This week in the lab

A new container for unreal-dev was added to the network on December 16, while several services experienced failures including forgejo, frigate, komga, scrypted, and an unifi-os-server instance over the past week. The most notable issues are the recurring exit-code and timeout errors affecting multiple containers, indicating potential instability or resource contention requiring investigation.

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
