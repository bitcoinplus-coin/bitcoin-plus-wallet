![Bitcoin Plus wallet guides](assets/bitcoin-plus-wallet-staking-xbc-guide-hub-banner.png)

# Bitcoin Plus Wallet Guides for the XBC Desktop Wallet

Step-by-step Bitcoin Plus (XBC) wallet guides: download v2.8.4, set up the desktop wallet, back up wallet.dat, restore it, update, send, receive and fix common problems.

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


> Every guide starts from the current release, and the download buttons above open the official release page.

## What these Bitcoin Plus wallet guides cover

This repository collects the wallet guides for BitcoinPlus Core, the desktop wallet for the Bitcoin Plus (XBC) network. A guide here takes one job on the wallet and walks through it in order: the short answer first, then the steps, then the next action. The set covers the whole life of a wallet, from the first download to a restore on a new computer.

The desktop wallet keeps keys in wallet.dat on your own computer. That single fact drives most of the guides: how to protect the file, how to copy it, how to bring it back after a crash and how to move it to another machine. Other guides cover the everyday tasks that sit on top of the file, such as sending XBC, receiving a payment, reading the balance and exporting a record of every transaction.

Each guide links to the other guides that share its job, so you can move from a symptom to the fix without searching again. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-download-guide.md">Bitcoin Plus wallet download guide</a> is the usual starting point, because the first fix for almost every problem is the current release.

## Download, install and keep the wallet current

- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-download-guide.md">Bitcoin Plus wallet download guide</a> lists the Windows .exe, macOS .dmg and Linux .tar.gz files from release v2.8.4 and shows the SHA-256 checksum command for each one.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-install-setup.md">Bitcoin Plus wallet setup checklist</a> walks through the first launch, the data folder, wallet encryption and the first block sync.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-update-guide.md">Bitcoin Plus wallet update guide</a> explains how to install the latest release over an older wallet and how the startup screen reports the installed version.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-2-7-migration.md">guide to migrating from Bitcoin Plus 2.7</a> covers the move from the older 2.7 wallet to the current release, including the backup step and the new network settings.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-new-computer.md">guide to moving your wallet to a new computer</a> shows how to carry wallet.dat to a second machine and open it with the same release.

## Back up and restore a wallet

- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">Bitcoin Plus wallet backup guide</a> covers File > Backup Wallet, the backupwallet command, encrypted backups and where to keep the copy.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-guide.md">Bitcoin Plus wallet restore guide</a> follows the built-in restore wizard from a backup file to a working wallet with a synced balance.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-from-keys.md">guide to restoring XBC from private keys</a> covers the case where only key material remains and explains how to import it and make a fresh backup.

## Send, receive and follow each payment

- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-send-xbc.md">guide to sending XBC from the desktop wallet</a> explains addresses, amounts, the fee field and the confirmation screen.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-receive-xbc.md">guide to receiving XBC</a> shows how to create a receiving address, share it and watch the incoming payment confirm.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-transaction-pending.md">pending transaction guide</a> explains relay state, rebroadcast and rescan when a send stays unconfirmed.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-balance.md">guide to checking your XBC balance</a> shows how confirmations, immature coins and the CSV export change the number on screen.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-privacy.md">guide to wallet privacy, Tor and encrypted messages</a> covers the proxy settings, the secure message window and the fee estimator.

## Fix a wallet that will not start or sync

- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-not-opening.md">wallet not opening guide</a> covers the startup log, the data folder lock and the safe mode start.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-crash.md">crash and assertion error guide</a> explains how to read the failing step in the log viewer and how to restart with a read-only wallet copy.
- The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">wallet sync troubleshooting guide</a> covers peer count, sync percentage, last block time and the extra node field.

## Common problems and quick fixes

- **The wallet will not open after an update.** Install the current release from the download table above, then follow the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-not-opening.md">wallet not opening guide</a>.
- **The balance looks wrong after a payment.** Wait for confirmations and check the transaction list as described in the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-balance.md">balance guide</a>.
- **A send stays pending.** Open the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-transaction-pending.md">pending transaction guide</a> and use rebroadcast from the transaction menu.
- **Staking never starts.** Coins must mature first, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-coin-maturity.md">coin maturity guide</a> explains the waiting period.

## Questions people ask

### How do I make a backup of my XBC wallet?

Open File > Backup Wallet in the desktop wallet and save the copy to a separate drive. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">backup guide</a> also covers encrypted backups and the backupwallet command.

### Can I use the same wallet on two computers?

Move a copy of wallet.dat to the second computer and open it with the current release. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-new-computer.md">new computer guide</a> shows the order of steps, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-guide.md">restore guide</a> covers the restore wizard.

### Why does the wallet show zero peers?

The wallet cannot find another node to talk to, so it stays at zero blocks. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">sync guide</a> explains the peer diagnostics and the node field that fixes it.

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


## About and license

These guides describe BitcoinPlus Core as released in v2.8.4. The wallet source is open under the MIT license, and the license file sits in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet">Bitcoin Plus desktop wallet repository</a>. More guides live in <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking">Bitcoin Plus staking guides</a> and <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security">Bitcoin Plus security guides</a>.
