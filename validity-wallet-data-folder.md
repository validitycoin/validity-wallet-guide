![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# Where Is the Validity Wallet Data Folder?

Find wallet.dat, the chain data and wallet settings.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


The v13.2.1.1 setup wizard shows the folder path, and <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> gives you that wizard before you move any files.

The Validity data folder is the working folder that holds wallet.dat, the block database and wallet settings. The v13.2.1.1 setup wizard shows the folder during install, and the wallet reads the same folder on every start.

<!-- ARTICLE-BODY-BEGIN -->

## What lives in the Validity data folder
The data folder keeps wallet.dat together with the chain database and the wallet settings. wallet.dat holds the private keys and the transaction records for your addresses, while the block database holds the verified Validity chain.

The setup wizard creates the folder and reports its path on the install screen. Keep the path in your notes so you can open the folder from a file manager later.

## How the setup wizard shows the folder
Version 13.2.1.1 added a screen in the setup wizard that shows the Validity data folder. The <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-setup-checklist.md">Validity Wallet setup checklist</a> explains what to do after you note that path: finish the sync, add a password and copy wallet.dat.

If you already run the wallet, open the same folder from the path you noted. On Windows, macOS and Linux the folder layout is the same for the wallet file and the chain data.

## Open the folder on Windows macOS and Linux
On Windows, open File Explorer and paste the path from the wizard into the address bar. On macOS, open Finder, choose Go to Folder and paste the path. On Linux, open your file manager and enter the path in the location bar.

Inside the folder, look for wallet.dat at the top level. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md">back up wallet.dat safely</a> explains which file to copy and where to store the copy.

## Copy or replace wallet.dat inside it
To back up, close the wallet and copy wallet.dat to an offline drive. To move the wallet to another computer, read the steps to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-restore.md">restore a Validity wallet from backup</a> before you replace the file on the new machine.

Keep the file name wallet.dat unchanged. A renamed file will not appear in the wallet on the next start.

## Keep the folder when you update
An update replaces the Validity Wallet program and keeps the data folder intact. Follow the guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-update.md">update Validity Wallet to v13.2.1.1</a> and leave wallet.dat and the block database where they are.

Never delete the data folder to solve a slow wallet or a sync problem. Start from the current build: <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and use the repair guides that keep your keys in place.

## FAQ
### Where is wallet.dat kept?
wallet.dat sits at the top level of the Validity data folder on every supported system. Open the folder with the path from the setup wizard and copy the file from there.

### Is the data folder the same as the program folder?
No. The program folder holds the Validity Wallet application, while the data folder holds wallet.dat, the chain database and settings. Updating the program leaves the data folder in place.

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
- [Back up wallet.dat safely](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md)
- [Restore a Validity wallet from backup](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-restore.md)
- [Update Validity Wallet to v13.2.1.1](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-update.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
