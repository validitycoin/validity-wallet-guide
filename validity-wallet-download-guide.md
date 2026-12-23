![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# Validity Wallet Download: Official Files for Windows macOS and Linux

Pick the official installer for your system, then check it.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


The safe starting point is to <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> from the official release page and ignore copycat sites.

Download Validity Wallet only from the official release page and pick the file for your operating system. Windows uses the .exe installer, macOS uses the .dmg disk image, and Linux uses the .zip archive.

<!-- ARTICLE-BODY-BEGIN -->

## Official download files for each system
Release tag v13.2.1.1 carries three files, one for each desktop system. The Windows file is validity-wallet-v13.2.1.1-windows.exe, the macOS file is validity-wallet-v13.2.1.1-macos.dmg, and the Linux file is validity-wallet-v13.2.1.1-linux.zip.

All three builds use the same wallet.dat format, so a wallet file can move between Windows, macOS and Linux. Choose the file that matches the computer you will run the wallet on.

## Check the file before you run it
Unofficial copies can appear on download sites and video descriptions. Compare the file name and SHA-256 value with the release page, and read the steps to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-fake-download.md">spot a fake Validity Wallet download</a> before you open anything.

The official release page lists each file with its own SHA-256 value. If a file name has extra words, a different version number or a different checksum, do not run it.

## Install steps for each desktop system
On Windows, run the .exe installer and follow the wizard through each screen. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-windows-install.md">install Validity Wallet on Windows</a> lists what each wizard page asks for.

On macOS, open the disk image and drag Validity Wallet into Applications. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-macos-install.md">install Validity Wallet on macOS</a> covers the first launch and the data folder location.

On Linux, unpack the zip archive into a folder you own and start the program inside. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-linux-install.md">install Validity Wallet on Linux</a> explains the archive layout and the first start.

## Keep the current release
An older build can miss the fee fix for the sync stall near block 5312140 and the reindex prompt for a damaged block database. If you already run an old copy, use the guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-update.md">update Validity Wallet to v13.2.1.1</a> before you move funds.

The release page is the only place to get the current files. When you need a clean download, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and keep the installer until you have a fresh backup of wallet.dat.

## FAQ
### Which systems does Validity Wallet run on?
Validity Wallet runs on 64-bit Windows 10 (1909) or later, macOS 12 or later, and x64 Linux such as Ubuntu 20.04 or later. The same wallet.dat file works on all three systems.

### How do I download Validity Core?
Validity Core is the alternate name for Validity Wallet, so the download files and install steps are identical. Use the same official release page and pick the file for your system.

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
- [Install Validity Wallet on Windows](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-windows-install.md)
- [Install Validity Wallet on macOS](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-macos-install.md)
- [Install Validity Wallet on Linux](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-linux-install.md)
- [Spot a fake Validity Wallet download](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-fake-download.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
