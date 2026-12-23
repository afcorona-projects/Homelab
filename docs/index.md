# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 23, 2026 5:15 AM**.

## Right now

- **21** of 29 containers and VMs running
- **27** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 8h 18m, RAM 61.5 GB of 91.7 GB
- TrueNAS pools: Safety 89%, protected 32%, tank 90%, tank2 64%

!!! warning "Needs a look"

    - CT 124 ersatztv is stopped, but it's set to start at boot
    - CT 138 dispatcharr is stopped, but it's set to start at boot
    - Uptime Kuma: ErsatzTV is down

## This week in the lab

Recent changes include adding container CT 140 unreal-dev, upgrading VM 205 ES with 16 cores, 32 GB RAM, and a new 200 GB disk, and increasing CPU cores for CT 108 plex. Multiple services experienced failures involving exit codes or timeouts, particularly affecting unifi-os-server, frigate, and discord.

**2026-12-23**

- CT 108 plex: CPU 2 → 8 cores
- CT 108 plex: passed-through devices now none
- CT 109 jellyfin: passed-through devices now none
- CT 130 openwebui: passed-through devices now none
- VM 205 ES: passed-through devices now mapping=gpu2060
- Incident: 15457b7c4af10ab497fc86672fa844e9ae86898290269b47197bbc125e310fd5-c16d30772ab5eb5 failed on unifi-os-server (exit-code), and 4 other services
- Incident: frigate failed on frigate (timeout), and 3 other services

**2026-12-22**

- CT 140 unreal-dev: RAM 4 GB → 8 GB
- Kernel on pve: Linux 7.0.14-32-pve → Linux 7.0.14-35-pve
- Incident: 15457b7c4af10ab497fc86672fa844e9ae86898290269b47197bbc125e310fd5-54afc69f65ad6ae1 failed on unifi-os-server (exit-code)
- Incident: 15457b7c4af10ab497fc86672fa844e9ae86898290269b47197bbc125e310fd5-54afc69f65ad6ae1 failed on unifi-os-server (exit-code), and 3 other services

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
