![Bitcoin Plus wallet crash and assertion error](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Wallet Crash and Assertion Error Fix

Read the failing step, protect wallet.dat and restart with a clean log.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Run the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> before you diagnose a crash, because many stop errors are fixed in it.

An assertion error closes the wallet when a check inside the program fails, often right after the wallet opens or coins mature for staking. Install the current release, copy wallet.dat to a safe drive, then start with the log viewer open and read the failing step. Safe mode opens a read-only copy of the wallet so you can take a backup before any repair.

<!-- ARTICLE-BODY-BEGIN -->

## What an assertion error means in the wallet

An assertion is a hard check in the code: the wallet compares a value it expects with the value it finds, and it stops when the two differ. The error dialog names the file and line of the check, for example a wallet database step or a block index step. That name is the first clue to the layer that failed.

Write the message down word for word. The startup log viewer in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> stores the same line with a timestamp, and the support bundle collects it without ever including keys or the wallet file.

## Protect wallet.dat before anything else

Close every wallet window and copy wallet.dat from the data folder to an external drive. If the wallet still opens long enough, use File then Backup Wallet for the same result. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">Bitcoin Plus wallet backup guide</a> lists the menu action, the backupwallet command and the passphrase rules.

The crash never changes the coins on the block chain. The backup protects the keys that control them while you repair the local files.

## Start with the crash log and safe mode

1. Start the wallet and open the log viewer as soon as the main window appears.
2. Note the last two lines before the wallet closes.
3. Start the wallet in safe mode, which opens a read-only copy of wallet.dat.
4. Take a fresh backup from safe mode when the copy loads.

Safe mode shows whether the wallet file itself is readable. When the copy opens in safe mode, the wallet data is intact and the fault sits in the block chain files or the local settings.

## Staking, coin maturity and sudden crashes

Coins that mature for staking trigger a staking check at the moment the wallet unlocks the stake. A wallet that crashed the day after coins matured points at that check in an older build, so the first move is the current release and a rescan of the wallet against the chain.

If staking stays inactive after the restart, the status panel names the reason. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-not-working.md">Bitcoin Plus staking fix guide</a> walks through status, maturity and connection checks.

## Rule out a stuck sync before a restart

A wallet that appears to freeze during startup can sit at the last block of an interrupted sync. Give the block counter a minute, then check the peer count. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">Bitcoin Plus wallet sync fixes</a> show the reconnect and rebuild steps.

When no window appears at all, the fault sits in the launch path. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-not-opening.md">wallet not opening guide</a> covers that case.

## FAQ

### Why does the wallet close right after coins mature?

The staking check runs when matured coins become eligible. Update to the current release and let the wallet rescan; the status panel shows whether the coins are staked or waiting.

### Can I send coins while the crash repeats?

Restore the backup on a working computer with the current release, sync it and send from there. Move coins to fresh addresses in that restored wallet once they arrive.

### Is the assertion error a sign of a hack?

No. The message comes from a consistency check inside the program. Run the hash check on your installer, update from the official release page and keep your keys offline.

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

- [Bitcoin Plus wallet not opening](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-not-opening.md)
- [Bitcoin Plus wallet sync fixes](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md)
- [Bitcoin Plus wallet backup guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
