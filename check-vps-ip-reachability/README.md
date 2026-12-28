# How to test a VPS IP from your country before you buy

Ping and TCP tests, what timeout and connection refused mean, and how to check several countries before choosing a VPS for a VPN.

Full guide: [How to test a VPS IP from your country before you buy](https://phantomvps.com/blog/check-vps-ip-reachability?ref=github)

## Exact commands: ping, traceroute / mtr, and TCP port check

```
# Linux / macOS
ping -c 20 TEST_IP
traceroute -n TEST_IP              # or: mtr -rwzc 20 TEST_IP
nc -vz -w 5 TEST_IP 443

# Windows (PowerShell)
ping -n 20 TEST_IP
tracert -d TEST_IP
Test-NetConnection -ComputerName TEST_IP -Port 443
```

---

Taken from the guide above (published 2026-11-06). The guide explains each step; read it before running these.
