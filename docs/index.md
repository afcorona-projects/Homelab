# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 31, 2026 5:15 AM**.

## Right now

- **23** of 29 containers and VMs running
- **23** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 6d 9h, RAM 66.5 GB of 91.7 GB
- TrueNAS pools: Safety 96%, protected 32%, tank 90%, tank2 67%

!!! warning "Needs a look"

    - Uptime Kuma: bazarr is down
    - Uptime Kuma: qbittorrent is down
    - Uptime Kuma: radarr is down
    - Uptime Kuma: sabnzbd is down
    - Uptime Kuma: sonarr is down

## This week in the lab

On December 25, 2026, the Plex container rootfs disk size on vm1 was increased from 32 GB to 48 GB. An incident occurred involving an unifi-os-server container failure with an exit code.

**2026-12-25**

- CT 108 plex: disk rootfs 32 GB on vm1 → 48 GB on vm1
- Incident: 15457b7c4af10ab497fc86672fa844e9ae86898290269b47197bbc125e310fd5-1448db97f41dccbc failed on unifi-os-server (exit-code)
