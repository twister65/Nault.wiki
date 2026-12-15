# Install and update

## Choose a distribution

| Platform | Package to select on the [v1.20.1 release page](https://github.com/twister65/Nault/releases/tag/v1.20.1) |
| --- | --- |
| Windows x64 | `Nault-Windows-Setup-1.20.1.exe` |
| Debian, Ubuntu, Mint x64 | `Nault-Linux-Debian-Ubuntu-Mint-1.20.1-amd64.deb` |
| Fedora, openSUSE x64 | `Nault-Linux-Fedora-openSUSE-1.20.1-x86_64.rpm` |
| Arch, Manjaro x64 | `Nault-Linux-Arch-Manjaro-1.20.1-x64.pkg.tar.zst` |
| Portable Linux x64 | `Nault-Linux-Portable-1.20.1-x86_64.AppImage` |
| macOS, mobile, ChromeOS or browser | [Web app](https://twister32.changeip.org/) in a compatible browser |

The native macOS distribution has been retired. Browser support for Ledger and notifications varies. The YAML and blockmap files are for the updater.

## Check a download

Download the package and `SHA256SUMS` from the same release. On Linux, run these commands from the download directory with just the selected package and checksum file.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

Check that the selected filename appears with `OK`. For an independent check of the build identity, use GitHub CLI with the exact file you downloaded. This example verifies the Linux AppImage.

```sh
gh attestation verify ./Nault-Linux-Portable-1.20.1-x86_64.AppImage \
  --repo twister65/Nault \
  --signer-workflow twister65/Nault/.github/workflows/electron_hash.yml \
  --source-ref refs/tags/v1.20.1 \
  --source-digest 51d6f4a8c3741736c9d00b9ef7658700ab78b59b
```

If verification fails, stop and check the file, release and source. See [build provenance](https://github.com/twister65/Nault/blob/v1.20.1/docs/security/release-build-provenance.md).

## Update an existing installation

1. Confirm that you can [recover the wallet](Wallet-recovery-and-transfer). Finish or cancel pending approvals.
2. On desktop, follow the updater or install the matching package. In the PWA, accept the update when prompted and reopen the app. A GitHub release and a PWA deployment are separate events.
3. In **About Nault**, check version **1.20.1** and commit [51d6f4a](https://github.com/twister65/Nault/commit/51d6f4a8c3741736c9d00b9ef7658700ab78b59b). Review the update summary and select **Got it**.

If a PWA still shows an old version, close other windows for the same site and reopen it online. Check the site address and browser profile before troubleshooting. Clearing site data can erase the local wallet.
