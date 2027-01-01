# wtmpdb-update-boot failed on arr (exit-code)

| What | Details |
|---|---|
| When | Jan 01, 2027 4:31 AM |
| Where | VM 200 arr, VM 202 AMP-T1, VM 204 Amp-T1 |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
4:31:08 AM [arr qemu-guest-agent] info: guest-exec called: "/bin/sh -c PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin LC_ALL=C DEBIAN_FRONTEND=noninteractive NEEDRESTART_SUSPEND=1 NEEDRESTART_MODE=l export PATH LC_ALL DEBIAN_FRONTEND N
4:31:25 AM [amp-t1 qemu-guest-agent] info: guest-exec called: "/bin/sh -c PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin LC_ALL=C DEBIAN_FRONTEND=noninteractive NEEDRESTART_SUSPEND=1 NEEDRESTART_MODE=l export PATH LC_ALL DEBIAN_FRONTEND N
4:31:55 AM [arr qemu-guest-agent] info: guest-exec called: "sh -c systemctl --failed --no-legend --plain 2>/dev/null | awk '{print $1}'" (×2)
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.272849793Z level=info msg="node exited without error" controller_id="" node=lokipipelinev2
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.272601841Z level=info msg="node exited without error" controller_id="" node=labelstore
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.272597501Z level=info msg="node exited without error" controller_id="" node=otel
4:31:56 AM [arr init.scope] wtmpdb-update-boot.service: Control process exited, code=exited, status=1/FAILURE
4:31:56 AM [arr init.scope] wtmpdb-update-boot.service: Failed with result 'exit-code'.
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.316324694Z level=info msg="node exited without error" controller_id="" node=cluster
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.31727507Z level=info msg="node exited without error" controller_id="" node=ui
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.323054959Z level=info msg="node exited without error" controller_id="" node=http
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.323384752Z level=info msg="node exited without error" controller_id="" node=remotecfg
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.323615282Z level=info msg="node exited without error" controller_id="" node=livedebugging
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.401713869Z level=info msg="node exited without error" controller_id="" node=loki.source.journal.system
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.403283647Z level=info msg="node exited without error" controller_id="" node=loki.relabel.journal
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.418540078Z level=info msg="node exited without error" controller_id="" node=loki.source.docker.containers
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.422806712Z level=info msg="node exited without error" controller_id="" node=loki.write.loki
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.423679185Z level=info msg="node exited without error" controller_id="" node=discovery.relabel.docker
4:31:56 AM [arr alloy] ts=2027-01-01T12:31:56.42646191Z level=info msg="node exited without error" controller_id="" node=discovery.docker.containers
4:32:02 AM [arr docker] time="2027-01-01T04:32:02.506946594-08:00" level=info msg="stopping event stream following graceful shutdown" error="grpc: the client connection is closing: context canceled" module=libcontainerd namespace=moby
4:32:02 AM [arr docker] time="2027-01-01T04:32:02.525013320-08:00" level=info msg="stopping event stream following graceful shutdown" error="context canceled" module=libcontainerd namespace=plugins.moby
4:32:16 AM [arr] shpchp 0000:05:01.0: pci_hp_register failed with error -16 (×4)
4:32:16 AM [arr] shpchp 0000:05:01.0: Slot initialization failed (×4)
4:32:16 AM [arr] shpchp 0000:07:1c.0: pci_hp_register failed with error -16
4:32:16 AM [arr] shpchp 0000:07:1c.0: Slot initialization failed
… and 67 other kinds of lines (the logs tool or Grafana has them all)
```

## Likely cause

Likely the arr VM experienced a resource contention or configuration issue causing the wtmpdb-update-boot.service to fail and the alloy components to exit without error. This failure chain subsequently triggered a graceful shutdown of the docker service on the arr machine, which is unrelated to the PCI slot initialization errors occurring later on the host. The timeline does not show a direct cause linking the initial service failures to the specific PCI hardware errors.

<small>Jarvis's draft from the timeline.</small>

## Impact

Services on VM 200 arr, VM 202 AMP-T1, VM 204 Amp-T1: bazarr, prowlarr, qbittorrent, radarr, sabnzbd, sonarr.

## What fixed it

_Not written up yet._
