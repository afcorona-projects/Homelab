# jarvis-snapshot failed on pve (exit-code)

| What | Details |
|---|---|
| When | Nov 29, 2026 5:45 AM |
| Where | pve |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
5:45:21 AM [pve init.scope] jarvis-snapshot.service: Failed with result 'exit-code'.
5:45:21 AM [pve init.scope] Failed to start jarvis-snapshot.service - Jarvis snapshot: commit Jarvis's own code to the private repo (Jarvis 4.0 A3).
5:48:22 AM [pve kernel] audit: type=1400 audit(1795960102.333:668): apparmor="DENIED" operation="change_onexec" class="file" info="label not found" error=-2 namespace="root//lxc-134_<-var-lib-lxc>" profile="unconfined" name="ubuntu_pro_apt_news (×2)
```

## Likely cause

Likely the jarvis-snapshot.service on pve failed to start because its process exited with an error code, and subsequent attempts by the ubuntuproaptnews process to change file execution attributes were denied by the unconfined AppArmor profile on the lxc-134 container. The logs indicate a service failure and a security policy denial but do not explicitly state the root cause of the initial exit.

<small>Jarvis's draft from the timeline.</small>

## Impact

Whatever runs on pve.

## What fixed it

_Not written up yet._
