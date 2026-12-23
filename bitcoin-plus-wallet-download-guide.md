![Bitcoin Plus wallet download guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Wallet Download Guide for Windows, macOS and Linux

Download the current Bitcoin Plus desktop wallet release for your computer.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Start with <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">download the current Bitcoin Plus wallet</a> and pick the file that matches your operating system.

Download the Bitcoin Plus desktop wallet from the official GitHub release page. Release v2.8.4 lists three files: a Windows .exe installer, a macOS .dmg installer and a Linux .tar.gz archive. Each file carries its own SHA-256 checksum, so you can confirm that the download is complete and unchanged before you open it.

<!-- ARTICLE-BODY-BEGIN -->

## Pick the file for your operating system

The <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">official Bitcoin Plus release page</a> holds all three files under one tag. The Windows installer is an executable file, the macOS installer is a disk image, and the Linux file is a .tar.gz archive that contains the desktop wallet.

| System | File in release v2.8.4 | Type |
| --- | --- | --- |
| Windows | bitcoinplus-wallet-v2.8.4-windows.exe | .exe installer |
| macOS | bitcoinplus-wallet-v2.8.4-mac.dmg | .dmg disk image |
| Linux | bitcoinplus-wallet-v2.8.4-linux64.tar.gz | .tar.gz archive |

## What the wallet needs to run

The desktop wallet is a full BitcoinPlus Core client. It keeps the block chain data, the wallet file and its own settings on your computer, so reserve disk space for the chain and a stable internet connection for the first sync. Windows 10 (64-bit), macOS 12 or a current 64-bit Linux distribution run the release without extra steps.

The wallet stores keys in wallet.dat inside its data folder. Plan where that folder lives before the first launch, because the backup guide and the restore steps both point to it.

## Check the checksum before you open the file

Every release asset has a SHA-256 value in PROJECT DATA and in the release notes. On Windows, open Command Prompt in your Downloads folder and run `certutil -hashfile bitcoinplus-wallet-v2.8.4-windows.exe SHA256`. On macOS run `shasum -a 256 bitcoinplus-wallet-v2.8.4-mac.dmg`, and on Linux run `sha256sum bitcoinplus-wallet-v2.8.4-linux64.tar.gz`.

Compare the printed value with the value on the release page. If the two values differ, delete the file. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-wallet-fake-download.md">fake wallet download guide</a> explains what a changed checksum means and how to get a clean file.

## Your first steps after the download

When the file sits on your computer, follow the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-install-setup.md">Bitcoin Plus wallet setup checklist</a> to finish the first run and reach the network.

For the list of changes in this version, the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-news-2026.md">Bitcoin Plus 2026 release notes overview</a> covers the current release and the versions before it.

## FAQ

### Is there a Bitcoin Plus wallet for Windows?

Yes. Release v2.8.4 includes bitcoinplus-wallet-v2.8.4-windows.exe. Open the file, finish the setup steps and start the desktop wallet from the Start menu.

### Is there a Bitcoin Plus wallet for macOS?

Yes. The macOS file is bitcoinplus-wallet-v2.8.4-mac.dmg. Open the disk image, drag the app to Applications and open it from there.

### Is there a Bitcoin Plus wallet for Linux?

Yes. The Linux file is bitcoinplus-wallet-v2.8.4-linux64.tar.gz. Extract the archive and launch the desktop wallet binary inside it.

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

- [Bitcoin Plus wallet setup checklist](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-install-setup.md)
- [Spot a fake Bitcoin Plus wallet download](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-wallet-fake-download.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
