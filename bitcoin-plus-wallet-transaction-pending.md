![Bitcoin Plus pending transaction guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus XBC Transaction Pending or Stuck: What to Check First

Find out whether the network has your transaction, then rebroadcast or rescan.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Check a pending send on the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>, which shows the live relay state of every transaction.

A pending XBC transaction is waiting for a miner to include it in a block. Check that the wallet is synced and connected, then look at the transaction in the history list and on a block explorer. When the network has not seen the transaction, the rebroadcast option sends it out again.

<!-- ARTICLE-BODY-BEGIN -->

## Why a transaction stays pending

A transaction stays unconfirmed for three common reasons: the fee sits below what miners take right now, the wallet lost its connection right after the send, or the destination node never relayed it. The <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> shows the relay state in the transaction menu and says which of the three applies.

The coins stay marked as spent in your wallet while the transaction is pending. They are not lost, and the block chain holds the final answer.

## Check the transaction on the network

Right-click the history entry and copy the transaction id. Paste it into a block explorer and read the result. A "0 confirmations" page with your amount means the network has the transaction and a miner will include it in time. An explorer that has never seen the id means the transaction never reached other nodes.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-block-explorer.md">Bitcoin Plus block explorer guide</a> explains the confirmation count and the fee field on the transaction page.

## Reconnect and rebroadcast

1. Confirm that the wallet shows peers and sits at the chain tip.
2. Open the transaction menu for the pending entry.
3. Choose Rebroadcast Transaction.
4. Wait a minute and check the explorer again.

A wallet that lost its connection at send time sends the same signed transaction again on rebroadcast, so the transaction id stays the same. If the fee was the problem, the next block with room includes it.

## When the wallet needs a rescan

A wallet that restarts from an old backup can miss the transaction in its own history even when the explorer shows confirmations. Run a blockchain rescan of the wallet from the console, `rescanblockchain`, and the history list rebuilds from the chain data.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">Bitcoin Plus wallet sync fixes</a> cover the chain rebuild and the peer checks that keep the wallet at the tip.

## Sending the payment again

Never send a second payment to the same address while the first one is still pending; wait for the explorer answer first. Once the first transaction confirms, the balance corrects itself. If the first truly never reached the network, sending again is safe, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-send-xbc.md">send XBC guide</a> shows the fee and confirmation steps.

## FAQ

### How long can a transaction stay pending?

Hours at most with a normal fee, and minutes with a fee that matches the current block. A transaction with a fee far below the market can sit in the mempool until nodes drop it.

### Why does the history list show a different status than the explorer?

The history list keeps the last known state of the transaction. A rescan or a rebroadcast refreshes it against the network.

### Do I lose the fee if the transaction never confirms?

A dropped transaction returns the coins to your balance and charges no fee. Only a confirmed transaction pays its fee.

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

- [Send XBC from the Bitcoin Plus wallet](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-send-xbc.md)
- [Bitcoin Plus wallet sync fixes](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
