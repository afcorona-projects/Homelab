# jarvis-snapshot failed on pve (exit-code)

| What | Details |
|---|---|
| When | Dec 01, 2026 5:45 AM |
| Where | pve |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
5:45:36 AM [pve init.scope] jarvis-snapshot.service: Failed with result 'exit-code'.
5:45:36 AM [pve init.scope] Failed to start jarvis-snapshot.service - Jarvis snapshot: commit Jarvis's own code to the private repo (Jarvis 4.0 A3).
5:48:22 AM [pve kernel] audit: type=1400 audit(1796132902.363:770): apparmor="DENIED" operation="change_onexec" class="file" info="label not found" error=-2 namespace="root//lxc-134_<-var-lib-lxc>" profile="unconfined" name="ubuntu_pro_esm_cach (×2)
```

## Likely cause

Likely the jarvis-snapshot.service on the host machine failed because its configured task could not execute, possibly due to the AppArmor denial of the ubuntuproesmcach process which was restricted by a missing label in the unconfined profile. The failure to commit code to the private repo suggests the service crashed immediately upon attempting the operation, while the subsequent kernel log indicates a security policy violation that may have contributed to the instability of the LXC container environment.

<small>Jarvis's draft from the timeline.</small>

## Impact

Whatever runs on pve.

## What fixed it

_Not written up yet._
