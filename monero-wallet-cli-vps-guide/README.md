# Monero Wallet CLI on a VPS: Create and Use a Wallet

Install monero-wallet-cli on an Ubuntu 24.04 or Debian 12 VPS, create a wallet, connect to a node, check the balance, send XMR and back up the seed safely.

Full guide: [Monero Wallet CLI on a VPS: Create and Use a Wallet](https://phantomvps.com/blog/monero-wallet-cli-vps-guide?ref=github)

## Before you start

```
sudo apt update
sudo apt install -y wget bzip2
```

## Download and verify the wallet

```
cd ~
wget -O monero-linux-x64.tar.bz2 https://downloads.getmonero.org/cli/linux64
sha256sum monero-linux-x64.tar.bz2
```

```
tar -xjf monero-linux-x64.tar.bz2
cd monero-x86_64-linux-gnu-*
./monero-wallet-cli --version
```

## Create a wallet

```
mkdir -m 700 ~/wallets
```

```
./monero-wallet-cli --generate-new-wallet ~/wallets/main
```

```
./monero-wallet-cli --generate-new-wallet ~/wallets/main --daemon-address 203.0.113.10:18089
```

```
./monero-wallet-cli --wallet-file ~/wallets/main
```

## Everyday commands

```
transfer ADDRESS 0.05
```

## Back up and restore

```
./monero-wallet-cli --restore-deterministic-wallet --generate-new-wallet ~/wallets/restored
```

---

Taken from the guide above (published 2026-12-26). The guide explains each step; read it before running these.
