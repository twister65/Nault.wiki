# Security and dependencies

## Trust boundaries

| Area | Protection | What still matters |
| --- | --- | --- |
| Software wallets | The modern `nault:v2:` format uses AES-256-GCM and PBKDF2-HMAC-SHA-256 with 600,000 iterations. | Keep a separate offline recovery backup. An unlocked wallet still depends on the security of the device. |
| Portable QR | Authenticated encryption protects the wallet secret and binds wallet type and account indexes. | The type and indexes remain visible. Copies can be attacked offline. |
| Ledger | Signing requires device approval. | Verify the address and transaction details on the device. |
| Desktop | Sandboxed renderer, isolated preload bridge and separate USB worker. | Install a verified package and keep the operating system current. |
| Network | RPC and WebSocket transport checks limit unsafe endpoints and retries. | A service can observe requests. Push subscriptions link public accounts to an endpoint. |

## Release evidence · 15 December 2026

[Version 1.20.1](https://github.com/twister65/Nault/releases/tag/v1.20.1) uses Angular **22.3.3**, Angular CLI and Build **22.3.1**, and Electron **45.7.0**. Check the [lockfile](https://github.com/twister65/Nault/blob/v1.20.1/package-lock.json) for exact dependency versions.

| Check | Evidence for commit `51d6f4a` |
| --- | --- |
| Automated application tests | [Regression checks passed](https://github.com/twister65/Nault/actions/runs/49642073833) |
| JavaScript, TypeScript and Actions | [CodeQL completed successfully](https://github.com/twister65/Nault/actions/runs/49642073803) |
| Dependency policy | [Critical dependency audit passed](https://github.com/twister65/Nault/actions/runs/49642073944) |
| Distribution | [Release workflow passed](https://github.com/twister65/Nault/actions/runs/49642857641), including package installation and removal on five Linux distributions, provenance checks and SHA-256 verification. |

These results describe a single build. They do not establish future dependency status or replace independent review. See [how to verify downloads](Install-and-update).

## Reporting concerns

Keep recovery material out of all reports. For ordinary bugs, use the [diagnostic guide](Diagnostics). For sensitive findings, check the [repository security page](https://github.com/twister65/Nault/security) for private reporting options. If none are available, request a private contact without publishing sensitive details.

[Encryption design](https://github.com/twister65/Nault/blob/v1.20.1/docs/security/S01-software-wallet-encryption.md) · [Dependency overrides](https://github.com/twister65/Nault/blob/v1.20.1/docs/security/dependency-overrides.md) · [Build provenance](https://github.com/twister65/Nault/blob/v1.20.1/docs/security/release-build-provenance.md)
