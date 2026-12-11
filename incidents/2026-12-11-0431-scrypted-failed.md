# scrypted failed on scrypted (exit-code)

| What | Details |
|---|---|
| When | Dec 11, 2026 4:31 AM |
| Where | CT 134 scrypted |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
4:31:47 AM [scrypted alloy] ts=2026-12-11T12:31:47.665534304Z level=info msg="node exited without error" controller_id="" node=otel
4:31:47 AM [scrypted alloy] ts=2026-12-11T12:31:47.665222343Z level=info msg="node exited without error" controller_id="" node=labelstore
4:31:47 AM [scrypted alloy] ts=2026-12-11T12:31:47.665543584Z level=info msg="node exited without error" controller_id="" node=lokipipelinev2
4:31:47 AM [scrypted alloy] ts=2026-12-11T12:31:47.668376746Z level=info msg="node exited without error" controller_id="" node=cluster
4:31:47 AM [scrypted alloy] ts=2026-12-11T12:31:47.668416756Z level=info msg="node exited without error" controller_id="" node=ui
4:31:47 AM [scrypted alloy] ts=2026-12-11T12:31:47.669829842Z level=info msg="node exited without error" controller_id="" node=http
4:31:47 AM [scrypted alloy] ts=2026-12-11T12:31:47.669850183Z level=info msg="node exited without error" controller_id="" node=remotecfg
4:31:47 AM [scrypted alloy] ts=2026-12-11T12:31:47.669861193Z level=info msg="node exited without error" controller_id="" node=livedebugging
4:31:47 AM [scrypted alloy] ts=2026-12-11T12:31:47.724816686Z level=info msg="node exited without error" controller_id="" node=loki.source.journal.system
4:31:47 AM [scrypted alloy] ts=2026-12-11T12:31:47.724852096Z level=info msg="node exited without error" controller_id="" node=loki.write.loki
4:31:47 AM [scrypted alloy] ts=2026-12-11T12:31:47.724861406Z level=info msg="node exited without error" controller_id="" node=loki.relabel.journal
4:31:47 AM [scrypted docker] time="2026-12-11T12:31:47.900361170Z" level=error msg="Failed to get event" error="error reading from server: EOF" module=libcontainerd namespace=moby
4:31:47 AM [scrypted docker] time="2026-12-11T12:31:47.900792932Z" level=error msg="Failed to get event" error="error reading from server: EOF" module=libcontainerd namespace=plugins.moby
4:31:47 AM [scrypted containerd] modprobe: FATAL: Module overlay not found in directory /lib/modules/7.0.14-32-pve
4:31:47 AM [scrypted containerd] time="2026-12-11T12:31:47.996574428Z" level=warning msg="failed check for fsverity support" error="enable fsverity failed: inappropriate ioctl for device" path=/var/lib/containerd/io.containerd.content.v1.content
4:31:47 AM [scrypted containerd] time="2026-12-11T12:31:47.997005870Z" level=info msg="skip loading plugin" error="no scratch file generator: skip plugin" id=io.containerd.snapshotter.v1.blockfile type=io.containerd.snapshotter.v1
4:31:47 AM [scrypted containerd] time="2026-12-11T12:31:47.997303771Z" level=info msg="skip loading plugin" error="path /var/lib/containerd/io.containerd.snapshotter.v1.btrfs (zfs) must be a btrfs filesystem to be used with the btrfs snapshotter: skip p
4:31:47 AM [scrypted containerd] time="2026-12-11T12:31:47.997312661Z" level=info msg="skip loading plugin" error="devmapper not configured: skip plugin" id=io.containerd.snapshotter.v1.devmapper type=io.containerd.snapshotter.v1
4:31:47 AM [scrypted containerd] time="2026-12-11T12:31:47.998063765Z" level=info msg="skip loading plugin" error="lstat /var/lib/containerd/io.containerd.snapshotter.v1.zfs: no such file or directory: skip plugin" id=io.containerd.snapshotter.v1.zfs ty
4:31:47 AM [scrypted containerd] time="2026-12-11T12:31:47.999533351Z" level=info msg="skip loading plugin" error="EROFS unsupported, please `modprobe erofs`: skip plugin" id=io.containerd.snapshotter.v1.erofs type=io.containerd.snapshotter.v1
4:31:48 AM [scrypted containerd] time="2026-12-11T12:31:48.000412845Z" level=info msg="skip loading plugin" error="skip plugin" id=io.containerd.server.v1.metrics type=io.containerd.server.v1
4:31:48 AM [scrypted containerd] time="2026-12-11T12:31:48.000420895Z" level=info msg="skip loading plugin" error="skip plugin: tracing endpoint not configured" id=io.containerd.tracing.processor.v1.otlp type=io.containerd.tracing.processor.v1
4:31:48 AM [scrypted containerd] time="2026-12-11T12:31:48.000429055Z" level=info msg="skip loading plugin" error="skip plugin: tracing endpoint not configured" id=io.containerd.internal.v1.tracing type=io.containerd.internal.v1
4:31:48 AM [scrypted containerd] time="2026-12-11T12:31:48.001250378Z" level=info msg="skip loading plugin" error="failed to check mkfs.erofs availability: failed to run mkfs.erofs --help: exec: \"mkfs.erofs\": executable file not found in $PATH: skip p
4:31:48 AM [scrypted containerd] time="2026-12-11T12:31:48.033047633Z" level=info msg="skip loading plugin" error="skip plugin" id=io.containerd.server.v1.grpc-tcp type=io.containerd.server.v1
… and 8 other kinds of lines (the logs tool or Grafana has them all)
```

## Likely cause

Likely the Scrypted application on the Proxmox machine shut down cleanly because all its internal nodes reported exiting without error. The surrounding containerd and docker logs show configuration mismatches for filesystems and missing kernel modules, but these warnings occurred after the main application nodes had already terminated.

<small>Jarvis's draft from the timeline.</small>

## Impact

Whatever runs on CT 134 scrypted.

## What fixed it

_Not written up yet._
