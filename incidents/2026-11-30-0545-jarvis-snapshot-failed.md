# jarvis-snapshot failed on pve (exit-code)

| What | Details |
|---|---|
| When | Nov 30, 2026 5:45 AM |
| Where | pve |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
5:45:32 AM [pve init.scope] jarvis-snapshot.service: Failed with result 'exit-code'.
5:45:32 AM [pve init.scope] Failed to start jarvis-snapshot.service - Jarvis snapshot: commit Jarvis's own code to the private repo (Jarvis 4.0 A3).
5:48:22 AM [pve kernel] audit: type=1400 audit(1796046502.334:720): apparmor="DENIED" operation="change_onexec" class="file" info="label not found" error=-2 namespace="root//lxc-134_<-var-lib-lxc>" profile="unconfined" name="ubuntu_pro_apt_news (×2)
```

## Likely cause

Likely the jarvis-snapshot.service failed because its execution was blocked by an AppArmor denial on the ubuntuproaptnews process within the lxc-134 container, preventing the service from committing code to the private repo. The error indicates that the security profile unconfined could not find the required label for the file operation, stopping the Jarvis 4.0 A3 update on the pve machine.

<small>Jarvis's draft from the timeline.</small>

## Impact

Whatever runs on pve.

## What fixed it

_Not written up yet._
