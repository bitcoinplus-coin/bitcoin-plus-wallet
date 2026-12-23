![Bitcoin Plus restore from private keys](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# How to Restore Bitcoin Plus XBC from Private Keys in the Desktop Wallet

Bring keys from an old record into the current desktop wallet locally.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


Use the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> for any key work, on your own computer only.

Load the keys from your own records into the local wallet on your computer, then let the wallet sync so it finds the coins behind those keys. The work happens inside the desktop wallet or its console; keys stay on your machine and never go into a website, chat, message or support form. Save a fresh backup after the load finishes.

<!-- ARTICLE-BODY-BEGIN -->

## What you need before you start

You need two things: a record of the private keys from the old wallet, and a computer with the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> installed. The record may be a paper printout, an encrypted note or an export from wallet software. Treat it like cash, because anyone with the keys controls the coins.

If your old computer still holds wallet.dat, the faster path is the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-guide.md">wallet.dat restore guide</a>. Key loading is the route for the case where the wallet file is gone and only the keys remain.

## Load the keys in the local wallet console

1. Start the desktop wallet and let it finish its sync.
2. Open Help then Debug window and switch to the Console tab.
3. Run `importprivkey` with the key from your record, one key at a time.
4. Wait for the wallet to rescan the chain after each key.
5. Check that the expected addresses and balance appear.

The rescan is automatic and can take a few minutes per key. If the wallet asks for the passphrase, enter the passphrase of the wallet on this computer. Do this only in the desktop wallet on your own machine.

## Keep keys off every other surface

The rules in the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-seed-phrase-safety.md">seed phrase and private key safety rules</a> apply the whole time: never paste a key into a website, a browser extension, a chat window, an email or a form, and never share it with a person who offers help.

If a third party asks for your keys before they can help, stop. The team behind the wallet never asks for keys, phrases or the wallet file.

## Save a fresh backup after the load

Once the addresses and balance show in the wallet, close the wallet and copy the new wallet.dat to a separate drive. This backup holds both the original keys and the imported ones. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">Bitcoin Plus wallet backup guide</a> shows the File menu backup and the copy check.

## FAQ

### How do I import an XBC private key?

Open the console in the desktop wallet on your own computer and run importprivkey with the key, then wait for the rescan. Never run the command in a web console or on a machine you do not control.

### The key loads but the balance stays at zero. Why?

The wallet needs a finished sync to see the coins behind a key. Check the sync first, then confirm that the address from your record appears in the wallet.

### Can I import many keys at once?

Yes, one at a time through the console. Each import rescans the chain, so plan the time and keep the wallet open until it finishes.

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

- [Restore a Bitcoin Plus wallet from backup](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-guide.md)
- [Bitcoin Plus wallet backup guide](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
