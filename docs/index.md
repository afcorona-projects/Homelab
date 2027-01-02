# Homelab Docs

!!! note "The public copy"

    These pages document a home lab and are written every night by Jarvis, a self-hosted assistant that reads Proxmox, TrueNAS, Uptime Kuma, Caddy and Loki. This copy is published from the private one: LAN addresses are swapped for machine names, the home domain is example.com, and private notes stay at home.

Jarvis keeps these pages up to date from the lab itself. Last run: **Jan 02, 2027 5:15 AM**.

## Right now

- **23** of 29 containers and VMs running
- **28** of 28 Uptime Kuma monitors up
- Proxmox host **pve**: Proxmox VE 9.3.1, up 8d 9h, RAM 65.6 GB of 91.7 GB
- TrueNAS pools: Safety 98%, protected 32%, tank 90%, tank2 67%

Nothing needs a look.

## This week in the lab

On 2027-01-01, the wtmpdb-update-boot process failed on the arr machine with an exit code. This incident indicates a potential trouble area requiring investigation into the boot logging mechanism.

**2027-01-01**

- Incident: wtmpdb-update-boot failed on arr (exit-code)
