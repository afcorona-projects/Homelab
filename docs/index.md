# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Dec 02, 2026 5:15 AM**.

## Right now

- **22** of 27 containers and VMs running
- **28** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 6d 4h, RAM 60.3 GB of 91.7 GB
- TrueNAS pools: Safety 63%, protected 32%, tank 92%, tank2 56%

Nothing needs a look.

## This week in the lab

Proxmox VE was updated from version 9.2.32 to 9.3.1 and the kernel was upgraded on the host. The most significant issue is a recurring failure of the jarvis-snapshot job on pve over multiple days, alongside other failed tasks on unifi-os-server and the encoder.

**2026-12-02**

- Uptime Kuma monitor removed: llama-ai
- Incident: jarvis-snapshot failed on pve (exit-code)

**2026-12-01**

- Incident: jarvis-snapshot failed on pve (exit-code)

**2026-11-30**

- Proxmox VE on pve updated: 9.2.32 → 9.3.1
- Incident: jarvis-snapshot failed on pve (exit-code)
- Incident: pve-cluster failed on pve2 (timeout)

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
