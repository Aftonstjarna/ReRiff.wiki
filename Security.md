> [Home](Home) · [Setup, Servers, and Releases](Home#setup-servers-and-releases) · Server security

# Server security

Summary of server security hardening applied since forking [`rumbadebu/riffapi-local-extended`](https://github.com/rumbadebu/riffapi-local-extended) (revision `d6b98d2845bfbc8ee2888f805f8f0dc36bb73ede`, initial import `019bd14`), covering the shared Parse backend, launcher-managed LAN server, standalone packages, Docker image, and CI pipeline.

| At a Glance | Details |
| --- | --- |
| **Category** | Setup, Servers, and Releases |
| **Applies To** | `1.4.9` (`:latest`, `27e1389+`), `1.5.0-beta.10` (`:experimental`), `1.5.0-beta.12` (beta client) |
| **Key Files / Config** | `vendor/riffapi-local-extended/riffapi-local.py`, `docker/server.py`, `compose.yaml`, `LinuxRuntime/`, `Progression/multiplayer.py` |
| **Status** | Hardened across `:latest` and `1.5.0-beta.12` |

**Contents:** [Path traversal and safe file serving](#path-traversal-and-safe-file-serving) · [Admin panel authentication and proxy-bypass prevention](#admin-panel-authentication-and-proxy-bypass-prevention) · [User credentials, sessions, and authorization](#user-credentials-sessions-and-authorization) · [Denial-of-Service, ReDoS, and resource limits](#denial-of-service-redos-and-resource-limits) · [Local LAN server isolation and control security](#local-lan-server-isolation-and-control-security) · [Windows server package extraction](#windows-server-package-extraction) · [Container runtime and CI supply chain](#container-runtime-and-ci-supply-chain) · [Channel availability](#channel-availability) · [See also](#see-also)

---

## Path traversal and safe file serving

- **Path containment (`d99739b`):** Class names, object IDs, uploaded file names, and ghost aliases are validated with `realpath` and `commonpath`. Requests containing `..`, path separators, symlinks escaping the server data directory, or NUL bytes are rejected with HTTP `400`.
- **Sandboxed downloads (`d99739b`):** `/files/<name>` responses are always served as `application/octet-stream` attachments with `X-Content-Type-Options: nosniff` and `Content-Security-Policy: sandbox` instead of inferring active content types from uploaded filenames.

---

## Admin panel authentication and proxy-bypass prevention

- **Gated `/admin` endpoints (`b330ace`, `40a61c2`, `cefbfe9`, `d9cbc4b`):** Access to `/admin` and `/admin/*` requires either a constant-time `X-ReRiff-Admin-Token` header (`RERIFF_ADMIN_TOKEN`) or HTTP Basic credentials (`RERIFF_ADMIN_USER` / `RERIFF_ADMIN_PASSWORD`). Denied or aborted requests no longer become HTTP `500` errors in trace hooks.
- **Default-off loopback bypass & proxy header checks (`5f779c4`, `1.5.0-beta.12`):** `RERIFF_ADMIN_LOCAL_BYPASS` defaults to `0` across `docker/server.py`, `compose.yaml`, and `docker/server.env.example` so host-networked reverse proxies or tunnels cannot reach `/admin` unauthenticated. Even when explicitly set to `1`, bypass requires all three conditions: a direct `127.0.0.1` or `::1` peer address, a loopback `Host` header, and absence of proxy forwarding headers (`Forwarded`, `X-Forwarded-For`, `X-Forwarded-Host`, `X-Forwarded-Proto`, `X-Real-IP`, `CF-Connecting-IP`, `True-Client-IP`).
- **Admin edits & deletion (`5f779c4`, `1.5.0-beta.12`):** Dedicated admin delete route (`admin_delete_object`) and safeguards in `admin.html` / `admin_replace_object` keep edits to `_User` records from wiping `passwordHash`, `passwordSalt`, or `sessionToken`.

---

## User credentials, sessions, and authorization

- **Salted password hashing (`b330ace`):** Plaintext password storage was replaced with salted PBKDF2-SHA256 (`120,000` iterations) and constant-time digest checks (`hmac.compare_digest`). Wrong passwords return HTTP `403` instead of logging into an existing account, legacy plaintext records upgrade automatically on the next valid login, and `/logout` clears stored session tokens.
- **Secret redaction across APIs and logs (`b330ace`, `5f779c4`):** `password`, `passwordHash`, `passwordSalt`, and `sessionToken` are redacted from class queries, single reads, pointer `include` expansions, `@User`/`_User` alias routes, and `/batch` responses. Request traces redact sensitive query strings (`redact_query_string`) and `X-Parse-Session-Token` headers.
- **Strict `_User` / `@User` write authorization (`5f779c4`, `1.5.0-beta.12`):** Direct user creation via `POST /classes/_User` is rejected (`403`, directing callers to `/login`), modifying or deleting a user object requires a matching active `sessionToken` (`load_authorized_user`), and client writes attempting to overwrite protected fields (`passwordHash`, `passwordSalt`, `sessionToken`) are refused.
- **Optional multiplayer progression password:** When `RERIFF_SERVER_PASSWORD` is configured, `Progression/multiplayer.py` verifies client credentials using constant-time SHA-256 digest comparison.

---

## Denial-of-Service, ReDoS, and resource limits

- **Request, batch, query, and write bounds (`3a5a099`):** HTTP request bodies are capped at `16 MiB` in both Flask and Waitress (`channel_timeout=120`), `/batch` is capped at `100` sub-requests, query `limit` is capped at `10,000`, `$regex` operands are capped at `256` characters, and object/file writes are atomic.
- **Catastrophic-backtracking regex guard (`5f779c4`, `1.5.0-beta.12`):** `is_safe_regex()` rejects nested quantifiers and unsafe alternation structures in Parse `$regex` queries before matching.

---

## Local LAN server isolation and control security

- **Loopback-only control & admin routes (`d99739b`, `5f779c4`):** `LinuxRuntime/serve.py` restricts `/reriff-local/*`, `/admin`, and `/admin/*` to `127.0.0.1` (`403` for LAN peers), enabling `local_admin_bypass=True` solely for the desktop-owned launcher instance.
- **Private stop token & instance locking (`d99739b`):** The 64-character hex `RERIFF_LOCAL_TOKEN` stays out of `/reriff-local/status` (which returns only `instance_id`), `/reriff-local/stop` requires both `127.0.0.1` and a constant-time `X-ReRiff-Local-Token` match, and startup acquires `server.lock` plus an exclusive port socket (`SO_EXCLUSIVEADDRUSE` on Windows) before touching data.

---

## Windows server package extraction

- **Streaming decompression cap (`51d4100`, `b6d9b1c`):** `LinuxRuntime/windows_package.py` streams ZIP archives in `64 KiB` chunks while tracking actual decompressed bytes against a `256 MiB` ceiling to defend against ZIP bombs, and `LinuxRuntime/entry.py` uses explicit runtime checks instead of `assert` statements.

---

## Container runtime and CI supply chain

- **Least-privilege container defaults:** `Dockerfile` runs as non-root `USER 10001:10001` on digest-pinned base images (`b6d9b1c`). `compose.yaml` binds ports to `127.0.0.1` by default, mounts the container root filesystem `read_only: true` with `/tmp` on `tmpfs`, drops all Linux capabilities (`cap_drop: [ALL]`), and sets `no-new-privileges:true`.
- **Hardened container CI (`0285a6e`, `b6d9b1c`):** `.github/workflows/container.yml` pins external GitHub Actions to full commit SHAs and splits the `test` job (`contents: read`) from `publish` (`packages: write`) so pull requests never receive registry write permissions.

---

## Channel availability

| Channel / Branch | Version | Hardening Included |
| --- | --- | --- |
| `reriff/main` (`:latest` container) | `1.4.9` (`27e1389+`) | Full server hardening set backported from `1.5.0-beta.12`: path containment, `/admin` gate with `RERIFF_ADMIN_LOCAL_BYPASS=0` default & proxy-header checks, PBKDF2-SHA256 hashing & secret redaction, strict `_User` authorization, DoS/ReDoS limits, streaming ZIP cap, non-root `read_only` Compose defaults, and digest-pinned/SHA-pinned container CI |
| `reriff/experimental-server` (`:experimental` container) | `1.5.0-beta.10` (`73a8179`) | `beta.9` + `beta.10` hardening (`d99739b`, `b330ace`, `3a5a099`, `51d4100`, `d9cbc4b`, `40a61c2`, `cefbfe9`, `0285a6e`, `b6d9b1c`), with `RERIFF_ADMIN_LOCAL_BYPASS=1` default until synced |
| `reriff/experimental-client` (`v1.5.0-beta.12`) | `1.5.0-beta.12` | Full hardening set including `5f779c4` (`RERIFF_ADMIN_LOCAL_BYPASS=0` default, proxy-header rejection, ReDoS guard, strict `_User` authorization, query-string redaction, and admin delete safety) |

---

## See also

- [Server administration](Server-administration)
- [Servers and singleplayer](Servers-and-singleplayer)
- [Building and releasing](Building-and-releasing)
