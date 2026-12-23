![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# How to Back Up wallet.dat in Validity Wallet

Copy the one file that holds your VAL keys.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Close the wallet before you copy the file, and get the current build from <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> if you also plan to update.

Back up wallet.dat by closing Validity Wallet and copying wallet.dat from the Validity data folder to an offline drive. Take a new copy after every new payment, password change and update, and test the copy before you need it.

<!-- ARTICLE-BODY-BEGIN -->

## Find the wallet.dat file on your computer
Validity Wallet stores its keys in wallet.dat inside the Validity data folder. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-data-folder.md">locate the Validity Wallet data folder</a> shows how to open that folder on Windows, macOS and Linux and how the setup wizard shows the path during install.

Close the application first so the file is complete when you copy it. The file name is wallet.dat with no extra words after it.

## Copy the file to an offline drive
Connect an external drive and copy wallet.dat into a folder with the date in its name. Disconnect the drive when the copy finishes, so the backup is not attached to the same computer all the time.

Keep a second copy in a different safe place, such as a second drive at another location. One copy on the same computer as the wallet does not protect you from a disk failure or a lost laptop.

## When to take a new backup
Take a fresh copy after you receive a payment, generate a new receiving address, change the password or install an update. Each of those changes adds keys or rewrites the file, and an older copy will not include the new state.

A wallet.dat copy holds the keys in the state they were when you copied the file. A payment received after the copy will not appear in the restored wallet until the newer keys are restored from a later backup.

## Back up before you encrypt or update
Set the password first, then copy the file again. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-encrypt.md">encrypt a Validity Wallet</a> explains that the encrypted file needs the password to open, so keep the password away from the backup drive.

Before any new version, close the wallet and make one more copy. The steps to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-update.md">update Validity Wallet to v13.2.1.1</a> replace the program and keep the data folder, and the fresh copy is your fallback if the new build needs attention.

## Test the backup before you need it
A backup is useful only if it restores cleanly. Read the steps to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-restore.md">restore a Validity wallet from backup</a> and know where wallet.dat belongs on another computer.

Try the backup on a spare computer or after renaming the current data folder only when you are ready to restore. When you install the current build on the test machine, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> so the restored file opens with current chain rules.

## FAQ
### Where should I store my wallet.dat backup?
Keep one copy on an external drive that stays offline and a second copy in a different safe place. Do not rely on a single copy stored on the same computer as the wallet.

### Does a backup let me recover a forgotten password?
No, the backup holds the same encrypted file, so it opens only with the password you set when you made the copy. Keep the password separate from the file and from the drive.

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
- [Find the Validity Wallet data folder](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-data-folder.md)
- [Restore a Validity wallet from backup](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-restore.md)
- [Encrypt a Validity Wallet](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-encrypt.md)
- [Update Validity Wallet to v13.2.1.1](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-update.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
