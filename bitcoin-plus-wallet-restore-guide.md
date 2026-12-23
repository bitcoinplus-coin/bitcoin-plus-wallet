![Bitcoin Plus wallet restore guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# How to Restore a Bitcoin Plus Wallet After a Crash

Install the current release, then open your saved wallet.dat copy.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Start the restore from the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> on a working computer.

Install the current desktop wallet release on a working computer. Copy your saved wallet.dat backup into the data folder, start the wallet and let it sync with the XBC network. Your addresses and balance come back from the wallet file and the block chain. The backup must come from your own storage, because the wallet cannot rebuild lost keys on its own.

<!-- ARTICLE-BODY-BEGIN -->

## Get a working wallet installed

Download the installer for your operating system from the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus release page</a> and finish the setup. Do not create a new wallet yet; the restore needs the data folder, not a fresh set of keys. The guided restore wizard detects a data folder that already holds a wallet file and offers to open it, move it or replace it with your backup copy.

If the crashed computer does not start, take the drive out and connect it with a USB adapter, or use a recent backup from your own storage. The file you want is named wallet.dat.

## Put the backup file in place

1. Close the wallet completely.
2. Open the data folder that Help then About shows.
3. Rename the current wallet.dat to wallet-old.dat as a safety copy.
4. Copy your backup into the folder and name it wallet.dat.
5. Start the desktop wallet again.

If the backup came from an encrypted wallet, the wallet asks for the passphrase at start-up. Enter the passphrase you stored with the backup. A copy of an encrypted wallet without its passphrase stays locked.

## Start the wallet and let it sync

The wallet opens, connects to peers and starts to sync the block chain from the last saved block. Leave it running until the sync reaches the tip. Then check the balance and the transaction list against what you remember from before the crash.

A full restore takes the same time as a fresh sync on that computer. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">wallet.dat backup guide</a> covers the regular backups that make the next restore quick.

## When the crash lost more than the wallet file

If the backup is gone, the keys must come from another copy you kept: an older backup, a second computer or an exported key list. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-from-keys.md">restore from private keys guide</a> covers the key path inside the desktop wallet.

Keep the rules in the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-seed-phrase-safety.md">seed phrase and key safety rules</a> in mind while you work: keys and wallet files stay on your own computer, and no website, chat or support form needs them.

## FAQ

### The wallet opens with an empty balance after the restore. What now?

Check the sync first: an unfinished sync shows the old balance. If the sync finishes and the balance stays at zero, the file in place is a different wallet, so put the backup back and repeat the copy step.

### Can I restore on the same computer?

Yes. Install the current release, copy the backup into the data folder and start the wallet as above. A restore on a second computer is the safer choice when the old drive still runs.

### How do I know the restore is complete?

The balance matches your records, the transaction list shows the old entries, and the wallet sits at the chain tip with peers connected.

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

- [Restore from Bitcoin Plus private keys](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-from-keys.md)
- [Bitcoin Plus wallet backup guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
