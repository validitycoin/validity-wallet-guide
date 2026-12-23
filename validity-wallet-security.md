![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# Is Validity Wallet Safe? Self-Custody Security Explained

How the desktop wallet protects keys and what you must do.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Install only official files, so <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> from the release page and check the SHA-256 value.

Validity Wallet is a self-custody desktop wallet that keeps keys on your own computer under a password you choose. Safety depends on a real build, a strong password, an offline wallet.dat backup and keeping the file away from websites and messages.

<!-- ARTICLE-BODY-BEGIN -->

## Keys stay on your own computer
Validity Wallet creates and stores private keys on your machine, protected by the wallet password. No account, email or identity check sits between you and the wallet, and the full client verifies the chain itself.

That control has a trade: you hold the keys instead of a company. The comparison of <a href="https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-vs-exchange.md">Validity Wallet or an exchange</a> explains what changes when you move coins into your own wallet.

## What the wallet password protects
The password encrypts wallet.dat on disk, so a copied file cannot open the keys without it. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-encrypt.md">encrypt a Validity Wallet</a> shows how to set it and when the wallet asks for it again.

The password is also needed to unlock staking, and there is no reset link. Store the password apart from the file and from the backup drive.

## Can a crypto wallet get hacked?
A wallet can lose coins when someone gets the wallet file and the password, installs a fake program or tricks the owner into typing secrets on a website. The steps to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-fake-download.md">spot a fake Validity Wallet download</a> close the fake-build gap.

On the network side, the chain uses proof-of-stake validation, and the current build carries the fee fix near block 5312140 to stay on the main chain. Never type your wallet password or a private key on any website or chat.

## Your receiving address is safe to share
A receiving address is the public part of the wallet. Share it with someone who needs to send you VAL, and the coins arrive without giving them access to your keys.

Sharing an address does not let a person take coins, because spending needs the private key inside your wallet. Keep the private key and wallet.dat to yourself.

## Keep wallet.dat backed up and offline
Copy wallet.dat to an offline drive and keep a second copy in a different safe place. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md">back up wallet.dat safely</a> shows the file and the places to store it.

If the password is lost, there is no reset path, as <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-forgot-password.md">forgot Validity Wallet password</a> explains. Keep the password away from the file so a stolen drive does not also hand over the password.

## The downsides of self-custody
Self-custody puts the backup, the password and the device security in your hands, with no support desk that can reset a password or reverse a transfer. The upside is that no exchange failure or withdrawal freeze can block your own keys.

Use a computer you trust and keep the wallet and backups away from shared drives. A careful backup routine removes most of the risk.

## Check that you have the real build
Before you install or update, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and compare the SHA-256 value for your system. The release page lists one file for Windows, macOS and Linux.

Keep the installer until your backup is fresh and the wallet is synced. Then remove old installers from your Downloads folder.

## FAQ
### Which crypto wallet is the safest?
A self-custody desktop wallet keeps keys on your own computer and leaves no account on a server. Validity Wallet adds a local password and a full-node check of the chain.

### Can a crypto wallet be hacked?
A wallet file can be stolen if a device is infected or a fake build is installed. Keeping the build official, the password private and wallet.dat offline removes most of that risk.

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
- [Encrypt a Validity Wallet](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-encrypt.md)
- [Back up wallet.dat safely](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md)
- [Spot a fake Validity Wallet download](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-fake-download.md)
- [Validity Wallet or an exchange](https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-vs-exchange.md)
- [Forgot Validity Wallet password](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-forgot-password.md)
