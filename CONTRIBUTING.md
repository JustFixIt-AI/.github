# Contributing to JustFixIt-AI

Thank you for contributing to JustFixIt!

## Core Safety Invariants

1. **Constrained JFX execution only** — never add arbitrary AI-generated shell, PowerShell, or bash execution paths.
2. **Fail-closed cryptographic verification** — JFX packages must verify Ed25519 + RFC 8785 JCS signatures before execution.
3. **Mandatory consent & rollback** — every mutating repair requires explicit user consent and pre-fix backup/snapshot protection.
4. **No PII or secrets in logs, telemetry, or commits** — keep all diagnostics and tests scrubbed of personal paths and credentials.

## Developer Certificate of Origin (DCO 1.1)

Every commit in a pull request must include a `Signed-off-by:` trailer certifying the [DCO 1.1](https://developercertificate.org/):

```sh
git commit -s -m "fix: describe your change"
```

## Licensing

Open-source repositories under `JustFixIt-AI` are licensed under the **Apache License, Version 2.0** unless explicitly marked otherwise (see each repository's `LICENSE`, `NOTICE`, and `TRADEMARKS.md`). Under Section 5 of Apache-2.0, contributions submitted for inclusion are licensed under the same Apache-2.0 terms. Brand names, logos, and mascot artwork are not licensed under Apache-2.0; see `TRADEMARKS.md`.

## Pull Request Checklist

- Link the issue your PR resolves.
- Include unit/regression tests and verify builds pass locally (`cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` for Rust; `pnpm test` and `pnpm lint` for TypeScript).
- Sign off every commit with `git commit -s`.
- Never commit secrets, `.env` files, or private keys.
