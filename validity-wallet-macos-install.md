![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# How to Install Validity Wallet on macOS

Open the official disk image and place the wallet in Applications.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


To begin safely, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and confirm the macOS file ends in -macos.dmg.

Download validity-wallet-v13.2.1.1-macos.dmg, open it and drag Validity Wallet into Applications. The first launch starts the setup wizard, shows the data folder and begins the chain sync.

<!-- ARTICLE-BODY-BEGIN -->

## Download and verify the macOS disk image
Save the .dmg file from the official release page and leave the browser copy alone. Check its SHA-256 value with the guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-fake-download.md">check a Validity Wallet disk image</a> before you open the file.

The official disk image contains one application icon and an Applications shortcut. If the disk image asks for extra software or shows several unknown files, stop and download it again from the release page.

## Move Validity Wallet into Applications
Drag the Validity Wallet icon onto the Applications folder inside the opened disk image. Then eject the disk image and open Validity Wallet from Launchpad or Applications.

macOS may ask whether to open an application downloaded from the internet. Choose Open after you have checked the file name and SHA-256 value. The wallet window then starts the setup wizard on first launch.

## The Validity data folder on macOS
The wallet file is wallet.dat inside the Validity data folder. The article to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-data-folder.md">locate the Validity Wallet data folder</a> shows how to reach it in Finder and which file to copy for a backup.

Do not move or delete the data folder to solve a launch problem. The folder holds the keys, the block database and the wallet settings together.

## First launch checklist for macOS
The setup wizard shows the data folder during install, and the <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-setup-checklist.md">Validity Wallet setup checklist</a> covers the sync, password and backup steps that come next. Set the password before you receive any VAL and copy wallet.dat after the chain is synced.

If you have an older copy in Applications, replace it with the current build from the release page. When you need the current file, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> for macOS and repeat the drag into Applications.

## FAQ
### Does Validity Wallet run on Apple silicon Macs?
Validity Wallet is a 64-bit desktop application and runs on Apple silicon and Intel Macs that meet the macOS 12 requirement. The same .dmg file serves both kinds of Mac.

### Can I move wallet.dat from Windows to macOS?
Yes, the Windows, macOS and Linux builds all use the same wallet.dat format. Copy the file into the Validity data folder on the Mac and open the wallet.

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
- [Where is the Validity Wallet data folder](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-data-folder.md)
- [Spot a fake Validity Wallet download](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-fake-download.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
