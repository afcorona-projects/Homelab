# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 22, 2026 5:15 AM**.

## Right now

- **23** of 29 containers and VMs running
- **28** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 10h 26m, RAM 64.2 GB of 91.7 GB
- TrueNAS pools: Safety 88%, protected 32%, tank 90%, tank2 64%

Nothing needs a look.

## This week in the lab

Over the last week, significant resources were added to the homelab, including a new container CT 140 unreal-dev, the expansion of VM 205 ES with double the CPU cores, doubled RAM, and a new 200 GB disk, alongside two new Caddy sites. Several services experienced stability issues, with incidents reported on unifi-os-server, jarvis-discord, forgejo, and frigate, while the Proxmox host kernel was updated. No machines were removed during this period, but the frequency of service failures warrants attention.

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
