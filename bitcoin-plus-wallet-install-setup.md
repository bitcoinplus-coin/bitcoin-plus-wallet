![Bitcoin Plus wallet install and setup](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Wallet Install and First Setup Checklist

Install the desktop wallet and finish the first run in the right order.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Every step below assumes the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">latest Bitcoin Plus desktop wallet release</a> is on your computer.

Run the installer for your operating system, open BitcoinPlus Core, and let the wallet create its data folder and wallet.dat file. Then check the network connection, confirm that the block chain is syncing, and save a first backup of wallet.dat before you send or receive any XBC.

<!-- ARTICLE-BODY-BEGIN -->

## Run the installer for your platform

Use the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-download-guide.md">Bitcoin Plus wallet download guide</a> to choose the right file for Windows, macOS or Linux. On Windows, open the downloaded .exe file and finish the setup steps. On macOS, open the .dmg image and drag the app to Applications. On Linux, extract the .tar.gz archive and run the desktop wallet binary from the extracted folder.

Each platform file in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus wallet release</a> ships with a SHA-256 checksum. Run the matching hash command on the downloaded file and compare the result with the release page before the first launch.

## The first run and the data folder

The first window you see is the setup dialog for the wallet data. Keep the default data folder so future updates and backups find wallet.dat in the expected place. The wallet creates wallet.dat inside that folder and starts to download block headers from the XBC network.

Choose a strong passphrase when the wallet offers encryption. Write the passphrase down on paper and keep it away from the computer, because an encrypted wallet file still needs its passphrase to open.

## Connect to the XBC network

The status bar shows the connection count and the sync progress. A working setup reaches several peers within a minute and the block counter starts to climb. Leave the wallet open until the sync finishes, since staking and accurate balances both depend on a wallet that sits at the chain tip.

If the peer count stays at zero, the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">Bitcoin Plus wallet sync fixes</a> cover peer checks, the network test and the version check to run next.

## Make the first backup before you use the wallet

Open the File menu and choose Backup Wallet. Save the copy to a separate drive and confirm that the file exists at the destination. This copy holds the keys to every address in the wallet, so treat it like cash and keep it private.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">Bitcoin Plus wallet backup guide</a> explains the menu action, the backupwallet command and the passphrase rules in detail.

## Checklist for the first day

1. Installer finished and the wallet opens its main window.
2. Data folder path noted and wallet.dat present in it.
3. Wallet encrypted with a passphrase kept off the computer.
4. Peer count above zero and the block sync at the chain tip.
5. Backup saved to a second location and checked on disk.

## FAQ

### How long does the first sync take?

It depends on your connection and disk speed, because the wallet downloads the full block chain. Most computers finish within a few hours and keep the chain up to date after that.

### Where does the wallet keep its files?

The wallet keeps wallet.dat, settings and block chain data in the data folder that the first-run dialog shows. Leave that folder in place during updates.

### Can I send XBC before the sync finishes?

Wait for the sync to complete first. A synced wallet shows the true balance and gives the transaction the best chance of confirmation.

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

- [Bitcoin Plus wallet backup guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md)
- [Bitcoin Plus wallet sync fixes](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md)
- [Download the latest Bitcoin Plus release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
