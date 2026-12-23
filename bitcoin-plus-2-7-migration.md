![Bitcoin Plus 2.7 migration guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus 2.7 to 2.8.4 Migration: Keep Keys and Move Cleanly

Back up the old wallet, install the current release and rescan once.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Migration ends on the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>, release v2.8.4, installed over the 2.7 data folder.

Version 2.7 uses the old data folder layout and the old network settings. Release v2.8.4 reads the same wallet.dat, so the coins carry over after a backup and an install. Copy wallet.dat first, install v2.8.4, let the wallet sync and rescan the history. Remove the old settings file when the wallet fails to start.

<!-- ARTICLE-BODY-BEGIN -->

## What changed between 2.7 and 2.8.4

Release 2.8.4 brings the wallet to the current Bitcoin Core base, adds the locked-vs-unlocked balance split, the receiving address book and a testnet switch. The wallet keeps the same keys and the same wallet.dat format. The network magic and the default ports changed, so 2.7 and 2.8.4 nodes do not talk to each other.

The developer change list and the release notes for the 2.x line are on the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-update-guide.md">Bitcoin Plus wallet update guide</a>.

## Back up the 2.7 wallet before you touch it

1. Open the 2.7 wallet and wait for it to finish any sync in progress.
2. Choose File then Backup Wallet and save wallet.dat away from the computer.
3. Close the 2.7 wallet completely.
4. Note the data folder path: the BitcoinPlus Core folder under the home directory on Windows, macOS or Linux.

The backup holds the keys that control the coins. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">Bitcoin Plus wallet backup guide</a> covers the checksum check and a second copy rule.

## Install v2.8.4 over the old data

Run the installer for your operating system from the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus release page</a> and let it finish. Start the new wallet and open Help then About to confirm release v2.8.4. The wallet reads the existing wallet.dat and the address book on first start.

When the wallet window closes during startup, a 2.7 settings file is the likely cause. Rename the settings file in the data folder, start the new wallet again, and the network parameters rebuild with the default values for 2.8.4.

## Sync, then rescan the history

The new wallet syncs the 2.8.4 chain from the start on the first run because the chain base changed. Let the block counter reach the chain tip, then run a blockchain rescan of the wallet from the console. The rescan rebuilds the transaction history with the correct confirmation counts.

Watch the staking status panel after the rescan; coins that sat idle during the migration become eligible again as maturity allows.

## What the migration did for the project

The 2.8 line and the 2026 release notes record the moves after 2.7: the new chain base, the updated wallet and the node list. Read the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-news-2026.md">Bitcoin Plus news for 2026</a> for the dated summary.

## FAQ

### What happened to Bitcoin Plus 2.7?

Version 2.7 was the last release on the old chain base. Release 2.8.4 replaces it, and only 2.8.4 nodes exchange blocks with each other.

### Can I still open the 2.7 wallet after the install?

Keep the 2.7 build and its data folder on a separate drive if you want to check an old figure. Do not run 2.7 and 2.8.4 against the same data folder at the same time.

### Do the coins change address during migration?

No. The addresses and keys stay the same; only the wallet software and the chain data change.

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

- [Bitcoin Plus wallet update guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-update-guide.md)
- [Bitcoin Plus wallet backup guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md)
- [Bitcoin Plus news for 2026](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-news-2026.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
