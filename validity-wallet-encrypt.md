![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# How to Encrypt Your Validity Wallet with a Password

Lock the wallet file with a password before you hold VAL.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Encrypt after you install, so <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and let the chain sync start before you change the wallet settings.

Encrypt Validity Wallet by opening Settings and adding a password before any VAL arrives. The password protects the private keys on disk, is asked on every start and is also needed to unlock staking.

<!-- ARTICLE-BODY-BEGIN -->

## Why the wallet password matters
The password locks the private keys inside wallet.dat while the wallet is closed. Without the password, a person who copies the file cannot open the keys and move your VAL.

The password does not hide the transaction history from the network, because Validity transactions are public. The explainer on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-security.md">Validity Wallet security</a> covers what the password protects and what it does not.

## Set a password inside Validity Wallet
Open the wallet and wait until the main window loads. Go to Settings, open the wallet security or encrypt section, then create a password.

1. Choose a password with several words and symbols.
2. Type it twice in the fields the wallet shows.
3. Confirm the change and restart the wallet when asked.
4. Enter the password at the prompt to open the wallet again.

The wallet asks for the password on every start after encryption. Store the password in a password manager or on paper in a safe place, not in a file inside the data folder.

## Unlock the encrypted wallet for staking
Staking needs the keys unlocked while the wallet runs. When the chain is synced, open the staking control and enter the password at the unlock prompt; the steps to <a href="https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md">stake VAL in Validity Wallet</a> show the rest of the setup.

The wallet keeps staking while it stays open, synced and unlocked for staking. Closing the wallet or locking it stops block validation until you unlock it again.

## Save the password apart from wallet.dat
There is no reset link for a wallet password. The guide on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-forgot-password.md">forgot Validity Wallet password</a> explains that a forgotten password cannot be recovered, so keep a backup and the password in separate safe places.

Do not store the password in the same folder as the wallet file or in the same bag as the drives. If someone gets both the file and the password, the encryption no longer protects the keys.

## Re-encrypt and back up after changes
Set the password first and then take a fresh copy of the file. The guide to <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md">back up wallet.dat safely</a> explains that the encrypted file needs the password to open, so make the copy after encryption and test it.

If you started from an older build, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and set the password in the current wallet instead.

## FAQ
### Can Validity support reset my wallet password?
No. The password protects your own wallet file only, so nobody can reset it for you.

### Does an encrypted wallet still stake?
Yes. After you unlock it for staking, the wallet keeps validating blocks while it stays open, synced and connected.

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
- [Forgot Validity Wallet password](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-forgot-password.md)
- [Stake VAL in Validity Wallet](https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md)
- [Back up wallet.dat safely](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-backup.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
