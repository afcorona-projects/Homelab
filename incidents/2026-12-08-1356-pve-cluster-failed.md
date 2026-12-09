# pve-cluster failed on pve (timeout), and 5 other services

| What | Details |
|---|---|
| When | Dec 08, 2026 1:56 PM – 2:04 PM |
| Where | CT 119 frigate, CT 120 unifi-os-server |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
1:47:28 PM [pve kernel] audit: type=1400 audit(1796766448.295:531): apparmor="DENIED" operation="change_onexec" class="file" info="label not found" error=-2 namespace="root//lxc-134_<-var-lib-lxc>" profile="unconfined" name="ubuntu_pro_apt_news (×4)
1:53:00 PM [komga systemd-networkd] Failed to increase receive buffer size for general netlink socket, ignoring: Operation not permitted (×2)
1:56:01 PM [pve pvescheduler] jobs: cfs-lock 'file-jobs_cfg' error: no quorum!
1:56:05 PM [pve init.scope] pve-cluster.service: State 'stop-sigterm' timed out. Killing.
1:56:05 PM [pve init.scope] pve-cluster.service: Main process exited, code=killed, status=9/KILL
1:56:05 PM [pve init.scope] pve-cluster.service: Failed with result 'timeout'.
1:56:06 PM [pve pve-firewall] status update error: Connection refused
1:56:06 PM [pve2 init.scope] pve-cluster.service: Failed with result 'timeout'.
1:56:07 PM [pve pve-cluster] [status] notice: RRDC update error /var/lib/rrdcached/db/pve-node-9.0/pve: -1
1:56:07 PM [pve pve-cluster] [status] notice: RRDC update error /var/lib/rrdcached/db/pve-vm-9.0/202: -1 (×28)
1:56:07 PM [pve pve-cluster] [status] notice: RRDC update error /var/lib/rrdcached/db/pve-storage-9.0/pve/vm2: -1 (×3)
1:56:07 PM [pve pve-cluster] [status] notice: RRDC update error /var/lib/rrdcached/db/pve-storage-9.0/pve/pbs: -1
1:56:07 PM [pve pve-cluster] [status] notice: RRDC update error /var/lib/rrdcached/db/pve-storage-9.0/pve/bad1: -1 (×2)
1:56:07 PM [pve pve-cluster] [status] notice: RRDC update error /var/lib/rrdcached/db/pve-storage-9.0/pve/local: -1
1:56:21 PM [pve kernel] Watchdog running with a hardware timeout of 30s. (×2)
1:57:04 PM [pve init.scope] Stopping earlyoom.service - Early OOM Daemon...
1:57:04 PM [pve alloy] ts=2026-12-08T21:57:04.10615612Z level=info msg="node exited without error" controller_id="" node=labelstore
1:57:04 PM [pve alloy] ts=2026-12-08T21:57:04.106933444Z level=info msg="node exited without error" controller_id="" node=lokipipelinev2
1:57:04 PM [pve alloy] ts=2026-12-08T21:57:04.106935534Z level=info msg="node exited without error" controller_id="" node=ui
1:57:04 PM [pve alloy] ts=2026-12-08T21:57:04.106936074Z level=info msg="node exited without error" controller_id="" node=livedebugging
1:57:04 PM [pve alloy] ts=2026-12-08T21:57:04.106934384Z level=info msg="node exited without error" controller_id="" node=otel
1:57:04 PM [pve alloy] ts=2026-12-08T21:57:04.11135163Z level=info msg="node exited without error" controller_id="" node=cluster
1:57:04 PM [pve alloy] ts=2026-12-08T21:57:04.113749859Z level=info msg="node exited without error" controller_id="" node=http
1:57:04 PM [pve alloy] ts=2026-12-08T21:57:04.113775459Z level=info msg="node exited without error" controller_id="" node=remotecfg
1:57:04 PM [pve init.scope] Stopped earlyoom.service - Early OOM Daemon.
… and 51 other kinds of lines (the logs tool or Grafana has them all)
```

## Likely cause

Likely the pve-cluster service failed due to a loss of quorum, which triggered a cascade of timeouts and watchdog events on the pve machine. This cluster failure caused the pve-cluster.service to be killed and subsequent services like earlyoom and alloy to exit, preventing normal operation of the Proxmox environment.

<small>Jarvis's draft from the timeline.</small>

## Impact

Services on CT 119 frigate, CT 120 unifi-os-server: Frigate, UniFi OS.

## What fixed it

_Not written up yet._
