# Dedicated server with 20 Gbps unmetered: what it means

What a 20 Gbps unmetered dedicated server offers, the arithmetic behind it, and how to check the port and measure throughput on Ubuntu 24.04 or Debian 12.

Full guide: [Dedicated server with 20 Gbps unmetered: what it means](https://phantomvps.com/blog/20gbps-unmetered-dedicated-server?ref=github)

## Check the port on the server

```
ip -br link
```

```
sudo apt update
sudo apt install -y ethtool
sudo ethtool eno1 | grep -E 'Speed|Duplex'
```

```
cat /proc/net/bonding/bond0
```

## Measure real throughput with iperf3

```
sudo apt update
sudo apt install -y iperf3
iperf3 --version
```

```
sudo ufw status
```

```
sudo ufw allow from 198.51.100.20 to any port 5201:5204 proto tcp
```

```
iperf3 -s
```

```
iperf3 -c 203.0.113.10 -P 8 -t 30
iperf3 -c 203.0.113.10 -P 8 -t 30 -R
```

```
for p in 5201 5202 5203 5204; do iperf3 -s -p $p -D; done
```

```
for p in 5201 5202 5203 5204; do iperf3 -c 203.0.113.10 -p $p -P 2 -t 30 & done; wait
```

```
pkill iperf3
sudo ufw delete allow from 198.51.100.20 to any port 5201:5204 proto tcp
```

## Watch real usage over time

```
sudo apt install -y vnstat
sudo systemctl enable --now vnstat
vnstat -l -i eno1
```

---

Taken from the guide above (published 2026-12-13). The guide explains each step; read it before running these.
