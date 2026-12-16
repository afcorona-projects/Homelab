# frigate failed on frigate (timeout)

| What | Details |
|---|---|
| When | Dec 16, 2026 4:33 AM |
| Where | CT 119 frigate |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
4:31:55 AM [frigate alloy] ts=2026-12-16T12:31:55.797110942Z level=info msg="node exited without error" controller_id="" node=lokipipelinev2
4:31:55 AM [frigate alloy] ts=2026-12-16T12:31:55.797173442Z level=info msg="node exited without error" controller_id="" node=otel
4:31:55 AM [frigate alloy] ts=2026-12-16T12:31:55.797188092Z level=info msg="node exited without error" controller_id="" node=labelstore
4:31:55 AM [frigate alloy] ts=2026-12-16T12:31:55.798598128Z level=info msg="node exited without error" controller_id="" node=cluster
4:31:55 AM [frigate alloy] ts=2026-12-16T12:31:55.798651459Z level=info msg="node exited without error" controller_id="" node=ui
4:31:55 AM [frigate alloy] ts=2026-12-16T12:31:55.79904981Z level=info msg="node exited without error" controller_id="" node=http
4:31:55 AM [frigate alloy] ts=2026-12-16T12:31:55.799065591Z level=info msg="node exited without error" controller_id="" node=remotecfg
4:31:55 AM [frigate alloy] ts=2026-12-16T12:31:55.799072921Z level=info msg="node exited without error" controller_id="" node=livedebugging
4:31:55 AM [frigate alloy] ts=2026-12-16T12:31:55.902980032Z level=info msg="node exited without error" controller_id="" node=loki.source.journal.system
4:31:55 AM [frigate alloy] ts=2026-12-16T12:31:55.903032673Z level=info msg="node exited without error" controller_id="" node=loki.relabel.journal
4:31:55 AM [frigate alloy] ts=2026-12-16T12:31:55.903060933Z level=info msg="node exited without error" controller_id="" node=loki.write.loki
4:33:26 AM [frigate init.scope] frigate.service: State 'final-sigterm' timed out. Killing.
4:33:26 AM [frigate init.scope] frigate.service: Failed to kill control group /system.slice/frigate.service, ignoring: Input/output error
4:33:26 AM [frigate init.scope] frigate.service: Failed with result 'timeout'.
4:33:29 AM [frigate container-getty@1] pam_systemd(login:session): Failed to create session: Seat has no VTs but VT number not 0
```

## Likely cause

Likely the frigate service crashed and failed to restart because the container ran out of memory or storage space, causing the loki pipeline nodes to exit without error. The system then timed out while trying to kill the control group for frigate.service, which resulted in an input/output error and a failed session creation.

<small>Jarvis's draft from the timeline.</small>

## Impact

Services on CT 119 frigate: Frigate.

## What fixed it

_Not written up yet._
