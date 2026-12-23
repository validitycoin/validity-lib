![validity-lib core library for Validity network data](assets/validity-wallet-desktop-staking-download-app-banner.png)

# validity-lib

Core library for working with Validity network data and wallet files. The downloads below are the companion Validity Wallet desktop app.

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v13.2.1.1

<p align="center"><a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`validity-wallet-v13.2.1.1-windows.exe`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`validity-wallet-v13.2.1.1-macos.dmg`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`validity-wallet-v13.2.1.1-linux.zip`](https://github.com/validitycoin/validity-wallet/releases/latest/download/validity-wallet-v13.2.1.1-linux.zip) |


## What this repository does
validity-lib provides shared code for working with Validity network data and wallet files. A library layer keeps common logic in one place, so the wallet and companion tools do not each implement their own versions of address handling, transaction parsing and file access. Validity uses proof of stake 3.0 with proof-of-stake voting (PoSV3) and a boosted proof-of-stake design, and the software line builds on Bitcoin Core 0.13.2 with newer patches.

The official desktop app is Validity Wallet, which runs on Windows, macOS and Linux, keeps keys in wallet.dat on your computer and downloads and verifies the Validity chain itself. Holders use the wallet to receive and send VAL, stake from their own wallet, swap VAL to USDT and send money to a bank account. The companion app on this page is that official wallet. The library in this repository supports the tooling around it and does not ask users to share a password or a private key.

The coin moved from Radium (RADS) to Validity (VAL) at a 1:1 rate, announced on 21-22 December 2020. The current desktop release is v13.2.1.1.

## Who uses it
Developers use validity-lib when they build a Validity tool that must read network data or a wallet file in the same way as the official client. Wallet teams use it to keep parsing and address logic consistent between components. Integrators use it to prepare data for an explorer, a server or an internal report without reimplementing the network rules.

End users do not install the library on its own. They install the companion Validity Wallet desktop app, which brings the full-node client, staking, the swap screen and the wallet file together in one program. For a tool builder, the library is the shared layer that keeps address formats, transaction parsing and wallet file reading consistent with the desktop client.

## Setup
To work with the library, start with the language runtime and build tools described in this repository for your platform. Pull the source, follow the build file for the package manager on your system and run the included checks before you connect a tool to live data. Keep a copy of any test wallet file separate from a wallet that holds real VAL.

For the companion wallet, install the current release from the official release page, let the chain sync finish and set a wallet password before you receive coins. Keep the wallet.dat backup on an offline drive.

When your tool reads a wallet file, use a copy for development and keep the real wallet.dat away from test runs. The library is here to read network data and wallet file formats, not to collect passwords or private keys. A wallet password protects the keys inside wallet.dat on the user's own computer, and no website or chat needs that password or a private key to read chain data.

The same wallet.dat format works across the Windows, macOS and Linux builds of Validity Wallet. That makes a backup from one desktop readable on another after a restore, and it lets a developer test parsing on any platform with a copy of a real wallet file. Check the release tag and the SHA-256 value of the companion installer when you match a tool version to a wallet version, and update both sides together.

## Contents
The repository groups the core modules for network data handling, wallet file access and shared data types, together with the build files and the documentation that describes the public interface. The package is designed to be included by other Validity tools rather than run as a graphical program. The official desktop app carries the banners, badges and release files on the main repository.

Keep the package version aligned with the wallet release you support. When the wallet moves to a new release tag, update the library build and rerun the checks against a copy of a wallet file created on the previous version. Record which release tag each tool targets, so a support answer matches the file a user actually runs.

The guides in the Validity hubs link the same release files for all three desktop systems. They cover setup, backups, staking, sync repairs and the swap and explorer tasks that use the data layer this library supports.

## Documentation and license
The main documentation for end users is the Validity Wallet README at <a href="https://github.com/validitycoin/validity-wallet">validitycoin/validity-wallet</a>. The companion app downloads are listed in the download block above, and every release file is published with its SHA-256 value on the <a href="https://github.com/validitycoin/validity-wallet/releases/latest">release page</a>.

The Validity Wallet desktop app is free and open source under the MIT licence, and the full licence text sits in the main repository. For wallet tasks in plain words, start with the <a href="https://github.com/validitycoin/validity-wallet-guide">Validity Wallet guide hub</a> and the <a href="https://github.com/validitycoin/validity-core-help">Validity Core help hub</a>.
