![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# What Is Validity Coin (VAL)?

The proof-of-stake coin behind the Validity network.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


To hold VAL yourself, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and create the wallet on your own computer.

VAL is the native coin of the Validity proof-of-stake network. It pays transaction fees, rewards stakers who validate blocks, and moves between wallets on the Validity chain.

<!-- ARTICLE-BODY-BEGIN -->

## What VAL is and how the network runs
Validity is a decentralised digital currency with near-instant transaction speeds and negligible transaction fees. The network uses proof of stake 3.0 with proof-of-stake voting (PoSV3) and a boosted proof-of-stake design, and Validity Wallet builds on Bitcoin Core 0.13.2 with newer patches.

The official desktop client is described in <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-explainer.md">what Validity Wallet is</a>. It downloads and verifies the Validity chain itself, so balances and transfers do not depend on a third-party server.

## Proof of stake and block rewards
VAL holders can validate blocks by leaving a synced wallet open and unlocked for staking. No pool and no custodian sit between the holder and the network, and coins mature after they arrive before they take part in staking.

The guide to <a href="https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md">stake VAL in Validity Wallet</a> shows the unlock step, coin maturity and the staking status in the wallet. Rewards arrive as the wallet validates blocks for the chain.

## Where VAL comes from: the Radium rebrand
The network started as Radium (RADS). The 1:1 rebrand from RADS to VAL was announced on 21-22 December 2020, and the coin took the VAL ticker after the change.

Holders from the Radium years keep the same keys and move to VAL at the 1:1 rate announced in December 2020. The same desktop wallet now holds and stakes VAL.

## How people buy and hold VAL
There is no in-wallet purchase flow, so buyers use an exchange or a trading service to get VAL and then withdraw it to their own wallet. The explainer on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-buy-val.md">where to buy VAL and check the price</a> covers the market checks before a purchase.

After a purchase, send the VAL to your Validity Wallet receiving address and check the transfer on the explorer. The address comes from your own wallet, so the coins sit under your keys.

## Keep VAL in your own wallet
Self-custody means the private keys stay on your computer, protected by your wallet password. The project publishes updates under versioned releases, and the article on <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-active.md">Validity coin release history</a> shows that development continues.

Keep the wallet backed up and encrypted before you hold a large balance. When you install on a new computer, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> from the official release page.

## FAQ
### Is VAL a token on another chain?
No. VAL runs on the Validity proof-of-stake network, and Validity Wallet is a full desktop client for that network.

### Can I stake VAL in the desktop wallet?
Yes. Keep the wallet open, synced and unlocked for staking to validate blocks and earn rewards.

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
- [What Validity Wallet is](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-explainer.md)
- [Stake VAL in Validity Wallet](https://github.com/validitycoin/validity-staking-guide/blob/HEAD/validity-wallet-staking.md)
- [Validity coin release history](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-active.md)
- [Where to buy VAL and check the price](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-buy-val.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
