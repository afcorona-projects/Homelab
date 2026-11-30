# pve-cluster failed on pve2 (timeout)

| What | Details |
|---|---|
| When | Nov 29, 2026 4:55 PM |
| Where | pve2 |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
4:53:05 PM [pve2] password check failed for user (root)
4:53:05 PM [pve2 pvedaemon] pam_unix(proxmox-ve-auth:auth): authentication failure; logname= uid=0 euid=0 tty= ruser= rhost=::ffff:lan-host-1 user=root
4:53:08 PM [pve2 pvedaemon] authentication failure; rhost=::ffff:lan-host-1 user=root@pam msg=Authentication failure
4:54:56 PM [pve2 multipathd] _check_bindings_file: failed to read header from /etc/multipath/bindings
4:55:05 PM [pve2 pvescheduler] jobs: cfs-lock 'file-jobs_cfg' error: no quorum!
4:55:07 PM [pve2 pveproxy] ipcc_send_rec[1] failed: Connection refused
4:55:07 PM [pve2 init.scope] pve-cluster.service: State 'stop-sigterm' timed out. Killing.
4:55:07 PM [pve2 init.scope] pve-cluster.service: Main process exited, code=killed, status=9/KILL
4:55:07 PM [pve2 init.scope] pve-cluster.service: Failed with result 'timeout'.
```

## Likely cause

Likely the root user on pve2 failed to authenticate from lan-host-1, causing pvedaemon to reject the login and triggering pve-cluster.service to time out while attempting to stop. This failure resulted in pveproxy being unable to send messages via ipcc and pvescheduler reporting a missing quorum for file-jobscfg.

<small>Jarvis's draft from the timeline.</small>

## Impact

Whatever runs on pve2.

## What fixed it

_Not written up yet._
