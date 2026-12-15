# Wallet recovery and transfer

## Choose the right recovery method

| What you have | What to do |
| --- | --- |
| New software wallet | Choose **Configure Wallet**, create a wallet and record its recovery material offline before using it. |
| Nano seed or recovery words | Select the matching import format. Check the word order and whether the source uses a Nano mnemonic or BIP39. |
| Encrypted wallet file | Use file import and the password that protected the export. |
| Ledger | [Connect the device](Ledger-connections). Keep its recovery phrase on the hardware-wallet recovery path. Never enter it into Nault. |

Check the restored account addresses against a trusted record. If the expected account is missing, verify format and account index before using the wallet. A password or biometric prompt by itself cannot restore a lost wallet.

## Transfer a software wallet by QR

1. On the source device, unlock a modern encrypted software wallet. Open **Manage Wallet** and choose **Export as QR code**. If the wallet is too large, use a wallet file.
2. On the destination, open the trusted web app or PWA and use its scanner. An unconfigured wallet also offers scanning from file import. Grant camera access when requested.
3. Enter the **source wallet password** on the destination. Review the replacement prompt carefully. Back up any existing destination wallet before replacing it.
4. Check the expected addresses on the destination. Keep the original and recovery backup until you have verified access. Transfer your address book separately if needed.

The encrypted QR discloses the wallet type and account indexes. Anyone with a copy can try passwords offline. A password change cannot revoke an old copy. Avoid screenshots, cloud photo libraries and third-party QR readers. Ledger secrets and biometric enrollment do not transfer.

## Change a password or enable device unlock

Unlock the software wallet before changing its password. Keep a working backup until the new password has been tested. On supported devices, enrollment may request several confirmations while Nault checks decryption. Retain the password as a fallback. Device unlock remains disabled in Windows browsers and PWAs in this version.

[QR transfer format](https://github.com/twister65/Nault/blob/v1.20.1/docs/security/S02-portable-wallet-qr.md) · [Device unlock](https://github.com/twister65/Nault/blob/v1.20.1/docs/security/device-unlock-webauthn-prf.md)
