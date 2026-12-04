# TLS fronting — external host infrastructure

Status: **not part of this project** · Owner: devops

The stack serves **plain HTTP on `127.0.0.1:8000`** (knobs: `MASTER_BIND`,
`PORT`). TLS termination and domain routing are **host infrastructure, not
part of this project**: `docker compose up -d` must work with zero config and
no TLS/domain dependency. An earlier in-compose Caddy service was removed —
coupling a run-with-one-command project to a TLS/domain front was the wrong
trade; the front lives in a separate host-owned infra checkout (own compose
project + cert volumes).

## If you want HTTPS

Run any reverse proxy outside this stack. Caddy example (Let's Encrypt):

```caddy
simc.example.com {
    encode zstd gzip
    log
    reverse_proxy 127.0.0.1:8000
}
```

## App-side notes when behind a TLS front

- Set `SIMC_COOKIE_SECURE=1` once all clients reach the app via HTTPS — adds
  the `Secure` attribute to `session_id`/`user_id` cookies (`HttpOnly` and
  `SameSite=Lax` are always set).
- `client_ip()` deliberately ignores proxy headers, so rate limiting sees the
  proxy's IP for every client. Fine for a single operator; if multi-user, add
  uvicorn `--proxy-headers`/`--forwarded-allow-ips` *and* restrict the master
  to the proxy network first.
- No HSTS until a real (non-self-signed) certificate is in place.

## Serving under a path prefix

All browser-side URLs are page-relative and page redirects are relative, so
the app is prefix-agnostic — no base-path config needed. Caddy example
(another app at `/`, simc_helper at `/simc/`):

```caddy
example.com {
    # bare /simc has no trailing slash — relative asset URLs would
    # resolve against / instead of /simc/
    redir /simc /simc/ 308
    handle_path /simc/* {
        reverse_proxy 127.0.0.1:8000
    }
    # ... other app at / ...
}
```

The `redir` line is required: the app cannot see the prefix (it is stripped
before proxying), so it cannot self-redirect `/simc` → `/simc/`.
