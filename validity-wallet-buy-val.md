![Validity Wallet guide](assets/validity-wallet-article-banner.png)

# Where to Buy Validity (VAL) and Check the Price Before You Buy

Find a market, check the price and withdraw to your wallet.

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


Set up the wallet before you buy, so <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> and keep your receiving address ready.

Buy VAL on an exchange or trading service that lists the VAL market, then withdraw the coins to your own Validity Wallet. Validity Wallet itself holds, stakes and swaps VAL to USDT, so it has no in-wallet buy button.

<!-- ARTICLE-BODY-BEGIN -->

## Find a market that lists VAL
VAL trades on exchanges and trading services that carry the VAL market. Open the exchange page for VAL and check that the pair and the network details match the Validity network before you deposit funds.

Confirm the withdrawal network name and the coin ticker on the exchange. A VAL withdrawal should go to a Validity network address from your own wallet.

## Check the price and volume before you buy
Prices move all the time, so read the current price and the 24-hour volume on the market page before you confirm any order. Check the fee for the trade and the fee for the withdrawal so the total cost is clear.

Before you pay, read <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-explainer.md">what Validity coin is</a> so you know the proof-of-stake network behind VAL. A price page shows market data, not a promise of future value.

## Withdraw VAL to your own wallet
Copy the receiving address from Validity Wallet and paste it into the exchange withdrawal form. The guide to <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-send-receive.md">send and receive VAL in Validity Wallet</a> shows where the address is on the receive screen.

If you do not have the wallet yet, <a href="https://github.com/validitycoin/validity-wallet/releases/latest">download the latest Validity Wallet release</a> before you buy so the address is ready. Withdraw in one test amount first if the exchange default for VAL is large.

## Confirm the coins arrived
Wait for the exchange to show the withdrawal as complete, then look at the transaction ID. Paste the ID into the Validity explorer with the steps to <a href="https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-explorer-transaction-check.md">check a VAL transaction</a> and compare the destination address with your wallet.

Inside Validity Wallet, the balance appears once the chain is synced to the block that holds the transfer. The transaction list shows the incoming entry at the top.

## Keep the purchase in self-custody
Coins left on an exchange sit in an account you do not control. Move them to your own address and follow the basics in <a href="https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-security.md">Validity Wallet security</a> so the keys stay on your computer.

If you plan to stake, unlock the wallet for staking after the coins mature. Staking runs from the desktop wallet with no pool and no custodian.

## FAQ
### Where can I buy VAL?
Buy VAL on an exchange or trading service that lists the VAL market. Send the coins to your own Validity Wallet address after the purchase.

### Does Validity Wallet have a built-in buy button?
No. Validity Wallet holds, stakes and swaps VAL to USDT, while buying VAL happens on an exchange or trading service outside the wallet.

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
- [Send and receive VAL in Validity Wallet](https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-wallet-send-receive.md)
- [What Validity coin is](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-coin-explainer.md)
- [Check a VAL transaction](https://github.com/validitycoin/validity-core-help/blob/HEAD/validity-explorer-transaction-check.md)
- [Validity Wallet security](https://github.com/validitycoin/validity-wallet-guide/blob/HEAD/validity-wallet-security.md)
- [Download the latest Validity Wallet release](https://github.com/validitycoin/validity-wallet/releases/latest)
