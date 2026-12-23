![Bitcoin Plus wallet update guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# How to Update the Bitcoin Plus Wallet to the Latest Version

Back up first, then install the current release over the old one.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


The <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus wallet release</a> is release v2.8.4, and it opens the wallet file from earlier versions.

Back up wallet.dat, note the version you run, then download and run release v2.8.4 from the official GitHub release page. The new version uses the same data folder, so your addresses, keys and history stay in place. After it starts, confirm the new version number and wait for the sync to finish.

<!-- ARTICLE-BODY-BEGIN -->

## Check the version you run now

Open Help and choose About. The dialog shows the exact version number of the wallet in front of you. Write it down before you start, because you compare it with the new version after the update and you need it if you ask for help later.

The same dialog names the data folder. Confirm that the folder holds wallet.dat, so you know the backup covers the wallet you are about to update. The check takes a few seconds and prevents updating the wrong installation.

## Back up before you touch the installation

Close the wallet, then copy wallet.dat to a drive that is not the computer. You can also use File then Backup Wallet inside the wallet before closing it. Keep the packed files from the old release until the new version runs correctly, because returning to the previous folder is the fastest recovery if a step goes wrong.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">wallet.dat backup guide</a> shows the File menu action, the copy check and where the passphrase belongs.

## Install the current release

Download the installer for your operating system from the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">official Bitcoin Plus release page</a>. Run the installer and let it finish. On Windows the setup replaces the program files and leaves the data folder alone. On macOS, drag the new app into Applications and choose Replace when the system asks. On Linux, extract the new archive over the old folder and start the new binary.

The update check inside the wallet opens the same release page and shows the installed version next to the newest tag. Use it whenever you want to confirm that you run the newest build.

## Confirm the update and check the sync

Start the wallet and open Help then About again. The version line now shows v2.8.4. Let the wallet connect to peers and reach the chain tip, then compare the balance with the figure you saw before the update.

If the block counter stops or the balance differs after the sync completes, the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">Bitcoin Plus wallet sync fixes</a> walk through the peer check and the rescan step.

## When the old wallet is version 2.7

Wallets from the 2.7 era keep their keys in wallet.dat, but they come from older network rules. Follow the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-2-7-migration.md">Bitcoin Plus 2.7 migration steps</a> to carry that file into the current release in the right order.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-news-2026.md">Bitcoin Plus release notes overview</a> lists the changes in each release, so you know what the update brings before you install it.

## FAQ

### What is the latest wallet version?

Release v2.8.4 is the current version. The release tag, the installers and the SHA-256 values sit together on the GitHub release page.

### What is in the changelog?

The release page carries the changes for v2.8.4, and the wallet release notes screen inside the app shows the same list next to the installed version.

### Can I keep the old version next to the new one?

Keep the installer file and a copy of the data folder, not a second running wallet on the same wallet.dat. Two programs writing to one wallet file cause conflicts, so run one version at a time.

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

- [Migrate from Bitcoin Plus 2.7](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-2-7-migration.md)
- [Bitcoin Plus 2026 release notes overview](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-news-2026.md)
- [Download the latest Bitcoin Plus release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
