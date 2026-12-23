![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# How to Check If a Crypto Coin Is Legit: Validity Checklist

Five checks to run before you trust a coin or a wallet.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Start the checks with the wallet file, so <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> from the official release page only.

A real crypto project publishes its client, its source code and its checksums, and its wallet keeps keys on your own computer. Run these checks on Validity or any other coin before you hold value.

<!-- ARTICLE-BODY-BEGIN -->

## Check the source code and licence
A legitimate project lets people inspect the software and the licence terms. Validity Wallet is open source under the MIT licence, and the source sits in the project's public repository.

The explainer on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-explainer.md">what Validity Wallet is</a> describes the official desktop client. A closed client with no licence page is a reason to look closer before you install.

## Check the official download and checksum
A real project lists one official release page and a SHA-256 value for every file. The steps to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-fake-download.md">spot a fake Validity Wallet download</a> show how to compare the file name and the checksum before you run a file.

Skip download sites that bundle extra software or ask for a payment to unlock the wallet. When a download is real, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> from the project page and compare the checksum.

## Check the network and supply facts
Read what the coin does and how its network runs. Validity is a proof-of-stake network with the VAL coin, formerly Radium (RADS), and the article on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-explainer.md">what VAL is</a> covers the network and the rebrand.

Look for clear facts about block rewards and staking rules. A page that promises fixed returns or sky-high yields is a warning sign, not evidence.

## Check that you control your keys
A self-custody wallet creates and stores private keys on your own computer. Validity Wallet keeps the keys in wallet.dat on your machine, and <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-security.md">Validity Wallet security</a> explains what the password protects.

Check whether the project asks you to send coins to an address it controls. Staking in Validity Wallet runs from your own wallet with no pool and no custodian.

## Red flags to walk away from
Walk away from any wallet or coin page that asks for your wallet password, a private key or a recovery phrase. The real desktop wallet never needs those details on a website.

Also treat unsolicited direct messages, lookalike pages and offers to recover lost funds as red flags. Check the official release page yourself instead of following a link from a message.

## FAQ
### Is Validity a known crypto project?
Validity is the proof-of-stake network behind VAL, formerly Radium. The official release page publishes the desktop wallet and its release files.

### What is the fastest red flag for a fake wallet?
A page that asks for your wallet password or a private key is a red flag, because the real wallet never needs those details on a website.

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
- [Validity Wallet security](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-security.md)
- [Spot a fake Validity Wallet download](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-fake-download.md)
- [What VAL is](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-explainer.md)
- [What Validity Wallet is](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-explainer.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
