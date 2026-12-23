![Bitcoin Plus wallet not opening](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Wallet Not Opening: Startup Fixes That Work

Work through startup checks in order and keep wallet.dat safe.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Put the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">latest Bitcoin Plus desktop wallet release</a> in place before working through the list below.

A wallet that does not open usually stops on a second running wallet process, an outdated build, or a locked or damaged wallet.dat. Install the current release, confirm that no copy of the wallet runs in the background, then check the data folder. Keep a copy of wallet.dat before any repair step so the keys stay safe.

<!-- ARTICLE-BODY-BEGIN -->

## Make sure no copy of the wallet is still running

A second wallet process locks the data folder, and the new window closes at once. Open Task Manager on Windows, Activity Monitor on macOS or the system monitor on Linux and end every BitcoinPlus Core process. Then start the wallet again from the Start menu, Launchpad or the extracted folder.

After a crash the lock can stay behind even when the program closed. A restart of the computer clears it, and the wallet opens with its normal window on the next start.

## Replace an outdated build with the current release

Older versions stop opening when the network rules move on. The <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">official Bitcoin Plus release page</a> holds release v2.8.4 for Windows, macOS and Linux. Install it, then check Help then About to confirm the new version before you start on the data folder.

If the old version closes before it reaches any menu, install the current release straight away without opening the old build again.

## Check the data folder and the wallet file

Open the data folder. It must contain wallet.dat and stay writable for your user account. A wallet.dat with zero bytes, or a permissions error on the folder, stops the wallet at start-up. Restore the last good copy from your backup and set the folder permissions so your user can write to it.

When the wallet window closes with an error on screen, the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-crash.md">crash and assertion error guide</a> explains how the log viewer names the failing wallet file.

## Start in a clean state and read the log

The startup log records each step of the launch, from opening wallet.dat to loading the block index. Open the log viewer from the help menu, or start the wallet with safe mode to open a read-only copy of wallet.dat. Safe mode lets you take a fresh backup before any repair.

If the log points at the block chain instead of the wallet file, the startup failure sits in the chain data. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">Bitcoin Plus wallet sync fixes</a> cover the chain rebuild and the peer checks.

## When the update itself is the trigger

A wallet that opened yesterday and fails today after an install deserves a second look at the version pair. Reinstall the newest build from the release page, keep the data folder unchanged, and confirm the version in Help then About. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-update-guide.md">Bitcoin Plus wallet update guide</a> lists the steps in the right order.

## FAQ

### The window appears for a moment and closes again. Why?

Another process still holds the data folder, or the log records a failed read of wallet.dat. End the old process and restart the computer before you inspect the log.

### The wallet opens with a blank overview. Is it broken?

A blank overview after start-up means the wallet has not loaded its addresses yet. Wait for the sync to begin, then open the Receive tab to see whether addresses fill in.

### Does reinstalling delete my coins?

No. The installer replaces the program files and leaves the data folder alone. The coins stay in wallet.dat and on the block chain.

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

- [Bitcoin Plus wallet crash fixes](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-crash.md)
- [Bitcoin Plus wallet sync fixes](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
