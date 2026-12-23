![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# How to Restore a Validity Wallet from wallet.dat

Put a saved wallet file back and reach your VAL.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Restore with the current build, so <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> before you copy a backup file into the data folder.

Restore Validity Wallet by closing the application, copying your saved wallet.dat into the Validity data folder and starting the current build. The wallet asks for the backup password, then syncs the chain and shows the balance.

<!-- ARTICLE-BODY-BEGIN -->

## What a wallet.dat restore can and cannot do
A restore brings back the keys that were inside wallet.dat when you copied it. If the backup was made before a payment arrived, the payment shows only after the wallet has the keys that came with it.

Only a file you already saved can be restored. Keep the habit from the guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md">back up wallet.dat safely</a> so you always have a recent copy on an offline drive.

## Put wallet.dat in the Validity data folder
Close Validity Wallet completely, then open the Validity data folder on the new or repaired computer. Replace the existing wallet.dat with your backup and keep the name wallet.dat with no extra words.

The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-data-folder.md">find the Validity Wallet data folder</a> shows where the folder is on Windows, macOS and Linux and how the setup wizard reports the path. If the data folder does not exist yet, start the wallet once so the wizard creates it, then close the wallet and copy the file in.

## Start the current wallet build
Run Validity Wallet from the current release so the wallet reads the restored file with the latest chain rules. If the computer has an old installer, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and install it before you copy the backup.

To replace an old build without losing the data folder, follow the guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-update.md">update Validity Wallet to v13.2.1.1</a>. The update changes the program and leaves your wallet.dat in place.

## After the restore: sync and check balances
Open the wallet and enter the password that was set when the backup was made. Let the chain sync reach the tip and check that the balance and transaction history match the backup date.

If the password is missing, the guide on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-forgot-password.md">forgot Validity Wallet password</a> explains what a forgotten password means. There is no reset link for a wallet password, so a backup with a known password is the path back.

## Do not delete the data folder to fix problems
Never delete the Validity data folder as a repair step. The folder holds wallet.dat and the block database, and deleting it removes the keys unless you have a separate backup.

For a sync or startup problem, keep the folder and work through the repair guides instead. A reindex prompt or a peer check fixes the local data without removing your wallet file.

## FAQ
### Can I get my VAL back without a backup?
No. The keys exist only in wallet.dat, so without a copy of the file there is nothing to restore. A backup made before the loss is the only way back.

### Can I move wallet.dat to another computer?
Yes. Install Validity Wallet on the new computer, close it, copy wallet.dat into the Validity data folder and start the wallet again.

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
- [Back up wallet.dat safely](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md)
- [Find the Validity Wallet data folder](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-data-folder.md)
- [Forgot Validity Wallet password](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-forgot-password.md)
- [Update Validity Wallet to v13.2.1.1](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-update.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
