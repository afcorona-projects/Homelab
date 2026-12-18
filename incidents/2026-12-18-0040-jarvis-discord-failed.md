# jarvis-discord failed on discord (exit-code)

| What | Details |
|---|---|
| When | Dec 18, 2026 12:40 AM – 12:54 AM |
| Where | discord |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
12:30:28 AM [discord jarvis-ram-watch] ERROR check failed: Discord GET /guilds/ answered HTTP 404: {'message': '404: Not Found', 'code': 0} (×4)
12:32:49 AM [discord jarvis-ram-watch] ERROR check failed: (×4)
12:33:15 AM [discord jarvis-discord] ERROR discord.client: Attempting a reconnect in 0.90s (×9)
12:33:15 AM [discord jarvis-discord] Traceback (most recent call last): (×11)
12:33:15 AM [discord jarvis-discord] socket.gaierror: [Errno -3] Temporary failure in name resolution (×10)
12:33:15 AM [discord jarvis-discord] The above exception was the direct cause of the following exception: (×10)
12:33:15 AM [discord jarvis-discord] self.ws = await asyncio.wait_for(coro, timeout=60.0) (×9)
12:33:15 AM [discord jarvis-discord] req, traces=traces, timeout=real_timeout (×10)
12:33:15 AM [discord jarvis-discord] proto = await self._create_connection(req, traces, timeout) (×10)
12:33:15 AM [discord jarvis-discord] _, proto = await self._create_direct_connection(req, traces, timeout) (×10)
12:33:15 AM [discord jarvis-discord] aiohttp.client_exceptions.ClientConnectorDNSError: Cannot connect to host gateway-us-east1-d.discord.gg:443 ssl:default [Temporary failure in name resolution] (×9)
12:35:58 AM [discord jarvis-ram-watch] ERROR check failed: Cannot connect to host discord.com:443 ssl:default [Temporary failure in name resolution] (×9)
12:40:24 AM [discord alloy] ts=2026-12-18T08:40:24.52909902Z level=info msg="node exited without error" controller_id="" node=labelstore
12:40:24 AM [discord alloy] ts=2026-12-18T08:40:24.530833877Z level=info msg="node exited without error" controller_id="" node=lokipipelinev2
12:40:24 AM [discord alloy] ts=2026-12-18T08:40:24.553158808Z level=info msg="node exited without error" controller_id="" node=otel
12:40:24 AM [discord alloy] ts=2026-12-18T08:40:24.566311717Z level=info msg="node exited without error" controller_id="" node=cluster
12:40:24 AM [discord alloy] ts=2026-12-18T08:40:24.566388037Z level=info msg="node exited without error" controller_id="" node=ui
12:40:24 AM [discord alloy] ts=2026-12-18T08:40:24.594814255Z level=info msg="node exited without error" controller_id="" node=http
12:40:24 AM [discord alloy] ts=2026-12-18T08:40:24.594849275Z level=info msg="node exited without error" controller_id="" node=remotecfg
12:40:24 AM [discord alloy] ts=2026-12-18T08:40:24.594858745Z level=info msg="node exited without error" controller_id="" node=livedebugging
12:40:24 AM [discord alloy] ts=2026-12-18T08:40:24.672315974Z level=info msg="node exited without error" controller_id="" node=loki.source.journal.system
12:40:24 AM [discord alloy] ts=2026-12-18T08:40:24.672429234Z level=info msg="node exited without error" controller_id="" node=loki.write.loki
12:40:24 AM [discord alloy] ts=2026-12-18T08:40:24.672449754Z level=info msg="node exited without error" controller_id="" node=loki.relabel.journal
12:40:27 AM [discord systemd-networkd] Failed to increase receive buffer size for general netlink socket, ignoring: Operation not permitted
12:40:27 AM [discord jarvis-discord] aiohttp.client_exceptions.ClientConnectorDNSError: Cannot connect to host discord.com:443 ssl:default [Temporary failure in name resolution]
… and 2 other kinds of lines (the logs tool or Grafana has them all)
```

## Likely cause

Likely a DNS resolution failure prevented the jarvis-discord service on the discord machine from reaching the discord.com host, causing repeated connection timeouts. Shortly after, the alloy service components on the same machine shut down cleanly, while systemd-networkd reported a permission error that is unrelated to the network outage.

<small>Jarvis's draft from the timeline.</small>

## Impact

Whatever runs on discord.

## What fixed it

_Not written up yet._
