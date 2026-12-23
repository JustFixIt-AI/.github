<div align="center">

<img src="images/mascot.png" alt="JustFixIt.AI mascot" width="112" />

<h1>JustFixIt.AI</h1>

<p><strong>Just fix it. Signed fixes, not invented ones — with your say-so and a way back.</strong></p>

<p>
  <a href="https://github.com/JustFixIt-AI/justfixit-agent/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/JustFixIt-AI/justfixit-agent/ci.yml?branch=main&style=flat-square&label=CI" alt="CI status" /></a>
  <a href="https://github.com/JustFixIt-AI/justfixit-agent/releases/tag/v0.3.2-beta"><img src="https://img.shields.io/badge/beta-v0.3.2--beta-0ea5e9?style=flat-square" alt="Beta installers v0.3.2-beta" /></a>
  <a href="https://github.com/JustFixIt-AI/justfixit-agent/releases/tag/v0.3.0-preview"><img src="https://img.shields.io/badge/source-v0.3.0--preview-6366f1?style=flat-square" alt="Source preview v0.3.0-preview" /></a>
  <a href="https://github.com/JustFixIt-AI/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/code-Apache%202.0-22c55e?style=flat-square" alt="Apache 2.0 License" /></a>
  <a href="https://github.com/JustFixIt-AI/.github/blob/main/LICENSE-CC-BY-SA-4.0"><img src="https://img.shields.io/badge/catalog-CC%20BY--SA%204.0-f59e0b?style=flat-square" alt="CC BY-SA 4.0 Catalog" /></a>
  <a href="https://github.com/JustFixIt-AI/justfixit-agent/blob/main/CODE_SIGNING_POLICY.md"><img src="https://img.shields.io/badge/provenance-SLSA%20%2F%20Sigstore-8b5cf6?style=flat-square" alt="SLSA Build Provenance" /></a>
  <img src="https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux-0f172a?style=flat-square" alt="Windows, macOS, Linux" />
</p>

<p>
  <a href="#download--install-v032-beta"><strong>Downloads</strong></a> &bull;
  <a href="https://justfixit.ai/convert"><strong>Convert a Script</strong></a> &bull;
  <a href="#see-it-in-30-seconds"><strong>Quick Start</strong></a> &bull;
  <a href="#how-it-works"><strong>How It Works</strong></a> &bull;
  <a href="https://github.com/JustFixIt-AI/justfixit-jfx/issues?q=is%3Aopen+label%3Afix-request"><strong>Good First Fixes</strong></a> &bull;
  <a href="#open-source-repositories"><strong>Repositories</strong></a> &bull;
  <a href="https://justfixit.ai/support"><strong>Support (Ad-Free)</strong></a>
</p>

</div>

---

> *I think we all want to live in the world where you just go to your computer and say or type "just fix it" and it figures out the problem and does exactly that: fixes it.*

If you are the computer fixer in your family, you have wanted this since you got paid in pizza. You know the call. It comes at nine at night: "the internet is broken," "the printer says offline," "my screen is sideways," "it says I have a virus." You remote in, search for the same error you fixed in March, click through the same dialogs, and hope the fix you half-remember is not the one that makes things worse. Nobody has ever thanked you for the second hour.

Then AI arrived and promised the world you wanted. What it actually does, too often, is invent a PowerShell or Bash command on the spot and ask you to paste it, as administrator, into the machine of someone you love. We wanted the other version: one where the fix was already known, already checked, signed by someone accountable, where you can see exactly what it will do before you say yes, and where there is a way back if it does not work.

I have been in IT for thirty years, and enterprise software taught me a few things. There is always a cloud, and there is always a license. Packages are always signed. And underneath all of it there is a lot of PowerShell. Those habits exist for a reason: when you are responsible for other people's machines, you want to know who made a change, that it has not been tampered with, and how to undo it.

Now there is AI, and some people are scared of it, with good reason. Handing a model the keys to your computer means trusting something that can make things up. So **JustFixIt combines the best of both worlds**: the brain of AI to work out what is wrong, and a growing library of **pre-scanned, validated, cryptographically signed fixes** to put it right, written by the community and, where vendors take part, by the vendors themselves. When you ask it to just fix it, you are not at risk of an AI inventing something on your machine. A fix that was already vetted just happens.

**Wow, about time.** That is the reaction we are building for.

### What is this?

- **The app** scans your computer locally, finds what is wrong, and matches it to a signed fix from the catalog. It shows you the exact steps and waits for your yes.
- **The catalog** is a public, open library of fixes (JFX packages). Anyone can write one. Maintainers review and sign what gets in. Today it holds **320 signed packages**.
- **The protocol** (JFX) is a small, typed fix language. No free-form shell: a fixed set of checked operations, with a short allowlist of system tools. AI assistants can use it too, through the MCP server.
- **Everything is open source** (Apache-2.0 code, CC BY-SA 4.0 fixes) and built in public. Verify the signatures yourself.

> **Beta, honestly:** this is an early public beta. Today it is a button, not a voice. Rollback is best-effort and still being proven on every OS, and the current Windows beta's background agent does not connect yet (a fix is in progress). macOS is the most tested. See each repo's status section for details.

### Why JustFixIt?

| Pillar | What It Guarantees |
| --- | --- |
| **Zero Arbitrary Shell** | Fixes use a strict vocabulary of **52 typed JFX 1.0 operations** executed by native code, with system tools only from an allowlist. Never AI-invented shell scripts. |
| **Cryptographically Signed** | Fail-closed **Ed25519 v1 + Hybrid PQC v2 (`ML-DSA-87 + ECDSA P-384` / `SHA-384`)** verification, RFC 8785 JCS duplicate-key rejection, and signed revocation lists. |
| **Consent + a Way Back** | Background auto-fix defaults to **OFF**. Mutating repairs require your explicit consent, back up first where your OS supports it (APFS / VSS / LVM / Btrfs), re-check the result, and try to roll back if it fails. Rollback is best-effort and still being proven on every OS. |
| **Local-First & Ad-Free** | **100% Apache-2.0** runtime with `JUSTFIXIT_LOCAL_ONLY=1` zero-egress mode, no silent telemetry, and zero third-party display ads across `justfixit.ai`. |

---

### Download & Install (`v0.3.2-beta`)

Built exclusively on ephemeral **GitHub-hosted runners** (`windows-latest`, `macos-latest`, `ubuntu-latest`) with SHA-256 checksums and Sigstore SLSA build provenance.

> **Code Signing:** Official macOS builds (app, DMG, CLI) are signed with an Apple Developer ID Application certificate (**JustFixIt.AI LLC**) and notarized/stapled by Apple. Official Windows installers and the standalone CLI are Authenticode-signed via **Microsoft Artifact Signing** (publisher: **Savy Advisors LLC**, RFC 3161 timestamped; embedded installer executables are covered by the installer signature and tracked as a follow-up). Linux packages are not OS-code-signed — verify with `SHA256SUMS.txt` and SLSA provenance (`CODE_SIGNING_POLICY.md`).

| Platform | Desktop Installer | Standalone Agent CLI |
| --- | --- | --- |
| **Windows 10/11 (x64)** | [`JustFixIt_0.3.2-beta_x64-setup.exe`](https://github.com/JustFixIt-AI/justfixit-agent/releases/download/v0.3.2-beta/JustFixIt_0.3.2-beta_x64-setup.exe) | [`justfixit-agent-windows-x86_64.exe`](https://github.com/JustFixIt-AI/justfixit-agent/releases/download/v0.3.2-beta/justfixit-agent-windows-x86_64.exe) |
| **macOS (Apple Silicon)** | [`JustFixIt_0.3.2-beta_aarch64.dmg`](https://github.com/JustFixIt-AI/justfixit-agent/releases/download/v0.3.2-beta/JustFixIt_0.3.2-beta_aarch64.dmg) | [`justfixit-agent-macos-arm64`](https://github.com/JustFixIt-AI/justfixit-agent/releases/download/v0.3.2-beta/justfixit-agent-macos-arm64) |
| **Linux (x86_64)** | [`JustFixIt_0.3.2-beta_amd64.deb`](https://github.com/JustFixIt-AI/justfixit-agent/releases/download/v0.3.2-beta/JustFixIt_0.3.2-beta_amd64.deb) · [`.AppImage`](https://github.com/JustFixIt-AI/justfixit-agent/releases/download/v0.3.2-beta/JustFixIt_0.3.2-beta_amd64.AppImage) | [`justfixit-agent-linux-x86_64`](https://github.com/JustFixIt-AI/justfixit-agent/releases/download/v0.3.2-beta/justfixit-agent-linux-x86_64) |

**No account needed:** Download, click **Skip for now**, and scan immediately.

**Contribute a fix in 30 seconds:** Paste any PowerShell or Bash script into **[justfixit.ai/convert](https://justfixit.ai/convert)** (100% browser-local, 1-click GitHub PR), bulk-import a folder with `jfx import ./my-scripts/ --out ./jfx-pack`, or pick a [Good First Fix issue](https://github.com/JustFixIt-AI/justfixit-jfx/issues?q=is%3Aopen+label%3Afix-request).

**Verify integrity & GitHub SLSA build provenance:**

```bash
sha256sum -c SHA256SUMS.txt
gh attestation verify <downloaded-file> --repo JustFixIt-AI/justfixit-agent
```

Browse all releases: [`justfixit-agent/releases`](https://github.com/JustFixIt-AI/justfixit-agent/releases)

---

### See It In 30 Seconds

**1. Preview a safe JFX 1.0 repair plan (dry-run default — zero changes to your machine)**

```bash
git clone https://github.com/JustFixIt-AI/justfixit-jfx.git
cd justfixit-jfx && corepack enable && pnpm install --frozen-lockfile && pnpm build
pnpm --filter @justfixit/jfx-lang exec node --import tsx/esm \
  ../../docs/public/examples/check-jfx-example.mjs --dry-run
```

**2. Run the Rust JFX runtime & local agent test suite**

```bash
git clone https://github.com/JustFixIt-AI/justfixit-agent.git
cd justfixit-agent/packages/local-agent && cargo test -p justfixit-jfx --locked
```

**3. Connect JustFixIt to Claude Desktop, Claude Code, or Cursor (MCP)**

After building [`justfixit-mcp`](https://github.com/JustFixIt-AI/justfixit-mcp#quick-start), add it to your MCP config:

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

MCP execution is strictly fail-closed: it requires interactive human consent elicitation and never accepts caller-asserted bypasses.

---

### How It Works

<p align="center">
  <img src="images/justfixit-ecosystem-architecture.jpg" alt="JustFixIt.AI Open-Core Ecosystem Architecture" width="100%" />
</p>

<p align="center">
  <img src="images/justfixit-zero-shell-lifecycle.jpg" alt="JustFixIt.AI Zero-Shell Fix Execution and Safety Lifecycle" width="100%" />
</p>

---

### How to Write & Submit a JFX Fix

No raw shell scripts. No CLA required — just a **DCO sign-off** (`git commit -s`).

1. **Fork & set up [`justfixit-jfx`](https://github.com/JustFixIt-AI/justfixit-jfx):**
   ```bash
   git clone https://github.com/<you>/justfixit-jfx.git
   cd justfixit-jfx && corepack enable && pnpm install --frozen-lockfile && pnpm build
   ```
2. **Start from the example package:**
   ```bash
   cp docs/public/examples/preview.jfx.json my-fix.jfx.json
   ```
   Fill in `diagnostics`, `prerequisites`, `execution.steps` (using the **52 typed JFX operations** only), `rollback.steps`, and `verification.success_criteria`. Leave `signatures` unsigned (maintainers co-sign accepted fixes).
3. **Validate safely with `--dry-run`:**
   ```bash
   pnpm --filter @justfixit/jfx-lang cli --dry-run "$PWD/my-fix.jfx.json"
   ```
4. **Open a Pull Request with DCO sign-off:**
   ```bash
   git checkout -b fix/my-new-jfx-package
   git add my-fix.jfx.json && git commit -s -m "feat(catalog): add <name> JFX fix"
   git push origin fix/my-new-jfx-package
   ```
   Submit your PR (or open a [JFX Package Proposal issue](https://github.com/JustFixIt-AI/justfixit-jfx/issues/new/choose)). Accepted community fixes are licensed under **CC BY-SA 4.0** so they remain open for everyone.

---

### Open-Source Repositories

All four repositories are **canonical public-first Apache-2.0 repositories** with public PRs, green cross-platform GitHub Actions CI, secret scanning, and SLSA build provenance workflows:

| Repository | Purpose | Latest Source | CI |
| --- | --- | --- | --- |
| [`justfixit-agent`](https://github.com/JustFixIt-AI/justfixit-agent) | Cross-platform Rust local agent, native JFX runtime, native OS actions, scanners, snapshot/rollback engine, and Tauri 2 desktop app | [`v0.3.2-beta`](https://github.com/JustFixIt-AI/justfixit-agent/releases/tag/v0.3.2-beta) | [![CI](https://img.shields.io/github/actions/workflow/status/JustFixIt-AI/justfixit-agent/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/JustFixIt-AI/justfixit-agent/actions/workflows/ci.yml) |
| [`justfixit-jfx`](https://github.com/JustFixIt-AI/justfixit-jfx) | JFX 1.0 declarative fix language schema (**52 typed ops**), parser, validator, RFC 8785 JCS, `--dry-run` CLI, Ed25519 + Hybrid PQC v2 signing | [`v0.3.0-preview`](https://github.com/JustFixIt-AI/justfixit-jfx/releases/tag/v0.3.0-preview) | [![CI](https://img.shields.io/github/actions/workflow/status/JustFixIt-AI/justfixit-jfx/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/JustFixIt-AI/justfixit-jfx/actions/workflows/ci.yml) |
| [`justfixit-mcp`](https://github.com/JustFixIt-AI/justfixit-mcp) | Model Context Protocol (MCP) server exposing 6 typed, consent-gated diagnostic & repair tools to AI assistants | [`v0.3.0-preview`](https://github.com/JustFixIt-AI/justfixit-mcp/releases/tag/v0.3.0-preview) | [![CI](https://img.shields.io/github/actions/workflow/status/JustFixIt-AI/justfixit-mcp/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/JustFixIt-AI/justfixit-mcp/actions/workflows/ci.yml) |
| [`justfixit-cloud-ce`](https://github.com/JustFixIt-AI/justfixit-cloud-ce) | Self-hostable Community Edition `/api/v1/*` server (Docker Compose & BYO-GCP), BYO Ed25519 catalog signer, and JS/TS & Python SDKs | [`v0.3.0-preview`](https://github.com/JustFixIt-AI/justfixit-cloud-ce/releases/tag/v0.3.0-preview) | [![CI](https://img.shields.io/github/actions/workflow/status/JustFixIt-AI/justfixit-cloud-ce/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/JustFixIt-AI/justfixit-cloud-ce/actions/workflows/ci.yml) |

> **Network behavior & privacy:** Telemetry and background auto-fix default to **OFF**. Set **`JUSTFIXIT_LOCAL_ONLY=1`** (or toggle **Local-only mode** in Desktop Settings) to block all outbound requests to maintainer hosts and run purely offline or against self-hosted `justfixit-cloud-ce`.

---

### Licenses, Governance & Support

Copyright/IP holder: **JustFixIt LLC**. Every commit uses the [Developer Certificate of Origin (DCO 1.1)](https://developercertificate.org/) (`git commit -s`).

| Component | License | Document |
| --- | --- | --- |
| Source code, Rust agent, desktop UI, JFX engine/CLI, MCP server, Cloud CE, SDKs, docs | **Apache License 2.0** | [`LICENSE`](https://github.com/JustFixIt-AI/.github/blob/main/LICENSE) · [`NOTICE`](https://github.com/JustFixIt-AI/.github/blob/main/NOTICE) |
| Community JFX fix packages (curated fix catalog) | **CC BY-SA 4.0** | [`LICENSE-CC-BY-SA-4.0`](https://github.com/JustFixIt-AI/.github/blob/main/LICENSE-CC-BY-SA-4.0) |
| Brand name, logos & mascot artwork | **Reserved** | [`TRADEMARKS.md`](https://github.com/JustFixIt-AI/.github/blob/main/TRADEMARKS.md) |
| Code signing, governance & maintainers | Policy docs | [`CODE_SIGNING_POLICY.md`](https://github.com/JustFixIt-AI/justfixit-agent/blob/main/CODE_SIGNING_POLICY.md) · [`GOVERNANCE.md`](https://github.com/JustFixIt-AI/justfixit-agent/blob/main/GOVERNANCE.md) · [`MAINTAINERS.md`](https://github.com/JustFixIt-AI/justfixit-agent/blob/main/MAINTAINERS.md) |

<p align="center">
  <a href="https://github.com/JustFixIt-AI/.github/blob/main/SECURITY.md"><strong>Security Reporting</strong></a> &bull;
  <a href="https://github.com/JustFixIt-AI/.github/blob/main/CONTRIBUTING.md"><strong>Contributing</strong></a> &bull;
  <a href="https://justfixit.ai/support"><strong>Support (Ad-Free)</strong></a> &bull;
  <a href="https://legal.justfixit.ai"><strong>Terms & Privacy</strong></a> &bull;
  <a href="https://justfixit.ai"><strong>justfixit.ai</strong></a> &bull;
  <code>hello@justfixit.ai</code>
</p>
