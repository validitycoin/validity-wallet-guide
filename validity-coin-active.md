![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# Is Validity Coin Still Active? Release History and Status

Current release status and how the network keeps going.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Install the current build to stay on the main chain: <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> for your desktop system.

Validity is actively maintained. The current desktop release is v13.2.1.1, the network accepts staking from the desktop wallet, and the project ships versioned updates with change lists.

<!-- ARTICLE-BODY-BEGIN -->

## Current release status
The current release tag is v13.2.1.1, and the notes on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-release-notes.md">what changed in Validity Wallet v13.2.1.1</a> list the fee fix, the reindex prompt and the shorter transaction list. Each tag carries its own version number and files for Windows, macOS and Linux.

The setup wizard in this release also shows the Validity data folder during install. That change makes wallet.dat easier to find for backups and restores.

## From Radium to Validity
The network began as Radium (RADS) and moved to Validity (VAL) at a 1:1 rate. The rebrand was announced on 21-22 December 2020, and the desktop wallet has carried the Validity name since then.

The explainer on <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-radium-explainer.md">what Radium coin is</a> covers the older name and the migration history for long-time holders.

## What keeps the project moving
Updates arrive as new release tags when fixes and features are ready, each with a version number and a change list. The client is open source under the MIT licence, and the release page publishes the files and checksums for every version.

The article on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-explainer.md">what Validity coin is</a> covers the network design behind the updates. The project continues to publish builds for all three desktop systems.

## Staking and network support
Holders support the network by leaving a synced wallet open and unlocked for staking. The guide to <a href="https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md">stake VAL in Validity Wallet</a> shows the steps and how rewards appear.

Staking needs the desktop wallet, and the coins mature after they arrive. There is no pool and no custodian in the process.

## Get the latest release
Run the current desktop build so your wallet stays on the main chain. When you install on a new computer, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and restore your wallet.dat backup.

The release page lists the checksum values for each system. Compare them before you install.

## FAQ
### When was Validity created?
Validity continues the Radium network, and the 1:1 rebrand from RADS to VAL was announced on 21-22 December 2020.

### Can old Radium holders still access coins?
Old Radium wallet files can be restored with the current wallet, and the migration guide covers the file steps. The rebrand changed the ticker 1:1 from RADS to VAL.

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
- [Validity Wallet release notes](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-release-notes.md)
- [What Radium coin is](https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-radium-explainer.md)
- [What Validity coin is](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-explainer.md)
- [Stake VAL in Validity Wallet](https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
