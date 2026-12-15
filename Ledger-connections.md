# Ledger connections

| Device | Connection paths covered here |
| --- | --- |
| Nano S Plus | USB |
| Nano X | USB or Bluetooth |

## Connect and verify

1. Unlock the Ledger and open its Nano app. In Nault, choose **Configure Wallet** and the Ledger option.
2. Select USB or Bluetooth and choose the intended device. If another application holds the device, close that application before retrying.
3. Use **Confirm Address On Ledger** and compare the complete address on the device with the expected account. Stop on any mismatch.
4. For a transaction, verify the details on the device before approving. Reject anything unexpected.

Selecting **Ledger Ready** performs a read-only status check. During signing, the widget skips this check and guards reconnect controls. You do not need to click the status to confirm a transaction.

## If Bluetooth fails

| Symptom | Next step |
| --- | --- |
| Bluetooth button unavailable | Check that the browser supports and enables Web Bluetooth. On Linux, follow the browser-specific hint if displayed. USB is an alternative. |
| Device appears but setup times out | Keep the Nano X close to the adapter and the Nano app open. Close competing sessions. A timeout during MTU negotiation concerns the initial exchange of Bluetooth packet-size information. |
| Repeated failure on Desktop | Finish or cancel pending operations. Export [diagnostics](Diagnostics) first if needed. Use **Reset Bluetooth session** when offered, then reconnect explicitly. |
| Connection lost during approval | Check account history and the current block status before initiating another send. Never assume that a lost response means the transfer failed. |

The initial Bluetooth handshake can retry before signing. Nault does not retry the signature automatically. An isolated disconnect does not identify a radio fault or a signing timer.

[Linux Bluetooth notes](https://github.com/twister65/Nault/blob/v1.20.1/docs/ledger-bluetooth-linux.md) · [Windows Bluetooth notes](https://github.com/twister65/Nault/blob/v1.20.1/docs/ledger-bluetooth-windows.md) · [Session handling change](https://github.com/twister65/Nault/pull/154)
