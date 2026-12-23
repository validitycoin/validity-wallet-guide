![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# What Is Validity Smartchain Core?

The older name that points to the Validity desktop wallet.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


The current desktop client carries the Validity Wallet name, so <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> for your system.

Validity Smartchain Core is the older name that still appears in search results and bookmarks for the Validity desktop client. The same client is published today as Validity Wallet, with the VAL coin on the Validity network.

<!-- ARTICLE-BODY-BEGIN -->

## What the Smartchain Core name means today
Validity Smartchain Core is an older label for the Validity desktop client from the Radium SmartChain era. The application itself is the same line of software that now ships as Validity Wallet under release tag v13.2.1.1.

The desktop client downloads and verifies the Validity chain, stores keys locally and stakes VAL while it is open. The current name for that program is Validity Wallet.

## Validity Smartchain in the Radium years
SmartChain and Smartchain Core belong to the Radium era of the project. Radium (RADS) became Validity (VAL) at a 1:1 rate, and the rebrand was announced on 21-22 December 2020.

The explainer on <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-radium-explainer.md">what Radium coin is</a> covers the older name and the trading history. Long-time holders keep the same wallet keys through the change.

## From SmartChain to the VAL network
After the rebrand, the coin on the network is VAL and the desktop client is Validity Wallet. The article on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-explainer.md">what Validity coin is</a> covers the proof-of-stake design behind the coin.

The release files also changed name with the rebrand. Current installers carry the validity-wallet prefix and a Validity Wallet version number.

## What the desktop wallet does today
Validity Wallet holds, sends and stakes VAL from your own computer. The explainer on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-explainer.md">what Validity Wallet is</a> describes the full-node sync, the encrypted wallet file and the built-in swap screen.

The project still ships versioned updates for Windows, macOS and Linux. The article on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-active.md">Validity coin release history</a> covers the current status and the latest changes.

## Where to get the current client
Install the current build instead of an old Smartchain Core page. When you need the file, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and compare the SHA-256 value before you run it.

The setup wizard in v13.2.1.1 shows the Validity data folder during install. That folder holds wallet.dat, which works with the older Radium-era wallet keys after the rebrand.

## FAQ
### Is Validity Smartchain Core a different wallet?
No. The Smartchain Core label refers to the Validity desktop client from the Radium era, while the current release is published as Validity Wallet.

### What is Validity Smartchain?
Validity Smartchain is the Radium-era name for the network and the tools around the RADS coin. After the 1:1 rebrand the coin is VAL and the desktop wallet is Validity Wallet.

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
- [What Radium coin is](https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-radium-explainer.md)
- [What Validity coin is](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-explainer.md)
- [What Validity Wallet is](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-explainer.md)
- [Validity coin release history](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-active.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
