# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 26, 2026 5:15 AM**.

## Right now

- **23** of 29 containers and VMs running
- **28** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 1d 9h, RAM 62.8 GB of 91.7 GB
- TrueNAS pools: Safety 92%, protected 32%, tank 90%, tank2 65%

Nothing needs a look.

## This week in the lab

This week saw significant resource adjustments, including expanding the CT 108 Plex root disk to 48 GB, increasing its CPU cores to eight, and raising RAM for the Unreal dev container, while also updating the host kernel. Multiple services experienced instability with repeated failures on the unifi-os-server and Frigate, and a new Caddy site was added to the infrastructure.

**2026-12-25**

- CT 108 plex: disk rootfs 32 GB on vm1 → 48 GB on vm1
- Incident: 15457b7c4af10ab497fc86672fa844e9ae86898290269b47197bbc125e310fd5-1448db97f41dccbc failed on unifi-os-server (exit-code)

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
