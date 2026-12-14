# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 14, 2026 5:15 AM**.

## Right now

- **22** of 28 containers and VMs running
- **23** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 5d 15h, RAM 49.0 GB of 91.7 GB
- TrueNAS pools: Safety 80%, protected 32%, tank 90%, tank2 60%

!!! warning "Needs a look"

    - Uptime Kuma: bazarr is down
    - Uptime Kuma: qbittorrent is down
    - Uptime Kuma: radarr is down
    - Uptime Kuma: sabnzbd is down
    - Uptime Kuma: sonarr is down

## This week in the lab

Over the last week, multiple services including komga, scrypted, unifi-os-server, and the pve-cluster experienced failures or timeouts, with the pve-cluster incident involving five other services. The Proxmox VE kernel was updated from version 7.0.14-31-pve to 7.0.14-32-pve on December 9th. These repeated exit-code errors and the cluster timeout suggest potential instability requiring investigation.

**2026-12-14**

- Incident: komga failed on komga (exit-code), and 1 other service

**2026-12-13**

- Incident: 5fa804261e600984555e727efe24933d0e4c987557cc9a54829c992b77f4d3a2-61a61193a2bf4202 failed on unifi-os-server (exit-code), and 1 other service

**2026-12-11**

- Incident: komga failed on komga (exit-code)
- Incident: scrypted failed on scrypted (exit-code)

**2026-12-09**

- Kernel on pve: Linux 7.0.14-31-pve → Linux 7.0.14-32-pve
- Incident: pve-cluster failed on pve (timeout), and 5 other services
