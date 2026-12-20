---
name: bb-workspace-setup
description: "Architectural guide and setup workflow for building a secure, isolated AI coding workspace around `bb` (Desktop / Web / Mobile). Adapts automatically to the host hardware: lightweight Linux microVMs on macOS (Virtualization.framework), hardware-virtualized containers on Linux with KVM (Kata Containers / Firecracker / Incus), or hardened Docker (+ optional gVisor) with firewall-backend-aware isolation on cloud VPSs—paired with host-side short-lived Git token brokering, an authorized Unix-socket sandbox manager (`sandboxd` + `bb` plugin with auto-sleep & wake-on-message), and optional VPS hardening, private VPN, monitoring, and post-quantum backups."
---

# bb-workspace-setup — Isolated AI Coding Workspace Blueprint

Use this skill when the user wants to design and build an isolated workspace for running coding agents (Codex, Claude Code, OpenCode, Antigravity, etc.) managed through **[`bb`](https://github.com/get-bb/bb)** — on a **personal laptop**, a **bare-metal Linux workstation/server**, or a **24/7 cloud VPS**.

This skill provides **architecture, security invariants, authorization/API contracts, known pitfalls, and live verification gates** — not rigid boilerplate scripts. Always inspect the actual host first and generate idiomatic, version-accurate configs tailored to the user's exact OS, interfaces, UID, firewall backend, and tool versions.

---

## Core Architecture & Security Invariants

Preserve these five principles across every deployment (documenting any intentional local-laptop relaxations transparently):

1. **1 Project = 1 Isolated Sandbox.** Each project runs in its own sandbox (`sb-<name>`): isolated network, dedicated `/workspace`, dedicated caches, isolated per-sandbox agent auth state, non-root user (`dev`, no `sudo`), dropped privileges, and explicit CPU/RAM/PID limits. Sandboxes never see the host filesystem or sibling projects.
2. **Strongest isolation the hardware supports.**
   - On **macOS / Linux with KVM**, prefer **separate guest Linux kernels per sandbox** (Apple `container` / separate Lima `vz` VMs / Kata Containers) over shared-kernel containers.
   - On **cloud VPSs without nested KVM**, combine hardened Docker (`--cap-drop ALL`, `no-new-privileges`, `--init`, per-project bridge, optional gVisor `runsc`) with a firewall-backend-aware unidirectional valve (`iptables` `DOCKER-USER` or native `nftables`) and host-side auditing.
3. **Zero host secrets and zero control sockets inside sandboxes or `bb`.**
   - Never mount `/var/run/docker.sock`, hypervisor sockets, personal SSH keys, GitHub App `.pem` keys, or master PATs into any sandbox or into the `bb` user.
   - On multi-user Linux hosts, run `bb` as a dedicated unprivileged system user with `Require sign-in` enabled and loopback-only binding.
4. **Host-side Credential Broker (least privilege by default).**
   - New sandboxes default to `--agents none`; when enabled, each sandbox gets **isolated** writable auth state (never shared read-write across projects).
   - Git access uses **short-lived, single-repo tokens** minted on the host, mounted as a read-only directory (`:ro`) for atomic rotation, refreshed on start/timer, with previous/stopped tokens revoked immediately.
5. **Narrow, Authorized Unix-Socket Management Boundary.**
   - Lifecycle actions from `bb` (create, start, stop, sleep, wake-on-message, token rotation) go through a host-side daemon (`sandboxd`) over a Unix socket enforcing **both** strict input validation **and** host-side authorization (repo/org allowlists, global quotas, mutation audit log) — never exposing raw container/VM control sockets or arbitrary mounts/flags.

---

## Execution Safety & Verification Policy

Follow these rules on every run (fresh setup, re-run, or upgrade):

- **Plan-first & one phase per checkpoint:** Never attempt to build the entire multi-phase stack in a single uncheckpointed pass. After discovery, write a concrete plan, get explicit user approval, execute **one phase at a time**, verify it live, record progress (so subsequent phases can even run in a fresh session without context rot), and pause for confirmation before the next phase.
- **Preflight & idempotency:** Inspect existing infrastructure, ports, subnets, services, and versions before mutating anything. Preserve unrelated services and user data; make changes idempotent and reversible.
- **Rollback & resume:** Define a concrete rollback procedure before every disruptive phase (SSH, firewall, VPN, Caddy, Docker daemon). Record completed phases in the workspace passport/state file so interrupted runs resume cleanly.
- **Fail-closed:** Never silently downgrade a security invariant to work around a compatibility issue. Treat unsupported security requirements as explicit blockers unless the user approves a documented alternative and residual risk.
- **Inspect live APIs before coding:** Check installed CLI/API versions before generating configs (`bb --help`, actual `bb` host-daemon routes, installed `@get-bb/plugin-sdk` `.d.ts` types). Never guess flags, Caddy paths, or plugin hook signatures (`message.dispatch`, RPCs) from memory — if an installed API differs, stop and adapt with the user. Verify checksums/signatures for binaries installed outside OS packages, and never pass raw secrets in CLI arguments (`ps` / `auditd`).
- **Real runtime verification:** Verify effective runtime behavior — never config files alone. Run **both positive and negative** isolation tests (e.g., confirm a sandbox can reach allowed endpoints AND is denied host/sibling/IMDS/unauthorized repo access). Revalidate critical boundaries after service restarts and a full host reboot (on VPS). Never report an unverified security property as satisfied.

---

## Step 0: Hardware Discovery & Intake

Inspect the host read-only first:
- **macOS:** `uname -m`, `sw_vers`, `sysctl -n kern.hv_support`, `id -u`, installed VM/container tools (`container`, `limactl`, `orb`, `colima`, `docker`).
- **Linux:** `/etc/os-release`, `nproc`, `free -h`, `df -h`, `ip -br link`, existing listening ports (`ss -tulpn`), existing firewall (`ufw`/`nft`/`iptables`), `systemd-detect-virt`, `[ -c /dev/kvm ] && ls -l /dev/kvm`, installed runtimes (`docker`, `containerd`, `kata-runtime`, `runsc`, `incus`), and if Docker is installed, its active **firewall backend** (`docker info` / `/etc/docker/daemon.json` `firewall-backend`: `iptables` vs native `nftables`).

Then ask **at most 4 concise questions** (pre-filling recommended defaults from discovery):

1. **Isolation Driver & Egress Profile:**
   - *macOS (Apple Silicon):* Apple `container` (macOS 26+, ~1–2s per-OCI microVM) or dedicated per-project Lima (`vz`) VMs (note: OrbStack Docker/Machines and default Colima share one Linux VM/kernel across projects).
   - *Linux with KVM:* **Kata Containers** (OCI containers inside per-sandbox microVMs) or Firecracker / Incus VMs.
   - *Cloud VPS (no nested KVM):* Hardened Docker + unidirectional firewall valve (optionally with **gVisor `runsc`** if compatible with the user's stack).
   - *Egress profile:* `open` (default for personal dev), `restricted` (host allowlist proxy with anti-SSRF blocking for LLM APIs/Git/registries), or `offline` (WAN egress blocked while keeping the `bb` host-daemon link).
2. **Base Dev Stack & Agents:** runtimes to include in the base sandbox image (e.g., Python `uv`, Node/pnpm/bun, Rust, Go) and which coding agent CLIs to support (`codex`, `opencode`, `claude`, `antigravity`).
3. **Git Credential Model:** GitHub App (1h single-repo tokens with old-token revocation), self-hosted GitLab (single-project `Private` Developer PATs with instant revoke on stop), both, or local-only (`none`).
4. **Optional Remote / VPS Hardening Module** *(skip on local-only laptops)*:
   - Base OS hardening (key-only SSH + PQC KEX, UFW + Fail2ban, `qemu-guest-agent` allowlist, `auditd`, `earlyoom`, swap)
   - Private VPN (`AmneziaWG` / `WireGuard`) + internal `dnsmasq` + DNS-01 wildcard TLS + `Caddy` (`admin off`, `@vpn` vs `@docker_allowed`)
   - Observability (Telegram topic alerts + stateful watchdog) & zero-knowledge post-quantum `age` backups

---

## Step 1: Execution Plan & Approval Gate (Mandatory)

Before making **any** system changes, **stop and present a concrete Execution Plan** tailored to this host:
- Discovered host facts (OS, CPU/RAM/disk, virtualization/firewall backend, exact `<WAN_IF>` / `<VPN_IF>` / `<SSH_PORT>` / UID).
- Selected phases in execution order, explicitly calling out the **minimum viable milestone first** (e.g., core isolation + working `bb` + 1 enrolled sandbox verified live **before** layering optional Git token brokers, `sandboxd` UI plugin, monitoring, and backups).
- Rollback procedure for every disruptive phase and any preflight conflicts found.

Wait for the user to approve the plan, then execute **strictly one phase per checkpoint** (verifying and recording progress after each phase before starting the next).

---

## Execution Phases

Work sequentially — **one phase per user checkpoint** — verifying each phase live before moving on. Load each reference guide only when entering its phase:

- **Phase 0.5 — VPS Perimeter, VPN & Wildcard TLS *(Cloud VPS only; skip on local laptops)*:** read [references/vps-hardening-and-ops.md](references/vps-hardening-and-ops.md) §1–2.
  - Apply SSH key-only hardening + PQC KEX, base UFW/Fail2ban, `qemu-guest-agent` allowlist (if installed), `auditd`, private VPN (`AmneziaWG` / `WireGuard`), `dnsmasq` (`bind-dynamic`), install `caddy`, and issue DNS-01 wildcard TLS **before** configuring Docker firewall rules or finalizing Caddy routes (which depend on `<VPN_IF>`, `<VPN_IP>`, and the `caddy` user existing).
- **Phase 1 — Isolation Driver & Base Sandbox Image:** read [references/isolation-profiles.md](references/isolation-profiles.md).
  - Configure the chosen runtime, egress profile, network isolation (and firewall-backend-aware unidirectional + IMDS valve using dedicated skill-owned chains/tables + container UFW barrier on Cloud VPS), and base sandbox image with supply-chain defaults.
  - **Verify:** launch a test sandbox; run positive + negative tests confirming non-root UID, dropped privileges, zero host/sibling/IMDS/VPN-peer reachability, expected egress behavior (including anti-SSRF on `restricted` proxy), and clean `SIGTERM` shutdown.
- **Phase 2 — Host-Side Credential Broker:** read [references/credential-broker.md](references/credential-broker.md).
  - Configure isolated per-sandbox opt-in agent auth, GitHub App and/or GitLab single-repo token managers + rotation timers (revoking superseded tokens), and inside-sandbox dynamic credential wrappers.
  - **Verify:** confirm `--agents none` exposes zero credentials; verify repository isolation using the same Git transport and credentials (`git ls-remote`) for both positive (assigned repo) and negative (unrelated `Private`/`Internal` repo) tests; confirm refresh on `sandbox start` and immediate failure after revoke.
- **Phase 3 — `bb` Server, `sandboxd` & `Sandboxes` Plugin:** read [references/bb-and-sandbox-manager.md](references/bb-and-sandbox-manager.md).
  - Lock down `bb` (unprivileged user on Linux, `Require sign-in`, minimized Caddy `@docker_allowed` route allowlist on remote/proxied hosts).
  - Implement the `sandbox` CLI, `sandboxd` Unix-socket daemon (with host-side allowlists, quotas, and mutation audit logging), and `bb` `Sandboxes` plugin (telemetry, smart idle auto-sleep, `message.dispatch` wake-on-message).
  - **Verify:** enroll a sandbox's `bb host-daemon`; stop the sandbox, send a message to its `bb` thread, confirm `message.dispatch` wakes it (minting fresh Git tokens) and delivers the turn; on remote/proxied hosts, confirm a sandbox receives `403` on `bb` user/admin APIs.
- **Phase 4 — Optional VPS Observability & Post-Quantum Backups *(Cloud VPS only; skip on local laptops)*:** read [references/vps-hardening-and-ops.md](references/vps-hardening-and-ops.md) §3–4.
  - Set up stateful watchdog alerts (including `auditd` lost-event checks and failed token-revocation alerts) and zero-knowledge post-quantum `age` backups.
  - **Verify:** confirm open public ports match minimal surface, run a live backup + test restore (`PRAGMA integrity_check` on SQLite), confirm the server cannot decrypt it, and revalidate all boundaries after a reboot (`systemctl --failed` empty).

---

## Final Handoff & Security Report

Before finishing, write a concise **Workspace Passport** (`WORKSPACE.md` or `SERVER.md`, zero secrets) recording the chosen driver, egress profile, CLI usage, emergency token revocation, and backup restore command — and present a structured verification table:

| Security Invariant | Verification Method | Observed Result | Status (`PASS`/`FAIL`/`SKIP`) | Residual Risk / Remediation |
|---|---|---|---|---|
| *(e.g. Container → VPN/IMDS blocked)* | *(Live probe from test sandbox)* | *(Timeout / Dropped)* | `PASS` | *(None / note if skipped)* |
