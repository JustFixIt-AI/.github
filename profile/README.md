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

### How to Download & Use

**Platform priority:** **Windows 10/11 first → macOS (Apple Silicon & Intel) second → Linux.**

- **Prebuilt installers (coming at launch):** Signed Windows (`.exe` / `.msi`) and macOS (`.dmg`) installers will be published under **GitHub Releases**.
- **From source today (safe offline preview & tests):**
  - Try the JFX authoring toolkit (zero changes to your machine):
    ```bash
    git clone https://github.com/JustFixIt-AI/justfixit-jfx.git
    cd justfixit-jfx && corepack enable && pnpm install --frozen-lockfile && pnpm build
    pnpm --filter @justfixit/jfx-lang exec node --import tsx/esm \
      ../../docs/public/examples/check-jfx-example.mjs --dry-run
    ```
  - Build & test the Rust JFX engine:
    ```bash
    git clone https://github.com/JustFixIt-AI/justfixit-agent.git
    cd justfixit-agent/packages/local-agent && cargo test -p justfixit-jfx --locked
    ```
- **Offline / BYOK ready:** Known problems match locally against cached Ed25519-verified JFX packages with no cloud call; optional AI fallback supports local Ollama / GGUF or your own provider key.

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
| Community JFX fix packages for the curated fix catalog | **CC BY-SA 4.0** | Attribution-ShareAlike 4.0 — keeps community fixes open for everyone |
| JustFixIt name, logo, and mascot artwork | **Reserved** (`TRADEMARKS.md`) | Not licensed under Apache-2.0; forks must replace brand assets |
| Hosted platform & cloud services (`api.justfixit.ai`, portals, billing) | **Proprietary** | Closed source; user diagnostics and private data stay private |

---

### Security & Contact

- **Vulnerability reporting:** See [SECURITY.md](https://github.com/JustFixIt-AI/.github/blob/main/SECURITY.md) — use GitHub Private Vulnerability Reporting or email `security@justfixit.ai`.
- **Contributing guide:** [CONTRIBUTING.md](https://github.com/JustFixIt-AI/.github/blob/main/CONTRIBUTING.md)
- **Website:** [justfixit.ai](https://justfixit.ai) · **Contact:** `hello@justfixit.ai`
