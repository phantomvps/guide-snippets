# Check network latency to an exchange from your VPS

Measure ping, TCP connect, TLS and first-byte time from your VPS to an exchange API with ping, mtr and curl, and read the results correctly.

Full guide: [Check network latency to an exchange from your VPS](https://phantomvps.com/blog/measure-latency-to-exchange-vps?ref=github)

## Install the tools

```
sudo apt update
sudo apt install -y curl mtr-tiny iputils-ping
```

## Run ping and mtr

```
ping -c 20 api.example.com
```

```
mtr -rw -c 50 api.example.com
```

## Time a real HTTPS request with curl

```
curl -o /dev/null -s -w 'ip %{remote_ip}\ndns %{time_namelookup}\nconnect %{time_connect}\ntls %{time_appconnect}\nfirst byte %{time_starttransfer}\ntotal %{time_total}\n' https://api.example.com/time
```

## Repeat the test and summarise

```
for i in $(seq 1 20); do curl -o /dev/null -s -w '%{time_namelookup} %{time_connect}\n' https://api.example.com/time; sleep 1; done
```

```
for i in $(seq 1 20); do curl -o /dev/null -s -w '%{time_namelookup} %{time_connect}\n' https://api.example.com/time; sleep 1; done | awk '$NF>0 {t=($NF-$(NF-1))*1000; n++; c+=t; if (t>m) m=t} END {if (n) printf "ok %d avg %.1f ms max %.1f ms\n", n, c/n, m; else print "no successful requests"}'
```

## Check the clock too

```
timedatectl
```

```
sudo apt install -y chrony
chronyc tracking
timedatectl
```

---

Taken from the guide above (published 2026-12-17). The guide explains each step; read it before running these.
