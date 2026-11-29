# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Nov 29, 2026 5:15 AM**.

## Right now

- **21** of 27 containers and VMs running
- **28** of 29 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.2.32, up 3d 4h, RAM 31.8 GB of 91.7 GB
- TrueNAS pools: Safety 61%, protected 32%, tank 93%, tank2 53%

!!! warning "Needs a look"

    - Uptime Kuma: llama-ai is down

## This week in the lab

The last week saw the removal of container CT 127 AI and the addition of a new dispatcharr container, alongside updates to the Proxmox kernel and a new Caddy site. Significant stability issues arose from multiple failed incidents on Jarvis, the encoder, and Scrypted, compounded by two OOM kills affecting the llama-server and another process on the AI container.

**2026-11-29**

- Incident: jarvis-snapshot failed on pve (exit-code)

**2026-11-28**

- Incident: jarvis-snapshot failed on pve (exit-code)
- Incident: hb-dv-build failed on encoder (exit-code)

**2026-11-27**

- Incident: jarvis-snapshot failed on pve (exit-code)

**2026-11-26**

- Kernel on pve: Linux 7.0.14-29-pve → Linux 7.0.14-30-pve
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-4f47cf8f3c0ba540 failed on unifi-os-server (exit-code)

**2026-11-25**

- New container: CT 138 dispatcharr at dispatcharr
- Incident: scrypted failed on scrypted (exit-code)

**2026-11-23**

- Removed: CT 127 AI
- New Caddy site: rom.example.com → romm
- Incident: OOM kill: llama-server in CT 137

**2026-11-22**

- CT 127 AI: start at boot off
- Incident: OOM kill: a process on ai
- Incident: logrotate failed on monitoring (exit-code)
