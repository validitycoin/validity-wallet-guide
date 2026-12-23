![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# Validity Wallet Setup Checklist: Sync Encrypt and Back Up

The first-run order that keeps your VAL safe and ready.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Install the current build first, so <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> before you open the setup wizard.

Work through four steps in order: let the wallet sync the chain, set an encryption password, copy wallet.dat to an offline drive, and unlock the wallet for staking. Each step builds on the one before it, so do not skip the backup.

<!-- ARTICLE-BODY-BEGIN -->

## Step 1: let the chain finish syncing
Validity Wallet is a full desktop client, so the first start downloads and verifies the Validity chain. The explainer on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-full-node.md">Validity Wallet full node syncing</a> describes what the progress bar is doing and why the first sync takes longer than later starts.

Keep the wallet open until the sync reaches the tip of the chain. You can use the wallet while it syncs, but balances and staking become reliable only after the chain is current.

## Step 2: put a password on the wallet
Open Settings and set a password before you receive any VAL. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-encrypt.md">encrypt a Validity Wallet</a> explains what the password protects and asks you to confirm it on restart.

An encrypted wallet asks for the password each time the application opens and when you unlock it for staking. Store the password apart from the computer and never put it in the same folder as wallet.dat.

## Step 3: copy wallet.dat off the computer
Close the wallet, then find wallet.dat in the Validity data folder. Copy the file to an external drive or another computer you control, and use the guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md">back up wallet.dat safely</a> to confirm you have the right file.

Take the backup again after you add a password or receive a new payment. A wallet.dat copy holds the keys in the state they were when you copied the file.

## Step 4: unlock staking when the sync is done
When the chain is current, open the staking control in the wallet and unlock the wallet for staking. The steps to <a href="https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md">stake VAL in Validity Wallet</a> cover coin maturity, the unlock prompt and how the wallet shows staking status.

Staking runs while the wallet stays open and synced. Rewards arrive as the wallet validates blocks for the network, with no pool and no custodian in between.

## Keep the checklist repeatable
Repeat these steps after every restore or update. Before you install another version, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a>, close the wallet and copy wallet.dat again.

Keep the installer, the wallet backup and the password in separate safe places. That way a lost drive or a forgotten password never locks you out of the wallet file.

## FAQ
### Do I need to finish the sync before I back up?
The wallet exists as soon as the file is created, and a backup after the first sync keeps used addresses and their keys together. Copy wallet.dat again after you add a password.

### How long should the first setup take?
The wizard and password steps take a few minutes, while the first chain sync is the long part and depends on your connection and disk. Leave the wallet open to finish it.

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
- [Validity Wallet full node syncing](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-full-node.md)
- [Encrypt a Validity Wallet](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-encrypt.md)
- [Back up wallet.dat safely](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md)
- [Stake VAL in Validity Wallet](https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
