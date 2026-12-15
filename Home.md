# Nault for Nano · twister65 fork

[Open the web wallet](https://twister32.changeip.org/) · [Download v1.20.1](https://github.com/twister65/Nault/releases/tag/v1.20.1) · [Browse the source](https://github.com/twister65/Nault/tree/v1.20.1)

Nault lets you manage Nano (XNO) accounts in a browser, as an installed web app, or on Linux and Windows. You can sign locally with a software wallet or approve transactions on a Ledger. This wiki covers the independent [twister65 fork](https://github.com/twister65/Nault/), based on [Nault/Nault](https://github.com/Nault/Nault).

## Where to start

| I want to… | Read |
| --- | --- |
| Choose an app or check a download | [Install and update](Install-and-update) |
| Create a wallet, restore a backup or move to another device | [Wallet recovery and transfer](Wallet-recovery-and-transfer) |
| Connect a Nano S Plus or Nano X | [Ledger connections](Ledger-connections) |
| Get alerts when the app is closed | [PWA notifications](PWA-notifications) |
| Understand an error or share a report | [Diagnostics](Diagnostics) |

**Before depositing funds**, check that you have a recovery method independent of the current installation. Keep your recovery words, seed, private key and wallet QR out of support tickets.

## What changed in 1.20.1

**15 December 2026** · [Release notes](https://github.com/twister65/Nault/blob/v1.20.1/docs/releases/v1.20.1.md) · [Changes since 1.20.0](https://github.com/twister65/Nault/compare/v1.20.0...v1.20.1)

- Use **About Nault → Send an error report** to review recent events locally and choose what to share.
- Selecting **Ledger Ready** checks the existing session. During signing, Nault skips the check to avoid interrupting approval.
- Bluetooth setup gives more specific guidance when Web Bluetooth is unavailable or connection setup times out.

The [previous release](https://github.com/twister65/Nault/blob/v1.20.1/docs/releases/v1.20.0.md) introduced encrypted wallet QR transfers, improved recovery checks and revised device unlock enrollment.

## Project guide

[Architecture](Architecture) explains where data travels. [Security and dependencies](Security-and-Dependencies) links to the checks for this build. [Roadmap](Roadmap) separates shipped changes from research.
