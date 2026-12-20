# Isolation Profiles & Base Sandbox Design

Pick the strongest isolation tier the host supports. Every profile implements the same **sandbox contract** so the `sandbox` CLI, `sandboxd`, and `bb` stay identical across machines.

## Common Sandbox Contract
- **Host layout (`<SANDBOX_BASE>/<name>/`):**
  - `workspace/` → mounted at `/workspace` (preserved on `sandbox rm` unless `--purge-workspace`).
  - `cache/` → per-project `cargo`, `uv`, `pnpm` caches (never shared across projects).
  - `bb-daemon/` → persistent `bb` host-daemon enrollment identity (`host_id`).
  - `agent-auth/` → optional per-sandbox isolated agent auth state (never shared writable across sandboxes).
  - `git-auth/` / `gitlab-auth/` → optional read-only (`:ro`) directory holding rotated single-repo tokens.
  - `meta.json` → sandbox metadata (`name`, `host_id`, `agents`, `repo`, `gitlab`, `egress`, `cpus`, `memory`, `keep_alive`, `idle_timeout_hours`, `created_at`).
- **Inside-sandbox baseline:**
  - Non-root user (`dev`, no `sudo`), pinned `bb-app` matching host `bb` version, proper PID 1 signal/zombie reaping (`--init` / `tini`) so `sandbox stop` exits cleanly instead of hanging 10s for `SIGKILL`.
  - Supply-chain guardrails for installed package managers: `npm` `ignore-scripts=true`, `pnpm` `minimumReleaseAge: 4320` (integer in minutes for 3 days, written to global pnpm `config.yaml` after checking the installed pnpm version's exact config path/support), and `bunfig.toml` lifecycle restrictions if `bun` is installed.
  - **UID / bind-mount hygiene:** On Ubuntu cloud images UID `1000` is often taken by the default `ubuntu` user (so a new admin user gets `1001`), and macOS users are `501`. Explicitly `chown` `workspace/`, `cache/`, `bb-daemon/`, and `agent-auth/` to the sandbox `dev` UID (or match `dev`'s UID to the host admin UID at image build time) so bind mounts never hit `EACCES`.

## Selectable Egress Profiles
Choose a default egress policy per host (overridable per sandbox):

| Profile | Policy | When to Use |
|---|---|---|
| `open` *(default)* | Normal outbound internet allowed (still blocking host, VPN peers, sibling sandboxes, and Cloud IMDS) | Personal daily development where packages, docs, and LLM APIs change frequently |
| `restricted` | Container has no direct WAN route; outbound traffic goes through a host allowlist HTTP/CONNECT proxy permitting only required LLM APIs, Git hosts, and package registries. **Anti-SSRF requirement:** the proxy must resolve destinations and reject loopback (`127.0.0.0/8`, `::1`), RFC1918, link-local/IMDS (`169.254.0.0/16`, `fe80::/10`, `fd00:ec2::254`), and `<VPN_CIDR>` (verify with a negative `CONNECT` test) | Higher-sensitivity codebases where data exfiltration must be constrained |
| `offline` | WAN egress (`-o <WAN_IF>`) blocked in the firewall while preserving the host-route link to `bb` (`<VPN_IP_V4>:443`) — **do not** use plain Docker `--internal` when `bb` is bound to `<VPN_IP_V4>:443`, because `--internal` drops the default route and causes `ENETUNREACH` | Auditing untrusted repos or air-gapped local tests |

---

## Profile A — macOS (Apple Silicon / Personal Laptop)
**Goal:** Isolate coding agents away from macOS `$HOME`, `~/.ssh`, and sibling projects using `Virtualization.framework`.

- **True per-sandbox kernel isolation:**
  - **Apple `container`** *(requires macOS 26+ Tahoe on Apple Silicon)*: native ~1–2s microVM with a dedicated Linux kernel per OCI container — strongest and cleanest option.
  - **Dedicated per-project Lima (`vmType: vz`) VMs:** separate Linux kernel per project (~5–15s cold boot, higher RAM overhead).
- **Shared-kernel macOS VM runtimes (weaker cross-project boundary):**
  - **OrbStack** (both Docker containers **and** OrbStack Linux Machines) and **default Colima** run all projects inside a **single shared Linux VM/kernel** (namespaces isolate projects inside that VM, and OrbStack enables deep macOS host integration by default unless explicitly isolated/disabled). They isolate containers from macOS when `$HOME` mounts and host integration are disabled, **not** separate kernels per project — always disclose this trade-off if chosen.
- **Mounts:** Mount **only** `~/sandboxes/<name>/{workspace,cache,bb-daemon,agent-auth}` and optional `:ro` token folders — never mount macOS `$HOME`.
- **Honest local-laptop trade-offs:** When running `bb` and `sandboxd` under the same macOS desktop user (`~/Library/LaunchAgents`), `bb` shares that user's OS privileges and sandboxes typically reach host `bb` directly unless fronted by a local reverse proxy enforcing the path allowlist. Document this clearly in the final report.

---

## Profile B — Linux Workstation / Bare-Metal Server (KVM Available)
**Goal:** Hardware-virtualized isolation with a dedicated guest kernel per sandbox.

- Verify KVM first: `[ -c /dev/kvm ]`.
- **Recommended runtimes:**
  - **Kata Containers** (`--runtime=kata` / `io.containerd.kata.v2`): keeps standard OCI images and mounts while running every sandbox inside its own lightweight microVM (QEMU / Cloud-Hypervisor / Firecracker) with a dedicated Linux kernel.
  - **Firecracker microVMs / Incus (`incus launch --vm`):** strong alternative for full systemd-capable microVMs per project.
- Pair the VM runtime with a **dedicated per-sandbox bridge network** (`sb-<name>`) and an unprivileged `bb` system user (never in `docker`/`kvm`/`incus` groups).

---

## Profile C — Cloud VPS (No Nested KVM)
**Goal:** Defense-in-depth hardened Docker when hardware virtualization isn't exposed.

- **Optional stronger runtime (no KVM required):** **gVisor (`runsc`, `--runtime=runsc`)** intercepts syscalls in a userspace Go kernel. Offer as an opt-in upgrade, noting I/O overhead and edge-case syscall incompatibilities (`io_uring`, `bun`, `node-pty`, certain native addons) — benchmark with the user's stack first.
- **Docker daemon config (`/etc/docker/daemon.json`):**
  - `"live-restore": true`, capped JSON logs (`max-size: 10m`, `max-file: 3`), `"icc": false` on default bridge.
  - **Critical pool fix:** set `"default-address-pools": [{"base": "172.20.0.0/14", "size": 24}]`. Without this, Docker exhausts `172.17–172.31` after ~15 per-project bridge networks and spills into `192.168.0.0/20`, silently breaking `172.16.0.0/12` firewall and Caddy rules.
- **Per-sandbox container flags:** `--init`, `--cap-drop=ALL`, `--security-opt=no-new-privileges:true`, `--cpus`, `--memory`, `--memory-swap`, `--pids-limit 1024`, `--network sb-<name>`, `--user <DEV_UID>:<DEV_GID>`, `--label sandbox.managed=true`, zero `/var/run/docker.sock`.
- **Private `bb` DNS inside sandboxes:** Keep `dnsmasq` closed to containers and pass `--add-host <BB_DOMAIN>:<VPN_IP_V4>` on container start so `bb host-daemon` resolves `bb` cleanly over `<VPN_IP_V4>:443` without exposing port `53`.
- **Firewall-backend-aware unidirectional valve (systemd unit + Docker `ExecStartPost`):**
  - **Scope rule:** Manage **only skill-owned firewall chains/tables and rules**. Never flush shared chains (such as `DOCKER-USER`) or overwrite unrelated firewall policies.
  - **Detect the active Docker firewall backend first** (`docker info` / `daemon.json` `firewall-backend`):
    - **`iptables` backend (classic default):** create and manage a dedicated skill-owned chain (e.g. `BB-SANDBOX-FW`) flushed atomically via `iptables-restore --noflush`, with a single idempotent jump rule from `DOCKER-USER` → `BB-SANDBOX-FW` (and matching `ip6tables` skill-owned chain when IPv6 is enabled).
    - **Native `nftables` backend (Docker 29+):** note that **`DOCKER-USER` does NOT exist** under Docker's native `nftables` backend. Enforce the **exact equivalent policy** in a dedicated skill-owned `inet` nftables table/forward hook evaluated before Docker's forward rules (or explicitly pin Docker's firewall backend if required). **Fail closed** if the backend cannot be verified.
  - **Policy required under BOTH backends:**
    1. **Validate actual interface names (`ip link show`) and fail loud** — never hardcode `eth0`/`wg0` blindly (`iptables` silently accepts nonexistent interface names!).
    2. Allow `ESTABLISHED,RELATED` return traffic.
    3. Drop unsolicited inbound traffic from `<WAN_IF>` into containers (closes Docker's UFW bypass).
    4. **Block Cloud Metadata (IMDS) & link-local:** drop forwarded container traffic to `169.254.0.0/16` (IPv4) and `fe80::/10`, `fd00:ec2::254` (IPv6), plus any host/provider private LAN ranges not needed by containers.
    5. **One-way VPN valve:** allow `-i <VPN_IF>` → containers (so personal devices can reach admin-exposed dev previews over VPN), but drop `-o <VPN_IF>` and `-d <VPN_CIDR>` for NEW connections initiated from containers.
    6. For `restricted` / `offline` sandboxes, drop `-o <WAN_IF>` from those sandbox subnets so they cannot bypass the proxy or reach the internet directly.
- **UFW host barrier (fail-closed):** Insert **above** any broad `allow <SSH_PORT>/tcp` rule:
  1. `allow from 172.16.0.0/12 to <VPN_IP_V4> port 443 proto tcp` (Caddy only),
  2. when using `restricted` egress, explicitly permit only the required host-side allowlist proxy endpoint while preserving default-deny for all other host services,
  3. blanket `deny from 172.16.0.0/12 to any` (blocks host SSH, VPN UDP, DNS, and any future host listeners).
  Also allow VPN peers on `<VPN_IF>` to reach `<VPN_IP>` ports `53` (DNS) and `443` (Caddy).
- **Cache hygiene (`sandbox prune --days 14`):** Sweep old per-sandbox build caches (`cargo-sweep` / `mtime`), `uv`/`pnpm` caches, dangling images, and BuildKit cache older than 7 days (`until=168h`).
