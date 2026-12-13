# Run a Monero node and P2Pool on a VPS: step by step

Run monerod and a P2Pool node on one Linux VPS: verified downloads, systemd services, firewall, a safe Stratum tunnel and checks. Tested on 11 Dec 2026.

Full guide: [Run a Monero node and P2Pool on a VPS: step by step](https://phantomvps.com/blog/monero-node-and-p2pool-on-a-vps?ref=github)

## Step 1: prepare the server

```
sudo apt update && sudo apt upgrade -y
sudo apt install -y ufw gnupg curl bzip2 chrony
```

```
sudo adduser --system --group --home /var/lib/monero monero
sudo adduser --system --group --home /var/lib/p2pool p2pool
```

```
sudo ufw limit 22/tcp
sudo ufw allow 18080/tcp
sudo ufw allow 37888/tcp
sudo ufw enable
sudo ufw status
```

## Step 2: install and verify monerod

```
cd /tmp
wget -O binaryfate.asc https://raw.githubusercontent.com/monero-project/monero/master/utils/gpg_keys/binaryfate.asc
gpg --keyid-format long --with-fingerprint binaryfate.asc
gpg --import binaryfate.asc
wget -O hashes.txt https://www.getmonero.org/downloads/hashes.txt
gpg --verify hashes.txt
wget -O monero-linux-x64.tar.bz2 https://downloads.getmonero.org/cli/linux64
sha256sum monero-linux-x64.tar.bz2
grep -i linux-x64 hashes.txt
```

```
tar -xjf monero-linux-x64.tar.bz2
sudo install -m 0755 monero-*/monerod /usr/local/bin/monerod
monerod --version
```

## Step 3: the monerod service

```
[Unit]
Description=Monero node
After=network-online.target
Wants=network-online.target

[Service]
User=monero
Group=monero
ExecStart=/usr/local/bin/monerod --non-interactive --prune-blockchain --data-dir /var/lib/monero --zmq-pub tcp://127.0.0.1:18083 --out-peers 32 --in-peers 64 --enforce-dns-checkpointing --enable-dns-blocklist --rpc-bind-ip 127.0.0.1 --rpc-bind-port 18081 --restricted-rpc --no-igd
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl daemon-reload
sudo systemctl enable --now monerod
sudo journalctl -u monerod -f
```

```
ss -ltn | grep -E ':(18080|18081|18083)'
curl -s http://127.0.0.1:18081/get_info | grep -E '"(height|target_height|synchronized|restricted)"'
```

## Step 5: install P2Pool

```
cd /tmp
wget https://github.com/SChernykh/p2pool/releases/download/v4.18.1/p2pool-v4.18.1-linux-x64.tar.gz
wget https://github.com/SChernykh/p2pool/releases/download/v4.18.1/sha256sums.txt.asc
sha256sum p2pool-v4.18.1-linux-x64.tar.gz
grep -A2 'p2pool-v4.18.1-linux-x64' sha256sums.txt.asc
```

```
tar -xzf p2pool-v4.18.1-linux-x64.tar.gz
sudo install -m 0755 p2pool-v4.18.1-linux-x64/p2pool /usr/local/bin/p2pool
p2pool --version
```

## Step 6: the P2Pool service

```
[Unit]
Description=P2Pool node
After=monerod.service
Requires=monerod.service

[Service]
User=p2pool
Group=p2pool
ExecStart=/usr/local/bin/p2pool --host 127.0.0.1 --rpc-port 18081 --zmq-port 18083 --wallet YOUR_WALLET_ADDRESS --mini --stratum 127.0.0.1:3333 --no-upnp --data-dir /var/lib/p2pool --no-console-log
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl daemon-reload
sudo systemctl enable --now p2pool
sudo systemctl status p2pool
```

```
sudo grep -E 'WARNING|ERROR' /var/lib/p2pool/p2pool.log
```

## Step 7: connect your own miner safely

```
ssh -N -L 3333:127.0.0.1:3333 your-user@your-server
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
