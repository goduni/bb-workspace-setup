# Optional Cloud VPS Hardening, Private VPN, Monitoring & PQ Backups

Apply these modular layers on always-on **cloud VPSs** or remote servers. Skip on local-only laptops.

---

## 1. OS & Perimeter Hardening (Linux — Ubuntu/Debian examples; adapt for other distros)
- **Non-root admin user + lockout-safe SSH rollout:**
  - Create `<ADMIN_USER>` with Ed25519 SSH key auth and verify a **second live SSH session** succeeds before disabling root/password login.
  - Drop-in `/etc/ssh/sshd_config.d/01-hardening.conf`: `PermitRootLogin no`, `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `AuthenticationMethods publickey`, `AllowUsers <ADMIN_USER>`.
  - **PQC KEX pitfall:** Prefer `mlkem768x25519-sha256` (OpenSSH 9.9+/10+), **always keeping classical fallbacks** (e.g. `sntrup761x25519-sha512@openssh.com,curve25519-sha256`) so older clients (macOS Sequoia / iOS / Ubuntu 24.04 OpenSSH 9.6) are not locked out. Check supported algorithms via `ssh -Q kex` and always run `sudo sshd -t` before reloading.
- **UFW + Fail2ban:**
  - Discover the effective SSH listening ports (e.g. `sshd -T | grep ^port`) and preserve the active administrative access path before enabling or modifying firewall rules. Default `deny incoming`, `allow outgoing`; open **only** `<SSH_PORT>/tcp` and `<VPN_PORT>/udp` publicly. Verify a fresh SSH connection after applying changes.
  - **UFW ordering pitfall:** UFW evaluates rules top-to-bottom. Insert container-subnet rules (`allow ... 443`, then `deny from 172.16.0.0/12 to any`) **above** any broad `allow <SSH_PORT>/tcp` rule!
  - Enable `fail2ban` (`sshd` jail configured for `<SSH_PORT>`, `aggressive`, `systemd` backend + `nftables-multiport`).
- **QEMU Guest Agent Lockdown (`/etc/qemu/qemu-ga.conf`, if `qemu-guest-agent` is installed):**
  - Restrict KVM hypervisor RPCs with an explicit `allow-rpcs` allowlist (`guest-ping`, `guest-shutdown`, `guest-fsfreeze-*`, read-only info; disable `guest-exec*`, `guest-file-*`, `guest-ssh-*`, `guest-set-user-password`).
  - **Pitfall:** Remove any default `block-rpcs` line before setting `allow-rpcs` (having both causes `qemu-guest-agent` to refuse starting on QEMU 8.x–9.0, or silently subtracts allowed RPCs on QEMU 9.1+).
- **Kernel & Service Audit (`auditd`) + Stability:**
  - Log `execve`/`execveat` in interactive user sessions (`auid>=1000 && auid!=unset`) and watch critical paths (`/etc/ssh`, `/etc/sudoers.d`, `/etc/passwd`, `/etc/shadow`, VPN config, Git broker secrets, `/etc/sandboxd`, backup/notify configs).
  - **Coverage caveat:** `auid>=1000 && auid!=unset` captures interactive/SSH sessions only, **not** system daemons (`sandboxd`, `bb`) or container workloads. Complement it by:
    - logging all mutating `sandboxd` operations with sandbox name/ID to journald & security notifications,
    - monitoring `auditctl -s` `lost` events in the watchdog (so audit ring-buffer drops alert immediately),
    - never passing raw secrets/tokens as CLI arguments (use stdin or `0600` files so `auditd` `execve` logs never capture secrets), and
    - optionally shipping audit/security logs off-host for tamper-resistant forensics.
  - Enable `unattended-upgrades` with explicit `Unattended-Upgrade::Automatic-Reboot "false";`, add a `4 GiB` swapfile (`vm.swappiness=10`), `earlyoom` (protecting `sshd`/`systemd`/`journald`/`fail2ban`), `journald` `SystemMaxUse=500M`, TCP `BBR + fq`, and `fs.inotify.max_user_watches=524288`.

---

## 2. Private VPN + Internal DNS + Real Wildcard HTTPS
- **Private Overlay VPN (`AmneziaWG` or `WireGuard`):**
  - Dual-stack private subnet (`<VPN_CIDR_V4>`, `<VPN_CIDR_V6>`) on custom/obfuscated `<VPN_PORT>/udp`.
  - Generate a **unique `PresharedKey` per peer** and **delete client private keys from the server** immediately after exporting peer configs/QR codes.
- **Internal Split-DNS (`dnsmasq`):**
  - Bind strictly to `<VPN_IP_V4>` / `<VPN_IP_V6>` using **`bind-dynamic`** (critical: plain `listen-address` binds wildcard `0.0.0.0:53` and collides with `systemd-resolved`, while `bind-interfaces` fails at boot if the VPN interface isn't up yet).
  - Resolve `*.int.example.com` → `<VPN_IP_V4>` / `<VPN_IP_V6>`.
- **Real Wildcard TLS via DNS-01 (`certbot`) + `Caddy`:**
  - Install `caddy` here so the `caddy` user exists for the deploy hook (finalizing `bb` routes in Phase 3).
  - Issue `*.int.example.com` via `certbot` DNS-01 (scoped DNS-Edit API token stored `0600 root:root`).
  - Deploy hook copies certs to `/etc/caddy/certs/`, sets **`chown root:caddy` + `chmod 0640`** on the private key (avoiding `caddy` `permission denied` on renewal), and restarts Caddy.
  - **Boot-order pitfall:** Because Caddy `bind`s directly to `<VPN_IP_V4>` / `<VPN_IP_V6>`, add a systemd drop-in ordering `caddy.service` `After=<vpn-service>` (e.g. `awg-quick@awg0.service` or `wg-quick@wg0.service`) so Caddy never fails at boot with `cannot assign requested address`.

---

## 3. Lightweight Observability
Split alerts into dedicated Telegram forum topics (`Alerts`, `Security`, `Updates`, `Status`, `Backups`) or equivalent webhook channels (bot token `0600 root:root`):
- **`server-watchdog.timer` (every 5 min, stateful):** critical systemd units, disk `>=85%`, RAM `<=8%`, TLS expiry `<=14d`, `earlyoom` kills, Git token refresh/revocation failures, `certbot` / backup timer failures, `auditd` watch hits & `lost` events, `/var/run/reboot-required`.
- **Security hooks:** PAM SSH login alert (with per-IP cooldown) + `fail2ban` ban notifications + `sandboxd` mutation notifications.
- **Daily updates check & weekly digest:** pending OS/agent updates + weekly `sandbox prune --days 14` summary.

---

## 4. Zero-Knowledge Post-Quantum Daily Backups (`age >= 1.3.0`)
Ensure that **even full root compromise of the VPS cannot decrypt or destroy historical backups**:

- **Version requirement:** Hybrid post-quantum keys (`age-keygen -pq`, `age1pq1...` = `ML-KEM-768 + X25519`) require **`age >= 1.3.0`** on both your workstation and the server (Ubuntu 24.04 `apt` ships `1.1.1` without `-pq` — install an official `age >= 1.3.0` release binary with SHA-256 checksum verification).
- **Key placement:**
  - Generate the keypair **locally on your workstation** (`age-keygen -pq -o ~/.config/age/vps-backup.key && chmod 600 ...`).
  - Copy **only** the public recipient key (`age1pq1...`) to the server at `/etc/server-backup/recipient.pub` (`0600 root:root`).
- **Immutability / deletion protection:** Store backups on an append-only / write-only target (e.g., S3/R2 bucket with **Object Lock / versioning** and write-only credentials, or a Telegram channel/group where the bot cannot delete historical messages >48h / lacks delete permission) so a compromised VPS cannot wipe past backups.
- **Scope & unpushed Git work policy:** Lightweight daily config backups capture consistent online SQLite snapshots (`sqlite3 -cmd ".timeout 5000" ... ".backup ..."`) of `bb.db` and plugin DBs, `/etc` configs, systemd units, `/usr/local/bin/sandbox*` & `/usr/local/sbin` scripts, base image build files, and per-sandbox `meta.json` — **excluding** bulky build caches and `/workspace` git repos. State this explicitly: push WIP branches to remote Git regularly, or enable an optional encrypted `/workspace` git-bundle/diff backup if uncommitted local work must also be covered.
- **Streamed encryption (no plaintext tarball on disk, fail-loud pipeline):**
  Run with `set -euo pipefail` (or check every stage exit code in Python) so a `tar` or `zstd` failure never exits `0` via `age` and ships a corrupt/empty archive:
  `tar -cf - ... | zstd -T0 -9 | age -R /etc/server-backup/recipient.pub` *(uppercase **`-R`** for recipient file path; `-r` expects a literal key string)*.
- **Mandatory restore & integrity verification:** Periodically (and immediately after initial setup) test a real restore on your local workstation and run `sqlite3 bb.db "PRAGMA integrity_check;"` to confirm backups are actually recoverable:
  ```bash
  # Single file (or replace `cat backup.age` with `cat backup.age.part*` if split):
  cat backup-YYYY-MM-DD_HHMMZ.tar.zst.age | age -d -i ~/.config/age/vps-backup.key | zstd -dc | tar -xvf -
  ```
