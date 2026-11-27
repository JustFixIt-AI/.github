## justfixit.AI

**AI-powered computer repair for everyone.**

Your computer breaks. You click one button. JustFixIt diagnoses the issue, selects a cryptographically signed JFX fix package (never arbitrary AI-generated shell commands), obtains your consent, creates a pre-fix backup/snapshot, executes the repair, and verifies the outcome — rolling back automatically if anything goes wrong.

### Open-Source Repositories (Apache-2.0)

JustFixIt follows an **open-core** model (copyright/IP holder: **JustFixIt.AI LLC**; brand names, logos, and mascot artwork are reserved under `TRADEMARKS.md`):

- **[`justfixit-agent`](https://github.com/JustFixIt-AI/justfixit-agent)** — Reference Rust local agent, standalone JFX engine (`justfixit-jfx`), RAG/SQLite search, snapshot/rollback engine, and Tauri desktop app
- **[`justfixit-jfx`](https://github.com/JustFixIt-AI/justfixit-jfx)** — JFX declarative fix language schema, parser, validator, dry-run CLI, signing helpers, shared types, and provider router
- **[`justfixit-mcp`](https://github.com/JustFixIt-AI/justfixit-mcp)** — Model Context Protocol (MCP) server for AI-assisted diagnostics and repair

### Security & Contributing

- **Vulnerability reporting:** See [SECURITY.md](https://github.com/JustFixIt-AI/.github/blob/main/SECURITY.md) — please use GitHub Private Vulnerability Reporting or email `security@justfixit.ai`.
- **Contributions:** Every commit requires a [Developer Certificate of Origin (DCO 1.1)](https://developercertificate.org/) `Signed-off-by:` trailer (`git commit -s`). See [CONTRIBUTING.md](https://github.com/JustFixIt-AI/.github/blob/main/CONTRIBUTING.md).
- **Website:** [justfixit.ai](https://justfixit.ai) · **Contact:** `hello@justfixit.ai`
