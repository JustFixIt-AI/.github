# Security Policy

JustFixIt builds local repair tools that can perform privileged system changes. We take security reports seriously and handle them with priority.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, pull requests, or discussions.**

Instead, report vulnerabilities privately through one of these channels:

1. **GitHub Private Vulnerability Reporting (Preferred):** Use the **Security → Advisories → Report a vulnerability** button on the affected repository.
2. **Email:** Send details to **`security@justfixit.ai`**.

Please include:
- Affected repository, commit SHA or release version, and operating system
- Clear description of the vulnerability and security impact
- Minimal reproduction steps or affected code path (no destructive testing against third-party systems)

## Response SLA

- **Acknowledgement:** Within **72 hours**
- **Triage & severity assessment:** Within **5 business days**
- **Coordinated disclosure:** We work with reporters on remediation and advisory publication (CVE assignment via GitHub Security Advisories where applicable).

## Cryptographic Trust Model (Summary)

- Certified JFX fix packages are verified using **Ed25519** over the **RFC 8785 (JCS)** canonical JSON representation of the package body (`content_hash` verified before Ed25519 signature verification).
- Official desktop releases are signed and notarized by **JustFixIt.AI LLC** (macOS) / Authenticode-signed (Windows) and published with SHA-256 checksums and build provenance attestations.
- Community builds and forks must use their own signing keys and must not reuse official signing identities or update feeds.

## Supported Versions

During pre-1.0 development, security fixes target the latest `main` branch and most recent tagged release.
