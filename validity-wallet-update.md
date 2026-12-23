![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# How to Update Validity Wallet to v13.2.1.1 Safely

Keep wallet.dat, replace the old app and stake again.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Back up first, then <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and close the wallet before you start the installer.

Update Validity Wallet by backing up wallet.dat, uninstalling the old app, installing v13.2.1.1 and opening it with the saved wallet file. Your keys and balances stay in the Validity data folder through the whole process.

<!-- ARTICLE-BODY-BEGIN -->

## What the v13.2.1.1 update changes
Version 13.2.1.1 carries a fee-handling fix that stops the sync stall near block 5312140 and keeps the wallet on the main chain. It also adds a reindex prompt for a damaged block database and limits the transaction list to the newest 2,000 entries.

The release notes on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-release-notes.md">what changed in Validity Wallet v13.2.1.1</a> list each change in one place. Read them before you update so you know what the new build does on first start.

## Back up wallet.dat before the update
Close the old wallet and copy wallet.dat from the Validity data folder to an offline drive. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md">back up wallet.dat safely</a> shows the file to copy and where to keep the second copy.

Keep the backup connected only while you copy. A fresh backup lets you roll back if the new build or the computer has a problem.

## Install the new build over the old one
Close every Validity Wallet window, then uninstall the old application. Your data folder remains in place because the uninstall removes the program, not the keys.

1. Open the official release page.
2. Pick the file for Windows, macOS or Linux.
3. Run the installer and follow the wizard.
4. Let the wallet open and check the version on the About screen.

If you need the file again, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and pick the same system. Do not delete the Validity data folder at any step.

## Open the saved wallet file again
The new build reads the same wallet.dat from the Validity data folder and asks for your password. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-restore.md">restore a Validity wallet from backup</a> covers the file placement if you move to a new computer at the same time.

If the chain needs to rebuild local blocks, the wallet shows a reindex prompt and continues on its own. Wait for the sync to reach the tip before you judge balances or staking status.

## Staking after an update
The update closes the wallet, so staking stops while the wallet is closed. After the sync reaches the tip, unlock the wallet for staking again; the steps to <a href="https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md">stake VAL in Validity Wallet</a> repeat the unlock and maturity details.

Check that staking is active before you leave the computer. Keep the wallet open and synced to keep validating blocks.

## FAQ
### Will updating delete my coins?
No. The update replaces the program and keeps the Validity data folder with wallet.dat inside it, so your keys and balances remain.

### Do I need to uninstall the old version first?
Close the wallet, keep your backup copy and uninstall the old app before you run the new installer. Your data folder stays in place during the uninstall.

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
- [Validity Wallet release notes](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-release-notes.md)
- [Back up wallet.dat safely](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md)
- [Restore a Validity wallet from backup](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-restore.md)
- [Stake VAL in Validity Wallet](https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
