![MYCE docker node setup for the MYCE chain](assets/myce-wallet-download-app-banner.png)

# MYCE Docker: Run MYCE (YCE) Nodes in Containers

A Docker setup for MYCE (YCE) nodes. The downloads below are the companion MYCE WALLET desktop app.

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


> The Dockerfile in this repository builds the mycewallet image, which runs MYCE nodes with RPC on port 4515 and chain data in the volume /myce/.myce.

## What this repository does

This repository packages a MYCE node as a Docker image. The Dockerfile builds the image mycewallet:1.0.0, which starts a MYCE node inside a container. The node saves its chain data in the volume /myce/.myce, so the blockchain stays on the host disk while the container runs. The node exposes its RPC interface on port 4515, which lets your tools, the explorer and a masternode setup reach the node over the local network.

Docker gives a node operator a repeatable way to run MYCE software on a host that already uses containers. You build the image once, create a container from it and attach a volume for the data. The volume survives container restarts and image rebuilds, so the chain does not need to download again after a change. A second container can share a copy of the same volume.

## Who uses it

Masternode operators use this repository to run the always-on node side of a MYCE masternode. The node must stay connected day and night, so a container that restarts on boot and keeps its data in a volume fits the job. Port 4515 lets the operator run wallet RPC calls against the node from the same host.

Holders who run a MYCE node for staking or for personal use can use the same image. The [MYCE masternode guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode.md) explains the 100,000 YCE collateral that the network requires for a masternode, and the [MYCE masternode setup guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode-setup.md) covers the wallet side and the node host side together.

Developers use the image to test MYCE software against a real node without installing the node directly on the host. The companion wallet that holds the collateral is the MYCE WALLET desktop app; its install files are in the install section below and the [MYCE WALLET release page](https://github.com/myce-network/myce-desktop-wallet/releases/latest) lists their SHA-256 values.

## Setup

Start with a host that has Docker installed and enough disk space for the MYCE chain. Build the image from the Dockerfile in this repository so the local image is named mycewallet:1.0.0. Create a volume for the chain data and mount it at /myce/.myce inside the container. Publish port 4515 on the host so the RPC interface is reachable from your tools.

The node starts in the container and begins syncing the chain. Test the RPC interface with a call on port 4515 once the node is running. The [MYCE block explorer guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md) explains how to compare the block height of a node with the chain tip, which is the quickest way to confirm that a fresh node is in sync.

One value helps when several nodes share a host: the image includes the data volume at /myce/.myce and the helper script `docker_clone_vol.sh`, which copies a volume so a new node starts from an existing chain copy. The README in this repository also notes a known connection issue when several nodes start at the same time: peer connections can be dropped when containers start together. The workaround is to stop the running nodes, start the new one first and then start the rest, or to clone the volume with the helper script.

## Contents

The repository holds the Dockerfile that builds the mycewallet:1.0.0 image, the helper script `docker_clone_vol.sh` for copying the chain volume and the README with the node details. The default branch is `main` and the history counts six commits.

The companion download block above lists the MYCE WALLET files for Windows, macOS and Linux. Check a file with the instructions in the [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md) before you run it.

## Documentation and license

The documentation for this repository stays inside this GitHub account. The [MYCE masternode guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode.md) explains the node role and the [MYCE blockchain guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-blockchain.md) explains the chain the node serves. For the wallet that holds a masternode collateral, start from the [MYCE WALLET download guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md).

The MYCE WALLET app in the myce-desktop-wallet repository is published under the MIT license; read the LICENSE file there for the full terms. See the files in this repository for the terms that apply to the Docker setup. A node holds no wallet keys unless you put a wallet on it, and no step in this project asks for a recovery phrase or a private key.

## How to install MYCE WALLET

### Windows
Quick install (CMD, PowerShell or Git Bash):

```cmd
curl.exe -fLo setup.exe https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe
powershell.exe -NoProfile -Command "Start-Process ./setup.exe"
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe">myce-wallet-v3.0.5-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg">myce-wallet-v3.0.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install (no quick install command for this file):
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip">myce-wallet-v3.0.5-linux.zip</a>.
2. Extract the ZIP archive to a folder you control.
3. Open the extracted folder and start the MYCE WALLET program.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
sha256sum myce-wallet-v3.0.5-linux.zip
```
