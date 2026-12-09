## justfixit.AI

**Autonomous, cryptographically signed computer repair for everyone.**

Your computer breaks. You click **Just Fix It**. The local Rust agent scans your machine, matches a **cryptographically signed JFX fix package** first (only falling back to AI if no certified JFX package matches), previews the exact steps for your consent, creates a pre-fix backup/snapshot, executes **pure-Rust native actions** (never arbitrary AI-generated shell commands), verifies the outcome, and rolls back automatically if anything goes wrong.

---

### Open-Source Repositories (Apache-2.0)

JustFixIt follows an **open-core** model (copyright/IP holder: **JustFixIt.AI LLC**; brand names, logos, and mascot artwork are reserved under `TRADEMARKS.md`):

- **[`justfixit-agent`](https://github.com/JustFixIt-AI/justfixit-agent)** — Reference Rust local agent, native JFX runtime (`justfixit-jfx`), pure-Rust Windows/macOS remediation actions, RAG/SQLite search, snapshot/rollback engine, and Tauri 2 desktop app
- **[`justfixit-jfx`](https://github.com/JustFixIt-AI/justfixit-jfx)** — JFX declarative fix language schema (50 typed operations), parser, validator, `--dry-run` CLI, signing helpers, shared types, and optional AI provider router
- **[`justfixit-mcp`](https://github.com/JustFixIt-AI/justfixit-mcp)** — Model Context Protocol (MCP) server exposing JustFixIt diagnostics and consent-gated repair tooling to AI assistants
- **[`justfixit-cloud-ce`](https://github.com/JustFixIt-AI/justfixit-cloud-ce)** — Self-hostable Apache-2.0 Community Edition `/api/v1/*` management server (Docker Compose & BYO-GCP Cloud Run Free Tier), BYO Ed25519 catalog tools, and JavaScript/TypeScript & Python SDKs

![JustFixIt.AI Open-Core Ecosystem Architecture](images/justfixit-ecosystem-architecture.jpg)

---

### Release Status, Download & Network Behavior

**Release status (matches [`RELEASE_STATUS.md`](https://github.com/JustFixIt-AI/justfixit-agent/blob/main/docs/public/RELEASE_STATUS.md)):**

- **Wave 1 Public Preview (live today):** Source repositories (`justfixit-agent`, `justfixit-jfx`, `justfixit-mcp`, `justfixit-cloud-ce`) are published as curated Apache-2.0 snapshots, with `v0.1.0` Public Preview releases published on `justfixit-jfx`, `justfixit-mcp`, and `justfixit-cloud-ce`.
- **Wave 2 General Availability (pending before end-user installer launch):** Signed and notarized desktop installers — Windows `.exe`/`.msi` (Authenticode) and macOS `.dmg`/`.pkg` (Apple Developer ID + notarization) — plus hosted verified local `Phi-4` / `Phi-4-mini` GGUF model weights and live Windows 11 Chaos/Apply-Undo hardware QA remain Wave 2 GA gates.
- **Platform priority:** **Windows 10/11 first → macOS (Apple Silicon & Intel) second → Linux.**

- **From source today (safe offline preview & tests):**
  - Try the JFX authoring toolkit (dry-run is the default — zero changes to your machine unless `--execute`, signature verification, and interactive human confirmation are all satisfied):
    ```bash
    git clone https://github.com/JustFixIt-AI/justfixit-jfx.git
    cd justfixit-jfx && corepack enable && pnpm install --frozen-lockfile && pnpm build
    pnpm --filter @justfixit/jfx-lang exec node --import tsx/esm \
      ../../docs/public/examples/check-jfx-example.mjs --dry-run
    ```
  - Build & test the Rust JFX engine and local agent:
    ```bash
    git clone https://github.com/JustFixIt-AI/justfixit-agent.git
    cd justfixit-agent/packages/local-agent && cargo test -p justfixit-jfx --locked
    ```

- **Default network calls vs. offline / local-only mode (matches [`justfixit-agent/README.md`](https://github.com/JustFixIt-AI/justfixit-agent#how-it-talks-to-the-rest-of-justfixit)):**
  - **Standard official desktop builds contact maintainer hosts by default** for: shell self-updates (`updates.justfixit.ai/latest.json`), first-run agent/catalog bootstrap (`justfixit.ai/downloads/manifest.json`), optional remote desktop config (`api.justfixit.ai/config/desktop.json`, falling back to bundled defaults), and periodic verified catalog sync. Cloud diagnosis, outcome telemetry, sign-in, and hosted billing are optional (telemetry and background auto-fix default to **OFF**; community builds built with `VITE_JUSTFIXIT_COMMUNITY_BUILD=true` hide hosted billing UI).
  - **Zero-egress / offline-capable operation:** Set `JUSTFIXIT_LOCAL_ONLY=1` (or enable **Local-only mode** in Desktop Settings) to block all outbound requests to maintainer hosts (updater, bootstrap manifest, remote config, catalog sync, telemetry/Sentry, auth refresh, billing, and remote model downloads). Locally cached cryptographically verified JFX packages (`Ed25519` v1 and Hybrid PQC v2 `ML-DSA-87 + ECDSA P-384`), the `jfx` CLI, self-hosted `justfixit-cloud-ce`, and optional local Ollama / GGUF inference run offline or with BYOK providers.

---

### How You Can Help

1. **Submit JFX fix packages** for repeatable Windows and macOS issues to [`justfixit-jfx`](https://github.com/JustFixIt-AI/justfixit-jfx).
2. **Test on real Windows 10/11 and macOS machines** (use a VM for live repairs) and open reproducible **GitHub Issues**.
3. **Expand pure-Rust native actions & OS scanners** in [`justfixit-agent`](https://github.com/JustFixIt-AI/justfixit-agent).
4. **Harden JFX tooling & MCP integrations** in [`justfixit-jfx`](https://github.com/JustFixIt-AI/justfixit-jfx) and [`justfixit-mcp`](https://github.com/JustFixIt-AI/justfixit-mcp).
5. **Audit security boundaries** (Ed25519 trust anchor, denied paths, symlink/reparse guards, elevation) and report issues privately via [SECURITY.md](https://github.com/JustFixIt-AI/.github/blob/main/SECURITY.md).

---

### How to Submit a JFX Fix Package

1. Fork & clone [`JustFixIt-AI/justfixit-jfx`](https://github.com/JustFixIt-AI/justfixit-jfx) and run `pnpm install && pnpm build`.
2. Copy `docs/public/examples/preview.jfx.json` and define `diagnostics`, `prerequisites`, `execution.steps` (from the 50 typed JFX operations only — no raw shell scripts), `rollback.steps`, and `verification.success_criteria`.
3. Preview safely with `--dry-run`: `pnpm --filter @justfixit/jfx-lang cli --dry-run "$PWD/my-fix.jfx.json"`.
4. Open a pull request **unsigned** (include `signatures.content_hash` only) with a DCO sign-off (`git commit -s`). Maintainers review, test on target OSes, and co-sign accepted fixes with the official Ed25519 key.

---

### Which Licenses You Submit Under

No CLA is required — every commit simply carries a [Developer Certificate of Origin (DCO 1.1)](https://developercertificate.org/) `Signed-off-by:` trailer (`git commit -s`):

| Contribution | License | Notes |
| --- | --- | --- |
| Source code, Rust agent, desktop UI, JFX engine/CLI, MCP server, Cloud CE, SDKs, docs, test fixtures | **Apache License 2.0** | Standard permissive OSS license (`LICENSE` + `NOTICE` in each repo) |
| Community JFX fix packages for the curated fix catalog | **CC BY-SA 4.0** | Attribution-ShareAlike 4.0 (`LICENSE-CC-BY-SA-4.0` + `docs/public/CATALOG_LICENSE_POLICY.md` in each repo) — keeps community fixes open for everyone |
| JustFixIt name, logo, and mascot artwork | **Reserved** (`TRADEMARKS.md`) | Not licensed under Apache-2.0; forks must replace brand assets |
| Hosted platform & cloud services (`api.justfixit.ai`, portals, billing) | **Proprietary** | Closed source; user diagnostics and private data stay private |

---

### Security & Contact

- **Vulnerability reporting:** See [SECURITY.md](https://github.com/JustFixIt-AI/.github/blob/main/SECURITY.md) — use GitHub Private Vulnerability Reporting or email `security@justfixit.ai`.
- **Contributing guide:** [CONTRIBUTING.md](https://github.com/JustFixIt-AI/.github/blob/main/CONTRIBUTING.md)
- **Website:** [justfixit.ai](https://justfixit.ai) · **Contact:** `hello@justfixit.ai`
