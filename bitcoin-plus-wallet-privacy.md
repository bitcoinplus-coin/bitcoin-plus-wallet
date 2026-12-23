![Bitcoin Plus wallet privacy guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Wallet Privacy: Tor, Encrypted Messages and Fees

Set the proxy, send encrypted messages and know what the chain shows.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


The privacy settings sit in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>, under Settings and Tools then Options.

The desktop wallet sends encrypted secure messages on the XBC network and includes a proxy setting for Tor connections. Open Settings to point the wallet at a local Tor SOCKS5 port and check the circuit status line. Encrypted messages cost a small XBC fee, and the message window shows how much a given amount covers before you send.

<!-- ARTICLE-BODY-BEGIN -->

## Encrypted messages in the desktop wallet

Open Tools then Secure Message to start an encrypted message. Enter the receiving XBC address and the note, and the wallet encrypts the text with keys derived from your wallet and the recipient's address keys. Only the holder of the matching address key can read the message.

The window estimates the fee before you press Send and shows the total cost beside the message length. Delivery uses a small XBC payment carried in the transaction, so the recipient's wallet picks the message up with the payment.

## The message fee and what it covers

One encrypted message pays a small fee in XBC, and the estimator in the secure message window shows how many messages a given amount covers. The fee line names the exact amount and the number of messages for that amount. There is nothing to calculate by hand.

The message travels inside a normal XBC transaction on a public chain, so the sending and receiving addresses stay visible to anyone reading the ledger. The text itself stays encrypted.

## Send wallet traffic through Tor

Open Settings, then Tools and Options, and fill in the SOCKS5 proxy field with your local Tor listener address and port. The wallet shows a Tor circuit status line next to the field, and the connection tab lists the proxy in use. Restart the wallet to apply the change to every connection.

With the proxy set, the wallet in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> sends peer traffic through Tor circuits. Your internet provider sees a Tor connection instead of the wallet peer addresses.

A user asked what happened to the built-in Tor button from version 2.7. The current release routes Tor through the SOCKS5 proxy field in the options, so the external Tor client runs beside the wallet and the wallet sends traffic over it.

## What other people can see on a public chain

XBC runs on a public block chain: every transaction shows the amount, the addresses and the time. Privacy comes from the two tools above, encrypted messages and the Tor proxy, and from using fresh addresses in the Receive tab for each payment.

The secure message window and the address book make this simple. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-send-xbc.md">send XBC guide</a> shows where the message window sits next to the Send tab.

Fresh addresses for each payer keep payments apart, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-receive-xbc.md">receive XBC guide</a> shows how to create one for every payment.

## Is XBC a privacy coin?

XBC is a proof-of-stake coin with a public ledger, like Bitcoin with its own 20% Proof-of-Stake rules. Privacy in XBC comes from encrypted messages and Tor routing on top of that public ledger, not from hidden transactions.

For the coin itself, the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md">Bitcoin Plus what is XBC guide</a> covers the basics in plain words.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-scam-guide.md">Bitcoin Plus scam guide</a> covers the people who abuse privacy wording to trick holders.

## FAQ

### Does the Bitcoin Plus wallet support encrypted messages?

Yes. Tools then Secure Message sends an encrypted note to another XBC address for a small XBC fee, and the estimator shows the cost first.

### Can I use a Tor proxy with the XBC wallet?

Yes. Enter your local Tor SOCKS5 listener in Settings, Tools and Options, and the circuit status line shows whether the wallet uses it.

### Does a proxy hide the transaction itself?

No. The transaction stays public on the block chain. The proxy hides the network path between your computer and the XBC peers.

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
- [What is XBC coin](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
