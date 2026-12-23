![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# How to Spot a Fake Validity Wallet Download

Check the file name, the checksum and the source page.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Only the official release page is the source for the files, so <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> from there and nowhere else.

A fake Validity Wallet download usually comes from a copycat page, an ad or a direct message. Check the file name, the SHA-256 value and the page it came from before you install anything.

<!-- ARTICLE-BODY-BEGIN -->

## Where the real Validity Wallet files live
The official release tag is v13.2.1.1 and it lists three files: the Windows .exe, the macOS .dmg and the Linux .zip. The <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-download-guide.md">Validity Wallet download guide</a> names each file and links the install steps for each system.

The release page also lists the SHA-256 value for every file. A real download matches that value exactly.

## Check the file name and SHA-256
Compare the saved file name with the release page. A real file reads validity-wallet-v13.2.1.1-windows.exe, validity-wallet-v13.2.1.1-macos.dmg or validity-wallet-v13.2.1.1-linux.zip with no words added.

Then run the system checksum tool on the file and compare the result with the SHA-256 on the page where you can <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a>. If the two values differ, delete the file and download it again.

## Signs of a copycat download page
A copycat page can copy the logo, the screenshots and the wording of the real site. Look at where the link goes: the real file sits on the official release page, while copycat pages often use file hosts or short links.

Other signs include a request for your wallet password, a request to type a private key on the page, or an offer to recover lost funds. Close the page and return to the official release page.

## If you already ran an unofficial file
Stop the program and disconnect the computer from the internet. Move any VAL to a wallet you control on a clean computer, following the habits in <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-security.md">Validity Wallet security</a> on the new machine.

Then remove the unofficial program and install the official build. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-update.md">update Validity Wallet to v13.2.1.1</a> shows the clean install order with your saved wallet.dat.

## Verify every new download
The check takes one minute and protects the keys on your computer. Keep the SHA-256 values next to your backup so you can check the next update against the same list.

## FAQ
### How do I verify a download on Windows?
Compare the file name and SHA-256 value with the release page before you run the .exe. A matching SHA-256 confirms the file is the official one.

### Do I need extra software to check SHA-256?
Windows, macOS and Linux each include a built-in checksum tool. Use it on the downloaded file and compare the result with the release page.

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
- [Validity Wallet download guide](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-download-guide.md)
- [Update Validity Wallet to v13.2.1.1](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-update.md)
- [Validity Wallet security](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-security.md)
- [Back up wallet.dat safely](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
