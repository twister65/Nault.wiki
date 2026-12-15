# Architecture

The Angular application runs in a browser or inside Electron. The active wallet determines where signing takes place. Network services provide account data, proof of work and block publication.

```mermaid
flowchart TD
  UI["Angular wallet"] --> Wallet{"Signing method"}
  Wallet -->|Software| Local["Local signer"]
  Wallet -->|Hardware| Transport{"Ledger connection"}
  Transport -->|Browser USB or Bluetooth| Web["Browser device APIs"]
  Transport -->|Desktop USB| Worker["Isolated HID worker"]
  Transport -->|Desktop Bluetooth| BLE["Chromium Web Bluetooth"]
  Web --> Ledger["Ledger approval"]
  Worker --> Ledger
  BLE --> Ledger
  Ledger --> Signed["Signed block data"]
  Local --> Signed
  Signed --> Publish["Publish with proof of work"]
  Work["Local or remote work"] --> Publish
  Publish --> RPC["Nano RPC node"]
```

## From account state to confirmation

1. Nault queries an RPC node for account state. A WebSocket connection supplies live events. Node outages can delay displayed updates.
2. The wallet prepares a block. A software wallet signs locally, or a Ledger signs after device approval. Desktop USB requests cross a restricted preload bridge to a native worker.
3. The block needs both a signature and valid work. Work may already be cached. A work provider does not need the signing key.
4. The RPC node processes the block. A successful signature, a successful submission and network confirmation are distinct milestones.

## Notifications when the PWA is closed

With opt-in transaction monitoring, the push backend watches public accounts and sends alerts through the browser push service. The service worker displays notifications. The signing path stays separate. See [notification privacy](PWA-notifications).

[Desktop IPC](https://github.com/twister65/Nault/blob/v1.20.1/docs/desktop-preload-ipc.md) · [RPC transport](https://github.com/twister65/Nault/blob/v1.20.1/docs/security/rpc-transport-hardening.md) · [Wallet encryption](https://github.com/twister65/Nault/blob/v1.20.1/docs/security/S01-software-wallet-encryption.md)
