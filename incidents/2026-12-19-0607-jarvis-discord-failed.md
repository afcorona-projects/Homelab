# jarvis-discord failed on discord (exit-code), and 1 other service

| What | Details |
|---|---|
| When | Dec 19, 2026 6:07 AM – 8:01 AM |
| Where | CT 135 forgejo |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
5:58:14 AM [discord jarvis-ram-watch] ERROR check failed: Discord GET /guilds/ answered HTTP 404: {'message': '404: Not Found', 'code': 0} (×4)
6:00:17 AM [discord jarvis-discord] ERROR discord.client: Attempting a reconnect in 0.59s (×9)
6:00:17 AM [discord jarvis-discord] Traceback (most recent call last): (×10)
6:00:17 AM [discord jarvis-discord] socket.gaierror: [Errno -3] Temporary failure in name resolution (×10)
6:00:17 AM [discord jarvis-discord] The above exception was the direct cause of the following exception: (×10)
6:00:17 AM [discord jarvis-discord] self.ws = await asyncio.wait_for(coro, timeout=60.0) (×9)
6:00:17 AM [discord jarvis-discord] req, traces=traces, timeout=real_timeout (×10)
6:00:17 AM [discord jarvis-discord] proto = await self._create_connection(req, traces, timeout) (×10)
6:00:17 AM [discord jarvis-discord] _, proto = await self._create_direct_connection(req, traces, timeout) (×10)
6:00:17 AM [discord jarvis-discord] aiohttp.client_exceptions.ClientConnectorDNSError: Cannot connect to host gateway-us-east1-c.discord.gg:443 ssl:default [Temporary failure in name resolution] (×9)
6:00:34 AM [discord jarvis-ram-watch] ERROR check failed: (×3)
6:02:51 AM [discord jarvis-ram-watch] ERROR check failed: Cannot connect to host discord.com:443 ssl:default [Temporary failure in name resolution] (×9)
6:07:36 AM [discord alloy] ts=2026-12-19T14:07:36.29560527Z level=info msg="node exited without error" controller_id="" node=lokipipelinev2
6:07:36 AM [discord alloy] ts=2026-12-19T14:07:36.301701776Z level=info msg="node exited without error" controller_id="" node=ui
6:07:36 AM [discord alloy] ts=2026-12-19T14:07:36.301722966Z level=info msg="node exited without error" controller_id="" node=livedebugging
6:07:36 AM [discord alloy] ts=2026-12-19T14:07:36.301748426Z level=info msg="node exited without error" controller_id="" node=otel
6:07:36 AM [discord alloy] ts=2026-12-19T14:07:36.303042322Z level=info msg="node exited without error" controller_id="" node=labelstore
6:07:36 AM [discord alloy] ts=2026-12-19T14:07:36.33538498Z level=info msg="node exited without error" controller_id="" node=loki.source.journal.system
6:07:36 AM [discord alloy] ts=2026-12-19T14:07:36.335866522Z level=info msg="node exited without error" controller_id="" node=loki.relabel.journal
6:07:36 AM [discord alloy] ts=2026-12-19T14:07:36.337532079Z level=info msg="node exited without error" controller_id="" node=loki.write.loki
6:07:36 AM [discord alloy] ts=2026-12-19T14:07:36.347419071Z level=info msg="node exited without error" controller_id="" node=cluster
6:07:36 AM [discord alloy] ts=2026-12-19T14:07:36.359593743Z level=info msg="node exited without error" controller_id="" node=http
6:07:36 AM [discord alloy] ts=2026-12-19T14:07:36.360122016Z level=info msg="node exited without error" controller_id="" node=remotecfg
6:07:39 AM [discord systemd-networkd] Failed to increase receive buffer size for general netlink socket, ignoring: Operation not permitted
6:07:39 AM [discord container-getty@2] pam_systemd(login:session): Failed to create session: Seat has no VTs but VT number not 0
… and 25 other kinds of lines (the logs tool or Grafana has them all)
```

## Likely cause

Likely the discord jarvis-discord service on the CT 135 forgejo machine failed to connect because it could not resolve the Discord gateway hostname. This DNS failure prevented the service from establishing a WebSocket connection, causing repeated reconnection attempts and check failures.

<small>Jarvis's draft from the timeline.</small>

## Impact

Whatever runs on CT 135 forgejo.

## What fixed it

_Not written up yet._
