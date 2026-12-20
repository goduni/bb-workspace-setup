# Host-Side Credential Broker

**Rule:** Sandboxes never hold long-lived master credentials, and writable auth state is never shared across sibling sandboxes. Master keys stay strictly on the host (`0600 root:root` on Linux; user Keychain / `0700` outside sandbox mounts on macOS).

---

## 1. Isolated Opt-In Agent Auth (`--agents`)
- Default `sandbox new <name>` to **`--agents none`** (least privilege).
- **No shared writable auth directories across sandboxes:** Mounting a single host directory like `_agent-auth/codex` read-write into multiple sandboxes creates a cross-project lateral channel (a compromised sandbox can tamper with config, hooks, or tokens read by sibling sandboxes).
- **Preferred patterns (pick based on provider CLI behavior):**
  1. **Per-sandbox isolated writable auth state (`<SANDBOX_BASE>/<name>/agent-auth/<provider>/`):** each sandbox gets its own private writable auth directory (either logged in independently per sandbox or cloned from a host seed on creation, owned by that sandbox's `dev` UID). Compromising one sandbox cannot tamper with another sandbox's auth state or CLI config.
  2. **Host-side brokered `:ro` tokens (where the provider supports short-lived API tokens / env files):** host refreshes tokens into a read-only directory mounted `:ro` into the sandbox.
- If a user explicitly chooses a shared writable host auth folder for convenience on a personal machine, require explicit opt-in and record the cross-sandbox tampering risk as a **residual risk** in the final security report.
- Support live updates (`sandbox update <name> --add-agent / --remove-agent / --agents none`) without losing `/workspace` or `bb` `host_id`.

---

## 2. Scoped GitHub Access (GitHub App — 1-Hour Single-Repo Tokens)
Avoid personal SSH keys or classic PATs (which expose every repository on the account).

- **Host setup:**
  1. Create a private **GitHub App** with minimal repo permissions (`Contents: R/W`, `Pull requests: R/W`, `Issues: R/W`, `Metadata: RO`) and install it on target repos. *(Note: GitHub App IP allow lists only enforce restrictions on GitHub Enterprise Cloud organizations, not personal accounts.)*
  2. Store the App private key (`.pem`), `APP_ID`, and `INSTALLATION_ID` strictly on the host (`0600 root:root`). Never mount into sandboxes.
- **Host token manager (`sandbox-git-token`):**
  - Signs a short-lived JWT and calls `POST /app/installations/<INSTALLATION_ID>/access_tokens` with `{"repositories": ["<repo_name>"]}`. **Pitfall:** GitHub's API requires the **bare repo name** without `owner/` (passing `owner/repo` returns `422`); validate and strip the owner prefix on the host.
  - Writes the new token atomically (`mktemp` → `chmod 0640` + `chgrp <DEV_GID>` → `mv` on Linux; user-owned `0600` aligned with VirtioFS UID mapping on single-user macOS) into `<SANDBOX_BASE>/<name>/git-auth/token`.
  - **Pitfall:** Always bind-mount the **directory** (`.../git-auth:/git-auth:ro`), **never** the single file directly — single-file bind mounts pin the old inode and break atomic `mv` rotation!
  - **Revoke superseded tokens on rotation:** A 40-minute rotation timer leaves the previous 60-minute token valid for ~20 minutes unless revoked. Immediately after atomically writing the new token (keeping at most a few seconds of overlap for in-flight git ops), revoke the **previous** token via `DELETE /installation/token` (authenticating with the old token). Retry transient network errors and emit a monitoring alert if revocation fails.
  - Timer every **40 minutes** refreshes tokens **only for running sandboxes** and exits non-zero on failure so monitoring alerts immediately.
  - **Lifecycle coupling:** `sandbox start` (including `wake-on-message` after sleep) **must mint a fresh GitHub token** before starting the container so waking a sandbox that slept `>1h` never hits `401 Unauthorized`. On `sandbox stop` / `sandbox rm`, immediately revoke the active token via `DELETE /installation/token` and delete the host token file.
- **Inside-sandbox dynamic wrappers:**
  - Configure Git's `credential.helper` script (`sandbox-git-cred`) to read `/git-auth/token` dynamically on every `git` call using `username=x-access-token` for GitHub App installation tokens (never bake tokens into `.git/config` or container env vars).
  - Wrap `gh` to inject `GH_TOKEN` only when `/git-auth/token` exists and is non-empty (fail gracefully if no GitHub repo is attached).

---

## 3. Scoped Self-Hosted GitLab Access (Single-Project Developer PATs)
- **Host setup:** Create a host-only provisioning **Personal Access Token** (`0600 root:root`, never mounted into sandboxes) — GitLab forbids Group Access Tokens from creating other project/group/personal access tokens, so the API strictly requires a PAT. Use a **Fine-Grained PAT** scoped to Project Access Token management when confirmed supported by the installed GitLab version; otherwise use a classic host-only `api` PAT on a dedicated service/admin account.
- **Visibility pitfall (`Internal` projects!):** On self-hosted GitLab, a Project Access Token's bot user is a regular non-external user by default — meaning **it can read ANY project on the GitLab instance whose visibility is `Internal`**, not just its own project!
  - Keep all non-public GitLab projects set to **`Private`** (never `Internal` on instances shared with sandbox bots), or configure GitLab external-user isolation if available.
  - **Mandatory verification test (same Git transport):** Verify repository isolation using the **same Git transport and credentials** for both positive and negative tests (e.g., `git ls-remote` succeeds on the assigned repository and fails on an unrelated `Private` or `Internal` repository) — do not rely on REST API checks alone, since Git and API permissions can differ.
- **Host token manager (`sandbox-gitlab-token`):**
  - URL-encode `<group/project>` (`%2F`) before interpolating into GitLab API URLs, and reject `.`/`..`/leading `-`.
  - `mint`: calls `POST /api/v4/projects/<encoded>/access_tokens` **with an explicit `expires_at` date** (omitting `expires_at` allows GitLab to default to up to 365 days) to issue a **`Developer` (`access_level=30`) Project Access Token** scoped to that single project (`read_repository`, `write_repository`; make `api` scope opt-in if `glab`/MR automation is needed, since `api` can trigger CI pipelines). Writes atomically (`0640 root:<DEV_GID>` on Linux; user-owned `0600` on macOS) into `<SANDBOX_BASE>/<name>/gitlab-auth/token` and tracks `token_id` on the host.
  - **Server-enforced TTL (`expires_at`) + host rotation:** Always set the shortest practical server-enforced expiration date (`expires_at`) that covers the rotation interval plus a safety margin (remembering GitLab expires tokens at midnight UTC). Never rely solely on host-side revocation for token expiry. Because `expires_at` has date-level granularity, enforce shorter **4-hour rotation** via the host timer (`refresh-all`, running sandboxes only), which immediately revokes the previous `token_id` after rotating (with retries and failure alerts).
  - **Lifecycle coupling:** `sandbox start` mints a fresh token; `sandbox stop` (including idle auto-sleep) and `sandbox rm` **immediately revoke** the active `token_id` and delete the host file.
- **Inside-sandbox wrappers:** `sandbox-git-cred` routes GitLab hosts to `/gitlab-auth/token` and `github.com` to `/git-auth/token`; wrap `glab` (if installed in the image) to read `/gitlab-auth/token` dynamically when present.
