# Roadmap

This page records the position at [v1.20.1](https://github.com/twister65/Nault/releases/tag/v1.20.1). The proposals below have no promised delivery dates.

## Delivered

- **Desktop and web** · Electron 45 and Angular 22, Linux and Windows packages, and a shared release identity for desktop and PWA.
- **Wallet management** · [Recovery and password changes](https://github.com/twister65/Nault/pull/148), [encrypted QR transfer](https://github.com/twister65/Nault/pull/149) and [device enrollment checks](https://github.com/twister65/Nault/pull/144).
- **Notifications** · Opt-in incoming, outgoing and update alerts for supported PWA installations.
- **Support** · Local diagnostic reports and [Ledger Ready status checks](https://github.com/twister65/Nault/pull/154) that preserve an active Bluetooth session.

## Maintenance priorities

| Topic | What would demonstrate progress |
| --- | --- |
| Ledger reliability | Repeat reconnect, approval and rejection tests with real devices on USB and Bluetooth. Keep the [closed Android report](https://github.com/twister65/Nault/issues/58) as a regression scenario. |
| Web Push | Verify server-side removal after an interrupted request, including the staging case described in [1.20.0](https://github.com/twister65/Nault/blob/v1.20.1/docs/releases/v1.20.0.md). |
| Windows device unlock | Require reproducible WebAuthn PRF enrollment, unlock, cancellation and password fallback before reconsidering browser support. |
| Release assurance | Review recovery and diagnostic privacy, update the legacy support table in [SECURITY.md](https://github.com/twister65/Nault/blob/v1.20.1/SECURITY.md), and verify updater behavior and rollback on each platform. |

## Hardware research

Ledger Stax, Flex and Nano Gen5 remain candidates for investigation. Confirm Nano app availability, model detection and transports first. Validate account identity, transaction review, approval, rejection and recovery on real hardware before adding a device to the support list. Evaluate Ledger Atom separately.

## Multisignature research

The inherited [MuSig service](https://github.com/twister65/Nault/blob/v1.20.1/src/app/services/musig.service.ts) and [multisig component](https://github.com/twister65/Nault/blob/v1.20.1/src/app/components/multisig/multisig.component.ts) provide a starting point for research. This fork does not offer a production-ready shared wallet.

1. Review the inherited M-of-M flow using disposable accounts. Every signer is needed. Losing one key can prevent future access.
2. Prototype shared account monitoring, block review and checks on signer messages. Test interrupted rounds, malformed messages and nonce reuse.
3. Establish independent recovery procedures and obtain a dedicated cryptographic review before use with funds.

M-of-N threshold signing and Ledger participation each need separate feasibility work. Standard single-device approval does not establish support for either.
