# jarvis-snapshot failed on pve (exit-code)

| What | Details |
|---|---|
| When | Dec 03, 2026 5:45 AM |
| Where | pve |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
5:37:10 AM [pve kernel] ata1.00: exception Emask 0x0 SAct 0x40e04cf4 SErr 0xd0000 action 0x6 frozen
5:37:11 AM [pve kernel] ata1.00: failed command: WRITE FPDMA QUEUED (×12)
5:37:11 AM [pve kernel] ata1.00: cmd 61/08:10:40:15:a7/00:00:0a:00:00/40 tag 2 ncq dma 4096 out res 40/00:00:00:4f:c2/00:00:00:00:00/00 Emask 0x4 (timeout)
5:37:11 AM [pve kernel] ata1.00: cmd 61/08:20:50:f9:aa/00:00:1e:00:00/40 tag 4 ncq dma 4096 out res 40/00:01:01:4f:c2/00:00:00:00:00/00 Emask 0x4 (timeout)
5:37:11 AM [pve kernel] ata1.00: cmd 61/08:28:60:f9:aa/00:00:1e:00:00/40 tag 5 ncq dma 4096 out res 40/00:ff:00:00:00/00:00:00:00:00/00 Emask 0x4 (timeout)
5:37:11 AM [pve kernel] ata1.00: cmd 61/00:30:a0:15:a1/01:00:0a:00:00/40 tag 6 ncq dma 131072 out res 40/00:00:00:4f:c2/00:00:00:00:00/00 Emask 0x4 (timeout) (×3)
5:37:11 AM [pve kernel] ata1.00: cmd 61/00:50:a0:17:a1/01:00:0a:00:00/40 tag 10 ncq dma 131072 out res 40/00:01:00:00:00/00:00:00:00:00/00 Emask 0x4 (timeout)
5:37:11 AM [pve kernel] ata1.00: cmd 61/00:70:a0:1c:a1/01:00:0a:00:00/40 tag 14 ncq dma 131072 out res 40/00:00:00:4f:c2/00:00:00:00:00/00 Emask 0x4 (timeout)
5:37:11 AM [pve kernel] ata1.00: cmd 61/08:a8:48:15:a7/00:00:0a:00:00/40 tag 21 ncq dma 4096 out res 40/00:01:01:4f:c2/00:00:00:00:00/00 Emask 0x4 (timeout)
5:37:11 AM [pve kernel] ata1.00: cmd 61/00:b0:a0:13:a1/01:00:0a:00:00/40 tag 22 ncq dma 131072 out res 40/00:00:00:4f:c2/00:00:00:00:00/00 Emask 0x4 (timeout) (×2)
5:37:11 AM [pve kernel] ata1.00: cmd 61/00:f0:a0:14:a1/01:00:0a:00:00/40 tag 30 ncq dma 131072 out res 40/00:01:00:00:00/00:00:00:00:00/00 Emask 0x4 (timeout)
5:45:23 AM [pve init.scope] jarvis-snapshot.service: Failed with result 'exit-code'.
5:45:23 AM [pve init.scope] Failed to start jarvis-snapshot.service - Jarvis snapshot: commit Jarvis's own code to the private repo (Jarvis 4.0 A3).
5:48:22 AM [pve kernel] audit: type=1400 audit(1796305702.326:870): apparmor="DENIED" operation="change_onexec" class="file" info="label not found" error=-2 namespace="root//lxc-134_<-var-lib-lxc>" profile="unconfined" name="ubuntu_pro_apt_news (×2)
```

## Likely cause

Likely the storage controller on machine pve failed because ata1.00 repeatedly timed out during write commands. This hardware failure eventually caused the jarvis-snapshot.service to exit and prevented the ubuntuproaptnews process from executing due to AppArmor denial.

<small>Jarvis's draft from the timeline.</small>

## Impact

Whatever runs on pve.

## What fixed it

_Not written up yet._
