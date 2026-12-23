![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# Forgot Your Validity Wallet Password? What to Do

What a forgotten password means and the only paths back.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Get the current build before you restore, so <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> is ready when you find a backup you can open.

A forgotten Validity Wallet password cannot be reset or recovered. Your only paths back are a backup made with a password you know, or finding the password in your own notes, so check saved copies before you give up.

<!-- ARTICLE-BODY-BEGIN -->

## Why no one can reset a wallet password
The password encrypts wallet.dat on your own computer. Validity Wallet stores no copy of the password and no account behind it, so there is no reset link and no support step that opens the file for you.

The guide on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-encrypt.md">encrypt a Validity Wallet</a> explains how the password locks the private keys. Once the wallet is locked with a password you cannot recall, the file stays closed.

## Try the password on another saved copy
An earlier backup may have been made before you changed the password. Look through every drive, folder and paper note where you stored a wallet copy, using the guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md">back up wallet.dat safely</a> as a reminder of the usual places.

Try the passwords you commonly use on each backup in turn. Open the wallet with a copy first, and do not overwrite the file you cannot open until you know the older copy works.

## Restore an older backup with a known password
When you find a backup you can open, the steps to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-restore.md">restore a Validity wallet from backup</a> put that file in place on your computer. The wallet then asks for the password that belongs to that backup.

The restored wallet shows the balance from the day you made the backup. Payments received after that date appear once the wallet has the newer keys, so check your transaction dates before you assume the balance is complete.

## Protect the new password from day one
After you are back in the wallet, set a password you can store safely and keep it apart from the file. The habits in <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-security.md">Validity Wallet security</a> help you keep the password, the wallet file and the backup separate.

Write the new password on paper and keep it where you keep important documents, or use a password manager you control. Take a fresh backup after the new password is set so the file and the password match.

## Check the wallet build before you restore
Use the current build with the restored file. If the computer has an old installer, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and install it before you copy the backup into the data folder.

The current build carries the fee fix for the sync stall near block 5312140 and the reindex prompt for a damaged block database. Those changes make the restore smoother on a fresh computer.

## FAQ
### Can I recover VAL if I forgot the password and have no backup?
No. Without the password or a backup made with a known password, the encrypted wallet file cannot be opened.

### Is the wallet password the same as a recovery phrase?
No. The password unlocks wallet.dat on your own computer. Keep both the file and the password away from websites and messages.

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
- [Encrypt a Validity Wallet](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-encrypt.md)
- [Back up wallet.dat safely](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md)
- [Restore a Validity wallet from backup](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-restore.md)
- [Validity Wallet security](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-security.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
