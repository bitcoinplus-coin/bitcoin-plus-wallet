![Bitcoin Plus wallet new computer guide](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# How to Move a Bitcoin Plus Wallet to a New Computer

Copy the backup, install the current release and restore on the new machine.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Install the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> on the new computer before you move the keys.

Back up wallet.dat on the old computer, copy the file to a drive you control, and install the current release on the new machine. Close the old wallet, put the backup in the new data folder, start the new wallet and let it sync. When the balance matches, clean up the shared copies and keep one fresh backup.

<!-- ARTICLE-BODY-BEGIN -->

## Back up on the old machine first

Open the old wallet and let it sync so the wallet file holds the newest keys. Choose File then Backup Wallet, save the copy to an external drive and confirm the file exists on the drive.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">Bitcoin Plus wallet backup guide</a> covers the menu action, the backupwallet command and the passphrase rules. If the wallet is encrypted, bring the passphrase along in a separate place, not in the same folder as the file.

## Install the release on the new machine

Download the installer for the new computer from the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus release page</a> and finish the setup. Start the wallet once, close it, and open Help then About to note the data folder on the new machine.

The setup steps are the same as a first install; the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-install-setup.md">Bitcoin Plus wallet setup checklist</a> lists the order for the first run.

## Copy the wallet file and start the new wallet

1. Close the wallet on both computers.
2. Open the data folder on the new computer.
3. Copy your backup into the folder and name it wallet.dat.
4. Start the wallet, enter the passphrase if the file is encrypted, and let the sync finish.
5. Compare the balance and the address list with the old computer.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-guide.md">Bitcoin Plus wallet restore guide</a> covers the file swap in detail if the wallet shows a different balance after the sync.

## Clean up shared copies

Once the new wallet works, stop using the old installation. Remove wallet.dat from shared drives, USB sticks and cloud folders that the wallet no longer needs, and keep only the backup copies you will actually check. An extra copy with the keys is a risk with no benefit.

When you only want to look at the balance on another computer, use watch-only mode in the wallet. It shows balances, history and staking progress without the spending keys, so the keys stay on one machine.

## FAQ

### Can I run the same wallet on two computers?

Keep one active wallet. Two programs that open the same wallet file drift apart and duplicate transactions, so restore the file on the new computer and retire the old install.

### Do I have to download the whole chain again?

Yes, the new computer starts with an empty block chain and syncs from the network. The wallet file brings the keys; the chain data comes from the network.

### The balance differs after the move. What do I check?

Let the sync finish first. Then compare the addresses in both wallets and repeat the copy step if the backup file was older than your last transaction.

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
- [Restore a Bitcoin Plus wallet](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-guide.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
