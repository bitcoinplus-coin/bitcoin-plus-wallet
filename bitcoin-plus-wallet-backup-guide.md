![Bitcoin Plus wallet backup guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus Wallet Backup Guide: wallet.dat and Backup Wallet

Copy wallet.dat to separate storage and check the copy exists.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Make the backup with the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> so the file format matches the version you run.

Open the wallet, choose File then Backup Wallet, and save the copy to a drive that is separate from the computer. Confirm that the file exists at the destination and keep the copy private. If the wallet is encrypted, store the passphrase apart from the backup so the file stays protected.

<!-- ARTICLE-BODY-BEGIN -->

## What wallet.dat holds

The file wallet.dat holds the private keys and the address records for your XBC. A balance screenshot or a list of transactions does not replace it, because neither one lets the wallet spend coins. The block chain records balances, and the wallet file records the keys that control them. The <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> writes wallet.dat in its data folder.

The wallet also ships a command-line backup: `backupwallet` copies the live wallet to a file or folder you name and is the safe choice while the wallet runs. Both paths produce a file you can restore later.

## Save a backup from the File menu

1. Open the desktop wallet and unlock it if it is encrypted.
2. Choose File then Backup Wallet.
3. Pick a destination on a separate drive or a network share you control.
4. Name the file with today's date, for example wallet-2026-12-22.dat.
5. Confirm that the wallet shows its success message and that the file is on disk.

Repeat the backup after every large change: new addresses, big sends, or a restored wallet. Keep older copies until a newer copy restores cleanly.

## Encrypt the wallet and store the passphrase

Open Settings and choose Encrypt Wallet, then enter a strong passphrase. From then on the wallet asks for the passphrase at start-up, and it signs no transaction without it. The passphrase is not stored in wallet.dat, so a copy of the file alone cannot open the coins.

Write the passphrase on paper and keep it in a different place from the backup. An encrypted wallet without its passphrase is locked, and a passphrase without the wallet file gives access to nothing.

## Keep copies that you can actually use

Move the backup off the computer: an external drive, a second machine or a private cloud folder that only you can open. Check the copy on the drive by opening the folder and comparing the file size and date. Do not email the file to yourself or leave it in a chat, because the file carries the keys.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-seed-phrase-safety.md">seed phrase and private key safety rules</a> cover the warnings that apply to the file and the passphrase.

## Restore a copy to prove it works

A backup that was never opened is a guess. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-guide.md">Bitcoin Plus wallet restore guide</a> takes the copy through a full restore on a spare folder or computer, which proves the file before you need it.

When the wallet moves to a new machine, the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-new-computer.md">move wallet to a new computer guide</a> keeps the copy and the new installation in step.

## FAQ

### How do I back up an encrypted XBC wallet?

Choose File then Backup Wallet as usual; the saved file stays encrypted with the passphrase. Store the passphrase in a separate safe place because the backup cannot open without it.

### Where does the wallet store wallet.dat?

The wallet keeps wallet.dat in its data folder, the location shown at first run and in Help then About. On Windows that folder sits under your user profile; on macOS and Linux it sits under your home folder.

### How do I know which wallet file is mine?

The wallet on your computer writes the newest wallet.dat in its own data folder. Older files you find elsewhere are copies from earlier backups, so mark each backup with a date and keep one active file.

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

- [Restore a Bitcoin Plus wallet](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-guide.md)
- [Move a wallet to a new computer](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-new-computer.md)
- [Bitcoin Plus seed phrase safety rules](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-seed-phrase-safety.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
