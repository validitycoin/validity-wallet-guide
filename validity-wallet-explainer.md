![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# What Is Validity Wallet? Desktop Wallet for VAL Explained

The desktop wallet that holds, stakes and swaps VAL.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Start with <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> so the details below match the build you run.

Validity Wallet is the official desktop wallet for the Validity (VAL) proof-of-stake network. It keeps your private keys on your own computer, downloads and verifies the chain itself, and lets you stake VAL without a pool or a custodian.

<!-- ARTICLE-BODY-BEGIN -->

## How the Validity Wallet desktop client works
Validity Wallet runs on Windows, macOS and Linux as a full desktop client. When you <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-download-guide.md">download Validity Wallet for your system</a> you get one application for your keys, the chain data and the transaction history, with no third-party server needed to show your balance.

The wallet builds on Bitcoin Core 0.13.2 with newer patches from the Validity team. It connects to the Validity peer network, downloads the blocks and checks them locally, so the balance you see comes from your own copy of the chain.

## The first run after you install
The setup wizard shows the Validity data folder during install, and that folder is where wallet.dat lives. Follow the <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-setup-checklist.md">Validity Wallet setup checklist</a> to let the chain sync, add a password and copy the wallet file before you receive coins.

The first sync is the longest part of setup because the client verifies the whole chain. After the sync the wallet is ready for receiving, sending, staking and the VAL to USDT swap screen.

## No account, no signup, no identity check
Validity Wallet has no login, no email step and no identity check. The wallet is created on your computer and the password you choose protects the keys on disk.

Because the keys stay on your machine, wallet.dat is the one file to protect. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md">back up wallet.dat safely</a> shows where the file lives and how to keep a copy on an offline drive.

## Staking VAL while the wallet is open
Validity uses proof of stake, so the wallet can validate blocks for the network when it is open, synced and unlocked for staking. Rewards come from blocks your coins help confirm, with no pool and no custodian holding your VAL.

The full steps to <a href="https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md">stake VAL in Validity Wallet</a> explain the unlock step, coin maturity and the settings that keep staking active. The same desktop window also holds the swap screen and the transaction list.

## Get the current build before you start
Each Validity Wallet guide refers to the current release. If you are setting up for the first time or replacing an old copy, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> before you move coins or change settings.

Keep the installer until you have a backup of wallet.dat and a copy of your password in a safe place. After that, the wallet runs on its own with no account to renew.

## FAQ
### Is Validity Wallet free?
Validity Wallet is free to download and use, and the source code is open under the MIT licence. There is no subscription, no account fee and no paid tier.

### What is ValidityTech?
ValidityTech is the team that develops the Validity network and publishes the official Validity Wallet builds. The wallet on the release page is that official software.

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
- [Validity Wallet download guide](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-download-guide.md)
- [Validity Wallet setup checklist](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-setup-checklist.md)
- [Stake VAL in Validity Wallet](https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md)
- [Back up wallet.dat safely](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
