# forgejo failed on forgejo (exit-code)

| What | Details |
|---|---|
| When | Dec 15, 2026 4:49 PM – 4:55 PM |
| Where | CT 135 forgejo |
| Found by | Jarvis Docs' nightly scan of Loki for OOM kills and failed services |

## Timeline

```text
4:49:15 PM [forgejo docs-build] Forgejo didn't answer: fatal: unable to access 'http://127.0.0.1:3000/jarvis/homelab-docs.git/': Failed to connect to 127.0.0.1 port 3000 after 0 ms: Could not connect to server
4:49:16 PM [forgejo forgejo] 2026/12/15 16:49:16 .../setting/security.go:156:loadSymmetricSigningKeyCfg() [I] [server] LFS_JWT_SECRET or LFS_JWT_SECRET_URI failed loading: invalid base64 decoded length: 0, expects: 32 - creating new key (×30)
4:49:16 PM [forgejo forgejo] 2026/12/15 16:49:16 ...s/setting/setting.go:160:LoadCommonSettings() [F] Unable to load settings from config: lfs key initialization failed: [server] save server.LFS_JWT_SECRET failed: failed to save "/etc/forgejo/app.in (×30)
4:49:16 PM [forgejo init.scope] forgejo.service: Main process exited, code=exited, status=1/FAILURE (×30)
4:49:16 PM [forgejo init.scope] forgejo.service: Failed with result 'exit-code'. (×167)
```

## Likely cause

Likely the Forgejo service failed to start because it could not initialize the LFS signing key and save it to /etc/forgejo/app.ini due to a permission or disk error. Consequently, the service exited with a failure status, causing the docs-build process to be unable to connect to the server on port 3000.

<small>Jarvis's draft from the timeline.</small>

## Impact

Whatever runs on CT 135 forgejo.

## What fixed it

_Not written up yet._
