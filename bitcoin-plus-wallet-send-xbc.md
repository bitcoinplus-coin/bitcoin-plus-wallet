![Bitcoin Plus send XBC guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# How to Send XBC from the Bitcoin Plus Desktop Wallet

Enter the address and amount, check the fee, then confirm the send.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Send from the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> with a synced wallet at the chain tip.

Open the Send tab, enter the receiving address and the amount, check the fee, then confirm. The wallet signs the transaction on your computer and broadcasts it to the XBC network. Watch the transaction in the history list until it confirms, and keep the transaction id for your records.

<!-- ARTICLE-BODY-BEGIN -->

## Before you press Send

The wallet from the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> must be unlocked and synced. Check the status bar for peers and a block height at the chain tip, because a wallet behind the network builds a transaction on old coins.

Check the destination address twice, including the first and last four characters. XBC addresses belong to the Bitcoin Plus network only; an address from another coin sends the coins nowhere. When you send to an exchange, use the exact address and any memo the receiving service asks for.

## Fill in address, amount and fee

1. Open the Send tab.
2. Paste the receiving address into the Pay to field.
3. Enter the amount in XBC and add a label for your own records.
4. Check the fee that the wallet suggests.
5. Review the total and press Send.

A transaction from a desktop wallet spends the exact amount plus the fee and returns the change to a fresh address inside your wallet. The Send coins tab shows the inputs and the change on the confirmation screen so you can check them before you press Send.

## Confirm and watch the confirmation

The new entry appears in the history list marked as pending. A transaction normally confirms with the next block or after a few blocks. Right-click the entry and copy the transaction id; you can paste that id into a block explorer to follow the confirmations.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-block-explorer.md">Bitcoin Plus block explorer guide</a> shows where the id, the confirmations and the fee appear.

## If the send does not confirm

A pending send usually waits on the fee or on peers. Let the wallet stay open and connected, then check the transaction on the explorer. When the network never saw the transaction, the wallet sends it again from the transaction menu.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-transaction-pending.md">pending and stuck transaction guide</a> lists the rebroadcast and rescan steps in order.

If the receive side did not see the payment yet, the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-receive-xbc.md">receive XBC guide</a> explains address and confirmation checks.

## Encrypted messages on the same screen

The secure message window sends an encrypted message to another XBC address for a small XBC fee. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-privacy.md">wallet privacy guide</a> covers the message fee, Tor settings and what stays public on the chain.

## FAQ

### How long does an XBC send take?

The broadcast is instant and the first confirmation usually follows with the next block. Peers with a slow connection can add a few minutes.

### Can I cancel a send?

Not after broadcast. A pending transaction sits in the mempool until a miner includes it; you can only ask a miner to ignore it by spending the same coins again, which the wallet does not do for you.

### Where is the transaction id?

Right-click the transaction in the history list and choose Copy transaction id. The Send confirmation screen shows the same id under the amount.

<!-- ARTICLE-BODY-END -->

## How to install Bitcoin Plus

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe">bitcoinplus-wallet-v2.8.4-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `5c723d8ff9c1eb8defbc43c3e1737184decc5ac233253306ae3d2fa89f0d21c1`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg">bitcoinplus-wallet-v2.8.4-mac.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `5667329569d553466ad7f2631e92ab213b8aa9d7d1e53cf8da0fc9b43e6fda31`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz && tar -xf app.tar.gz && chmod +x bitcoinplus-wallet && ./bitcoinplus-wallet
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz">bitcoinplus-wallet-v2.8.4-linux64.tar.gz</a>.
2. Extract the archive.
3. Run `bitcoinplus-wallet`.

Check the download: run the command below and compare the result with `31a6cdf880748d8a524245f2e7033d3f15787593ecb362c9a1aa352bff9f2e88`.

```bash
sha256sum app.tar.gz
```


## Related guides

- [Receive XBC in the Bitcoin Plus wallet](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-receive-xbc.md)
- [Bitcoin Plus pending transaction guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-transaction-pending.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
