![Bitcoin Plus wallet balance guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Wallet Balance and History: Read Totals and Export Records

Check confirmed and pending XBC, then export the history for your records.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Balance totals in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> follow the synced chain, so sync first when a figure looks wrong.

Open the overview panel to see the confirmed XBC balance, the pending amount and the staked total. Open the history list, or the Transactions tab, to see every payment with its own confirmation count. The wallet exports the same list as CSV so you can keep a copy off the computer.

<!-- ARTICLE-BODY-BEGIN -->

## Where the balance shows in the wallet

The main window of the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> shows two figures side by side: the confirmed balance and the pending balance. Confirmed coins count blocks behind them; pending coins sit in a transaction the network has seen but not yet mined. The staking panel adds the amount held in stakes and the status of each matured batch.

The history tab lists every transaction with a label, the amount, the time and the confirmation count. Use the search field to filter by address or label, and right-click to copy a transaction id, an address or an amount.

## Why a balance looks wrong after a sync

Coins appear in the wallet only when the wallet has scanned the blocks that hold them. A wallet that is still downloading blocks shows less than the explorer. Compare the block height in the status bar with a block explorer and wait for the counter to reach the tip.

A restored wallet also needs a rescan before old payments appear. Run `rescanblockchain` from debug window console, then wait for the history to rebuild. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-guide.md">Bitcoin Plus wallet restore guide</a> shows that step in the full restore flow.

## Export history for your own records

1. Open the history list.
2. Press Export and choose CSV.
3. Pick a save location outside the data folder.
4. Open the file and check that each row holds a date, an amount and a transaction id.

The exported list covers every transaction the wallet knows about. Keep it with your other records. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-records.md">UK tax records guide</a> explains what a UK holder needs to keep beside the file.

## Check one payment on a block explorer

The explorer is the independent source for every figure the wallet shows. Paste a transaction id from the history list into the explorer to see the amount, the addresses and the confirmations. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-block-explorer.md">Bitcoin Plus block explorer guide</a> covers the explorer pages and their fields.

When the explorer shows a payment your wallet does not, the incoming transaction is either still unconfirmed or the wallet has not scanned that block yet. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-receive-xbc.md">receive XBC guide</a> explains the pending to confirmed path.

## Protect the numbers with a backup

The balance belongs to the keys in wallet.dat. Back up that file after any new receiving address is used, and store the copy away from the computer. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">Bitcoin Plus wallet backup guide</a> covers the File menu action and the passphrase rules.

## FAQ

### Why is my XBC balance zero after the wallet opens?

A fresh wallet or a restored wallet scans the chain from the start before old coins show. Wait for the sync to finish and run a rescan if the history stays empty.

### Does the pending amount count toward my balance?

Pending coins show beside the confirmed total and become confirmed coins once a block includes the transaction. Spend only the confirmed amount until then.

### Can I export the balance alone, without the transaction list?

The CSV export carries the full history, and the total sits at the top of the history window. You can sum the confirmed rows of the file for the same figure.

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

- [Bitcoin Plus block explorer guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-block-explorer.md)
- [Receive XBC in the Bitcoin Plus wallet](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-receive-xbc.md)
- [Bitcoin Plus wallet backup guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
