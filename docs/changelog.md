# Changelog

What changed in the lab, newest first, found by comparing each night's snapshot with the one before.

## 2027-01-01

- Incident: wtmpdb-update-boot failed on arr (exit-code)

## 2026-12-25

- CT 108 plex: disk rootfs 32 GB on vm1 → 48 GB on vm1
- Incident: 15457b7c4af10ab497fc86672fa844e9ae86898290269b47197bbc125e310fd5-1448db97f41dccbc failed on unifi-os-server (exit-code)

## 2026-12-23

- CT 108 plex: CPU 2 → 8 cores
- CT 108 plex: passed-through devices now none
- CT 109 jellyfin: passed-through devices now none
- CT 130 openwebui: passed-through devices now none
- VM 205 ES: passed-through devices now mapping=gpu2060
- Incident: 15457b7c4af10ab497fc86672fa844e9ae86898290269b47197bbc125e310fd5-c16d30772ab5eb5 failed on unifi-os-server (exit-code), and 4 other services
- Incident: frigate failed on frigate (timeout), and 3 other services

## 2026-12-22

- CT 140 unreal-dev: RAM 4 GB → 8 GB
- Kernel on pve: Linux 7.0.14-32-pve → Linux 7.0.14-35-pve
- Incident: 15457b7c4af10ab497fc86672fa844e9ae86898290269b47197bbc125e310fd5-54afc69f65ad6ae1 failed on unifi-os-server (exit-code)
- Incident: 15457b7c4af10ab497fc86672fa844e9ae86898290269b47197bbc125e310fd5-54afc69f65ad6ae1 failed on unifi-os-server (exit-code), and 3 other services

## 2026-12-20

- Incident: jarvis-discord failed on discord (exit-code), and 1 other service

## 2026-12-19

- New Caddy site: nv.example.com → lan-host-4:4533

## 2026-12-18

- VM 205 ES: CPU 8 → 16 cores
- VM 205 ES: RAM 16 GB → 32 GB
- VM 205 ES: new disk scsi1 (200 GB on vm3)
- New Caddy site: chat.example.com → lan-host-3:8080
- Incident: jarvis-discord failed on discord (exit-code)

## 2026-12-16

- New container: CT 140 unreal-dev at unreal-dev
- Incident: forgejo failed on forgejo (exit-code)
- Incident: frigate failed on frigate (timeout)

## 2026-12-14

- Incident: komga failed on komga (exit-code), and 1 other service

## 2026-12-13

- Incident: 5fa804261e600984555e727efe24933d0e4c987557cc9a54829c992b77f4d3a2-61a61193a2bf4202 failed on unifi-os-server (exit-code), and 1 other service

## 2026-12-11

- Incident: komga failed on komga (exit-code)
- Incident: scrypted failed on scrypted (exit-code)

## 2026-12-09

- Kernel on pve: Linux 7.0.14-31-pve → Linux 7.0.14-32-pve
- Incident: pve-cluster failed on pve (timeout), and 5 other services

## 2026-12-06

- New VM: VM 205 ES at lan-host-12
- Incident: frigate failed on frigate (timeout), and 2 other services
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-2e5a47a102a00323 failed on unifi-os-server (exit-code)

## 2026-12-05

- Kernel on pve: Linux 7.0.14-30-pve → Linux 7.0.14-31-pve
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-17b1cce9deea6bab failed on unifi-os-server (exit-code)

## 2026-12-04

- New Caddy site: recipes.example.com → lan-host-6:9000
- Backup job backup-3b30127f-7238 changed (now 2:00 to pbs)
- Incident: jarvis-snapshot failed on pve (exit-code)

## 2026-12-03

- Incident: jarvis-snapshot failed on pve (exit-code)

## 2026-12-02

- Uptime Kuma monitor removed: llama-ai
- Incident: jarvis-snapshot failed on pve (exit-code)

## 2026-12-01

- Incident: jarvis-snapshot failed on pve (exit-code)

## 2026-11-30

- Proxmox VE on pve updated: 9.2.32 → 9.3.1
- Incident: jarvis-snapshot failed on pve (exit-code)
- Incident: pve-cluster failed on pve2 (timeout)

## 2026-11-29

- Incident: jarvis-snapshot failed on pve (exit-code)

## 2026-11-28

- Incident: jarvis-snapshot failed on pve (exit-code)
- Incident: hb-dv-build failed on encoder (exit-code)

## 2026-11-27

- Incident: jarvis-snapshot failed on pve (exit-code)

## 2026-11-26

- Kernel on pve: Linux 7.0.14-29-pve → Linux 7.0.14-30-pve
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-4f47cf8f3c0ba540 failed on unifi-os-server (exit-code)

## 2026-11-25

- New container: CT 138 dispatcharr at dispatcharr
- Incident: scrypted failed on scrypted (exit-code)

## 2026-11-23

- Removed: CT 127 AI
- New Caddy site: rom.example.com → romm
- Incident: OOM kill: llama-server in CT 137

## 2026-11-22

- CT 127 AI: start at boot off
- Incident: OOM kill: a process on ai
- Incident: logrotate failed on monitoring (exit-code)

## 2026-11-21

- Proxmox VE on pve updated: 9.2.27 → 9.2.32
- Incident: pve-cluster failed on pve2 (timeout)

## 2026-11-20

- Removed: CT 102 homarr
- Removed: CT 104 patchmon
- Removed: CT 105 kometa
- Removed: CT 106 jelly-seerr
- Removed: CT 107 plex-seerr
- Removed: CT 110 tautulli
- Removed: CT 111 navidrome
- Removed: CT 113 audiobookshelf
- Removed: CT 114 komga
- Removed: CT 117 speedtest-tracker
- Removed: CT 118 qui
- Removed: CT 121 Monitoring
- Removed: CT 122 agregarr
- Removed: CT 123 sparkyfitness
- Removed: CT 129 ntfy
- Removed: CT 133 uptimekuma
- Backup job backup-3b30127f-7238 changed (now 2:00 to pbs)

## 2026-11-19

- CT 115 Amp-UI: start at boot on

## 2026-11-18

- Kernel on pve: Linux 7.0.14-28-pve → Linux 7.0.14-29-pve
- Incident: OOM kill: a process on pve2
- Incident: jarvis-docs-caddy failed on pve (exit-code), and 1 other service

## 2026-11-17

- VM 204 Amp-T1: CPU 4 → 12 cores

## 2026-11-15

- CT 102 homarr: start at boot off
- CT 104 patchmon: start at boot off
- CT 105 kometa: start at boot off
- CT 106 jelly-seerr: start at boot off
- CT 107 plex-seerr: start at boot off
- CT 110 tautulli: start at boot off
- CT 111 navidrome: start at boot off
- CT 113 audiobookshelf: start at boot off
- CT 114 komga: start at boot off
- CT 117 speedtest-tracker: start at boot off
- CT 118 qui: start at boot off
- CT 121 Monitoring: start at boot off
- CT 122 agregarr: start at boot off
- CT 123 sparkyfitness: start at boot off
- CT 129 ntfy: start at boot off
- CT 133 uptimekuma: start at boot off
- VM 204 Amp-T1: start at boot on
- Proxmox VE on pve updated: 9.2.26 → 9.2.27
- TrueNAS updated: 25.10.7 → 25.10.8
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-6abb8eefb4dde0f8 failed on unifi-os-server (exit-code)
- Incident: komga failed on komga (exit-code), and 2 other services

## 2026-11-14

- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-52594ed44ecba93f failed on unifi-os-server (exit-code)

## 2026-11-13

- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-13c9ad3618030068 failed on unifi-os-server (exit-code)

## 2026-11-12

- Incident: OOM kill: frigate.embeddi in CT 119

## 2026-11-11

- Incident: llm failed on ai (exit-code)

## 2026-11-10

- New Caddy site: abs.example.com → lan-host-2:13378

## 2026-11-09

- Uptime Kuma monitor removed: homepage

## 2026-11-08

- Kernel on pve: Linux 7.0.14-26-pve → Linux 7.0.14-28-pve
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-36f4230e97b751c5 failed on unifi-os-server (exit-code)

## 2026-11-07

- CT 116 romm: disk rootfs 30 GB on vm1 → 50 GB on vm1
- Proxmox VE on pve updated: 9.2.25 → 9.2.26

## 2026-11-06

- New container: CT 136 debian at debian
- New Uptime Kuma monitor: Jarvis bot Discord → http://debian:8099/health

## 2026-11-04

- Proxmox VE on pve updated: 9.2.24 → 9.2.25

## 2026-11-02

- New Caddy site: docs.example.com → forgejo:80
- Incident: OOM kill: a process on ai
- Incident: OOM kill: a process on ai
- Incident: OOM kill: a process on ai
- Incident: OOM kill: a process on ai
- Incident: caddy failed on caddy (exit-code)
- Incident: jarvis-docs-caddy failed on pve (exit-code), and 1 other service

## 2026-11-01

- Incident: frigate failed on frigate (timeout)
- Incident: pve-cluster failed on pve (timeout), and 1 other service
- Incident: OOM kill: systemd in CT 119
- Incident: OOM kill: frigate.capture in CT 119
- Incident: OOM kill: frigate.capture in CT 119
- Incident: OOM kill: frigate.capture in CT 119
- Incident: OOM kill: frigate.capture in CT 119
- Incident: bd6890ba914464281443b114c638d97ba040751c5d0b168cdcdec79ae36da3bf-79afdded6fc56c6c failed on unifi-os-server (exit-code)

## 2026-10-31

- Jarvis started documenting the lab: 42 containers and VMs.
