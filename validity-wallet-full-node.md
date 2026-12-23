![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# Validity Wallet Full Node: First Sync and the Whole Blockchain

Why the first start downloads the whole Validity chain.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Because the v13.2.1.1 fee fix changes how blocks near 5312140 are handled, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> before you begin a fresh sync.

Validity Wallet is a full node, so the first start downloads and verifies the whole Validity chain from peers. The first sync takes the longest time, and later starts only fetch new blocks after the tip.

<!-- ARTICLE-BODY-BEGIN -->

## What full node means in Validity Wallet
A full node keeps its own copy of the Validity chain and checks every block against the network rules. Validity Wallet includes that node in the desktop program, so your balance, staking status and transaction history come from your own verified chain instead of a third-party server.

The client connects to Validity peers, receives blocks and checks the proof-of-stake signatures and transactions inside them. The wallet window stays usable during the sync while blocks arrive in the background.

A fresh sync on the current build starts here: <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> before the wallet connects to peers.

## What the first chain sync does
The first start walks through the chain block by block from the beginning to the current tip. The progress bar shows how far the download has reached and how many blocks remain.

There is no fixed time for the first sync because it depends on your connection, your disk and how far behind the chain is. You can pause and continue later, and the wallet resumes from the blocks it already verified.

## Where the chain and wallet file are kept
The block database and wallet.dat share the Validity data folder. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-data-folder.md">find the Validity Wallet data folder</a> explains how to open the folder on Windows, macOS and Linux and what each file inside it does.

The chain takes disk space as it grows, so keep free room on the drive that holds the data folder. Do not move the data folder during a sync.

## When the sync stops before the tip
A sync can stall on a peer problem, a port block or an old build. If the block count stops moving, the fix order in <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-not-syncing.md">Validity Wallet not syncing</a> covers the current build, peer checks and the local database.

When a damaged block database is found, the current wallet shows a reindex prompt instead of closing. Accept the prompt and the wallet rebuilds the local database from the chain data.

## Finish setup after the sync
Once the chain reaches the tip, use the <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-setup-checklist.md">Validity Wallet setup checklist</a> to set a password, copy wallet.dat to an offline drive and unlock staking. The wallet is then ready for receiving, sending and validating blocks.

Keep the installer from the release page until you have the backup and the password stored in separate safe places.

## FAQ
### Do I need the whole blockchain to use Validity Wallet?
Validity Wallet is a full desktop client and verifies the chain itself, so the first start downloads the blocks from peers. Later starts only fetch new blocks after the tip.

### Can I use the wallet while the chain syncs?
You can open the wallet and view its screens while blocks download. Balances and staking become reliable only after the chain catches up to the current tip.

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
- [Validity Wallet setup checklist](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-setup-checklist.md)
- [Fix Validity Wallet not syncing](https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-not-syncing.md)
- [Find the Validity Wallet data folder](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-data-folder.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
