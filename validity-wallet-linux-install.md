![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# How to Install Validity Wallet on Linux

Unpack the official zip archive and start the Validity wallet.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


The Linux build is a zip archive, so <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and save validity-wallet-v13.2.1.1-linux.zip first.

Download validity-wallet-v13.2.1.1-linux.zip from the official release page and unpack it into a folder your user account owns. Start the program inside the archive, then let the wallet sync and finish the first-run steps.

<!-- ARTICLE-BODY-BEGIN -->

## Get the Linux archive from the release page
The release tag v13.2.1.1 lists one Linux file, validity-wallet-v13.2.1.1-linux.zip. Save it to your home folder, which is a location your user account can read and write.

Check the SHA-256 value before you unpack the archive. The value on the release page is the reference for the file you saved.

## Unpack and start the Validity wallet
Unpack the zip archive with your file manager or an archive tool. Open the extracted folder and look for the Validity Wallet program inside it.

1. Right-click the archive and choose Extract here or Extract to folder.
2. Open the new folder and find the Validity Wallet program.
3. If the program does not start, open file properties and allow executing the file as a program.
4. Double-click the program and wait for the wallet window.

If the program still does not start after unpacking, the checks in the guide to <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-wont-open.md">fix Validity Wallet not opening</a> cover file permissions, missing libraries and display settings on Linux.

## Where Linux stores wallet.dat
The wallet file is wallet.dat inside the Validity data folder. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-data-folder.md">find the Validity Wallet data folder</a> shows how to reach the folder from your file manager and what each file inside it is for.

Keep the extracted program folder and the data folder separate. Updating the wallet means replacing the program, not deleting the data folder that holds your keys.

## Run the first sync and set your password
The wallet connects to peers and starts downloading the Validity chain as soon as it opens. When the window is ready, follow the <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-setup-checklist.md">Validity Wallet setup checklist</a> to finish the sync, add a wallet password and copy wallet.dat to an offline drive.

Leave the wallet open while the first sync runs. When you need the current build for another Linux computer, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and unpack the same zip archive there.

## FAQ
### Does Validity Wallet need a system package on Linux?
No, the Linux release is a zip archive, so you unpack it and run the program inside without a package manager. Keep the extracted folder in a location your user account owns.

### Where should I unpack the Linux archive?
Unpack it in a folder your user account owns, such as your home folder. That gives the program normal read access and lets the wallet create its data folder.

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
- [Find the Validity Wallet data folder](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-data-folder.md)
- [Fix Validity Wallet not opening](https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-wont-open.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
