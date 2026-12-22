## JustFixIt.AI

**Autonomous, cryptographically signed computer repair — zero arbitrary shell, explicit consent, automatic rollback.**

Your computer breaks. The local Rust agent scans your machine, matches a **cryptographically signed JFX 1.0 fix package** first (only falling back to AI if no certified package matches), previews the exact steps for your explicit consent, captures a pre-fix OS snapshot, executes **pure-Rust native actions** (never AI-generated shell commands), re-scans to verify the fix, and rolls back automatically if anything fails.

> **Current Status — Canonical Open-Source Developer & Security Preview (`v0.3.0-preview`):** All four public Apache-2.0 repositories are now canonical public-first repositories with public PRs, commit history, and green cross-platform CI. GitHub-hosted release workflows and SLSA build provenance attestations (`actions/attest-build-provenance`) are rolling out alongside our [`CODE_SIGNING_POLICY.md`](https://github.com/JustFixIt-AI/justfixit-agent/blob/main/CODE_SIGNING_POLICY.md) for free open-source Windows code signing (SignPath Foundation) and Apple Developer ID macOS notarization. Older `v0.1.0` preview tags have been retired — use **`v0.3.0-preview`** or `main`.

---

### See It In 30 Seconds

**1. Preview a safe JFX 1.0 repair plan (dry-run default — zero changes to your machine)**

```bash
git clone https://github.com/JustFixIt-AI/justfixit-jfx.git
cd justfixit-jfx && corepack enable && pnpm install --frozen-lockfile && pnpm build
pnpm --filter @justfixit/jfx-lang exec node --import tsx/esm \
  ../../docs/public/examples/check-jfx-example.mjs --dry-run
```

**2. Run the Rust JFX engine & local agent unit tests**

```bash
git clone https://github.com/JustFixIt-AI/justfixit-agent.git
cd justfixit-agent/packages/local-agent && cargo test -p justfixit-jfx --locked
```

**3. Connect JustFixIt to Claude Desktop, Claude Code, Cursor, or OpenClaw (MCP)**

After building `justfixit-mcp` (see [`justfixit-mcp/README.md`](https://github.com/JustFixIt-AI/justfixit-mcp#quick-start)), add it to your MCP client config (example for stdio):

```json
{
  "mcpServers": {
    "justfixit": {
      "command": "node",
      "args": ["/path/to/justfixit-mcp/packages/mcp-server/dist/index.js"],
      "env": {
        "JUSTFIXIT_API_URL": "http://127.0.0.1:8080",
        "JUSTFIXIT_API_KEY": "jfx_your_local_cloud_ce_key"
      }
    }
  }
}
```

MCP execution is fail-closed: it requires interactive consent elicitation and never accepts caller-asserted bypasses.

---

### Open-Source Repositories (Apache-2.0)

JustFixIt follows an **open-core** model (copyright/IP holder: **JustFixIt LLC**; brand names, logos, and mascot artwork are reserved under `TRADEMARKS.md`; Terms, Privacy & Legal FAQ at **[legal.justfixit.ai](https://legal.justfixit.ai)**):

- **[`justfixit-agent`](https://github.com/JustFixIt-AI/justfixit-agent)** (`v0.3.0-preview`) — Cross-platform Rust local agent (Windows, macOS, Linux), native JFX runtime (`justfixit-jfx`), pure-Rust native actions, browser scareware/hijack & PUP/persistence scanners, Minecraft crash fixer + undo CLI, OS snapshot/rollback engine (APFS / VSS / LVM / Btrfs), and Tauri 2 desktop app
- **[`justfixit-jfx`](https://github.com/JustFixIt-AI/justfixit-jfx)** (`v0.3.0-preview`) — JFX 1.0 declarative fix language schema (**52 typed operations**), parser, validator, RFC 8785 JCS canonicalization, `--dry-run` CLI, Ed25519 v1 + Hybrid PQC v2 (`ML-DSA-87 + ECDSA P-384` / `SHA-384`) signing helpers, shared types, and AI provider router
- **[`justfixit-mcp`](https://github.com/JustFixIt-AI/justfixit-mcp)** (`v0.3.0-preview`) — Model Context Protocol (MCP) server exposing JustFixIt diagnostics and fail-closed, consent-gated repair tooling to AI assistants and desktop agent frameworks
- **[`justfixit-cloud-ce`](https://github.com/JustFixIt-AI/justfixit-cloud-ce)** (`v0.3.0-preview`) — Self-hostable Apache-2.0 Community Edition `/api/v1/*` management server (Docker Compose & BYO-GCP Cloud Run Free Tier), signed catalog tools, and JavaScript/TypeScript & Python SDKs

![JustFixIt.AI Open-Core Ecosystem Architecture](images/justfixit-ecosystem-architecture.jpg)

---

### Highlights in `v0.3.0-preview`

- **Zero-shell safety & cryptographic trust:** 52 typed JFX 1.0 operations with TS/Rust validator parity, RFC 8785 JCS duplicate-key rejection, **Ed25519 v1 + Hybrid PQC v2 (`ML-DSA-87 + ECDSA P-384` / `SHA-384`)** verification, and signed revocation lists.
- **Fail-closed consent & OS isolation:** Single-use elevated consent proofs with nonce replay protection, OS-native auth prompts, background auto-fix default **OFF**, fail-closed MCP elicitation, and strict `local_only` zero-egress enforcement.
- **Real pre-fix snapshots & post-fix verification:** State capture and rollback across APFS (macOS), VSS/System Restore (Windows), and LVM/Btrfs (Linux), paired with originating-check re-scans and automatic rollback on confirmed failure.
- **Everyday diagnostic & cleanup scanners:** Multi-profile browser Web Push scareware and policy/PAC/`.lnk` hijack detectors, 3-tier PUP/bloatware scanner, persistence & CodeSign audit with AV/EDR escalation boundary, Bluetooth/audio/display detectors, and Minecraft modpack repair + undo CLI.
- **Self-hosted Community Edition:** Validated package signing/verification in `justfixit-cloud-ce`, rate-limited `/api/v1/auth/verify` for native agent MCP interop, and bundled starter-catalog support.

---

### Release Status & Network Behavior

**Release status (matches [`RELEASE_STATUS.md`](https://github.com/JustFixIt-AI/justfixit-agent/blob/main/docs/public/RELEASE_STATUS.md)):**

- **Canonical Open-Source Preview (`v0.3.0-preview`, live today):** All four repositories (`justfixit-agent`, `justfixit-jfx`, `justfixit-mcp`, `justfixit-cloud-ce`) are canonical Apache-2.0 repositories with public GitHub Actions CI, secret scanning, governance/maintainer docs, and CycloneDX SBOM / third-party notices. Older `v0.1.0` tags were removed because they carried unsafe defaults.
- **Code Signing & Installers:** See [`justfixit-agent/CODE_SIGNING_POLICY.md`](https://github.com/JustFixIt-AI/justfixit-agent/blob/main/CODE_SIGNING_POLICY.md) and [`GOVERNANCE.md`](https://github.com/JustFixIt-AI/justfixit-agent/blob/main/GOVERNANCE.md). Free Windows code signing is planned via the SignPath Foundation open-source program; macOS installers use Apple Developer ID + notarization; all releases attach `SHA256SUMS.txt` and SLSA provenance (`actions/attest-build-provenance`).
- **General Availability (pending before end-user installer launch):** Signed Windows `.exe`/`.msi` and signed/notarized macOS `.dmg`/`.pkg` installers, hosted verified local `Phi-4` / `Phi-4-mini` GGUF model weights, and live Windows 11 Chaos/Apply-Undo hardware QA.
- **Platform priority:** **Windows 10/11 first → macOS (Apple Silicon & Intel) second → Linux.**
- **Default network calls vs. zero-egress mode:** Standard official desktop builds check maintainer hosts for updates, bootstrap manifest, optional remote config, and verified catalog sync (telemetry and background auto-fix default to **OFF**; community builds hide hosted billing UI). Set **`JUSTFIXIT_LOCAL_ONLY=1`** (or enable **Local-only mode** in Desktop Settings) to block all outbound requests to maintainer hosts and run purely offline or against self-hosted `justfixit-cloud-ce`.

---

### How You Can Help

1. **Submit JFX fix packages** for repeatable Windows, macOS, and Linux issues to [`justfixit-jfx`](https://github.com/JustFixIt-AI/justfixit-jfx).
2. **Test in a disposable VM** on Windows 10/11, macOS, or Linux and open reproducible **GitHub Issues**.
3. **Expand pure-Rust native actions & scanners** in [`justfixit-agent`](https://github.com/JustFixIt-AI/justfixit-agent).
4. **Build MCP integrations & skills** (Claude Cowork, OpenClaw, Cursor, Windows MCP connectors) with [`justfixit-mcp`](https://github.com/JustFixIt-AI/justfixit-mcp).
5. **Audit security boundaries** (trust anchors, JCS canonicalization, denied paths, symlink/reparse guards, elevation/consent proofs) and report issues privately via [SECURITY.md](https://github.com/JustFixIt-AI/.github/blob/main/SECURITY.md).

---

### How to Submit a JFX Fix Package

1. Fork & clone [`JustFixIt-AI/justfixit-jfx`](https://github.com/JustFixIt-AI/justfixit-jfx) and run `pnpm install && pnpm build`.
2. Copy `docs/public/examples/preview.jfx.json` and define `diagnostics`, `prerequisites`, `execution.steps` (from the **52 typed JFX operations** only — no raw shell scripts), `rollback.steps`, and `verification.success_criteria`.
3. Preview safely with `--dry-run`: `pnpm --filter @justfixit/jfx-lang cli --dry-run "$PWD/my-fix.jfx.json"`.
4. Open a pull request **unsigned** (include `signatures.content_hash` only) with a DCO sign-off (`git commit -s`). Maintainers review, test on target OSes, and co-sign accepted fixes with official keys.

---

### Which Licenses You Submit Under

No CLA is required — every commit simply carries a [Developer Certificate of Origin (DCO 1.1)](https://developercertificate.org/) `Signed-off-by:` trailer (`git commit -s`):

| Contribution | License | Notes |
| --- | --- | --- |
| Source code, Rust agent, desktop UI, JFX engine/CLI, MCP server, Cloud CE, SDKs, docs, test fixtures | **Apache License 2.0** | Standard permissive OSS license (`LICENSE` + `NOTICE` in each repo) |
| Community JFX fix packages for the curated fix catalog | **CC BY-SA 4.0** | Attribution-ShareAlike 4.0 (`LICENSE-CC-BY-SA-4.0` + `docs/public/CATALOG_LICENSE_POLICY.md`) — keeps community fixes open for everyone |
| JustFixIt name, logo, and mascot artwork | **Reserved** (`TRADEMARKS.md`) | Not licensed under Apache-2.0; forks must replace brand assets |
| Hosted platform & cloud services (`api.justfixit.ai`, portals, billing) | **Proprietary** | Closed source; user diagnostics and private data stay private |

---

### Security, Legal & Contact

- **Vulnerability reporting:** [SECURITY.md](https://github.com/JustFixIt-AI/.github/blob/main/SECURITY.md) — use GitHub Private Vulnerability Reporting or email `security@justfixit.ai`.
- **Contributing guide:** [CONTRIBUTING.md](https://github.com/JustFixIt-AI/.github/blob/main/CONTRIBUTING.md)
- **Legal portal (zero-JS, zero-cookie):** [legal.justfixit.ai](https://legal.justfixit.ai)
- **Website:** [justfixit.ai](https://justfixit.ai) · **Contact:** `hello@justfixit.ai`
