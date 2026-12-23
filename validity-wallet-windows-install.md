![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# How to Install Validity Wallet on Windows

Run the official installer, keep wallet.dat and finish first setup.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Before the first start, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and confirm the Windows file name ends in -windows.exe.

Run validity-wallet-v13.2.1.1-windows.exe from the official release page and accept the Windows prompt. The setup wizard shows the Validity data folder, then the wallet opens and starts its first sync.

<!-- ARTICLE-BODY-BEGIN -->

## Before you start the Windows installer
Save the .exe file to your Downloads folder and check that the name matches the release page exactly. Confirm the SHA-256 value with the steps to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-fake-download.md">verify a Validity Wallet installer</a> before you double-click the file.

Close any older Validity Wallet window first. A window that is still running can lock the data folder during the install.

## Run the Validity Wallet setup wizard
The wizard has a short path from download to first start. Follow it in this order:

1. Double-click validity-wallet-v13.2.1.1-windows.exe.
2. Choose Yes when Windows asks about running the new program.
3. Pick the install location or keep the default.
4. Wait while the wizard copies the files.
5. Note the Validity data folder shown on the wizard screen.
6. Choose Finish and let the wallet window open.

The wizard shows the data folder so you know where wallet.dat will be created. Write that location down or take a screenshot for your records.

## Where Windows keeps your wallet file
The wallet file is wallet.dat in the Validity data folder. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-data-folder.md">find the Validity Wallet data folder</a> explains how to open the folder from File Explorer and what each file inside it does.

Do not delete the data folder to fix a slow or stuck wallet. Keep the folder and the wallet file in place while you check the sync or update the build.

## Finish first start and protect the file
The wallet begins syncing the chain as soon as it opens and asks for no account, email or identity check. Use the <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-setup-checklist.md">Validity Wallet setup checklist</a> to encrypt the wallet, let the sync finish and copy wallet.dat to an offline drive in the right order.

If you find an older installer on the computer, replace it with the current release. When you need the installer again, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> for Windows and run the same wizard.

## FAQ
### Do I need to remove an older Validity Wallet first?
Close the old wallet and keep a copy of wallet.dat before you run the new installer over the old build. The installer keeps your existing data folder and wallet file in place.

### Windows shows a security warning. Is that normal?
Windows SmartScreen can warn about a new program downloaded from the internet. Choose More info and Run anyway only after you check the official file name and its SHA-256 value.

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
- [Spot a fake Validity Wallet download](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-fake-download.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
