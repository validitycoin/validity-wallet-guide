![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# Validity Wallet v13.2.1.1: What Changed

The fee fix, reindex prompt and faster transaction list.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Version 13.2.1.1 is the current release, and you can <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> for Windows, macOS or Linux.

Validity Wallet v13.2.1.1 fixes the sync stall near block 5312140, adds a reindex prompt for a damaged block database and shows the newest 2,000 transactions in the list. The setup wizard also shows the Validity data folder during install.

<!-- ARTICLE-BODY-BEGIN -->

## Fee fix for the block 5312140 sync stall
Older builds could stop syncing near block 5312140 because of how transaction fees were handled. Version 13.2.1.1 changes the fee handling so the wallet keeps moving past that block and stays on the main chain.

When a wallet stalls on one block, the checks in <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-not-syncing.md">Validity Wallet not syncing</a> start with installing the current release. After the update, the wallet continues from the blocks it already has.

## Reindex prompt for a damaged block database
A damaged block database used to close the app and leave users with an error. The new build shows a reindex prompt that offers to rebuild the local database from the chain data and keeps the wallet running.

If you see the message on an older build, read the guide to <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-core-block-database-error.md">fix a Validity Core block database error</a> before you do anything else. Accept the reindex prompt after you update and let the wallet rebuild in the background.

## Faster transaction list with the newest 2,000 entries
Long staking histories made older builds redraw thousands of rows on every new block. The v13.2.1.1 transaction list shows the newest 2,000 entries instead, which keeps the window responsive as the chain grows.

The full history stays on the chain and in your wallet file, and the explorer can check any older transaction. The fix for <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-slow-transactions.md">Validity Wallet slow transactions</a> explains what changed and how to read the list.

## Setup wizard now shows the data folder
The setup wizard reports the Validity data folder during install so new users can find wallet.dat from the start. That path is the same folder the wallet uses on every later start.

To install this release on an existing computer, follow the steps to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-update.md">update Validity Wallet to v13.2.1.1</a> and keep your backup copy ready. The wizard then opens the existing wallet file after the install.

## How the release history keeps moving
Each update ships under a new release tag with a version number and a change list. The article on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-active.md">Validity coin release history</a> explains how the project publishes fixes across desktop systems.

When you install the current build, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and check the version under About after the wallet opens. New tags appear on the same release page.

## FAQ
### How do I know which Validity Wallet version I run?
Open the wallet's About screen or compare the installer name with the release page. Version 13.2.1.1 is the current release tag.

### Does the release page list older versions?
Each release tag carries its own version number and change list. Read the tag list on the official release page for older entries.

<!-- ARTICLE-BODY-END -->

## How to install Validity

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe">validity-wallet-v13.2.1.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `fed1cd7f76a9467b476c8c9ad61babd8e3b6c7c07cbfa4a0ca13fb6718199272`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg">validity-wallet-v13.2.1.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `ba9a9f6a4472e1709608babbc0781d2b75ed2a543b781b8c6c9a5922261e8002`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip && unzip -o app.zip && chmod +x validity-wallet-v13.2.1.1-linux && ./validity-wallet-v13.2.1.1-linux
```

Manual install:
1. Download <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip">validity-wallet-v13.2.1.1-linux.zip</a>.
2. Extract the archive.
3. Run `validity-wallet-v13.2.1.1-linux`.

Check the download: run the command below and compare the result with `84fbd04187ae457e417e221497e3dd9176114df2d105f835dbc9e9828fc56ff1`.

```bash
sha256sum app.zip
```


## Related guides
- [Update Validity Wallet to v13.2.1.1](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-update.md)
- [Fix Validity Wallet not syncing](https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-not-syncing.md)
- [Fix a Validity Core block database error](https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-core-block-database-error.md)
- [Fix Validity Wallet slow transactions](https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-slow-transactions.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
