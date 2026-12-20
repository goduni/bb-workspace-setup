# `bb` Server, `sandboxd` & `Sandboxes` Plugin

Connects isolated sandboxes to **`bb`** across Desktop, Web, and Mobile **without** giving `bb` root privileges or container/VM control sockets.

---

## 1. Hardened `bb` Server & Reverse Proxy Barrier
- **Unprivileged user (Linux):** Run `bb` under a dedicated system user `bb` (no `sudo`, no `docker`/`kvm`/`incus` groups), bound strictly to `127.0.0.1:<BB_PORT>`, with **Require sign-in** enabled (`bb access pair` for new devices) and cloud relays disabled.
- **Systemd hardening (`bb.service`):**
  - `User=bb`, `NoNewPrivileges=true`, `ProtectSystem=strict`, `PrivateTmp=true`.
  - Order `After=network-online.target sandboxd.service` and use optional `ReadWritePaths=/home/bb /tmp -/run/sandboxd` (paired with `RuntimeDirectoryPreserve=yes` on `sandboxd.service` and/or a `tmpfiles.d` entry so `/run/sandboxd` always exists before `bb` starts, while `bb` can still boot if `sandboxd` is stopped).
- **Caddy minimized `@docker_allowed` barrier (remote/VPS deployments):**
  - Run Caddy with `admin off` in global options (validate with `caddy validate`, apply with `systemctl restart caddy`).
  - Bind private sites strictly to `<VPN_IP_V4>` and `<VPN_IP_V6>`, with standard security headers (`HSTS`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `-Server`).
  - **Default-deny for sandboxes (minimize routes, don't blindly trust all of `/internal/*` forever):**
    - `@vpn` (VPN CIDR + loopback) → full reverse proxy to `bb`.
    - `@docker_allowed` (`172.16.0.0/12`): inspect the installed `bb` version's actual host-daemon enrollment/WebSocket routes and allow **only the minimal required endpoints** (e.g., the specific `/internal/...` host-daemon paths, `/health`, and optionally `/api/v1/plugins/bb--mcp-gateway/http/*` if used). **Re-verify this route allowlist after every `bb` upgrade** so newly introduced internal endpoints are not silently exposed to sandboxes.
    - Everything else → `handle { respond 403 }`. Every user/admin API (`/api/v1/threads*`, `/api/v1/hosts*`, `/api/v1/access*`, `/api/v1/settings*`) must return `403` from inside sandboxes.

---

## 2. `sandbox` CLI & Authorized `sandboxd` Unix-Socket Boundary
Split lifecycle management into two thin layers:

1. **`sandbox` CLI (`/usr/local/bin/sandbox`):**
   - Admin CLI wrapping the chosen isolation driver (`container`/Lima on macOS, Kata/Incus on Linux KVM, or hardened Docker on Cloud VPS).
   - Core commands: `auth`, `new`, `ls [--json]`, `start`, `stop`, `update`, `exec`, `rm [--purge-workspace]`, `rebuild`, `prune [--days 14]`.
   - `sandbox new` creates the isolated network/dirs, mints scoped Git tokens, starts the sandbox, enrolls its `bb host-daemon` (using `bb`'s current enrollment CLI flow), and saves `meta.json`.
   - Optional dev-server preview ports (if exposed on `<VPN_IP>`) remain **admin-CLI-only** (never exposed via `sandboxd`).

2. **`sandboxd` (`/usr/local/sbin/sandboxd`, `sandboxd.service`):**
   - Host daemon listening **only** on a private Unix domain socket:
     - *Linux:* `/run/sandboxd/api.sock` (`0660 root:bb`, `Group=bb`, `UMask=0007`, `RuntimeDirectory=sandboxd`, `RuntimeDirectoryMode=0750`, `RuntimeDirectoryPreserve=yes`).
     - *macOS (single-user):* `~/Library/Application Support/sandboxd/api.sock` (`0600`, managed via `~/Library/LaunchAgents`).
   - **Strict allowlisted JSON API** (all mutations serialized under a mutex lock, invoking `sandbox` with `shell=False` and `--` argument separators):
     - `GET /v1/state` — fast `<150ms` endpoint reading `meta.json` + container/VM state only (zero `du` / `docker stats`), used on the hot path by `message.dispatch`.
     - `GET /v1/overview` — TTL-cached host + sandbox telemetry (`du` ~30s, stats ~5s, `started_at`, `has_interactive_tty`, `workspace_mtime` via bounded recursive walk skipping `.git/objects`, `node_modules`, and `target`, `cpu_pct_num`, `keep_alive`, `idle_timeout_hours`).
     - `POST /v1/sandboxes` (create), `PATCH /v1/sandboxes/<name>` (update), `PATCH /v1/sandboxes/<name>/policy` (fast `keep_alive`/`idle_timeout_hours` toggle without restart), `POST .../start`, `POST .../stop`, `POST .../sleep`, `POST .../git-refresh`, `DELETE /v1/sandboxes/<name>`.
   - **Syntax validation + host-side authorization (defense against a compromised `bb`):**
     - *Syntax:* `name`: `^[a-z0-9][a-z0-9-]{0,30}$` (reject reserved names); `repo` / `gitlab`: every path segment must match `^[A-Za-z0-9][A-Za-z0-9_.-]*$` (rejecting `.`, `..`, and leading `-`); `agents` in configured allowlist; bounded `cpus` and `memory` (`>=256m` up to host cap). Never accept bind mounts, host ports, privileged flags, custom images, or shell commands.
     - *Authorization policy (`/etc/sandboxd/policy.json`, `0600 root:root`):*
       - **Repo/org allowlist:** restrict which GitHub owners/repos and GitLab groups/projects `sandboxd` may bind to sandboxes.
       - **Credential-binding guard:** optionally forbid changing a sandbox's `repo`/`gitlab` or attaching new `agents` over the socket (requiring host admin CLI for privilege escalation).
       - **Global quotas:** cap total sandbox count, total allocated CPU/RAM, and minimum free host disk before allowing `create` or `start`.
       - **Mutation audit trail:** log every state-changing request (timestamp, action, sandbox name, requested fields, outcome) to systemd journal / security alerts — never logging token values.

---

## 3. `bb` Sandboxes Plugin (`bb-plugin-sandboxes`)
Consult `bb`'s installed `@get-bb/plugin-sdk` types (`bb-plugin-sdk.d.ts`) on the host when generating the plugin so RPC, panel, schedule, and hook signatures match the user's exact `bb` version.

- **UI panel:** Host telemetry bar, filterable sandbox list (`All / Running / Stopped`), per-sandbox CPU/RAM/Disk, `Keep alive` pin toggle, sleep countdown / `sleeping · auto-wake` badge, one-click Start / Stop / Rotate Git Token / Configure / Safe Delete (preserving `/workspace` by default), and Create Sandbox dialog with optional auto-linked `bb` project (`/workspace`).
- **Smart idle auto-sleep (scheduled every 15 min):** Stops a sandbox **only when ALL conditions hold**:
  1. Global auto-sleep is on and `keep_alive` is `false`.
  2. Idle duration exceeds threshold (default `6h`, overridable per sandbox).
  3. Zero running `bb` threads on that `host_id` (`threads.listRunning()`).
  4. Zero open interactive TTY shells (`has_interactive_tty == false`).
  5. CPU is idle (`< 8%`) and `/workspace` has no recent writes within the idle window.
  - Sleeping a sandbox drops RAM to `0` and immediately revokes temporary Git tokens (reducing runtime attack surface to zero).
- **Automatic `wake-on-message` (`message.dispatch` hook):**
  - Calls fast `GET /v1/state` (`<150ms`) on `sandboxd`.
  - If the target sandbox is stopped, fires a deduplicated `POST /v1/sandboxes/<name>/start` (minting fresh Git tokens), polls `bb` machine status until connected (~2–5s), and lets the message proceed seamlessly.
