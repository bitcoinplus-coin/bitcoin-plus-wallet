![Bitcoin Plus wallet not syncing](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Wallet Not Syncing: Connection and Block Sync Fixes

Check peers, clock and block height, then reconnect the wallet.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Sync problems are easier to judge on the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">latest Bitcoin Plus desktop wallet release</a>, so install it first.

A wallet that does not sync has either no peers or a stuck block download. Check the peer count in the status bar, confirm the computer clock and the internet connection, then restart the wallet so it finds peers again. If the block counter stays still, add a known node and check the version of the wallet.

<!-- ARTICLE-BODY-BEGIN -->

## Read the peer count and the block height

The bottom bar shows the number of connected peers and the block height. A synced wallet shows quite a few peers and a height close to the block explorer. A peer count of zero explains the stall on its own: with no peers, there are no blocks to download.

Open Help then Debug window for the detailed view. The peers tab lists each connection, the direction and the time connected, and shows whether the wallet reaches the network at all.

## Network checks that restore peers

1. Confirm the computer is online by opening a website in a browser.
2. Set the system clock to automatic time; a wrong clock breaks peer handshakes.
3. Allow BitcoinPlus Core through the firewall on the first start, for both private and public networks.
4. Pause any VPN or proxy once, then start the wallet again.
5. Restart the wallet and watch the peer count for a minute.

Most wallets find fresh peers within seconds of a clean restart. The wallet asks the DNS seeders for node addresses on every start, and the seeders listed in the project account answer from a live crawl.

## Add a node and reconnect

When the seeder reply is slow, add a node address by hand in the debug window console with `addnode` followed by the address and `add`, then reconnect. The peers tab then shows the manual connection and the block download resumes behind it. Remove the node later with the same command and `remove`.

The node and seeder guide explains how those addresses are collected. Read the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-node-seeder.md">Bitcoin Plus node and DNS seeder guide</a> to see how a seeder crawls the network and keeps the list fresh.

## Rebuild the block index when sync stalls

A download stopped by a power loss can leave a damaged block index; the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> rebuilds it from the data folder. Close the wallet, open the data folder and delete the files in the blocks and chainstate folders, then start the wallet again. The wallet downloads the chain from scratch and the counter moves as blocks arrive.

If the wallet never shows a window after the restart, the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-not-opening.md">wallet not opening guide</a> lists the startup checks.

## When the sync break follows an update

Old versions that keep an outdated network magic cannot talk to current peers. Confirm that Help then About shows release v2.8.4, then follow the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-update-guide.md">Bitcoin Plus wallet update guide</a> to install the current version over the old one.

## FAQ

### Why is my XBC wallet not syncing?

Most cases come down to zero peers or a damaged block index. Check the peer count, restart, and rebuild the chain data if the counter does not move.

### How do I check if my wallet is connected to peers?

Look at the status bar figure, then open the peers tab in the debug window. A synced wallet shows several connections and a block height near the explorer.

### The explorer is ahead of my wallet. Is that a problem?

No. The wallet catches up as it downloads blocks. Compare the numbers again after the block counter has been still for a few minutes at the chain tip.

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

- [Bitcoin Plus node and DNS seeder guide](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-node-seeder.md)
- [Bitcoin Plus wallet not opening](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-not-opening.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
