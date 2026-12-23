![Bitcoin Plus receive XBC guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# How to Receive XBC in the Bitcoin Plus Desktop Wallet

Share an address or payment request and watch the coins confirm.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Receive on the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> so the address format and the history list match the network.

Open the Receive tab, copy an address or create a payment request, and send it to the payer. The incoming coins show in the history list as pending and move to confirmed after blocks are mined. Check the transaction on a block explorer when the amount matters.

<!-- ARTICLE-BODY-BEGIN -->

## Create a receiving address

Open the Receive tab in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> and press New Address. Give the address a label so the history list shows who paid, then copy the address with the copy button. The address stays in your address book for reuse, and every new address belongs to the same wallet and the same wallet.dat file.

Your wallet does not need to stay open to receive XBC. The coins land on the block chain at your address, and the wallet shows them the next time it syncs.

## Share an address or a payment request

For a plain payment, send the address to the payer. For an amount in mind, fill the Label, Amount and Message fields on the Receive tab and press Request Payment. The wallet produces a payment request that carries the address, the amount and a note, and the payer's wallet reads all three from it.

Check the address you send against the Receive tab screen one more time, especially the first and last four characters. A wrong character sends the coins to an address that is not yours.

## Watch the incoming payment confirm

An incoming transaction appears at the top of the history list with a pending mark. Wait for the confirmations to build before you treat the payment as final or spend it. The balance on the overview follows the confirmed coins, and the pending amount sits beside it.

If the payment does not appear, check the sync state first. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">Bitcoin Plus wallet sync fixes</a> cover the peer count and the chain height checks.

## Check the payment on a block explorer

The payer can give you the transaction id, and the history list shows the same id. Paste the id into a block explorer to see the amount, the addresses and the number of confirmations. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-block-explorer.md">Bitcoin Plus block explorer guide</a> explains each field on the transaction page.

When the coins show on the explorer and in the wallet history, the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-balance.md">balance and history guide</a> shows how to read the totals and export the list for your records.

## Sending XBC back from the same wallet

The Send tab spends the coins you received. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-send-xbc.md">send XBC guide</a> covers the address rules, the fee field and the confirmation steps.

## FAQ

### Can I reuse a receiving address?

Yes. The address belongs to your wallet for as long as you keep wallet.dat. A fresh address per payment keeps the history cleaner for your records.

### Why does the pending amount differ from what I expected?

The network shows the amount minus any fee the sender chose. Check the transaction in the history list or on the explorer to see the exact amount and the fee.

### Do I need the wallet open to receive XBC?

No. Coins arrive at the address on the block chain. The wallet shows them after its next sync.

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
- [Check Bitcoin Plus transactions on a block explorer](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-block-explorer.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
