# bb-workspace-setup

An **architecture-first agent skill** for building a **safe, isolated AI coding workspace around [`bb`](https://github.com/get-bb/bb)** — from a local Apple Silicon MacBook or KVM Linux workstation to a hardened 24/7 cloud VPS.

> **Why a skill instead of brittle install scripts?** Hardcoded shell scripts and Dockerfiles break across distros, interface names (`eth0` vs `ens3` vs `awg0`), Docker firewall backends (`iptables` vs `nftables`), UIDs, and fast-moving CLI versions. This skill gives your coding agent the **architecture, security invariants, authorization/API contracts, real-world pitfalls, and positive/negative verification gates** — so the agent inspects your actual machine and builds clean, idiomatic configs tailored to your exact setup.

---

## Use

### Option 1 — Just ask your agent
Paste this into Codex, Claude Code, OpenCode, Antigravity, or any Agent Skills-compatible coding agent:

```text
Use the bb-workspace-setup skill from https://github.com/goduni/bb-workspace-setup to set up an isolated bb workspace on this machine.
```

### Option 2 — Install the skill locally
```bash
# Via Agent Skills CLI (Codex, Claude Code, OpenCode, Antigravity, Cursor, etc.)
npx skills add goduni/bb-workspace-setup

# Or install manually into ~/.agents/skills/
git clone https://github.com/goduni/bb-workspace-setup.git /tmp/bb-workspace-setup \
  && mkdir -p ~/.agents/skills \
  && cp -r /tmp/bb-workspace-setup/.agents/skills/bb-workspace-setup ~/.agents/skills/ \
  && rm -rf /tmp/bb-workspace-setup
```

Then start a session with your coding agent and ask:
> *"Use the `bb-workspace-setup` skill to set up an isolated `bb` workspace on this machine."*

The agent will inspect your hardware, ask **4 scoping questions** (isolation driver & egress profile, dev stack, Git token model, optional VPS hardening), and present a **concrete phase-by-phase plan** before changing anything — then execute **one phase per approval checkpoint** (starting with a minimal working slice before layering optional brokers, plugins, and backups), ending with a structured `PASS / FAIL / SKIP` security report.

> **Tip:** On an existing or production host, take a VPS snapshot or test in a disposable VM first. Each phase records progress so you can even run subsequent phases in fresh agent sessions without context rot.

---

## Architecture Overview

```mermaid
flowchart LR
    subgraph Devices["Your Devices (Desktop / Mobile / Web)"]
        UI["bb Client"]
    end

    subgraph Host["Host Machine (Laptop / Home Server / Cloud VPS)"]
        Caddy["Caddy HTTPS (VPN-only, admin off)"]
        BB["bb Server (unprivileged user, Require sign-in)"]
        Broker["Host Credential Broker (1-repo Git tokens, per-sandbox agent auth)"]
        Daemon["sandboxd (Unix socket 0660, allowlist + quotas + audit)"]
    end

    subgraph Sandboxes["Isolated Per-Project Sandboxes (1 project = 1 sandbox)"]
        SB1["sb-project-a (microVM / Kata / hardened container)"]
        SB2["sb-project-b (microVM / Kata / hardened container)"]
    end

    UI -->|"Localhost or Private VPN + TLS"| Caddy --> BB
    BB -->|"Unix socket (no Docker/VM socket)"| Daemon
    Daemon -->|"Lifecycle + auto-sleep + wake"| SB1
    Daemon -->|"Lifecycle + auto-sleep + wake"| SB2
    Broker -->|"Read-only :ro dir with rotated tokens"| SB1
    Broker -->|"Read-only :ro dir with rotated tokens"| SB2
    SB1 -.->|"Minimal bb host-daemon routes ONLY"| Caddy
    SB2 -.->|"Minimal bb host-daemon routes ONLY"| Caddy
```

## Hardware-Adaptive Isolation Profiles

The skill profiles your host first and recommends the strongest isolation tier available:

| Host Type | Recommended Isolation Driver | Isolation Boundary |
|---|---|---|
| **macOS (Apple Silicon)** | Apple `container` *(macOS 26+)* for ~1–2s per-OCI microVMs, or dedicated per-project **Lima (`vz`)** VMs | Dedicated Linux guest kernel per sandbox *(note: OrbStack Docker/Machines and default Colima share one Linux VM/kernel across projects)* |
| **Linux Desktop / Bare-Metal (KVM)** | **Kata Containers** (or Firecracker microVMs / Incus VMs) | Hardware-virtualized OCI containers with a separate guest kernel per sandbox |
| **Cloud VPS (no nested KVM)** | Hardened Docker (`--cap-drop ALL`, `no-new-privileges`, `--init`, per-project bridge) + firewall-backend-aware unidirectional valve (+ optional **gVisor `runsc`**) | Defense-in-depth Linux namespaces (or userspace kernel) + strict network & credential boundaries |

---

## What's Inside

Everything lives in a single self-contained skill folder [`.agents/skills/bb-workspace-setup/`](.agents/skills/bb-workspace-setup/):

- [`SKILL.md`](.agents/skills/bb-workspace-setup/SKILL.md) — Interactive workflow, `Execution Safety & Verification Policy` (preflight, idempotency, rollback, fail-closed, resume, post-reboot checks), 4 scoping questions, phased rollout, and structured final security report.
- [`references/isolation-profiles.md`](.agents/skills/bb-workspace-setup/references/isolation-profiles.md) — macOS `Virtualization.framework` (Apple `container` / separate Lima VMs vs shared-VM OrbStack/Colima), Linux KVM Kata/Firecracker, Cloud VPS hardened Docker + optional gVisor, `default-address-pools`, `iptables` vs native `nftables` unidirectional + IMDS firewall valve, selectable egress profiles (`open` / `restricted` / `offline`), UID/bind-mount hygiene.
- [`references/credential-broker.md`](.agents/skills/bb-workspace-setup/references/credential-broker.md) — Opt-in `--agents none` default with isolated per-sandbox agent auth, GitHub App 1h single-repo tokens (revoking superseded tokens on rotation & stop), self-hosted GitLab Developer PATs (`Private` visibility & negative cross-project test), atomic `:ro` directory mounts & dynamic CLI wrappers.
- [`references/bb-and-sandbox-manager.md`](.agents/skills/bb-workspace-setup/references/bb-and-sandbox-manager.md) — Unprivileged `bb`, minimized Caddy `@docker_allowed` route allowlist (`admin off`), `sandbox` CLI + `sandboxd` Unix-socket contract with host-side authorization (repo/org allowlists, global quotas, mutation audit log), `Sandboxes` plugin UX (telemetry, smart idle auto-sleep, `message.dispatch` wake-on-message).
- [`references/vps-hardening-and-ops.md`](.agents/skills/bb-workspace-setup/references/vps-hardening-and-ops.md) — Optional Cloud VPS module: lockout-safe SSH PQC hardening, UFW/Fail2ban, `qemu-guest-agent` allowlist, `auditd` (interactive + daemon audit, lost-event monitoring, no-secret-in-argv), AmneziaWG/WireGuard + `dnsmasq` (`bind-dynamic`) + DNS-01 wildcard TLS, Telegram watchdog, and zero-knowledge post-quantum `age` (`>= 1.3.0`, `ML-KEM-768 + X25519`) backups with test restore & immutability guidance.

---

## Honest Threat Model & Trade-offs

This blueprint optimizes for **limiting blast radius** when a coding agent runs untrusted code, builds dependencies, or hits a prompt injection:

### What is mitigated
- **Cross-project & host escape:** Every project lives in its own sandbox with its own network, `/workspace`, build caches, and isolated agent auth state. Neither sandboxes nor `bb` receive Docker/VM sockets or host secrets.
- **Credential blast radius:** GitHub App private keys and GitLab master PATs stay strictly on the host (`0600 root:root`). Sandboxes get short-lived single-repo tokens in `:ro` directories; old tokens are revoked on rotation and stopping a sandbox drops runtime RAM to zero and revokes active tokens.
- **Control-plane hijacking from inside a sandbox:** On remote Linux hosts, Caddy's minimized `@docker_allowed` allowlist blocks sandboxes from hitting `bb`'s user/admin APIs (`/api/v1/threads*`, `/api/v1/hosts*`, `/api/v1/access*`), permitting only the minimal required host-daemon routes and `/health`.
- **Backup compromise:** On remote VPSs, backups are encrypted with a post-quantum `age` **public key** (`ML-KEM-768 + X25519`) and stored on write-only/immutable remote targets; even full root compromise of the VPS cannot decrypt or wipe historical backups.

### Explicit trade-offs
- **Selectable egress (default `open`):** Outbound internet stays open by default so package managers, docs, and LLM APIs work smoothly; switch to `restricted` (anti-SSRF allowlist proxy) or `offline` (WAN egress blocked while keeping the `bb` host-daemon link) for sensitive workloads.
- **Local macOS single-user simplification:** On a personal Mac where `bb` and `sandboxd` run under your regular desktop user, `bb` shares that user's OS privileges unless you separate users/proxies. The primary local gain is isolating coding agents inside microVMs away from `$HOME`, `~/.ssh`, and sibling repos.
- **Opt-in agent OAuth (`--agents`):** Each sandbox receives its own isolated writable auth copy (preventing cross-sandbox tampering), though compromising that sandbox still grants use of that provider account until revoked. Keep `--agents none` as the default.
- **Public key-only SSH (`<SSH_PORT>/tcp`) on VPS:** Kept open as an out-of-band rescue path in case VPN breaks (mitigated by key-only auth, Fail2ban, PAM alerts, and `auditd`). Close `<SSH_PORT>/tcp` on WAN if your provider has a reliable serial console.
- **Shared kernel on non-KVM cloud VPSs:** Standard Docker shares the host kernel; prefer macOS microVMs or Linux KVM + Kata Containers wherever hardware virtualization is available.

## License

MIT
