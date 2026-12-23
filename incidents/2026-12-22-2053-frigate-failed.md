# frigate failed on frigate (timeout), and 3 other services

| What | Details |
|---|---|
| When | Dec 22, 2026 8:53 PM – 8:58 PM |
| Where | CT 119 frigate, CT 120 unifi-os-server |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
8:51:29 PM [pve init.scope] Stopping earlyoom.service - Early OOM Daemon...
8:51:29 PM [pve alloy] ts=2026-12-23T04:51:29.17828752Z level=info msg="node exited without error" controller_id="" node=otel
8:51:29 PM [pve alloy] ts=2026-12-23T04:51:29.17829684Z level=info msg="node exited without error" controller_id="" node=livedebugging
8:51:29 PM [pve alloy] ts=2026-12-23T04:51:29.17829348Z level=info msg="node exited without error" controller_id="" node=lokipipelinev2
8:51:29 PM [pve alloy] ts=2026-12-23T04:51:29.176894775Z level=info msg="node exited without error" controller_id="" node=labelstore
8:51:29 PM [pve alloy] ts=2026-12-23T04:51:29.17829003Z level=info msg="node exited without error" controller_id="" node=ui
8:51:29 PM [pve alloy] ts=2026-12-23T04:51:29.188227885Z level=info msg="node exited without error" controller_id="" node=cluster
8:51:29 PM [pve alloy] ts=2026-12-23T04:51:29.192326909Z level=info msg="node exited without error" controller_id="" node=http
8:51:29 PM [pve alloy] ts=2026-12-23T04:51:29.192340479Z level=info msg="node exited without error" controller_id="" node=remotecfg
8:51:29 PM [pve init.scope] Stopped earlyoom.service - Early OOM Daemon.
8:51:29 PM [pve alloy] ts=2026-12-23T04:51:29.276900256Z level=info msg="node exited without error" controller_id="" node=loki.source.journal.host
8:51:29 PM [pve alloy] ts=2026-12-23T04:51:29.277875109Z level=info msg="node exited without error" controller_id="" node=loki.write.default
8:51:29 PM [pve alloy] ts=2026-12-23T04:51:29.277909789Z level=info msg="node exited without error" controller_id="" node=loki.relabel.journal
8:51:31 PM [pve pve-guests] Stopping VM 204 (timeout = 180 seconds) (×3)
8:51:31 PM [pve pve-guests] Stopping CT 140 (timeout = 180 seconds) (×19)
8:51:34 PM [unifi-os-server alloy] ts=2026-12-23T04:51:34.444362958Z level=info msg="node exited without error" controller_id="" node=lokipipelinev2
8:51:34 PM [unifi-os-server alloy] ts=2026-12-23T04:51:34.444362928Z level=info msg="node exited without error" controller_id="" node=otel
8:51:34 PM [unifi-os-server alloy] ts=2026-12-23T04:51:34.444516118Z level=info msg="node exited without error" controller_id="" node=labelstore
8:51:34 PM [unifi-os-server alloy] ts=2026-12-23T04:51:34.444532028Z level=info msg="node exited without error" controller_id="" node=ui
8:51:34 PM [unifi-os-server alloy] ts=2026-12-23T04:51:34.444541358Z level=info msg="node exited without error" controller_id="" node=livedebugging
8:51:34 PM [unifi-os-server uosserver] INFO Stopping container: uosserver (timeout: 120s)
8:51:34 PM [unifi-os-server alloy] ts=2026-12-23T04:51:34.459913092Z level=info msg="node exited without error" controller_id="" node=cluster
8:51:34 PM [unifi-os-server alloy] ts=2026-12-23T04:51:34.461388177Z level=info msg="node exited without error" controller_id="" node=remotecfg
8:51:34 PM [unifi-os-server alloy] ts=2026-12-23T04:51:34.461319447Z level=info msg="node exited without error" controller_id="" node=http
8:51:34 PM [unifi-os-server alloy] ts=2026-12-23T04:51:34.499388541Z level=info msg="node exited without error" controller_id="" node=loki.source.journal.system
… and 49 other kinds of lines (the logs tool or Grafana has them all)
```

## Likely cause

Likely the system ran out of memory and triggered the earlyoom.service to stop, which caused the host to shut down the running containers and VMs including CT 140 and VM 204. The subsequent clean exit messages from the alloy nodes on unifi-os-server and pve indicate that the shutdown sequence completed successfully after the resource pressure forced the stop.

<small>Jarvis's draft from the timeline.</small>

## Impact

Services on CT 119 frigate, CT 120 unifi-os-server: Frigate, UniFi OS.

## What fixed it

_Not written up yet._
