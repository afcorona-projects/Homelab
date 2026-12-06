# frigate failed on frigate (timeout), and 2 other services

| What | Details |
|---|---|
| When | Dec 05, 2026 3:33 PM – 3:47 PM |
| Where | CT 119 frigate, CT 120 unifi-os-server |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
3:31:10 PM [pve init.scope] Stopping earlyoom.service - Early OOM Daemon...
3:31:10 PM [pve alloy] ts=2026-12-05T23:31:10.861985263Z level=info msg="node exited without error" controller_id="" node=labelstore
3:31:10 PM [pve alloy] ts=2026-12-05T23:31:10.863049997Z level=info msg="node exited without error" controller_id="" node=lokipipelinev2
3:31:10 PM [pve alloy] ts=2026-12-05T23:31:10.863054807Z level=info msg="node exited without error" controller_id="" node=ui
3:31:10 PM [pve alloy] ts=2026-12-05T23:31:10.863048957Z level=info msg="node exited without error" controller_id="" node=otel
3:31:10 PM [pve alloy] ts=2026-12-05T23:31:10.867998974Z level=info msg="node exited without error" controller_id="" node=cluster
3:31:10 PM [pve alloy] ts=2026-12-05T23:31:10.870282462Z level=info msg="node exited without error" controller_id="" node=http
3:31:10 PM [pve alloy] ts=2026-12-05T23:31:10.870296762Z level=info msg="node exited without error" controller_id="" node=remotecfg
3:31:10 PM [pve alloy] ts=2026-12-05T23:31:10.870306422Z level=info msg="node exited without error" controller_id="" node=livedebugging
3:31:10 PM [pve alloy] ts=2026-12-05T23:31:10.875952472Z level=info msg="node exited without error" controller_id="" node=loki.source.journal.host
3:31:10 PM [pve alloy] ts=2026-12-05T23:31:10.875987722Z level=info msg="node exited without error" controller_id="" node=loki.relabel.journal
3:31:10 PM [pve alloy] ts=2026-12-05T23:31:10.876018723Z level=info msg="node exited without error" controller_id="" node=loki.write.default
3:31:10 PM [pve init.scope] Stopped earlyoom.service - Early OOM Daemon.
3:31:13 PM [pve pve-guests] Stopping VM 204 (timeout = 180 seconds) (×3)
3:31:13 PM [pve pve-guests] Stopping CT 138 (timeout = 180 seconds) (×18)
3:31:16 PM [unifi-os-server alloy] ts=2026-12-05T23:31:16.076927234Z level=info msg="node exited without error" controller_id="" node=otel
3:31:16 PM [unifi-os-server uosserver] INFO Stopping container: uosserver (timeout: 120s)
3:31:16 PM [unifi-os-server alloy] ts=2026-12-05T23:31:16.078146058Z level=info msg="node exited without error" controller_id="" node=lokipipelinev2
3:31:16 PM [unifi-os-server alloy] ts=2026-12-05T23:31:16.078182568Z level=info msg="node exited without error" controller_id="" node=ui
3:31:16 PM [unifi-os-server alloy] ts=2026-12-05T23:31:16.078191438Z level=info msg="node exited without error" controller_id="" node=livedebugging
3:31:16 PM [unifi-os-server alloy] ts=2026-12-05T23:31:16.086918879Z level=info msg="node exited without error" controller_id="" node=labelstore
3:31:16 PM [unifi-os-server uosserver] ERROR UcpWsConnection received error: Io(Custom { kind: UnexpectedEof, error: "peer closed connection without sending TLS close_notify: https://docs.rs/rustls/latest/rustls/manual/_03_howto/index.html#unexpected-eof" })
3:31:16 PM [unifi-os-server alloy] ts=2026-12-05T23:31:16.109446209Z level=info msg="node exited without error" controller_id="" node=cluster
3:31:16 PM [unifi-os-server alloy] ts=2026-12-05T23:31:16.116324173Z level=info msg="node exited without error" controller_id="" node=http
3:31:16 PM [unifi-os-server alloy] ts=2026-12-05T23:31:16.116367494Z level=info msg="node exited without error" controller_id="" node=remotecfg
… and 60 other kinds of lines (the logs tool or Grafana has them all)
```

## Likely cause

Likely the low-memory condition on the host triggered earlyoom.service to terminate processes, causing VM 204 and CT 138 to stop and forcing the unifi-os-server alloy nodes to exit without error. This shutdown resulted in the uosserver container losing its network connection to the client, which generated an UnexpectedEof error when the peer closed the TLS connection.

<small>Jarvis's draft from the timeline.</small>

## Impact

Services on CT 119 frigate, CT 120 unifi-os-server: Frigate, UniFi OS.

## What fixed it

_Not written up yet._
